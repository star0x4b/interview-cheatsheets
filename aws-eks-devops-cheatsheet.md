# Modern AWS Kubernetes (EKS) Cheatsheet for DevOps Interviews

This sheet is a refresher on Kubernetes on Amazon Web Services (AWS). Amazon Elastic Kubernetes Service (EKS) is the managed Kubernetes service of AWS. The sheet covers compute, scaling, networking, storage, identity, deployment and hard interview questions. It is for senior and staff-level interview preparation. Hard terms are explained in the glossary at the end.

---

## Table of Contents

1. [EKS Cluster Architecture](#1-eks-cluster-architecture)
2. [EKS Modes: Standard vs Auto Mode](#2-eks-modes-standard-vs-auto-mode)
3. [Compute Options for Worker Nodes](#3-compute-options-for-worker-nodes)
4. [Karpenter — Modern Node Autoscaling](#4-karpenter--modern-node-autoscaling)
5. [Pod-Level Autoscaling (HPA / VPA / KEDA)](#5-pod-level-autoscaling-hpa--vpa--keda)
6. [Networking — VPC CNI and Pod Networking](#6-networking--vpc-cni-and-pod-networking)
7. [Cross-VPC / Cross-Account / Cross-Region Connectivity](#7-cross-vpc--cross-account--cross-region-connectivity)
8. [VPC Lattice for EKS](#8-vpc-lattice-for-eks)
9. [Ingress & Load Balancing](#9-ingress--load-balancing)
10. [Storage Classes & CSI Drivers](#10-storage-classes--csi-drivers)
11. [Identity & Security — IRSA vs EKS Pod Identity](#11-identity--security--irsa-vs-eks-pod-identity)
12. [Secrets Management](#12-secrets-management)
13. [Observability](#13-observability)
14. [GitOps & Deployment Patterns](#14-gitops--deployment-patterns)
15. [Cluster Upgrades](#15-cluster-upgrades)
16. [Cost Optimization](#16-cost-optimization)
17. [Disaster Recovery & Multi-Cluster Patterns](#17-disaster-recovery--multi-cluster-patterns)
18. [Tricky Interview Questions](#18-tricky-interview-questions)
19. [Quick Reference Tables](#19-quick-reference-tables)
20. [Glossary](#glossary)

---

## 1. EKS Cluster Architecture

An EKS cluster has two parts. AWS runs the control plane. You run the data plane (the worker nodes), except in Auto Mode.

**Control plane**
- AWS manages it fully. The API servers run in at least 2 Availability Zones (AZs). etcd runs across 3 AZs.
- AWS isolates each cluster from other clusters.
- You pay a flat $0.10/hr per cluster.
- Extended Support adds about $0.50/hr per cluster. It starts when a version is past Standard Support.

**Data plane** — this is your responsibility (except in Auto Mode). The choices are:
- Managed Node Groups (MNG)
- Self-managed nodes (Amazon EC2 instances that you patch yourself)
- Fargate (serverless pods)
- EKS Auto Mode (AWS-managed nodes through Karpenter)
- EKS on Outposts / EKS Anywhere / EKS Hybrid Nodes (for on-premises)

**API endpoint modes:**
- **Public** — you can reach it from the internet. You can add an optional allow-list of CIDR ranges.
- **Public + Private** — the public endpoint accepts only the allowed CIDR ranges. Traffic from the VPC uses the private endpoint.
- **Private only** — you need a VPN, Direct Connect, PrivateLink, or VPC Lattice (newer).

**Add-ons** — AWS manages the lifecycle of these components: VPC CNI, kube-proxy, CoreDNS, EBS CSI, EFS CSI, Mountpoint S3 CSI, Snapshot Controller, Pod Identity Agent, and ADOT (AWS Distro for OpenTelemetry).

---

## 2. EKS Modes: Standard vs Auto Mode

EKS has two modes. In Standard mode, you manage the nodes. In Auto Mode, AWS also manages compute, storage and networking.

EKS Auto Mode became generally available (GA) in December 2024, at re:Invent. It moved the shared responsibility line. AWS now manages the lifecycle of compute, storage and networking, not only the control plane.

| Aspect | Standard EKS | EKS Auto Mode |
|---|---|---|
| Control plane | AWS-managed | AWS-managed |
| Node provisioning | You (MNG / self-managed / Karpenter you install) | AWS-managed Karpenter, no node groups visible |
| OS patching | You (or MNG rolls AMIs) | AWS (Bottlerocket, auto-rotated every ~21 days) |
| CNI / kube-proxy / CoreDNS | Run as pods you manage | AWS manages them; they do not run as pods |
| EBS CSI, ALB controller | Add-ons you install | Built-in |
| GPU support | Install NVIDIA device plugin | NVIDIA plugin + DCGM exporter pre-installed |
| Node SSH / SSM access | Available | **Not allowed** (nodes are locked down) |
| Custom AMIs | Yes | No |
| Pricing | EC2 + $0.10/hr cluster | EC2 + ~12% Auto Mode fee + $0.10/hr cluster |

**When to choose Auto Mode:**
- New (greenfield) clusters.
- Small platform teams.
- You want AWS to do OS patching.
- You accept Bottlerocket and the defaults that AWS sets.

**When to stay on Standard:**
- You need custom Amazon Machine Images (AMIs) or special kernels.
- You need SSM (AWS Systems Manager) or SSH access to nodes.
- You work in a regulated environment that needs fine-grained control.
- You already have a mature, tuned Karpenter setup.

---

## 3. Compute Options for Worker Nodes

Worker nodes run your pods. Each option gives a different balance between control and operational work.

### Managed Node Groups (MNG)
- EKS manages EC2 Auto Scaling groups (ASGs) for you.
- AWS rotates the AMI and drains nodes during an update.
- MNG supports launch templates, custom AMIs, taints and labels.
- Use it for predictable baseline capacity. Add Karpenter for bursts.

### Self-managed nodes
- You own the ASG and the launch template.
- You need them for very custom AMIs, unusual kernel parameters, or special GovCloud cases.
- Today, they are seldom the correct choice.

### Fargate
- Serverless pods. Each pod runs in its own micro-VM (Firecracker).
- There is no node management. There are no DaemonSets, no privileged containers, and no HostPath or HostNetwork.
- Pods start slower: about 30-60s cold start.
- Fargate Profiles select the pods (by namespace and label selectors).
- Use it for low-traffic services, isolated workloads, build runners, and system pods that you want to isolate.

### EKS Auto Mode (Karpenter-as-a-service)
- AWS-managed Karpenter creates nodes just in time.
- It uses Bottlerocket AMIs. AWS patches them. The maximum node lifetime is 21 days.
- See section 2 for the trade-offs.

### Bottlerocket vs Amazon Linux 2023
- **Bottlerocket** — an OS made only for containers. It has a small attack surface and atomic A/B updates. It is the default in Auto Mode.
- **AL2023** (Amazon Linux 2023) — a general-purpose OS with familiar tools. It is the default for new MNGs.
- **AL2** (Amazon Linux 2) — EKS stopped releasing AL2 AMIs on November 26, 2025. The AL2 operating system reached end of life (EOL) on June 30, 2026. Do not use it for new nodes.

---

## 4. Karpenter — Modern Node Autoscaling

Karpenter is a node autoscaler. It replaces Cluster Autoscaler (CAS) and is faster and more flexible. **Key idea:** CAS uses pre-defined ASGs with fixed instance types. Karpenter reads the pending pods and launches the cheapest EC2 instance that meets their requirements.

### Karpenter v1 API (GA August 2024)

Karpenter uses two Custom Resource Definitions (CRDs):
- **`NodePool`** (`karpenter.sh/v1`) — scheduling constraints, disruption policy, and limits.
- **`EC2NodeClass`** (`karpenter.k8s.aws/v1`) — AWS settings: AMI family, subnets, security groups, IAM role, user data, and kubelet config. In v1, the kubelet config moved here from NodePool.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64", "arm64"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["5"]
      expireAfter: 720h   # force node refresh every 30d
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 30s
  limits:
    cpu: 1000
    memory: 1000Gi
  weight: 10
```

### Karpenter vs Cluster Autoscaler

| | Cluster Autoscaler | Karpenter |
|---|---|---|
| Node selection | Tied to pre-defined ASGs | Picks any allowed instance type at launch |
| Speed | ~2-5 min to scale up | ~30-60 sec |
| Bin-packing | Limited (ASG-bound) | Strong (consolidation) |
| Spot diversification | Manual (multiple ASGs) | Automatic across types |
| Consolidation | No | Yes (replaces underutilized nodes) |

### Karpenter pitfalls
- **Topology spread constraints** can force you onto expensive instance types. Set the AZs (zones) explicitly.
- **Consolidation** can interrupt pods if PodDisruptionBudgets (PDBs) are missing or wrong. Always set `PodDisruptionBudgets`.
- The **`do-not-disrupt`** annotation on a pod blocks voluntary disruption. Use it for batch jobs.
- **`do-not-disrupt`** on a node blocks all consolidation for that node. Use it only when necessary.
- Karpenter handles Spot interruptions through an SQS queue and EventBridge. Make sure that you configure the interruption queue.
- `NodeClaim` is immutable in v1. A change needs a new claim, so drift causes node replacement.

### Disruption controls
- `WhenEmpty` — delete only empty nodes (safest).
- `WhenEmptyOrUnderutilized` — replace nodes that are not well packed with smaller ones (most efficient).
- `Budgets` — limit how many nodes Karpenter can disrupt in a time window.

---

## 5. Pod-Level Autoscaling (HPA / VPA / KEDA)

These tools change the number or the size of pods. Karpenter then adds or removes nodes to fit those pods.

- **HPA** (Horizontal Pod Autoscaler) — scales replicas on CPU, memory or custom metrics. It needs metrics-server (CPU/memory) or Prometheus Adapter / CloudWatch Metrics Adapter (custom metrics).
- **VPA** (Vertical Pod Autoscaler) — recommends or applies correct requests and limits. **Do not run VPA in `Auto` mode with HPA on the same metric.** They work against each other.
- **KEDA** (Kubernetes Event-Driven Autoscaling) — scales on 70+ event sources: SQS depth, Kafka lag, CloudWatch, Redis, cron, Prometheus. It uses HPA internally. Its most important feature is scale to zero.
- **Cluster Proportional Autoscaler** — scales replicas based on cluster size. It is used for CoreDNS.

**Interview tip:** A common question is "How do you scale a queue worker?" The modern answer is KEDA + the SQS scaler + Karpenter. It scales to zero when the queue is empty.

---

## 6. Networking — VPC CNI and Pod Networking

The Container Network Interface (CNI) plugin gives each pod a network address. On EKS, the default AWS VPC CNI gives pods real IP addresses from your Virtual Private Cloud (VPC).

### AWS VPC CNI (default)
- Each pod gets a real VPC IP from an Elastic Network Interface (ENI) attached to the node.
- The IPs come from the **same subnet as the node**. With custom networking, they can come from a different subnet.
- ENI and IP limits per instance type limit pod density. Max pods = `MaxENI × (IPsPerENI − 1) + 2`. The short form `MaxENI × IPsPerENI − 1` is not exact for all instance types.
- **Prefix Delegation** gives `/28` prefixes instead of single secondary IPs. It greatly increases pod density on Nitro instances.
- **Custom networking** — pods get IPs from a different subnet. This is often a secondary CIDR like `100.64.0.0/16`. It solves VPC IP exhaustion.
- **Security Groups for Pods** — assign security groups (SGs) to single pods through the SG policy CRD.

### Alternative CNIs
- **Cilium** — eBPF data plane, NetworkPolicies with Layer 7 (L7) rules, Hubble for observability. It can replace kube-proxy.
- **Calico** — mature NetworkPolicy. It can run on top of VPC CNI in policy-only mode.
- **AWS VPC CNI + Cilium chaining** — VPC CNI does IP address management (IPAM). Cilium does policy and observability.

### Common pitfalls
- **VPC IP exhaustion** — a `/16` runs out faster than you expect with prefix delegation. Use a secondary CIDR. `100.64.0.0/10` is RFC 6598 space. It is not RFC 1918 space, but it is routable in a VPC.
- **CoreDNS scaling** — the default of 2 replicas is not sufficient at scale. Use Cluster Proportional Autoscaler or NodeLocal DNSCache.
- **NodeLocal DNSCache** — a DaemonSet that runs a CoreDNS cache on each node. It greatly decreases DNS latency and conntrack pressure.

---

## 7. Cross-VPC / Cross-Account / Cross-Region Connectivity

Interviewers often ask about this area. There are **many** options. The correct one depends on scale, overlapping CIDRs, account and region boundaries, and Layer 4 (L4) vs Layer 7 (L7) traffic.

### Cross-VPC (same region, same account)

| Option | When to use | Limits |
|---|---|---|
| **VPC Peering** | 2 VPCs, non-overlapping CIDRs, simple | No transitive routing; doesn't scale to many VPCs |
| **Transit Gateway (TGW)** | Hub-and-spoke for many VPCs | $0.05/hr + data; route tables per attachment |
| **VPC Lattice** | Service-to-service L7, overlapping CIDRs OK | App-layer only (HTTP/HTTPS/gRPC); not for pod-to-pod IP traffic |
| **PrivateLink (VPC Endpoint Service)** | Expose a single service via NLB | One-way; client → provider |
| **Shared VPC (RAM)** | Multiple accounts in one VPC | Single blast radius |

### Cross-Account
- **TGW + RAM** — AWS Resource Access Manager (RAM) shares the TGW across accounts. You attach VPCs from many accounts.
- **VPC Lattice + RAM** — share Service Networks across accounts. It works with overlapping CIDRs. This is its main advantage.
- **PrivateLink** — the most common pattern to expose a service to other accounts (SaaS style).
- **Cross-account VPC Peering** — it works, but it does not scale.

### Cross-Region
- **TGW Inter-Region Peering** — peer TGWs in different regions. This is the most common enterprise pattern.
- **VPC Peering inter-region** — point-to-point. It does not scale.
- **Cloud WAN** — an AWS-managed global network for many regions and accounts. It is a layer on top of TGW and peering.
- **Site-to-Site VPN over Internet** — low cost, lower throughput.
- **AWS Direct Connect + Transit Gateway** — connects on-premises to many regions.

### Cross-Cluster Kubernetes specifically

| Pattern | Description |
|---|---|
| **Submariner** | OSS, connects pod/service networks across clusters via IPSec/VXLAN |
| **Cilium Cluster Mesh** | eBPF-based, service discovery across clusters, identity-aware policies |
| **Istio multi-cluster** | Service mesh spanning clusters via east-west gateways |
| **VPC Lattice + Gateway API Controller** | AWS-native, light service mesh; no sidecars |
| **Cross-cluster Service API (KEP-1645)** | Upstream Kubernetes multi-cluster services, still close to alpha |

**Key point for interviews:** VPC Lattice is the AWS answer for cross-cluster service connectivity. Use it when CIDRs overlap and you do not want to run Istio. It does L7 routing and IAM-based authentication, similar to mutual TLS (mTLS). It works across accounts through RAM. It needs no TGW, no peering and no NAT.

---

## 8. VPC Lattice for EKS

VPC Lattice is a fully managed L7 application network. It connects services across VPCs, accounts and compute types (EKS, ECS, EC2, Lambda). Think of it as a managed control plane for service-to-service traffic.

### Components
- **Service Network** — a logical group. You associate VPCs and services with it.
- **Service** — a logical destination (target groups with HTTP/HTTPS/gRPC listeners).
- **Target Group** — Lambda, IPs, instance IDs, ALB, or a Kubernetes Service (through the controller).
- **Auth Policies** — IAM-based authorization (SigV4 request signing).

### EKS integration
- Install the **AWS Gateway API Controller** in your cluster.
- Use the upstream Kubernetes **Gateway API** CRDs (`Gateway`, `HTTPRoute`, `GRPCRoute`).
- The controller reconciles these objects and creates VPC Lattice resources.

### Why it matters
- **Overlapping CIDR** — pods in cluster A can talk to pods in cluster B, even if both VPCs use `192.168.0.0/16`.
- **No sidecars** — Istio usually uses sidecars; Lattice does not.
- **Auth via IAM** — pods authenticate with Pod Identity. VPC Lattice enforces the auth policy.
- **Private EKS API access** — a newer pattern. Expose the EKS API endpoint through Lattice instead of TGW or peering.

### Lattice limitations
- HTTP/HTTPS/gRPC only. It does not carry raw TCP/UDP.
- About 10 Gbps per service network association (check the current quotas).
- You pay per request and per GB ($/req + $/GB).

---

## 9. Ingress & Load Balancing

Ingress and load balancers bring outside traffic to your pods. On EKS, the AWS Load Balancer Controller creates the AWS load balancers for you.

### AWS Load Balancer Controller
It is the standard controller. It reconciles:
- **`Ingress`** → ALB (Application Load Balancer, L7)
- **`Service type=LoadBalancer` with annotations** → NLB (Network Load Balancer, L4)

### IP vs Instance targeting
- **`target-type: ip`** (preferred) — registers pod IPs directly. It works with Fargate. Traffic does not take an extra hop through `kube-proxy`.
- **`target-type: instance`** — registers nodes. Traffic goes NodePort → kube-proxy → iptables/IPVS.

### IngressGroup
Many `Ingress` resources can share one ALB through `alb.ingress.kubernetes.io/group.name`. This saves money and prevents too many ALBs.

### Gateway API
Gateway API is the successor to the Ingress API. These controllers support it:
- AWS Load Balancer Controller (ALB-backed Gateway)
- AWS Gateway API Controller (VPC Lattice-backed Gateway)
- Cilium, Istio, and others

### Other options
- **NLB** — for non-HTTP traffic, very low latency, keeping the source IP, and gRPC (without ALB tuning).
- **CLB** (Classic Load Balancer) — deprecated. Do not use it.
- **External-DNS** — copies Ingress and Service hostnames to Route 53.

---

## 10. Storage Classes & CSI Drivers

A Container Storage Interface (CSI) driver connects Kubernetes to an AWS storage service. A StorageClass tells Kubernetes which driver and settings to use for a new volume.

### EBS CSI Driver (`ebs.csi.aws.com`)
- Elastic Block Store (EBS) is block storage. It is ReadWriteOnce and bound to one AZ.
- Example: a PVC in `us-east-1a` can attach only to nodes in `us-east-1a`.
- Volume types: `gp3` (default, recommended), `gp2` (legacy), `io1`/`io2` (provisioned IOPS), `st1`/`sc1` (throughput HDD / cold HDD).
- **`gp3` is almost always the correct default.** It costs less than `gp2`. You can set IOPS and throughput independently of size.
- It supports volume expansion and snapshots (through the Snapshot Controller).
- **Topology-aware:** use `WaitForFirstConsumer`. The PVC then binds in the same AZ as the pod.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
  iops: "3000"
  throughput: "125"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
```

### EFS CSI Driver (`efs.csi.aws.com`)
- Elastic File System (EFS) is NFS storage. It is ReadWriteMany and works across AZs.
- Access points give sub-directories. They enforce per-namespace quotas and POSIX UID/GID.
- Use it for shared data: ML training, CMS uploads, build caches.
- Watch the latency. It is NFS, not block storage.

### FSx CSI Drivers
- **FSx for Lustre** — a high-performance parallel file system for ML and HPC. S3 can back it.
- **FSx for OpenZFS** — POSIX, snapshots, ReadWriteMany (RWX).
- **FSx for NetApp ONTAP / Windows File Server** — less common, but supported.

### Mountpoint for S3 CSI
- Mounts an S3 bucket as a file system in a pod.
- Use it for read-heavy workloads (ML datasets, logs).
- It is not a real file system. It has no random writes and no rename. Be careful with eventual consistency.
- It is cheap, and the capacity is almost unlimited.

### Instance Store
- Local NVMe disks on `i3`/`i4i`/`m5d`/`r5d` and similar types.
- It is ephemeral. The data is lost when the node stops.
- Use it for high-IO scratch space and caches. Provision it with local-volume-provisioner or use it directly.

### Snapshot & DR
- **VolumeSnapshot** CRD through the Snapshot Controller (add-on).
- **AWS Backup** backs up EBS, EFS and FSx on a schedule, with cross-region copy.
- **Velero** — cluster-level backup (manifests + PV snapshots). It is good for migrations.

---

## 11. Identity & Security — IRSA vs EKS Pod Identity

Pods need AWS credentials to call AWS APIs. IRSA and Pod Identity give each pod its own IAM role, so pods do not use the node role.

### IRSA (IAM Roles for Service Accounts)
- The original pattern (since 2019).
- The ServiceAccount has the annotation `eks.amazonaws.com/role-arn: arn:aws:iam::...`.
- It works through an **OpenID Connect (OIDC) provider** trust between the cluster and IAM.
- The pod gets a projected JSON Web Token (JWT). It calls the Security Token Service (STS) `AssumeRoleWithWebIdentity`.
- **Per-cluster setup:** you must register the OIDC provider of each cluster in each account that has roles.
- **Cross-account works.** The trust policy of the remote role must trust the OIDC issuer of the cluster.

### EKS Pod Identity (GA late 2023)
- A newer, simpler pattern.
- Install the **EKS Pod Identity Agent** as a DaemonSet. It is built in with Auto Mode.
- Create a **Pod Identity Association**. It maps `(cluster, namespace, service account) → IAM role`.
- **No OIDC trust per cluster.** The trust policy uses `pods.eks.amazonaws.com`.
- It is easier to reuse one role across many clusters.
- **Session tags** — Pod Identity automatically sends the cluster, namespace and service account (SA) as session tags. You can use them in IAM policy conditions.

| | IRSA | Pod Identity |
|---|---|---|
| OIDC provider needed | Yes, per cluster | No |
| Cross-account | Manual OIDC trust | Native via association in source account |
| Role reuse across clusters | Difficult (each OIDC) | Easy |
| Session tags | Manual | Automatic |
| When to use | Existing setups, very fine-grained | New clusters, default choice |

**Interview tip:** Say "Pod Identity is the strategic direction. IRSA is the legacy pattern that still works." Mention session tags and fewer OIDC providers to manage.

### RBAC
- Role-Based Access Control (RBAC) maps IAM identities to Kubernetes permissions.
- Use the ConfigMap `aws-auth` (legacy) **OR** **Access Entries** (newer, API-driven, recommended).
- Access Entries support **access policies**, for example `AmazonEKSClusterAdminPolicy` and `AmazonEKSViewPolicy`. You do not need to write cluster role bindings for basic admin access.

### Network Policies
- **VPC CNI Network Policy** (since 2023) — implements NetworkPolicy with eBPF. You do not need Calico.
- **Cilium NetworkPolicy** — L7-aware, FQDN-based and identity-based.
- Always enforce default-deny in production.

---

## 12. Secrets Management

Do not store plain secrets in Git. These tools get secrets from a safe store or keep them encrypted.

| Tool | Pattern |
|---|---|
| **External Secrets Operator (ESO)** | CRD `ExternalSecret` → fetches from AWS Secrets Manager/Parameter Store → creates K8s Secret |
| **Secrets Store CSI Driver + AWS provider** | Mounts secrets as files; can sync to K8s Secret |
| **Sealed Secrets (Bitnami)** | Encrypted secrets committed to git, decrypted in-cluster |
| **SOPS + ArgoCD plugin** | Git-stored encrypted YAML, decrypted at sync time with KMS |

ESO is usually the modern default for AWS-native teams. SOPS is a good fit for pure GitOps.

---

## 13. Observability

Observability means metrics, logs and traces. You use them to find problems before users report them.

### Metrics
- **CloudWatch Container Insights** — ready to use with no setup, AWS-native, expensive at scale.
- **Amazon Managed Prometheus (AMP)** — managed Prometheus with Thanos-like compaction. Scrape with ADOT or kube-prometheus-stack remote-write.
- **Self-hosted Prometheus** — flexible, but you must scale the storage yourself.
- **Datadog / New Relic** — agent-based, expensive but complete.

### Logs
- **FluentBit → CloudWatch Logs / OpenSearch / S3** (default through aws-for-fluent-bit).
- **Vector** — a modern alternative. It uses fewer resources and has better routing.
- **Loki** — low cost, stores logs in object storage, works with Grafana.

### Traces
- **ADOT (AWS Distro for OpenTelemetry)** — collector and SDKs. It sends data to X-Ray, AMP, Datadog and others.
- **AWS X-Ray** — managed tracing, with good Lambda integration.

### Dashboards
- **Amazon Managed Grafana (AMG)** — has native data sources for AMP, CloudWatch and X-Ray.
- Single sign-on (SSO) through AWS IAM Identity Center.

### Critical EKS metrics to watch
- `apiserver_request_duration_seconds` (API server latency)
- `etcd_request_duration_seconds`
- Karpenter `karpenter_nodes_created/terminated`, `karpenter_disruption_actions_performed_total`
- VPC CNI `awscni_ip_addresses_total`, `awscni_eni_allocated`
- CoreDNS `coredns_dns_request_duration_seconds`

---

## 14. GitOps & Deployment Patterns

GitOps means that Git holds the desired state of the cluster. A tool in the cluster applies the changes from Git.

### ArgoCD
- Pull-based: ArgoCD runs in the cluster and watches Git.
- Use **App-of-Apps** or **ApplicationSets** to deploy to many clusters.
- Use **sync waves** and **resource hooks** to set the order.
- **Sharding** — at scale, split the application controller across replicas.

### Flux
- Small and modular (source-controller, kustomize-controller, helm-controller, notification-controller).
- More CRD-native and less of a "platform" than Argo.

### Helm
- Templating plus release tracking.
- Always check `helm diff` before you apply.
- Do not run `helm` directly in CI. Let ArgoCD or Flux do the apply.

### Kustomize
- Patch-based, no templating.
- Built into `kubectl`.
- Often used with Helm: Helm renders, then Kustomize patches.

### Deployment strategies on EKS
- **RollingUpdate** (default) — set `maxSurge` and `maxUnavailable`.
- **Blue/Green** — use Argo Rollouts or Flagger. Run two ReplicaSets. Switch the Service selector or the load balancer target group.
- **Canary** — use Argo Rollouts (analysis templates with Prometheus/Datadog) or Flagger (Istio/Linkerd/ALB/NGINX).
- **Progressive delivery** — canary plus automatic rollback when a service level objective (SLO) is breached.

### Argo Rollouts integration with ALB
- It uses ALB target group weights to shift canary traffic.
- You do not need a service mesh.
- Define an `AnalysisTemplate` that queries Prometheus. Argo Rollouts rolls back if the error rate increases quickly.

---

## 15. Cluster Upgrades

Each Kubernetes minor version has a limited support period on EKS. Plan upgrades so that clusters do not fall into paid Extended Support.

### Versions and support
- AWS supports each Kubernetes minor version for about 14 months (Standard Support).
- After that, **Extended Support** starts. It costs about $0.50/hr per cluster for up to 12 more months.
- AWS publishes a deprecation calendar. Always know your N, N+1 and N+2 versions.

### Upgrade order
1. Check for **deprecated APIs** with `pluto` or `kubent`.
2. Upgrade the control plane (`eksctl upgrade cluster`, or the console, or Terraform).
3. Upgrade the **managed add-ons** (VPC CNI, CoreDNS, kube-proxy, EBS CSI).
4. Upgrade the node groups (rolling AMI update). MNG does this for you.
5. Upgrade self-managed nodes and Karpenter nodes. Karpenter respects `expireAfter` and replaces drifted nodes when the AMI changes. In v1, you set the AMI in the `EC2NodeClass` (`amiSelectorTerms`), not in `nodepool.amiFamily`.

### Pitfalls
- **Skipping versions** — EKS does not let you skip a minor version on the control plane. To go from 1.28 to 1.30, upgrade to 1.29 first. Nodes can stay some minor versions behind the control plane, so you can upgrade them later.
- **Pod Security Standards** — Kubernetes removed Pod Security Policies (PSPs) in 1.25. On older clusters, migrate to Pod Security Standards (PSS) or OPA/Kyverno first.
- **CoreDNS** — a fast upgrade can break because of `lameduck` config differences.
- **VPC CNI** — for a major version jump, check the init container behavior.

### Blue/green cluster upgrades
Use this for high-risk workloads. It also lets you move more than one minor version at a time.
1. Create a new cluster on the new version.
2. Deploy the workloads to it through GitOps.
3. Shift traffic with Route 53 weighted records or ALB weighted target groups.
4. Remove the old cluster.

Karpenter and ArgoCD make this much easier than before.

---

## 16. Cost Optimization

Most EKS cost comes from compute, storage and data transfer. The items below give the largest savings.

### Compute
- **Spot instances** — Karpenter automatically spreads across many instance types. Aim for 60-80% Spot for stateless workloads.
- **Graviton (arm64)** — about 20% cheaper, often better performance per dollar. You must build multi-arch images.
- **Right-sizing** — use VPA in `Off` mode (recommendations only), or tools like Goldilocks and Kubecost.
- **Karpenter consolidation** — always turn it on.
- **Compute Savings Plans** — 1-3 year commitments for baseline capacity. Combine them with Spot for bursts.

### Storage
- Always prefer `gp3` over `gp2`.
- Set an EBS snapshot lifecycle. Delete old snapshots automatically with AWS Backup or Data Lifecycle Manager (DLM).
- Use S3 Intelligent-Tiering for log archives.
- Use Mountpoint S3 instead of EFS when access is mostly reads.

### Networking
- Use **VPC endpoints** for S3, ECR, STS and CloudWatch. They avoid NAT Gateway egress charges ($0.045/GB).
- NAT Gateway data processing is one of the largest hidden EKS costs.
- Cross-AZ traffic costs $0.01/GB in each direction. Keep workloads that exchange a lot of traffic in one AZ where possible. Use PodAntiAffinity as a guardrail.

### Tooling
- **Kubecost / OpenCost** — cost allocation per namespace.
- **Cloud Custodian** — policy-as-code for cleanup.
- **AWS Compute Optimizer** — instance recommendations.

---

## 17. Disaster Recovery & Multi-Cluster Patterns

Disaster recovery (DR) keeps your service available when a region or a cluster fails. The pattern you select sets the cost and the recovery time.

### Active/Passive multi-region
- The GitOps repo is the source of truth.
- Run ArgoCD or Flux in the cluster of each region.
- Stateful data: use cross-region replication (Aurora Global, DynamoDB Global Tables, S3 Cross-Region Replication (CRR)).
- Fail over with Route 53 health checks or AWS Global Accelerator.

### Active/Active
- Cell-based architecture. Each region serves a subset of users.
- DNS-based routing (latency-based or geo).
- A conflict-free data layer (CRDTs, Aurora Global writer endpoints, DynamoDB Global Tables).

### Backup
- **Velero** with the S3 plugin — cluster manifests + PV snapshots, cross-region restore.
- **AWS Backup** for EBS, EFS and RDS schedules.
- Always test the restore. A backup that you have not restored is not a reliable backup.

### EKS-specific resilience
- Always use multi-AZ node groups.
- Set `topologySpreadConstraints` on Deployments.
- Set PodDisruptionBudgets on every workload that receives traffic.
- Base pod readiness on health checks of real dependencies, not only on `/healthz`.

---

## 18. Tricky Interview Questions

These questions test real production experience. Each answer is a short list that you can expand in the interview.

### Networking

**Q: What are the possible ways to connect Kubernetes clusters between regions?**
- TGW Inter-Region Peering (most common at the VPC level).
- Cloud WAN (managed global network).
- VPC Peering inter-region (point-to-point, does not scale).
- Site-to-Site VPN over the internet (low cost, lower throughput).
- At the service level: VPC Lattice (HTTP/gRPC), Cilium Cluster Mesh, Istio multi-cluster with east-west gateways, Submariner.
- For data only: cross-region replication of the data stores (Aurora Global, DynamoDB Global Tables, S3 CRR).

**Q: What about between accounts?**
- TGW + RAM (share the TGW across accounts).
- VPC Lattice + RAM (share Service Networks; supports overlapping CIDRs, which is the key advantage).
- PrivateLink (one service at a time, one-way).
- Cross-account VPC Peering (does not scale).
- Shared VPC through RAM (many accounts share one VPC subnet).

**Q: Two EKS clusters with overlapping CIDRs need to talk. How?**
- VPC Lattice is the AWS-native answer. It works at L7, so IP overlap does not matter.
- Cilium Cluster Mesh with `clusterID`-based identity.
- NAT in front of each cluster (complex; use it only as a last resort).
- Submariner with Globalnet (CIDR translation).

**Q: Pod in cluster A needs to reach an RDS in account B's VPC without VPC peering.**
- Use PrivateLink: RDS behind an NLB → VPC Endpoint Service in account B → VPC Endpoint in account A.
- Or use RDS Proxy + a VPC Endpoint.

**Q: How do you privately access the EKS API endpoint from another VPC?**
- Traditional: TGW or VPC peering. Route the traffic to the EKS-managed ENIs.
- Modern (2025): a VPC Lattice resource configuration that points at the EKS API endpoint, shared through RAM.

**Q: What's the difference between VPC Lattice and a service mesh like Istio?**
- Lattice: AWS-managed, no sidecars, IAM-based auth, HTTP/gRPC only. It works across compute types (Lambda, EC2, ECS, EKS). You pay per request.
- Istio: you run it in the cluster, with sidecars (Envoy) or ambient mode. It has mTLS, all L4/L7 traffic and richer policy. Cross-cluster needs east-west gateways. You operate the control plane.

### Compute & Scaling

**Q: Karpenter vs Cluster Autoscaler — when would you still pick CAS?**
- Highly regulated environments where the automatic instance selection of Karpenter is too dynamic.
- When compliance mandates the node group composition (only specific instance families). Karpenter can also enforce this.
- In practice, seldom. Karpenter is the default for new clusters.

**Q: How does Karpenter handle Spot interruptions?**
- It watches an SQS queue. EventBridge sends these events to the queue: `EC2 Spot Interruption Warning`, `Scheduled Change`, `Instance Rebalance`, `Instance State-change`.
- It cordons and drains the node within the 2-minute warning window.
- It launches replacement capacity before the node stops.

**Q: A pod is stuck `Pending`. Karpenter isn't launching a node. Why?**
- No NodePool matches the requirements of the pod (nodeSelector, affinity, taints/tolerations, topology).
- The NodePool `limits` are reached.
- The resource requests are larger than the capacity of every allowed instance type.
- IAM or network problem: the EC2 launch failed (insufficient capacity, subnet IP exhaustion, missing IAM role).
- The Karpenter controller is down or does not have the necessary permissions.

**Q: What's the difference between requests and limits, and why does it matter for autoscaling?**
- HPA scales on utilization relative to the `request`.
- Karpenter packs nodes based on requests.
- Pods without requests cause scheduling problems. They get BestEffort Quality of Service (QoS) and can starve.
- Limits without requests do not help scaling decisions.
- When memory use exceeds the `limit`, the kernel kills the container (OOMKill). When CPU use exceeds the `limit`, the container is throttled, not killed.

**Q: How would you scale a worker that processes SQS messages, including down to zero when idle?**
- Use a KEDA `ScaledObject` with the `aws-sqs-queue` trigger.
- Use a Karpenter NodePool with Spot for the worker nodes.
- Scale to zero when the queue is empty. KEDA (through HPA) scales the pods. Karpenter scales the nodes.
- Use Pod Identity (or IRSA) for SQS access.

### Storage

**Q: PVC stuck in `Pending`. What do you check?**
- The StorageClass exists and is correct.
- `volumeBindingMode: WaitForFirstConsumer` — the PVC does not bind until the pod is scheduled.
- The CSI driver pod on the node is healthy.
- The IAM role of the CSI driver has the permissions (EBS attach/detach).
- The AZ where the pod is scheduled has available capacity.
- Quotas (EBS volume count, throughput).

**Q: A pod can't be rescheduled to a different AZ because its EBS volume is stuck.**
- EBS is local to one AZ. If that AZ is unhealthy, the pod cannot run in another AZ.
- Mitigations:
  - Use EFS or FSx when you need ReadWriteMany.
  - Use snapshot and restore patterns.
  - Use Stork-style schedulers.
  - Design the app as stateless. Let the data layer (RDS, DynamoDB) do the replication.

**Q: When would you choose EFS over EBS in EKS?**
- You need ReadWriteMany.
- You need multi-AZ availability without replication in the app.
- Shared content (CMS, ML datasets).
- Trade-offs: NFS latency, file lock behavior, and a higher cost per GB.

**Q: gp2 vs gp3 — why migrate?**
- gp3 is about 20% cheaper for the same baseline.
- gp3 lets you scale IOPS and throughput independently of size.
- gp2 ties IOPS to the volume size (3 IOPS/GB up to 16k).
- You can migrate in place with `modify-volume`.

### Identity & Security

**Q: IRSA vs Pod Identity — explain the trust chain for each.**
- IRSA:
  1. The OIDC provider URL of the cluster is registered as an IAM identity provider.
  2. The service account has the role annotation.
  3. The pod gets a projected JWT (audience `sts.amazonaws.com`).
  4. The pod calls STS `AssumeRoleWithWebIdentity`.
  5. The trust policy of the role trusts the OIDC provider ARN, with `aud` and `sub` conditions.
- Pod Identity:
  1. The Pod Identity Agent runs on each node. It exposes a local credential endpoint.
  2. The EKS API associates the service account of the pod with a role.
  3. The trust policy trusts `pods.eks.amazonaws.com`.
  4. The agent gets and rotates the credentials. The pod uses the SDK normally.

**Q: A pod is making AWS API calls with the node's instance role instead of its own. Why?**
- The Instance Metadata Service (IMDS) is open to pods. The IMDSv2 hop limit is too high, or tokens are not required. The pod calls 169.254.169.254 directly.
- The pod has no Pod Identity association or IRSA annotation.
- Mitigations:
  - Set HTTPPutResponseHopLimit=1 on the instances.
  - Block IMDS with a NetworkPolicy or iptables rule.
  - Note: VPC CNI `AWS_VPC_K8S_CNI_EXTERNALSNAT=true` controls source NAT (SNAT). It does not block IMDS.

**Q: How do you give a pod access to an S3 bucket in another account?**
- Create a Pod Identity association to an IAM role in the cluster account.
- Cross-account: the role in the cluster account assumes a role in the target account (role chaining). Or the bucket policy trusts the cluster-account role directly.
- With Pod Identity session tags, you can write bucket policies that limit access by namespace or service account.

### Upgrades & Operations

**Q: How do you do a zero-downtime EKS minor version upgrade?**
- Check for deprecated APIs (`kubent`, `pluto`) and update the charts.
- Upgrade the control plane. The data plane can stay one minor version behind for a short time; this is supported.
- Upgrade the add-ons in a compatible order (CNI, kube-proxy, CoreDNS).
- Roll the nodes. MNG does rolling AMI updates and respects PDBs. Karpenter does it through drift detection.
- Test the upgrade in a lower environment first.

**Q: What's "Kubernetes Extended Support" and when do you use it?**
- A version leaves Standard Support after 14 months. AWS then patches it for about 12 more months at extra cost (about $0.50/hr per cluster, on top of $0.10/hr).
- Use it as a temporary buffer, not as a strategy. The cost grows quickly across many clusters.

**Q: How does Pod Disruption Budget interact with Karpenter consolidation?**
- Karpenter respects PDBs during voluntary disruption.
- Without PDBs, consolidation can stop all replicas of a service.
- PDBs use `minAvailable` or `maxUnavailable`. `minAvailable: 50%` is a safe default for stateless services.

### Observability

**Q: API server is slow. How do you debug?**
- Turn on the CloudWatch control plane logs (`audit`, `api`, `controllerManager`, `scheduler`).
- Check `apiserver_request_duration_seconds` and `apiserver_request_total` by verb and resource.
- Common causes: a CRD controller in a tight loop, too many `watch` connections, etcd compaction lag.
- Webhook latency: admission webhooks block API requests.

**Q: CoreDNS returning SERVFAIL for some queries.**
- Check NodeLocal DNSCache, if it is installed.
- Compare the CoreDNS replica count with the cluster size.
- The VPC `.2` resolver throttles at 1024 packets per second (PPS) per ENI. Fix this with NodeLocal DNSCache.
- `ndots:5` can cause too many search-path lookups. Set `dnsConfig.options` to a lower `ndots`.

### GitOps

**Q: Two engineers edited the same resource — one in Git, one with `kubectl edit`. What happens with ArgoCD?**
- ArgoCD detects drift (`OutOfSync`).
- The result depends on the sync policy:
  - Manual sync: a person must act.
  - Auto-sync: ArgoCD reverts the manual change.
  - With `selfHeal: true`: ArgoCD reverts it immediately.
- Best practice: deny direct cluster writes through RBAC. Make all changes through Git.

**Q: How do you roll out a feature flag change across 50 clusters?**
- Use an ApplicationSet in ArgoCD with a generator (cluster, list, or git).
- Or use a shared Helm values file in Git. The Application of each cluster reads it.
- For a staged rollout: use sync waves, or progressive ApplicationSet rollout (Argo CD 2.10+).

### Cost & Architecture

**Q: Your NAT Gateway bill is $5k/month. Where's it going?**
- Pods pull images from public registries. Fix: use ECR with a VPC endpoint, or a pull-through cache.
- Pods call public endpoints of AWS services. Fix: add VPC endpoints (S3, ECR, STS, Secrets Manager, and others).
- External API calls (Datadog, third-party APIs). You cannot avoid these, but consider regional endpoints.
- Cross-AZ pod-to-pod traffic does not go through NAT, but it is also expensive.

**Q: When would you NOT use EKS?**
- Very small workloads: ECS Fargate or App Runner is simpler.
- Pure event-driven workloads: Lambda.
- You have Kubernetes skills, need full control, and run on-premises: EKS Anywhere or self-managed Kubernetes.
- Latency-critical or edge workloads: EKS on Outposts, or build your own platform.

---

## 19. Quick Reference Tables

Use these tables for a fast review before the interview. Prices change often, so always check the current AWS pricing.

### EKS pricing components (always check current pricing)
| Component | Approx cost |
|---|---|
| EKS control plane | $0.10/hr/cluster |
| EKS Extended Support | +$0.50/hr/cluster |
| EKS Auto Mode | +~12% on EC2 |
| Fargate | per-vCPU + per-GB second |
| NAT Gateway | $0.045/hr + $0.045/GB |
| Cross-AZ data | $0.01/GB each way |
| VPC Lattice | per-request + per-GB |

### Common Karpenter requirement keys
| Key | Example values |
|---|---|
| `karpenter.sh/capacity-type` | `spot`, `on-demand` |
| `kubernetes.io/arch` | `amd64`, `arm64` |
| `karpenter.k8s.aws/instance-category` | `c`, `m`, `r`, `t`, `g` |
| `karpenter.k8s.aws/instance-generation` | `5`, `6`, `7` |
| `karpenter.k8s.aws/instance-cpu` | `2`, `4`, `8`, `16` |
| `karpenter.k8s.aws/instance-memory` | `8192`, `16384` |
| `topology.kubernetes.io/zone` | `us-east-1a`, etc. |

### Networking decision tree
```
Need pod-to-pod IP-level routing across VPCs?
├── Non-overlapping CIDR + few VPCs → VPC Peering
├── Many VPCs / hub-and-spoke → Transit Gateway
└── Cross-region → TGW Inter-Region Peering or Cloud WAN

Need only service-to-service (HTTP/gRPC)?
├── Overlapping CIDRs OK → VPC Lattice
├── Sidecar-free, IAM auth → VPC Lattice
└── Need rich L7 policy / mTLS / multi-cluster → Istio or Cilium

Expose one service to consumers?
└── PrivateLink (NLB + Endpoint Service)
```

### Storage decision tree
```
Block, single pod, AZ-local? → EBS gp3
Shared FS across pods? → EFS (NFS) or FSx for OpenZFS (POSIX)
HPC / parallel FS? → FSx for Lustre
Read-heavy from object store? → Mountpoint for S3
Ephemeral high IOPS? → Instance store on i3en/i4i/m6id
```

---

## Final Interview Prep Tips

- **Always give numbers** in your answers (latency, throughput, cost differences, scale).
- For each tool you mention, know **one failure mode** and **one alternative**.
- "It depends" is an acceptable start. Then always say how you decide.
- If you do not know recent details, say so. Then reason from first principles. Senior engineers state uncertainty clearly.
- Prepare a **real story** for each of these: a bad upgrade, an expensive mistake, a debugging session, a successful migration.

Good luck.

---

## Glossary

- **ADOT**: AWS Distro for OpenTelemetry. The AWS version of the OpenTelemetry collector and SDKs.
- **AMI**: Amazon Machine Image. The disk image that an EC2 instance starts from.
- **ASG**: Auto Scaling group. A group of EC2 instances that AWS keeps at a set size.
- **AWS services named in this sheet**: EC2 (virtual machines), ECS (Elastic Container Service), ECR (Elastic Container Registry), RDS (Relational Database Service), SQS (Simple Queue Service).
- **AZ**: Availability Zone. One or more isolated data centers in an AWS region.
- **Bin-packing**: placing pods on as few nodes as possible to use capacity well.
- **CIDR**: Classless Inter-Domain Routing. A notation for an IP range, for example `/16`.
- **Consolidation**: Karpenter removes or replaces nodes that are empty or not well used.
- **CRD**: Custom Resource Definition. It adds a new object type to the Kubernetes API.
- **CRDT**: Conflict-free Replicated Data Type. A data structure that merges concurrent writes without conflicts.
- **DCGM**: NVIDIA Data Center GPU Manager. Its exporter gives GPU metrics.
- **Drift**: the difference between a node and its NodePool or EC2NodeClass spec. Karpenter replaces drifted nodes.
- **eBPF**: a Linux kernel feature that runs small, safe programs in the kernel. Cilium uses it for networking.
- **ENI**: Elastic Network Interface. A virtual network card on an EC2 instance.
- **FQDN**: Fully Qualified Domain Name, for example `api.example.com`.
- **IAM**: AWS Identity and Access Management. It controls who can do what in AWS. An ARN (Amazon Resource Name) identifies an IAM role or other resource.
- **IMDS**: Instance Metadata Service. The endpoint (169.254.169.254) that gives an instance its data and credentials.
- **IOPS**: input/output operations per second. A measure of disk speed.
- **IPAM**: IP Address Management.
- **IRSA**: IAM Roles for Service Accounts.
- **JWT**: JSON Web Token. A signed token that proves an identity.
- **KMS**: AWS Key Management Service. It stores and uses encryption keys.
- **L4 / L7**: Layer 4 (TCP/UDP) and Layer 7 (HTTP, gRPC) of the network model.
- **mTLS**: mutual TLS. Both the client and the server prove their identity with certificates.
- **NAT**: Network Address Translation. It changes the IP addresses of packets.
- **NFS**: Network File System. A protocol to share files over the network. EFS uses it.
- **OIDC**: OpenID Connect. An identity protocol. IAM trusts the OIDC issuer of the cluster for IRSA.
- **PV / PVC**: PersistentVolume / PersistentVolumeClaim. A PVC is a request for storage; a PV is the volume that satisfies it.
- **PDB**: PodDisruptionBudget. The minimum number of pods that must stay up during voluntary disruptions.
- **Prefix Delegation**: the VPC CNI assigns `/28` IP prefixes to an ENI instead of single IPs.
- **RAM**: AWS Resource Access Manager. It shares AWS resources between accounts.
- **SigV4**: AWS Signature Version 4. The AWS method to sign API requests.
- **Spot instance**: spare EC2 capacity at a lower price. AWS can take it back with a 2-minute warning.
- **STS**: AWS Security Token Service. It gives temporary credentials.
- **TGW**: Transit Gateway. A regional router that connects many VPCs and networks.
- **VPC**: Virtual Private Cloud. Your private network in AWS.
