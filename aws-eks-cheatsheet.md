# AWS EKS Cheatsheet for DevOps and SRE Interviews
This sheet is a refresher on Kubernetes on Amazon Web Services (AWS). Amazon Elastic Kubernetes Service (EKS) is the managed Kubernetes service of AWS. The sheet covers architecture, cluster access, compute, Karpenter, scaling, networking and storage. It explains pod access to AWS: AWS Identity and Access Management (IAM) Roles for Service Accounts (IRSA) and Pod Identity. It also covers secrets, observability, deployment, upgrades, cost, troubleshooting and hard interview questions. It is a companion to the core Kubernetes sheet and is for senior and staff-level interview preparation. Hard terms are explained in the glossary at the end.

## Table of Contents
1. [Architecture](#1-architecture)
2. [EKS Modes Standard vs Auto Mode](#2-eks-modes-standard-vs-auto-mode)
3. [Cluster Access and Authentication](#3-cluster-access-and-authentication)
4. [Compute Options and AMIs](#4-compute-options-and-amis)
5. [Karpenter](#5-karpenter)
6. [Pod Autoscaling](#6-pod-autoscaling)
7. [VPC CNI and Pod Networking](#7-vpc-cni-and-pod-networking)
8. [Cross-VPC, Cross-Account, Cross-Region and VPC Lattice](#8-cross-vpc-cross-account-cross-region-and-vpc-lattice)
9. [Ingress and Load Balancing](#9-ingress-and-load-balancing)
10. [Storage](#10-storage)
11. [Pod Access to AWS IRSA vs Pod Identity](#11-pod-access-to-aws-irsa-vs-pod-identity)
12. [Secrets Management](#12-secrets-management)
13. [Observability](#13-observability)
14. [GitOps and Deployment Patterns](#14-gitops-and-deployment-patterns)
15. [Add-ons](#15-add-ons)
16. [Upgrades](#16-upgrades)
17. [Cost Optimization](#17-cost-optimization)
18. [Disaster Recovery and Multi-Cluster Patterns](#18-disaster-recovery-and-multi-cluster-patterns)
19. [Troubleshooting](#19-troubleshooting)
20. [Quick Reference Annotations and Labels](#20-quick-reference-annotations-and-labels)
21. [Interview Questions](#21-interview-questions)
22. [Glossary](#22-glossary)

## 1. Architecture
An EKS cluster has two parts. AWS runs the control plane. You run the data plane (the worker nodes), except in Auto Mode. You cannot log in to the control plane, so you must know what you can configure: the endpoint access and the logs.

### Control plane
- AWS fully manages it in a Virtual Private Cloud (VPC) that you do not see. AWS isolates each cluster from other clusters.
- It has high availability (HA) across many Availability Zones (AZs). The API servers run in at least 2 AZs. etcd runs across 3 AZs.
- AWS manages etcd. etcd is encrypted at rest with AWS Key Management Service (KMS). Envelope encryption for Secrets is optional.
- You get an **API endpoint** and a **cluster OIDC issuer URL**. OIDC is OpenID Connect. You cannot SSH to the control plane nodes.
- You pay a flat $0.10/hr per cluster. The size of the cluster does not change this price.
- Extended Support adds about $0.50/hr per cluster. It starts when a version is past Standard Support. See [Upgrades](#16-upgrades).

### API endpoint access modes
- **Public** (default) — you can reach it from the internet. Restrict it with an optional allow-list of Classless Inter-Domain Routing (CIDR) ranges (`publicAccessCidrs`).
- **Public + Private** — the public endpoint accepts only the allowed CIDR ranges. Traffic from the VPC uses the private endpoint. Traffic from inside the cluster stays private.
- **Private only** — you can reach it only from inside the VPC. It needs VPC DNS resolution and a private hosted zone. EKS creates the zone.
- From outside the VPC, a private endpoint needs a VPN, Direct Connect, PrivateLink, or VPC Lattice (newer).

### Control plane logs
- Control plane logs go to CloudWatch Logs. You must turn them on.
- There are 5 types: `api`, `audit`, `authenticator`, `controllerManager`, `scheduler`.
- All log types are off by default. **Enable `audit` as a minimum** for compliance and debugging.

### Data plane
This is your responsibility (except in Auto Mode). The choices are Managed Node Groups (MNG), self-managed Amazon Elastic Compute Cloud (EC2) nodes, Fargate (serverless pods), Karpenter-provisioned nodes and EKS Auto Mode. See [Compute Options and AMIs](#4-compute-options-and-amis) for details. AWS also manages the lifecycle of some components (add-ons). See [Add-ons](#15-add-ons).

## 2. EKS Modes Standard vs Auto Mode
EKS has two modes. In Standard mode, you manage the nodes. In Auto Mode, AWS also manages compute, storage and networking.

EKS Auto Mode became generally available (GA) in December 2024, at re:Invent. It moved the shared responsibility line. AWS now manages the lifecycle of compute, storage and networking, not only the control plane.

| Aspect | Standard EKS | EKS Auto Mode |
|---|---|---|
| Control plane | AWS-managed | AWS-managed |
| Node provisioning | You (MNG / self-managed / Karpenter you install) | AWS-managed Karpenter, no node groups visible |
| OS patching | You (or MNG rolls Amazon Machine Images (AMIs)) | AWS (Bottlerocket, auto-rotated every ~21 days) |
| Container Network Interface (CNI) / kube-proxy / CoreDNS | Run as pods you manage | AWS manages them; they do not run as pods |
| Elastic Block Store (EBS) Container Storage Interface (CSI) driver, AWS Load Balancer Controller | You install them (EBS CSI as an EKS add-on, the controller with Helm) | Built-in |
| GPU support | Install NVIDIA device plugin | NVIDIA plugin + NVIDIA Data Center GPU Manager (DCGM) exporter pre-installed |
| Node SSH / AWS Systems Manager (SSM) access | Available | **Not allowed** (nodes are locked down) |
| Custom AMIs | Yes | No |
| Pricing | EC2 + $0.10/hr cluster | EC2 + ~12% Auto Mode fee + $0.10/hr cluster |

**When to choose Auto Mode:**
- New (greenfield) clusters.
- Small platform teams.
- You want AWS to do OS patching.
- You accept Bottlerocket and the defaults that AWS sets.

**When to stay on Standard:**
- You need custom AMIs or special kernels.
- You need SSM or SSH access to nodes.
- You work in a regulated environment that needs fine-grained control.
- You already have a mature, tuned Karpenter setup.

## 3. Cluster Access and Authentication
EKS uses AWS Identity and Access Management (IAM) to identify users. Then Kubernetes Role-Based Access Control (RBAC) decides what they can do. There are two ways to connect IAM identities to Kubernetes users: the `aws-auth` ConfigMap (legacy) **OR** **Access Entries** (newer, API-driven, recommended).

### aws-auth ConfigMap (legacy)
- It is a ConfigMap in `kube-system`. It maps IAM entities to Kubernetes users and groups.
- It is **prone to race conditions, not versioned, and not API-driven**. If you break it, you lock yourself out.
- Clusters that do not use Access Entries still need it.

```yaml
# aws-auth (legacy)
mapRoles:
  - rolearn: arn:aws:iam::123:role/NodeRole
    username: system:node:{{EC2PrivateDNSName}}
    groups: [system:bootstrappers, system:nodes]
mapUsers:
  - userarn: arn:aws:iam::123:user/alice
    username: alice
    groups: [system:masters]
```

### Access Entries (GA Dec 2023) — prefer this
- You manage them through the EKS API (`aws eks create-access-entry`). They are auditable and work well with Infrastructure as Code (IaC).
- **Access Policies** are managed by AWS. They grant common Kubernetes RBAC bundles: `AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSViewPolicy`, `AmazonEKSEditPolicy`.
- You do not need to write cluster role bindings for basic admin access.
- The cluster setting is `authenticationMode` = `CONFIG_MAP` | `API` | `API_AND_CONFIG_MAP`.
- To migrate: set API_AND_CONFIG_MAP, create the entries, then change to API.
- Access Entries are the real fix for the classic problem "I lost access to my cluster".

### The authentication flow
1. `aws eks get-token` creates a pre-signed URL for AWS Security Token Service (STS) `GetCallerIdentity`. The client sends it as a bearer token.
2. The apiserver calls **aws-iam-authenticator** (built into EKS). It validates the token with STS.
3. EKS maps the IAM identity to Kubernetes users and groups through aws-auth or an Access Entry.
4. Normal Kubernetes RBAC applies.

## 4. Compute Options and AMIs
Nodes (worker nodes) are the machines that run your pods. EKS gives several ways to get nodes. Each way gives a different balance between control and operational work.

| Option | What | When to use |
|---|---|---|
| **Managed Node Groups (MNG)** | An Auto Scaling group (ASG) that AWS manages. Uses EKS-optimized AMIs, auto-updates, drains nodes on scale-down | Default choice for most workloads |
| **Self-managed nodes** | EC2 instances that you patch yourself: your own ASG + launch template | Custom AMIs, bottlerocket before EKS supported it, special kernel or CNI needs |
| **Fargate** | Serverless at pod level; one micro-VM per pod | Short-lived jobs, bursts, strict isolation |
| **Karpenter-provisioned** | Calls the EC2 API directly, no ASG | Dynamic mixed fleets, Spot, fast scale |
| **EKS Auto Mode** | AWS-managed nodes through Karpenter (Karpenter-as-a-service) | See [section 2](#2-eks-modes-standard-vs-auto-mode) |
| **EKS on Outposts / EKS Anywhere / EKS Hybrid Nodes** | EKS for on-premises | On-premises workloads |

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
Fargate removes node management, but it removes node features too. Know these limits before you select it.
- Serverless pods. Each pod runs in its own micro-VM (Firecracker).
- **One pod per Fargate task.** Each pod gets its own VM and Elastic Network Interface (ENI).
- **No DaemonSets**, because there is no node to run them on. Use a sidecar for logs and metrics.
- No privileged containers, no hostPath, no hostNetwork, no `NodePort` Services.
- EKS on Fargate does not support EBS volumes. **Elastic File System (EFS) is the practical RWX (ReadWriteMany) option.**
- Pods start more slowly than on an EC2 node: about 30-60s cold start.
- Fargate Profiles select the pods (by namespace and label selectors). If the selectors do not match, the pods go to EC2 nodes.
- Use it for low-traffic services, isolated workloads, build runners, and system pods that you want to isolate.

### EKS Auto Mode (Karpenter-as-a-service)
- AWS-managed Karpenter creates nodes just in time.
- It uses Bottlerocket AMIs. AWS patches them. The maximum node lifetime is 21 days.
- See section 2 for the trade-offs.

### EKS-optimized AMIs
- Choices: **AL2023**, **Bottlerocket**, **Windows**.
- **Bottlerocket** — an OS made only for containers. It is minimal and immutable. It has a small attack surface and atomic A/B updates.
  - It has a read-only root and SELinux. It ships `control` and `admin` containers.
  - It is the recommended choice for security. It is the default in Auto Mode.
- **AL2023** (Amazon Linux 2023) — a general-purpose OS with familiar tools. It is the default for new MNGs.
- **AL2** (Amazon Linux 2) — EKS stopped releasing AL2 AMIs on November 26, 2025. The AL2 operating system reached end of life (EOL) on June 30, 2026. Do not use it for new nodes.

## 5. Karpenter
Karpenter adds and removes nodes based on the pods that wait to run. It is an open-source node provisioner (node autoscaler). On EKS it replaces Cluster Autoscaler (CAS), and it is faster and more flexible. Providers also exist for other clouds, for example Azure.

### Why not Cluster Autoscaler
- CAS scales **ASGs that you define first**, with fixed instance types. You select the instance types in advance. Each ASG has one size.
- Karpenter reads the pending pods. It selects **any instance type that fits** and launches the cheapest EC2 instance that meets the requirements. It calls EC2 `RunInstances` directly.
- Karpenter is faster because it does not go through an ASG. It packs pods more densely, supports Spot natively, and uses mixed fleets.

| | Cluster Autoscaler (CAS) | Karpenter |
|---|---|---|
| Provisioning path | ASG (indirect) | Direct EC2 API |
| Node selection | Tied to pre-defined ASGs; instance diversity per ASG | Picks any allowed instance type at launch; per pod, dynamic |
| Scale-up latency | ~2-5 min | ~30-60 sec |
| Bin-packing | Limited (ASG-bound) | Strong (consolidation) |
| Spot | Yes, but tied to the ASG; manual diversification (multiple ASGs) | Native; automatic diversification across types |
| Consolidation | No (scale-down only) | Yes, active repacking (replaces underutilized nodes) |
| Config surface | ASG + CAS flags | CRDs (NodePool, EC2NodeClass) |

### Karpenter v1 API (GA August 2024)
Karpenter uses two Custom Resource Definitions (CRDs):
- **`NodePool`** (`karpenter.sh/v1`) — which nodes are allowed: requirements (scheduling constraints), disruption policy, limits, and weight.
- **`EC2NodeClass`** (`karpenter.k8s.aws/v1`) — the AWS-specific template: AMI family, subnets, security groups, IAM role, user data, block device, and kubelet config. In v1, the kubelet config moved here from NodePool.

Example 1 — broad requirements and a forced node refresh:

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

Example 2 — explicit instance families, zones and a disruption budget:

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
        - key: kubernetes.io/arch
          operator: In
          values: [amd64, arm64]
        - key: karpenter.sh/capacity-type
          operator: In
          values: [spot, on-demand]
        - key: karpenter.k8s.aws/instance-family
          operator: In
          values: [m5, m6i, m7i, c6i, c7i]
        - key: topology.kubernetes.io/zone
          operator: In
          values: [us-east-1a, us-east-1b]
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 30s
    budgets:
      - nodes: "10%"
  limits:
    cpu: "1000"
```

### Common Karpenter requirement keys
| Key | Example values |
|---|---|
| `karpenter.sh/capacity-type` | `spot`, `on-demand` |
| `kubernetes.io/arch` | `amd64`, `arm64` |
| `karpenter.k8s.aws/instance-category` | `c`, `m`, `r`, `t`, `g` |
| `karpenter.k8s.aws/instance-family` | `m5`, `m6i`, `c7i` |
| `karpenter.k8s.aws/instance-generation` | `5`, `6`, `7` |
| `karpenter.k8s.aws/instance-cpu` | `2`, `4`, `8`, `16` |
| `karpenter.k8s.aws/instance-memory` | `8192`, `16384` |
| `topology.kubernetes.io/zone` | `us-east-1a`, etc. |

### Disruption and consolidation
Disruption is how Karpenter removes or replaces nodes. It saves cost and keeps nodes up to date.

- `WhenEmpty` — delete only empty nodes (nodes that run only DaemonSet pods). This is the safest policy.
- `WhenEmptyOrUnderutilized` (it was `WhenUnderutilized` in v1beta1) — also repack pods if a smaller or cheaper node can hold the workload. This is the most efficient policy.
- **Drift** — when the NodePool or NodeClass changes, Karpenter marks existing nodes as drifted. Then it replaces them gradually.
- `NodeClaim` is immutable in v1. A change needs a new claim, so drift causes node replacement.
- **Expiration** — `spec.template.spec.expireAfter` forces node rotation, for AMI updates or compliance.
- `Budgets` — limit how many nodes Karpenter can disrupt in a time window (`nodes: "10%"` or cron windows).
- The **`do-not-disrupt`** annotation on a pod (`karpenter.sh/do-not-disrupt: "true"`) blocks voluntary disruption. Use it for batch jobs.
- **`do-not-disrupt`** on a node blocks all consolidation for that node. Use it only when necessary.
- **Consolidation** can interrupt pods if PodDisruptionBudgets (PDBs) are missing or wrong. Always set `PodDisruptionBudgets`.

### Spot integration
- Karpenter uses the **price-capacity-optimized** allocation strategy. It gives fewer interruptions and a good price.
- **Interruption queue** (Amazon Simple Queue Service (SQS)): EventBridge sends EC2 Spot Interruption Notices and Scheduled Events to it.
- Karpenter drains nodes before the interruption (~2 min warning).
- Setup: create the SQS queue and EventBridge rules. Pass the queue to the `--interruption-queue` flag of the Karpenter controller. Make sure that you configure the interruption queue.

### Karpenter pitfalls
| Mistake | Result or fix |
|---|---|
| **Requirements too specific** | Fewer instance options, so capacity problems. Let Karpenter choose from a wide set. |
| **Topology spread constraints** | They can force you onto expensive instance types. Set the AZs (zones) explicitly. |
| **No `topology.kubernetes.io/zone` constraint** with EBS PersistentVolumeClaims (PVCs) | Pods go to the wrong AZ and the volume mount fails. Use `topologySpreadConstraints` and a `WaitForFirstConsumer` StorageClass. |
| **No taints on special node pools** | General workloads go to GPU nodes and use them all. |
| **IAM** | The controller needs many EC2 permissions (RunInstances, TerminateInstances, DescribeSubnets/DescribeSecurityGroups, CreateTags, PassRole). Use IRSA or Pod Identity. |
| **Version mismatch** with EKS | Check the compatibility matrix. |
| Subnet/security group (SG) **discovery by tags** (`karpenter.sh/discovery: <cluster>`) | If you forget the tag, Karpenter creates no nodes. |
| DaemonSets ignored | DaemonSets use node capacity. If you ignore them, pods stay pending after scale-up. |

## 6. Pod Autoscaling
These tools change the number or the size of pods. Karpenter then adds or removes nodes to fit those pods.

- **HPA** (Horizontal Pod Autoscaler) — scales replicas on CPU, memory or custom metrics. It needs metrics-server (CPU/memory) or Prometheus Adapter / CloudWatch Metrics Adapter (custom metrics).
- **VPA** (Vertical Pod Autoscaler) — recommends or applies correct requests and limits. **Do not run VPA in `Auto` mode with HPA on the same metric.** They work against each other.
- **KEDA** (Kubernetes Event-Driven Autoscaling) — scales on 70+ event sources: SQS depth, Kafka lag, CloudWatch, Redis, cron, Prometheus. It uses HPA internally. Its most important feature is scale to zero.
- **Cluster Proportional Autoscaler** — scales replicas based on cluster size. It is used for CoreDNS.

**Interview tip:** A common question is "How do you scale a queue worker?" The modern answer is KEDA + the SQS scaler + Karpenter. It scales to zero when the queue is empty.

## 7. VPC CNI and Pod Networking
The Container Network Interface (CNI) plugin gives each pod a network address. On EKS, the default AWS VPC CNI (amazon-vpc-cni-k8s) gives pods real IP addresses from your VPC. This makes networking simple, but you can run out of IP addresses.

### The model
- Each pod gets a **real VPC IP** from an ENI attached to the node. There is no overlay and no encapsulation.
- The IPs come from the **same subnet as the node**. With custom networking, they can come from a different subnet.
- Each node has **multiple ENIs**. Each ENI has one primary IP and some secondary IPs.
- Pros: native routing, security groups (SGs) work, low latency, VPC flow logs see pod IPs.
- Cons: **IP exhaustion**, and ENI limits for each instance type.

### Max pods per node
ENI and IP limits per instance type limit pod density. Max pods = `MaxENI × (IPsPerENI − 1) + 2`. The short form `MaxENI × IPsPerENI − 1` is not exact for all instance types.

Default formula (secondary IP mode):
```
max_pods = (N_ENI × (IPs_per_ENI - 1)) + 2
```
- EKS AMIs cap this at 110 by default.
- Use the official `max-pods-calculator.sh`, or let the AMI bootstrap script calculate it.
- Example: `m5.large` → 3 ENIs × (10 IPs - 1) + 2 = **29 max pods**.

### Prefix Delegation Mode
This mode gives many more pod IPs per node. It is the most important fix for low pod density.

- ENIs get `/28` prefixes (16 IPs each) instead of single secondary IPs.
- You get many more pods per node and fewer API calls.
- Enable: `ENABLE_PREFIX_DELEGATION=true` on the aws-node DaemonSet.
- Example: `m5.large` → 3 ENIs × 9 prefixes × 16 IPs + 2 ≈ **434 IPs**. The EKS default caps it at 110. Raise `--max-pods` in the kubelet.
- It works only on Nitro instances.
- Tuning: `WARM_PREFIX_TARGET`, `MINIMUM_IP_TARGET`, `WARM_IP_TARGET`.

### Warm pool tuning (secondary IP mode)
The warm pool is a set of free IPs that the node keeps ready. It makes pod start faster.

- `WARM_ENI_TARGET` (default 1): keep N ENIs fully ready.
- `WARM_IP_TARGET`: keep N free IPs ready.
- `MINIMUM_IP_TARGET`: the minimum. The CNI attaches ENIs until it reaches this number.
- When many pods start and stop, **ipamd (the IP address management daemon) is the bottleneck**. Watch for EC2 API throttling (`DescribeNetworkInterfaces`).

### Custom Networking (pods in separate subnets)
- Why: to save VPC IPs in the node subnet, or to put pods in a larger or secondary CIDR range. This is often a secondary CIDR like `100.64.0.0/16`. It solves VPC IP exhaustion.
- How: set `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true`. Create one `ENIConfig` CRD per AZ. It lists the subnet and SGs.
- The node's primary ENI stays in the original subnet for the node itself.
- **Secondary ENIs and pods go to the ENIConfig subnet.**
- In custom networking, pods do **not use the first ENI's IPs**. You lose some capacity.

### Security Groups for Pods (SGP)
- SGP assigns specific SGs to single pods, not only the node SG.
- It uses **branch ENIs** through VPC trunking. Only Nitro instances with trunking support it.
- Enable: `ENABLE_POD_ENI=true`.
- A pod annotation or a `SecurityGroupPolicy` CRD selects the pods.
- **It reduces pod density**, because branch ENIs are counted differently. Watch capacity.

### IPv6
- `IP_FAMILY=ipv6` gives dual-stack or IPv6-only.
- It solves IP exhaustion permanently. But the full VPC and subnets need IPv6 configuration. Workloads must support IPv6.

### Network Policy
- **VPC CNI Network Policy** (since 2023, ~1.25+) — the VPC CNI has built-in NetworkPolicy support. It uses an eBPF-based agent.
- Enable: `ENABLE_NETWORK_POLICY=true`. You do not need Calico or Cilium only for policy.
- It has fewer features than Cilium. It has no Layer 7 (L7) policies and no FQDN policies.
- **Cilium NetworkPolicy** — L7-aware, FQDN-based and identity-based.
- Always enforce default-deny in production.

### Alternative CNIs
- **Cilium** — eBPF data plane, NetworkPolicies with L7 rules, Hubble for observability. It can replace kube-proxy.
- **Calico** — mature NetworkPolicy. It can run on top of VPC CNI in policy-only mode.
- **AWS VPC CNI + Cilium chaining** — VPC CNI does IP address management (IPAM). Cilium does policy and observability.

### Common VPC CNI failures
| Symptom | Likely cause |
|---|---|
| Pods stuck `ContainerCreating`, "failed to assign an IP" | The subnet has no free IPs, or the ENI limit is reached |
| Very slow pod startup during scale events | EC2 API throttling on ENI/IP attach |
| "InvalidParameterValue: Security group does not belong to VPC" | Wrong SG in ENIConfig |
| Pods cannot talk across AZs | Route tables or Network ACLs (NACLs); or bad custom networking configuration |
| `aws-node` CrashLoopBackOff | IAM permissions missing. Attach `AmazonEKS_CNI_Policy` through IRSA, not the node role |

**Best practice**: run `aws-node` itself with **IRSA**, not with the node role. Then the node does not need CNI permissions.

### EKS networking pitfalls
Interviewers often ask about these EKS-specific problems.

- **VPC IP exhaustion** — a `/16` runs out faster than you expect with prefix delegation. Use a secondary CIDR. `100.64.0.0/10` is RFC 6598 space. It is not RFC 1918 space, but it is routable in a VPC.
- **IMDSv2 hop limit**: the default is 1.
  - A pod on the host network can reach the Instance Metadata Service (IMDS).
  - A pod on the pod network needs a hop limit ≥ 2. This is a **security risk**.
  - Prefer IRSA or Pod Identity. **Block IMDS access from pods** completely with an `iptables` rule. Also set `AWS_EC2_METADATA_DISABLED=true` so the AWS software development kit (SDK) does not call IMDS.
- **kube-proxy + security groups**: in the default VPC CNI mode, pods share the node SG. Use SGP for tighter control.
- **Client IP on a Network Load Balancer (NLB)**: in `instance` target mode, the NLB keeps the client IP only with `externalTrafficPolicy: Local`. Otherwise the client IP is the node IP. In `ip` target mode, turn on the `preserve_client_ip.enabled=true` target group attribute, or use Proxy Protocol v2.
- **Cross-AZ traffic and Network Address Translation (NAT) costs**: see [Cost Optimization](#17-cost-optimization) for topology-aware routing and VPC endpoints.
- **conntrack table exhaustion** on nodes with high queries per second (QPS): raise `net.netfilter.nf_conntrack_max`. Watch `nf_conntrack_count`.
- **CoreDNS scaling** — the default of 2 replicas is often too small at scale. Scale it by node count with Cluster Proportional Autoscaler.
- **NodeLocal DNSCache** — a DaemonSet that runs a CoreDNS cache on each node. It greatly decreases DNS latency and conntrack pressure. Use it for high-QPS clusters.

## 8. Cross-VPC, Cross-Account, Cross-Region and VPC Lattice
Interviewers often ask about this area. There are **many** options. The correct one depends on scale, overlapping CIDRs, account and region boundaries, and Layer 4 (L4) vs L7 traffic.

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

### Cross-cluster Kubernetes
| Pattern | Description |
|---|---|
| **Submariner** | OSS, connects pod/service networks across clusters via IPSec/VXLAN |
| **Cilium Cluster Mesh** | eBPF-based, service discovery across clusters, identity-aware policies |
| **Istio multi-cluster** | Service mesh spanning clusters via east-west gateways |
| **VPC Lattice + Gateway API Controller** | AWS-native, light service mesh; no sidecars |
| **Cross-cluster Service API (KEP-1645)** | Upstream Kubernetes multi-cluster services, still close to alpha |

**Key point for interviews:** VPC Lattice is the AWS answer for cross-cluster service connectivity. Use it when CIDRs overlap and you do not want to run Istio. It does L7 routing and IAM-based authentication, similar to mutual TLS (mTLS). It works across accounts through RAM. It needs no TGW, no peering and no NAT.

### VPC Lattice for EKS
VPC Lattice is a fully managed L7 application network. It connects services across VPCs, accounts and compute types (EKS, ECS, EC2, Lambda). Think of it as a managed control plane for service-to-service traffic.

**Components**
- **Service Network** — a logical group. You associate VPCs and services with it.
- **Service** — a logical destination (target groups with HTTP/HTTPS/gRPC listeners).
- **Target Group** — Lambda, IPs, instance IDs, Application Load Balancer (ALB), or a Kubernetes Service (through the controller).
- **Auth Policies** — IAM-based authorization (SigV4 request signing).

**EKS integration**
- Install the **AWS Gateway API Controller** in your cluster.
- Use the upstream Kubernetes **Gateway API** CRDs (`Gateway`, `HTTPRoute`, `GRPCRoute`).
- The controller reconciles these objects and creates VPC Lattice resources.

**Why it matters**
- **Overlapping CIDR** — pods in cluster A can talk to pods in cluster B, even if both VPCs use `192.168.0.0/16`.
- **No sidecars** — Istio usually uses sidecars; Lattice does not.
- **Auth via IAM** — pods authenticate with Pod Identity. VPC Lattice enforces the auth policy.
- **Private EKS API access** — a newer pattern. Expose the EKS API endpoint through Lattice instead of TGW or peering.

**Lattice limitations**
- HTTP/HTTPS/gRPC only. It does not carry raw TCP/UDP.
- About 10 Gbps per service network association (check the current quotas).
- You pay per request and per GB ($/req + $/GB).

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

## 9. Ingress and Load Balancing
Ingress and load balancers bring outside traffic to your pods. On EKS, the AWS Load Balancer Controller creates the AWS load balancers for you.

### AWS Load Balancer Controller
It is the standard controller. It is not a first-party EKS add-on, so install it with Helm. It reconciles:
- **`Ingress`** → ALB (Application Load Balancer, L7). It uses `alb.ingress.kubernetes.io/*` annotations and `IngressClass: alb`.
- **`Service type=LoadBalancer` with annotations** → NLB (Network Load Balancer, L4). The annotation is `service.beta.kubernetes.io/aws-load-balancer-type: external`.
- **TargetGroupBinding** CRD: refers to target groups (TGs) that already exist, for example load balancers (LBs) that CDK or Terraform manage.
- Annotations set the Web Application Firewall (WAF), certificate (`aws-load-balancer-ssl-cert`), scheme, subnets and SGs.

### IP vs Instance targeting
- **`target-type: ip`** (preferred) — registers pod IPs directly. It needs the VPC CNI and works with Fargate. Traffic does not take an extra hop through `kube-proxy`.
- **`target-type: instance`** — registers nodes. Traffic goes NodePort → kube-proxy → iptables/IPVS. This adds a hop. You lose the client IP unless you set `externalTrafficPolicy: Local`.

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

### From the Internet to a Pod on EKS (the full path)
This is the EKS version of the general path in [kubernetes-interview-cheatsheet.md](kubernetes-interview-cheatsheet.md#from-the-internet-to-a-pod-the-full-path). On EKS, AWS resources do most of the hops. Know which controller creates each resource and which AWS setting can block traffic.

```
Client → Route 53 → (optional: CloudFront, AWS WAF, Cloudflare) → ALB or NLB in public subnets → target group → pod IP (ip mode) or node NodePort → kube-proxy (instance mode) → pod
```

| Hop | What happens on EKS | Who creates it | What can block it |
|---|---|---|---|
| 1. DNS | A Route 53 alias record points `app.example.com` to the ALB or NLB DNS name | You, or ExternalDNS (it reads the Ingress or Service and needs IAM access to Route 53) | Wrong hosted zone, record not created |
| 2. Edge (optional) | AWS WAF on the ALB (`alb.ingress.kubernetes.io/wafv2-acl-arn`), CloudFront or Cloudflare in front | You (Terraform, annotations) | WAF rules, origin settings |
| 3. Load balancer | An ALB (Layer 7) from an Ingress, or an NLB (Layer 4) from a Service. TLS ends here with an AWS Certificate Manager (ACM) certificate. | The AWS Load Balancer Controller, or the built-in controller in Auto Mode | No subnets with the `kubernetes.io/role/elb` tag (an ALB needs subnets in at least two AZs). Missing IAM permissions for the controller. |
| 4. Security groups | The load balancer security group must reach the node or pod security group on the target port | The controller adds the inbound rules | Custom security groups without the rule. Security Groups for Pods with a wrong pod security group. |
| 5. Target group | **ip mode**: the targets are pod IPs. The VPC CNI gives pods real VPC IPs, so the load balancer sends traffic directly to the pod. **instance mode**: the targets are nodes. Traffic goes to a NodePort, then kube-proxy sends it to a pod. | The controller. It watches EndpointSlices and registers or removes targets. | Failed health check (wrong path or port), target not registered |
| 6. Pod | The app answers on `containerPort`. Only healthy targets get traffic. | Kubernetes | Readiness probe fails, NetworkPolicy blocks the traffic |

- Most EKS clusters use **ip mode**. It removes the NodePort hop, works with Fargate, and keeps the client IP more easily.
- In **instance mode**, the backend Service must be `NodePort` or `LoadBalancer`. In ip mode, `ClusterIP` is enough.
- The ALB adds the client IP in `X-Forwarded-For`. For the NLB client IP rules, see the "Client IP on a Network Load Balancer" item in section 7.

**Patterns on EKS**

| Pattern | Use it for | Trade-off |
|---|---|---|
| ALB from an Ingress | HTTP(S) apps: host and path routing, ACM certificates, AWS WAF | Each Ingress makes a new ALB unless you use an IngressGroup (`group.name`) to share one ALB |
| NLB from a `Service type: LoadBalancer` | TCP, UDP, TLS, gRPC, static IPs (one Elastic IP per AZ), very low latency | One NLB per Service. No host or path routing. |
| NLB in front of an in-cluster proxy (Envoy Gateway, Traefik, Istio gateway) | One NLB for all apps. The proxy does Layer 7 routing with Gateway API. Same setup on every cloud. | You run and scale the proxy pods. One more hop. |
| Gateway API with the AWS Load Balancer Controller | Gateway and HTTPRoute objects that create an ALB or NLB | Newer. Check which features the controller version supports. |
| EKS Auto Mode | The same Ingress and Service objects. AWS runs the load balancer controller for you. | Different class names (see below). Fewer settings than the self-installed controller. |

- If the AWS Load Balancer Controller is installed, its webhook sets `loadBalancerClass: service.k8s.aws/nlb` on new `LoadBalancer` Services by default. Then the controller creates an NLB and not a Classic Load Balancer. Helm value `enableServiceMutatorWebhook: false` turns this off.
- The AWS Gateway API Controller uses VPC Lattice. It connects services between VPCs and clusters, not internet users. See section 8.

**Example: ALB from an Ingress (AWS Load Balancer Controller)**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing      # or internal
    alb.ingress.kubernetes.io/target-type: ip              # pod IPs as targets
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80},{"HTTPS":443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:eu-central-1:111122223333:certificate/abcd-1234
    alb.ingress.kubernetes.io/healthcheck-path: /healthz
    alb.ingress.kubernetes.io/group.name: public           # share one ALB with other Ingresses
spec:
  ingressClassName: alb
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }   # a ClusterIP Service is enough in ip mode
```

**Example: NLB from a Service (AWS Load Balancer Controller)**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nlb
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  selector: { app: web }
  ports: [{ port: 443, targetPort: 8443 }]
```

**Example: EKS Auto Mode**

```yaml
# ALB: the IngressClass points to the Auto Mode controller. Settings go in IngressClassParams, not in IngressClass annotations.
apiVersion: eks.amazonaws.com/v1
kind: IngressClassParams
metadata: { name: alb }
spec:
  scheme: internet-facing
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata: { name: alb }
spec:
  controller: eks.amazonaws.com/alb
  parameters: { apiGroup: eks.amazonaws.com, kind: IngressClassParams, name: alb }
---
# NLB: eks.amazonaws.com/nlb is the default class in Auto Mode, so you can leave it out
apiVersion: v1
kind: Service
metadata: { name: web-nlb }
spec:
  type: LoadBalancer
  loadBalancerClass: eks.amazonaws.com/nlb
  selector: { app: web }
  ports: [{ port: 443, targetPort: 8443 }]
```

**Rolling updates without errors (ip mode)**
- The ALB can send traffic to a new pod before its target is healthy, or to an old pod after it stops. This causes 502 and 503 errors during a deploy.
- Label the namespace with `elbv2.k8s.aws/pod-readiness-gate-inject=enabled`. Then the controller adds a readiness gate. A new pod becomes Ready only when its target is healthy in the target group.
- Add a `preStop` sleep (for example 15–30 s) so the pod keeps serving while the load balancer removes it.
- Decrease the deregistration delay (default 300 s) with `alb.ingress.kubernetes.io/target-group-attributes: deregistration_delay.timeout_seconds=30`. Keep `terminationGracePeriodSeconds` longer than the `preStop` sleep plus the app shutdown time.

**Debug the EKS path**

```bash
dig +short app.example.com                                    # points to the ALB/NLB DNS name?
kubectl get ingress web -o wide                               # ADDRESS empty = the controller did not create the ALB
kubectl describe ingress web                                  # Events: subnet discovery, IAM or certificate errors
kubectl logs -n kube-system deploy/aws-load-balancer-controller
kubectl get targetgroupbindings -A                            # one binding per Service backend
aws elbv2 describe-target-health --target-group-arn <arn>     # unhealthy reason: health check path, port, security group
kubectl get endpointslices -l kubernetes.io/service-name=web  # empty = wrong selector or no Ready pods
```

| Symptom | Common cause |
|---|---|
| Ingress has no ADDRESS | Controller not installed, wrong `ingressClassName`, missing IAM permissions, no tagged subnets |
| All targets unhealthy | Wrong health check path or port, security group does not allow the load balancer, app listens on `127.0.0.1` |
| 502 Bad Gateway | The pod closed the connection. Often the app keep-alive timeout is shorter than the ALB idle timeout (60 s default). Also during deploys without the readiness gate. |
| 503 Service Unavailable | No healthy targets, or no rule matches the request |
| 504 Gateway Timeout | The app is slower than the ALB idle timeout, or a security group drops the traffic |
| The app sees the wrong client IP | Read `X-Forwarded-For` behind an ALB. For an NLB, see the client IP item in section 7. |


## 10. Storage
A Container Storage Interface (CSI) driver connects Kubernetes to an AWS storage service. A StorageClass tells Kubernetes which driver and settings to use for a new volume. Each storage type has different rules for AZs and sharing.

### EBS CSI Driver (`ebs.csi.aws.com`)
- EBS is block storage. It is ReadWriteOnce and **locked to one AZ**.
- Example: a PVC in `us-east-1a` can attach only to nodes in `us-east-1a`.
- Volume types: `gp3` (default, recommended), `gp2` (legacy), `io1`/`io2` (provisioned input/output operations per second (IOPS)), `st1`/`sc1` (throughput HDD / cold HDD).
- **`gp3` is almost always the correct default.** It costs less than `gp2`. You can set IOPS and throughput independently of size.
- It supports volume expansion and snapshots (VolumeSnapshot CRDs through the Snapshot Controller).
- **Topology-aware:** use `volumeBindingMode: WaitForFirstConsumer` in the StorageClass. Then EKS creates the PersistentVolume (PV) in the AZ where the pod is scheduled.
- StatefulSets + EBS + a zonal ASG mismatch cause the classic stuck-pending pod.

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
- EFS is Network File System (NFS) storage. It is ReadWriteMany (RWX) and multi-AZ.
- Use it for shared data and assets: shared config, machine learning (ML) training, CMS uploads, build caches. Do not use it for databases.
- Create **Access Points** for each workload. They give sub-directories, enforce per-namespace quotas and POSIX UID/GID isolation.
- Do not give access to the whole file system root.
- There is no dynamic provisioning at the file system level. Dynamic provisioning works only at the Access Point level.
- Watch the latency. It is NFS, not block storage.

### FSx CSI Drivers
- **FSx for Lustre** — a high-performance parallel file system for ML and high-performance computing (HPC). Scratch or persistent. S3 can back it.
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
- High IOPS and no extra cost. Use it for high-IO scratch space and caches.
- Provision it with local-volume-provisioner or `local-path-provisioner`. Or use it directly, with manual `hostPath` and a DaemonSet that formats the disks.

### Snapshot and Disaster Recovery (DR)
- **VolumeSnapshot** CRD through the Snapshot Controller (add-on).
- **AWS Backup** backs up EBS, EFS and FSx on a schedule, with cross-region copy.
- **Velero** — cluster-level backup (manifests + PV snapshots). It is good for migrations.

### Storage decision tree
```
Block, single pod, AZ-local? → EBS gp3
Shared FS across pods? → EFS (NFS) or FSx for OpenZFS (POSIX)
HPC / parallel FS? → FSx for Lustre
Read-heavy from object store? → Mountpoint for S3
Ephemeral high IOPS? → Instance store on i3en/i4i/m6id
```

## 11. Pod Access to AWS IRSA vs Pod Identity
Pods need AWS credentials to call AWS APIs. IRSA and Pod Identity give each pod its own IAM role with a limited scope, so pods do not use the node role. The node instance profile gives every pod on the node the same credentials.

### IRSA (IAM Roles for Service Accounts)
IRSA is the original pattern (since 2019). It gives a specific pod (through its ServiceAccount) an IAM role.

**How it works**
1. The EKS cluster has an **OIDC issuer URL** (`oidc.eks.<region>.amazonaws.com/id/<hash>`).
2. You register it as an **IAM OIDC Identity Provider**. Do this once per cluster, in each account that has roles.
3. Annotate the ServiceAccount with `eks.amazonaws.com/role-arn: arn:aws:iam::...:role/MyRole`.
4. A pod admission webhook changes (mutates) the pod:
   - It mounts a **projected ServiceAccount (SA) token** (a JSON Web Token (JWT)) with audience `sts.amazonaws.com`. The token rotates about every hour.
   - It adds environment variables: `AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE`, `AWS_STS_REGIONAL_ENDPOINTS=regional`.
5. The AWS SDK reads these variables. It calls `sts:AssumeRoleWithWebIdentity` with the token.
6. STS returns short-lived credentials (1h default, up to 12h).
7. The IAM role's **trust policy** checks the `sub` claim of the OIDC token: `system:serviceaccount:<ns>:<sa>`.

**Cross-account works.** The trust policy of the remote role must trust the OIDC issuer of the cluster.

**Trust policy template**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::123:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/ABC" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.us-east-1.amazonaws.com/id/ABC:sub": "system:serviceaccount:prod:my-app",
        "oidc.eks.us-east-1.amazonaws.com/id/ABC:aud": "sts.amazonaws.com"
      }
    }
  }]
}
```

**Common IRSA pitfalls**
| Problem | Result or fix |
|---|---|
| **OIDC provider not created** | `InvalidIdentityToken`. Create it with `eksctl utils associate-iam-oidc-provider`. |
| **Wrong trust policy condition** | The sub claim must be exactly `system:serviceaccount:<ns>:<sa>`. |
| **SDK too old** | The SDK must support Web Identity. Go v1 before 1.23 and boto3 < 1.9.100 do not work. |
| **Pod not restarted** after you annotate the SA | The webhook adds env vars only at pod admission. Restart the pod. |
| **Wrong region endpoint** | Set `AWS_STS_REGIONAL_ENDPOINTS=regional`. Newer webhooks set it by default. |
| **`AWS_DEFAULT_REGION` missing** | The SDK falls back to IMDS. This defeats the purpose of IRSA. |
| Token file has 0600 permissions | Do not copy it to other containers. |

**Session tags and scoping**
- A trust policy can use `StringLike` for wildcards, for example all SAs in a namespace. Prefer exact matches.
- Use a separate role for each service. Do not share one role with all permissions (a "god role").

### EKS Pod Identity (GA Nov 2023)
Pod Identity is the newer, simpler way to give IAM roles to pods. It removes most of the setup work of IRSA.

**Why it exists:** IRSA has problems. You need one OIDC provider per cluster. Cross-account setup is difficult. Trust policies become very large.

**How it works**
- The **`eks-pod-identity-agent`** (EKS Pod Identity Agent) DaemonSet runs on each node. It gives a local credential endpoint (`169.254.170.23:80`). It is built in with Auto Mode.
- Create a **Pod Identity Association**. It maps `(cluster, namespace, service account) → IAM role`.
- You manage the association through the EKS API. You do not use annotations or trust policies:
  ```
  aws eks create-pod-identity-association \
    --cluster-name prod --namespace app --service-account api \
    --role-arn arn:aws:iam::123:role/ApiRole
  ```
- **No OIDC trust per cluster.** The role trust policy uses the **`pods.eks.amazonaws.com`** service principal. You use the same template for all clusters.
- It is easier to reuse one role across many clusters.
- The SDK gets credentials from the `AWS_CONTAINER_CREDENTIALS_FULL_URI` env var. EKS adds this variable automatically. The agent gets and rotates the credentials.
- **Session tags** — Pod Identity automatically sends the cluster, namespace and service account (SA) as session tags. You can use them in IAM policy conditions.

### IRSA vs Pod Identity
| | IRSA | Pod Identity |
|---|---|---|
| Trust principal | OIDC federated | `pods.eks.amazonaws.com` |
| OIDC provider needed | Yes, per cluster | No |
| Cross-account | Complex: manual OIDC trust per cluster | One reusable role; native via association in source account |
| Role reuse across clusters | Difficult: role tied to each cluster OIDC | Easy: same role works everywhere |
| Session tags | Limited, manual | Automatic and richer (namespace, SA, cluster as tags) |
| SDK requirement | Web Identity support | Container credentials support |
| Fargate | Supported | **Not supported** |
| Windows nodes | Supported | **Not supported** (Linux EC2 nodes only) |
| When to use | Existing setups, very fine-grained, Fargate | New clusters, default choice |

**Rule of thumb**: Use Pod Identity for new clusters. Do not migrate existing IRSA unless you want simpler cross-account access.

**Interview tip:** Say "Pod Identity is the strategic direction. IRSA is the legacy pattern that still works." Mention session tags and fewer OIDC providers to manage.

## 12. Secrets Management
Do not store plain secrets in Git. These tools get secrets from a safe store or keep them encrypted.

| Tool | Pattern |
|---|---|
| **External Secrets Operator (ESO)** | CRD `ExternalSecret` → fetches from AWS Secrets Manager/Parameter Store → creates K8s Secret |
| **Secrets Store CSI Driver + AWS provider** | Mounts secrets as files; can sync to K8s Secret |
| **Sealed Secrets (Bitnami)** | Encrypted secrets committed to git, decrypted in-cluster |
| **SOPS + ArgoCD plugin** | Git-stored encrypted YAML, decrypted at sync time with KMS |

ESO is usually the modern default for AWS-native teams. SOPS is a good fit for pure GitOps. For etcd, turn on **KMS envelope encryption** of Secrets.

## 13. Observability
Observability means metrics, logs and traces. You use them to find problems before users report them.

### Metrics
- **CloudWatch Container Insights** — ready to use with no setup, AWS-native, expensive at scale.
- **Amazon Managed Prometheus (AMP)** — managed Prometheus with Thanos-like compaction. Scrape with AWS Distro for OpenTelemetry (ADOT) or kube-prometheus-stack remote-write.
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

## 14. GitOps and Deployment Patterns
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

## 15. Add-ons
Add-ons are cluster components that AWS can install and update for you. Each add-on has its own version, so you must upgrade it with the cluster.

- Manage them through the EKS API (`aws eks create-addon`) or Terraform.
- Each add-on version is pinned to the cluster version. You upgrade add-ons independently.
- AWS manages the lifecycle of these components: VPC CNI, kube-proxy, CoreDNS, EBS CSI, EFS CSI and Mountpoint S3 CSI.
- AWS also manages the Snapshot Controller, Pod Identity Agent, and ADOT (AWS Distro for OpenTelemetry).

| Add-on | Purpose | Notes |
|---|---|---|
| **VPC CNI** | Pod networking | Prefix delegation, Network Policy, SGP |
| **CoreDNS** | Cluster DNS | Scale the replicas; NodeLocal DNSCache recommended for large clusters |
| **kube-proxy** | Service VIPs | iptables default; IPVS supported |
| **EBS CSI driver** | Persistent block storage | Needs IRSA/Pod Identity with EBS permissions; gp3 > gp2 default |
| **EFS CSI driver** | RWX shared file system | Works across AZs; mount through Access Points |
| **Pod Identity Agent** | Pod Identity credentials | Required if you use Pod Identity |
| **ADOT / CloudWatch Observability** | Metrics, logs, traces | Container Insights, OpenTelemetry (OTel) collector |
| **GuardDuty agent** | Runtime security | EKS runtime monitoring (eBPF-based) |

The AWS Load Balancer Controller is not a first-party add-on. See [Ingress and Load Balancing](#9-ingress-and-load-balancing).

## 16. Upgrades
Each Kubernetes minor version has a limited support period on EKS. An upgrade has a fixed order. If you skip a step or a version, workloads can break. Plan upgrades so that clusters do not fall into paid Extended Support.

### Versions and support
- AWS supports each Kubernetes minor version for about 14 months (Standard Support).
- After that, **Extended Support** starts. It costs about $0.50/hr per cluster for up to 12 more months.
- AWS publishes a deprecation calendar. Always know your N, N+1 and N+2 versions.

### Order of operations
1. **Read the release notes and find deprecated APIs** with `pluto` or `kubent`, and the audit logs.
2. **Upgrade the control plane**: `aws eks update-cluster-version`, `eksctl upgrade cluster`, the console, or Terraform. Upgrade one minor version at a time.
3. **Upgrade the managed add-ons**: VPC CNI, CoreDNS, kube-proxy, EBS CSI. Use versions that support the new Kubernetes version.
4. **Upgrade the data plane**:
   - Managed Node Groups: `aws eks update-nodegroup-version` (rolling AMI update, respects PDBs). MNG does this for you.
   - Self-managed: change the AMI in the launch template, then roll the nodes.
   - Karpenter: change the AMI in the `EC2NodeClass` (`amiSelectorTerms`), not in `nodepool.amiFamily`. Drift replaces the nodes when the AMI changes. Karpenter also respects `expireAfter`.
5. **Verify**: workloads are Ready. There are no deprecated API errors in the audit logs.

### Skew policy (AWS)
- **Do not skip versions.** EKS does not let you skip a minor version on the control plane. To go from 1.28 to 1.30, upgrade to 1.29 first.
- The kubelet can be up to 3 minor versions behind the control plane (since 1.28). So you can upgrade nodes later.

### Things that break during upgrades
- Removed APIs. For example, `policy/v1beta1 PodDisruptionBudget` is gone in 1.25.
- **Pod Security Policy (PSP)** — Kubernetes removed it in 1.25. On older clusters, migrate first to Pod Security Admission with Pod Security Standards (PSS), or to OPA/Kyverno.
- Dockershim is gone in 1.24. EKS AMIs use containerd, so this does not affect them. Custom AMIs can still have problems.
- **VPC CNI** — new features need a recent CNI version before the upgrade. For a major version jump, check the init container behavior.
- **CoreDNS** — a fast upgrade can break because of `lameduck` config differences.

### Blue/green cluster upgrades
Use this for high-risk workloads. It also lets you move more than one minor version at a time.
1. Create a new cluster on the new version.
2. Deploy the workloads to it through GitOps.
3. Shift traffic with Route 53 weighted records or ALB weighted target groups.
4. Remove the old cluster.

Karpenter and ArgoCD make this much easier than before.

## 17. Cost Optimization
Most EKS cost comes from compute, storage and data transfer. The items below give the largest savings. Prices change often, so always check the current AWS pricing.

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
- Use **VPC endpoints** in private subnets: ECR (api + dkr), S3 gateway, STS, EC2, CloudWatch, Logs, etc. They avoid NAT Gateway egress charges ($0.045/GB).
- NAT Gateway data processing is one of the largest hidden EKS costs.
- **Cross-AZ traffic costs money**, also for pod-to-pod traffic: $0.01/GB in each direction.
- Keep workloads that exchange a lot of traffic in one AZ where possible. Use PodAntiAffinity as a guardrail. Also use:
  - `topology.kubernetes.io/zone` and `topologySpreadConstraints`;
  - **Topology Aware Routing** (`service.kubernetes.io/topology-mode: Auto`).

### Tooling
- **Kubecost / OpenCost** — cost allocation per namespace.
- **Cloud Custodian** — policy-as-code for cleanup.
- **AWS Compute Optimizer** — instance recommendations.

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

## 18. Disaster Recovery and Multi-Cluster Patterns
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

## 19. Troubleshooting
Use these commands to check cluster health, access, networking, Karpenter and IRSA.

```bash
# Cluster health
aws eks describe-cluster --name prod --query 'cluster.health'
aws eks list-updates --name prod

# Can I reach the API?
aws eks update-kubeconfig --name prod --region us-east-1
kubectl auth whoami

# VPC CNI debug
kubectl logs -n kube-system -l k8s-app=aws-node
kubectl exec -n kube-system aws-node-xxx -- /app/aws-k8s-agent-cli describe-pod
kubectl describe ds aws-node -n kube-system
# IPAM state on a node:
kubectl exec -n kube-system aws-node-xxx -- curl -s 127.0.0.1:61679/v1/enis | jq

# Karpenter debug
kubectl logs -n karpenter deploy/karpenter
kubectl get nodeclaims
kubectl describe nodepool default

# IRSA verification from inside a pod
kubectl exec -it <pod> -- env | grep AWS_
kubectl exec -it <pod> -- aws sts get-caller-identity
```

### Classic "pod cannot reach the AWS API" checklist
1. **Is the IRSA/Pod Identity SA annotation set?** `kubectl describe sa`.
2. **Did you restart the pod after you added the annotation?**
3. **Does the OIDC provider exist for the cluster?** `aws iam list-open-id-connect-providers`.
4. **Is the trust policy sub claim correct?** `system:serviceaccount:<ns>:<sa>`.
5. **Does the SDK version support Web Identity / Container Credentials?**
6. **Do the NACL and SG allow port 443 outbound to STS?** (Or use an STS VPC endpoint.)
7. **Is the region endpoint set?** `AWS_STS_REGIONAL_ENDPOINTS=regional`.

More symptom-based checks are in [Interview Questions](#21-interview-questions).

## 20. Quick Reference Annotations and Labels
Interviewers often ask about these annotations, labels and tags.

| Annotation / Label | Where | What it does |
|---|---|---|
| `eks.amazonaws.com/role-arn` | ServiceAccount | IRSA role binding |
| `eks.amazonaws.com/compute-type: fargate` | Node label | Marks a Fargate node |
| `karpenter.sh/do-not-disrupt: "true"` | Pod | Blocks Karpenter disruption |
| `karpenter.sh/nodepool` | Node | Which NodePool created it |
| `alb.ingress.kubernetes.io/scheme` | Ingress | `internet-facing` or `internal` |
| `alb.ingress.kubernetes.io/target-type` | Ingress | `ip` (VPC CNI) vs `instance` |
| `alb.ingress.kubernetes.io/group.name` | Ingress | Share one ALB across many Ingresses |
| `service.beta.kubernetes.io/aws-load-balancer-type: external` | Service | Use the AWS LB Controller (NLB) |
| `service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip` | Service | NLB sends traffic directly to pods |
| `service.kubernetes.io/topology-mode: Auto` | Service | Topology-aware routing (keeps traffic in the AZ) |
| `kubernetes.io/role/elb` | Subnet tag | Placement of public LBs |
| `kubernetes.io/role/internal-elb` | Subnet tag | Placement of internal LBs |
| `karpenter.sh/discovery: <cluster>` | Subnet/SG tag | Karpenter auto-discovery |

## 21. Interview Questions
These questions test real production experience. Each answer is a short list of the main points that you can expand in the interview.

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

**Q: Your EKS cluster runs out of pod IPs. What now?**

Immediate options:
- **Prefix delegation mode** on the VPC CNI. It gives the biggest gain with little disruption.
- **Custom networking** to take pod IPs from a separate, larger CIDR.
- An **IPv6** cluster. This needs a rebuild or a design from day one.
- **Secondary VPC CIDRs** (for example 100.64.0.0/16, the CG-NAT range). Associate them with the VPC and add subnets.

Long term:
- Size the subnets correctly in the cluster design (a `/19` minimum per AZ).
- Use fewer, larger nodes (prefix delegation with bigger instance types, 110 pod cap).
- Plan IPAM and CIDR growth before launch.

**Q: Walk through a request from the internet to a pod on EKS.**
- Route 53 resolves the hostname to an ALB or NLB. ExternalDNS often creates the record.
- The AWS Load Balancer Controller created that load balancer from an Ingress (ALB) or a `LoadBalancer` Service (NLB), in subnets tagged `kubernetes.io/role/elb`.
- TLS ends at the load balancer with an ACM certificate. AWS WAF can filter requests on the ALB.
- In ip mode, the target group holds pod IPs from the VPC CNI, so traffic goes directly to the pod. In instance mode, it goes to a NodePort, then kube-proxy sends it to a pod.
- Security groups must allow the load balancer to reach the targets. Only Ready pods with healthy targets get traffic.
- Debug in the same order. Details: [From the Internet to a Pod on EKS](#from-the-internet-to-a-pod-on-eks-the-full-path).

**Q: How does the AWS Load Balancer Controller work internally?**
- It runs as a Deployment in `kube-system` (or a custom namespace) with IRSA or Pod Identity.
- It watches Ingress, Service and TargetGroupBinding objects.
- When an Ingress or Service changes, it:
  - creates an ALB or NLB through the Elastic Load Balancing API;
  - creates target groups and registers pod IPs (in IP mode) from a pod IP watch;
  - manages listeners, rules, and certificates from AWS Certificate Manager (ACM).
- When pods change, it watches EndpointSlices and updates the target groups directly.
- Failure modes:
  - missing IAM permissions (common);
  - missing subnet tags (`kubernetes.io/role/elb` for public, `.../internal-elb` for internal);
  - security group limits.

### Compute and Scaling
**Q: Karpenter vs Cluster Autoscaler — when would you still pick CAS?**
- Highly regulated environments where the automatic instance selection of Karpenter is too dynamic.
- When compliance mandates the node group composition (only specific instance families). Karpenter can also enforce this.
- In practice, seldom. Karpenter is the default for new clusters.

**Q: How does Karpenter handle Spot interruptions?**
- It watches an SQS queue. EventBridge sends these events to the queue: `EC2 Spot Interruption Warning`, `Scheduled Change`, `Instance Rebalance`, `Instance State-change`.
- It cordons and drains the node within the 2-minute warning window.
- It launches replacement capacity before the node stops.

**Q: A pod is stuck `Pending` and Karpenter does not launch a node (the nodes do not scale up). Why?**

Check in this order:
- `kubectl describe pod`: what is the unschedulable reason? (Insufficient resources, no matching tolerations, or affinity.)
- No NodePool matches the requirements of the pod (nodeSelector, affinity, taints/tolerations, topology).
- The NodePool `requirements` are too strict. (For example only `c5.large`, with no capacity.)
- The NodePool `limits` are reached. (`cpu: 1000` used.)
- The resource requests are larger than the capacity of every allowed instance type.
- The `EC2NodeClass` subnet/SG discovery tags are missing.
- IAM or network problem: the EC2 launch failed (insufficient capacity, subnet IP exhaustion, missing IAM role).
- There is no EC2 capacity in the AZ. Look for `InsufficientInstanceCapacity` for Spot.
- The subnets have no free IPs.
- The Karpenter controller is down or does not have the necessary permissions. Check the controller logs.

**Q: Spot nodes: how do you keep workloads stable?**
- Use **NTH (AWS Node Termination Handler)** or the Karpenter interruption queue.
- Mixed NodePools: critical workloads on on-demand (PriorityClass), batch jobs on Spot.
- Set **PDBs** for every deployment.
- Use **many instance types and AZs** to diversify Spot pools. Karpenter does this natively.
- Use the `price-capacity-optimized` allocation strategy. (`priority-capacity-optimized` is not a real EC2 strategy name.)
- **Checkpoint** long-running work, or design the work so it can be interrupted.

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

### Identity and Security
**Q: Walk me through what happens when a pod with IRSA calls S3.**
1. The pod starts. The webhook has added a projected SA token (audience `sts.amazonaws.com`) and env vars.
2. The SDK reads `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE`.
3. The SDK calls `sts:AssumeRoleWithWebIdentity` with the token. STS validates the token against the OIDC provider. STS returns temporary credentials (1h).
4. The SDK caches the credentials and uses them to sign the S3 request.
5. S3 evaluates the role's permission policy and allows or denies.
6. Near expiry, the SDK assumes the role again. The kubelet rotates the token file every hour (projected volume).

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

**Q: Compare IRSA and Pod Identity. When do you pick which?**
- **New cluster, simple case**: Pod Identity. No OIDC, a simpler trust policy, and associations managed by API.
- **Fargate workloads**: IRSA, because Pod Identity does not support Fargate.
- **Existing IRSA setup**: keep it, unless you have cross-account or cross-cluster problems.
- **Reuse of a role across accounts**: Pod Identity is better (one role trust).

**Q: A pod is making AWS API calls with the node's instance role instead of its own. Why?**
- IMDS is open to pods. The IMDSv2 hop limit is too high, or tokens are not required. The pod calls 169.254.169.254 directly.
- The pod has no Pod Identity association or IRSA annotation.
- Mitigations:
  - Set HTTPPutResponseHopLimit=1 on the instances.
  - Block IMDS with a NetworkPolicy or iptables rule.
  - Note: VPC CNI `AWS_VPC_K8S_CNI_EXTERNALSNAT=true` controls source NAT (SNAT). It does not block IMDS.

**Q: How do you give a pod access to an S3 bucket in another account?**
- Create a Pod Identity association to an IAM role in the cluster account.
- Cross-account: the role in the cluster account assumes a role in the target account (role chaining). Or the bucket policy trusts the cluster-account role directly.
- With Pod Identity session tags, you can write bucket policies that limit access by namespace or service account.

**Q: Audit and compliance — what is your baseline on EKS?**
- Control plane audit logs → CloudWatch → security information and event management (SIEM).
- **GuardDuty for EKS** (audit log monitoring) and **GuardDuty Runtime Monitoring** (eBPF agent).
- **IAM Access Analyzer** for all IRSA and Pod Identity roles.
- Secrets: **KMS envelope encryption** for etcd. External Secrets Operator → Secrets Manager.
- **Pod Security Admission** that enforces the `restricted` baseline.
- **Image scanning**: ECR enhanced scanning (Inspector) or Trivy in CI.
- **Network policy** for least-privilege pod-to-pod traffic.
- **Inspector** on nodes and container images.
- CIS EKS Benchmark checks (kube-bench).

### Upgrades and Operations
**Q: How do you do a zero-downtime EKS minor version upgrade?**
- Check for deprecated APIs (`kubent`, `pluto`) and update the charts.
- Upgrade the control plane. The data plane can stay behind for a while (up to 3 minor versions since 1.28); this is supported.
- Upgrade the add-ons in a compatible order (CNI, kube-proxy, CoreDNS).
- Roll the nodes. MNG does rolling AMI updates and respects PDBs. Karpenter does it through drift detection.
- Test the upgrade in a lower environment first.

**Q: How do you do blue/green for an EKS cluster?**

This is blue/green for the whole cluster, not only for one deployment.
- Create a new cluster next to the old one, at the new version.
- Copy workloads to both clusters with GitOps (ArgoCD/Flux).
- Shift traffic with **Route 53 weighted records** or **Global Accelerator** in front of the ALB/NLB of both clusters.
- Data layer: keep it outside the cluster (RDS, DynamoDB), or use cross-cluster replication for stateful data.
- Rollback: change the DNS weights back.
- Cost: about 2x during the switchover. For risky version jumps, this is better than an in-place upgrade.

**Q: What's "Kubernetes Extended Support" and when do you use it?**
- A version leaves Standard Support after 14 months. AWS then patches it for about 12 more months at extra cost.
- The extra cost is about $0.50/hr per cluster, on top of $0.10/hr.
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

### Cost and Architecture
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

**Q: What is your EKS multi-account strategy?**
- Use one cluster per account. This limits the blast radius (prod / staging / dev / sandbox).
- Use **AWS Organizations + Control Tower** for guardrails.
- Use **IAM Identity Center** (formerly SSO) for human access, mapped through Access Entries.
- Use cross-account Pod Identity associations for central workloads (observability, CI).
- Use Terraform or Crossplane for accounts, and GitOps for clusters.

### Final interview prep tips
- **Always give numbers** in your answers (latency, throughput, cost differences, scale).
- For each tool you mention, know **one failure mode** and **one alternative**.
- "It depends" is an acceptable start. Then always say how you decide.
- If you do not know recent details, say so. Then reason from first principles. Senior engineers state uncertainty clearly.
- Prepare a **real story** for each of these: a bad upgrade, an expensive mistake, a debugging session, a successful migration.

## 22. Glossary
- **ADOT**: AWS Distro for OpenTelemetry. The AWS version of the OpenTelemetry collector and SDKs.
- **AMI**: Amazon Machine Image. The disk image that an EC2 instance starts from.
- **ASG**: Auto Scaling group. An EC2 feature that keeps a group of identical instances at a set size.
- **AWS services named in this sheet**: EC2 (virtual machines), ECS (Elastic Container Service), ECR (Elastic Container Registry), RDS (Relational Database Service), SQS (Simple Queue Service).
- **AZ**: Availability Zone. One or more isolated data centers in an AWS region.
- **Bin-packing**: placing pods on as few nodes as possible to use capacity well.
- **Branch ENI**: a network interface for one pod, attached through a trunk ENI. SGP uses it.
- **CIDR**: Classless Inter-Domain Routing. A notation for a block of IP addresses, for example `/16` or `/19`.
- **Consolidation**: Karpenter removes or replaces nodes that are empty or not well used. It packs pods more densely and saves cost.
- **CRD**: Custom Resource Definition. It adds a new object type to the Kubernetes API.
- **CRDT**: Conflict-free Replicated Data Type. A data structure that merges concurrent writes without conflicts.
- **DCGM**: NVIDIA Data Center GPU Manager. Its exporter gives GPU metrics.
- **Drift**: the difference between a node and its NodePool or EC2NodeClass spec. Karpenter replaces drifted nodes.
- **eBPF**: a Linux kernel feature that runs small, safe programs in the kernel. Cilium uses it for networking.
- **ENI**: Elastic Network Interface. A virtual network card on an EC2 instance.
- **Envelope encryption**: data is encrypted with a data key, and KMS encrypts that data key.
- **FQDN**: Fully Qualified Domain Name, for example `api.example.com`.
- **IAM**: AWS Identity and Access Management. It controls who can do what in AWS. An ARN (Amazon Resource Name) identifies an IAM role or other resource.
- **IMDS**: Instance Metadata Service. The local endpoint (169.254.169.254) on each EC2 instance that gives the instance its data and credentials.
- **IOPS**: input/output operations per second. A measure of disk speed.
- **IPAM**: IP Address Management.
- **ipamd**: the IP address management daemon of the VPC CNI. It attaches ENIs and IPs.
- **IRSA**: IAM Roles for Service Accounts. Pods get IAM roles through an OIDC token.
- **JWT**: JSON Web Token. A signed token that proves an identity.
- **KMS**: AWS Key Management Service. It stores and uses encryption keys.
- **L4 / L7**: Layer 4 (TCP/UDP) and Layer 7 (HTTP, gRPC) of the network model.
- **mTLS**: mutual TLS. Both the client and the server prove their identity with certificates.
- **NAT**: Network Address Translation. It changes the IP addresses of packets.
- **NFS**: Network File System. A protocol to share files over the network. EFS uses it.
- **Nitro**: the modern EC2 hardware platform. Some CNI features need it.
- **OIDC**: OpenID Connect. An identity protocol. IAM trusts the OIDC issuer of the cluster for IRSA.
- **PDB**: PodDisruptionBudget. It limits how many pods of an app can be down at the same time during voluntary disruptions.
- **Pod Identity**: the newer EKS way to give IAM roles to pods through an agent and the EKS API.
- **Prefix Delegation**: the VPC CNI assigns `/28` IP prefixes to an ENI instead of single IPs.
- **PV / PVC**: PersistentVolume / PersistentVolumeClaim. A PVC is a request for storage; a PV is the volume that satisfies it.
- **RAM**: AWS Resource Access Manager. It shares AWS resources between accounts.
- **SGP**: Security Groups for Pods. It gives security groups to single pods.
- **SigV4**: AWS Signature Version 4. The AWS method to sign API requests.
- **Spot instance**: spare EC2 capacity at a lower price. AWS can take it back with a 2-minute warning.
- **STS**: AWS Security Token Service. It gives temporary credentials.
- **TGW**: Transit Gateway. A regional router that connects many VPCs and networks.
- **Trust policy**: the part of an IAM role that says who can assume the role.
- **VPC**: Virtual Private Cloud. Your private network in AWS.
- **Warm pool**: free IPs or ENIs that the VPC CNI keeps ready for new pods.
