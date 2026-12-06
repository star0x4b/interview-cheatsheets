# AWS / EKS Interview Cheatsheet (Staff DevOps/SRE)

This sheet covers Amazon Elastic Kubernetes Service (EKS) on Amazon Web Services (AWS). It is a companion to the core Kubernetes sheet and is for interview preparation. It explains EKS architecture, Karpenter, and common production problems. It also explains pod access to AWS: Identity and Access Management (IAM) Roles for Service Accounts (IRSA) and Pod Identity. It covers the VPC Container Network Interface (CNI) too. Hard terms are in the glossary at the end.

## Contents
1. EKS Control Plane — Architecture
2. Node Options
3. Authentication & Authorization
4. IRSA (IAM Roles for Service Accounts)
5. EKS Pod Identity
6. VPC CNI
7. Karpenter
8. Key EKS Add-ons
9. Storage on EKS
10. Networking Gotchas
11. Upgrades
12. EKS-Specific Troubleshooting
13. Staff-Level Probing Questions
14. Quick Reference — Annotations
15. Glossary

---

## 1. EKS Control Plane — Architecture

AWS runs the control plane for you. You cannot log in to it. You must know what you can configure: the endpoint access and the logs.

- **AWS fully manages it** in a Virtual Private Cloud (VPC) that you do not see.
- It has high availability (HA) across many Availability Zones (AZs). The API servers run in at least 2 AZs. etcd runs across 3 AZs.
- AWS manages etcd. etcd is encrypted at rest with AWS Key Management Service (KMS). Envelope encryption for Secrets is optional.
- You get an **API endpoint** and a **cluster OIDC issuer URL**. OIDC is OpenID Connect. You cannot SSH to the control plane nodes.
- Endpoint access modes:
  - **Public** (default): you can reach it from the internet. Restrict it with `publicAccessCidrs`.
  - **Private**: you can reach it only from inside the VPC. It needs VPC DNS resolution and a private hosted zone. EKS creates the zone.
  - **Public + Private**: both modes. Traffic from inside the cluster stays private.
- **Control plane logs** go to CloudWatch Logs. You must turn them on. There are 5 types: `api`, `audit`, `authenticator`, `controllerManager`, `scheduler`.
- All log types are off by default. **Enable `audit` as a minimum** for compliance and debugging.
- You pay about $0.10/hour per cluster. The size of the cluster does not change this price.

---

## 2. Node Options

Nodes are the machines that run your pods. EKS gives four ways to get nodes. Each way has a different balance of control and effort.

| Option | What | When to use |
|---|---|---|
| **Managed Node Groups (MNG)** | An Auto Scaling group (ASG) that AWS manages. Uses EKS-optimized Amazon Machine Images (AMIs), auto-updates, drains nodes on scale-down | Default choice for most workloads |
| **Self-managed nodes** | Your own ASG + launch template | Custom AMIs, bottlerocket before EKS supported it, special kernel or CNI needs |
| **Fargate** | Serverless at pod level; one microVM per pod | Short-lived jobs, bursts, strict isolation |
| **Karpenter-provisioned** | Calls the Elastic Compute Cloud (EC2) API directly, no ASG | Dynamic mixed fleets, spot, fast scale |

### Fargate Limitations (common gotchas)
Fargate removes node management, but it removes node features too. Know these limits before you select it.

- **No DaemonSets**, because there is no node to run them on. Use a sidecar for logs and metrics.
- No privileged containers, no hostPath, no hostNetwork, no `NodePort` Services.
- **One pod per Fargate task.** Each pod gets its own VM and Elastic Network Interface (ENI).
- EKS on Fargate does not support Elastic Block Store (EBS) volumes. **Elastic File System (EFS) is the practical RWX (ReadWriteMany) option.**
- Pods start more slowly (~30–60s) than on an EC2 node.
- Fargate profile selectors must match the pods. If they do not match, the pods go to EC2 nodes.

### EKS-Optimized AMIs
- Choices: **AL2023** (EKS stopped releasing Amazon Linux 2 AMIs in November 2025; the OS reached end of life in June 2026), **Bottlerocket**, **Windows**.
- Bottlerocket is minimal, immutable and made for containers. It ships `control` and `admin` containers.
- Bottlerocket is the recommended choice for security. It has a read-only root, SELinux, and a smaller attack surface.

---

## 3. Authentication & Authorization

EKS uses AWS IAM to identify users. Then Kubernetes Role-Based Access Control (RBAC) decides what they can do. There are two ways to connect IAM identities to Kubernetes users.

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
- The cluster setting is `authenticationMode` = `CONFIG_MAP` | `API` | `API_AND_CONFIG_MAP`.
- To migrate: set API_AND_CONFIG_MAP, create the entries, then change to API.
- Access Entries are the real fix for the classic problem "I lost access to my cluster".

### The authentication flow
1. `aws eks get-token` creates a pre-signed URL for STS `GetCallerIdentity`. The client sends it as a bearer token.
2. The apiserver calls **aws-iam-authenticator** (built into EKS). It validates the token with AWS Security Token Service (STS).
3. EKS maps the IAM identity to Kubernetes users and groups through aws-auth or an Access Entry.
4. Normal Kubernetes RBAC applies.

---

## 4. IRSA (IAM Roles for Service Accounts)

IRSA gives AWS permissions to one pod, not to the whole node. It is the original way to do this on EKS.

### What it does
IRSA gives a specific pod (through its ServiceAccount) an IAM role with a limited scope. It does **not** use the node instance profile. The instance profile gives every pod on the node the same credentials.

### How it works
1. The EKS cluster has an **OIDC issuer URL** (`oidc.eks.<region>.amazonaws.com/id/<hash>`).
2. You register it as an **IAM OIDC Identity Provider**. Do this once per cluster.
3. Annotate the ServiceAccount with `eks.amazonaws.com/role-arn: arn:aws:iam::...:role/MyRole`.
4. A pod admission webhook changes (mutates) the pod:
   - It mounts a **projected SA token** with audience `sts.amazonaws.com`. The token rotates about every hour.
   - It adds environment variables: `AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE`, `AWS_STS_REGIONAL_ENDPOINTS=regional`.
5. The AWS SDK reads these variables. It calls `sts:AssumeRoleWithWebIdentity` with the token.
6. STS returns short-lived credentials (1h default, up to 12h).
7. The IAM role's **trust policy** checks the `sub` claim of the OIDC token: `system:serviceaccount:<ns>:<sa>`.

### Trust policy template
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

### Common IRSA pitfalls
| Problem | Result or fix |
|---|---|
| **OIDC provider not created** | `InvalidIdentityToken`. Create it with `eksctl utils associate-iam-oidc-provider`. |
| **Wrong trust policy condition** | The sub claim must be exactly `system:serviceaccount:<ns>:<sa>`. |
| **SDK too old** | The SDK must support Web Identity. Go v1 before 1.23 and boto3 < 1.9.100 do not work. |
| **Pod not restarted** after you annotate the SA | The webhook adds env vars only at pod admission. Restart the pod. |
| **Wrong region endpoint** | Set `AWS_STS_REGIONAL_ENDPOINTS=regional`. Newer webhooks set it by default. |
| **`AWS_DEFAULT_REGION` missing** | The SDK falls back to IMDS. This defeats the purpose of IRSA. |
| Token file has 0600 permissions | Do not copy it to other containers. |

### Session tags & scoping
- A trust policy can use `StringLike` for wildcards, for example all SAs in a namespace. Prefer exact matches.
- Use a separate role for each service. Do not share one role with all permissions (a "god role").

---

## 5. EKS Pod Identity (GA Nov 2023)

Pod Identity is the newer way to give IAM roles to pods. It removes most of the setup work of IRSA.

### Why it exists
IRSA has problems. You need one OIDC provider per cluster. Cross-account setup is difficult. Trust policies become very large.

### How it works
- The **`eks-pod-identity-agent`** DaemonSet runs on each node. It gives a local credential endpoint (`169.254.170.23:80`).
- You manage the association through the EKS API. You do not use annotations or trust policies:
  ```
  aws eks create-pod-identity-association \
    --cluster-name prod --namespace app --service-account api \
    --role-arn arn:aws:iam::123:role/ApiRole
  ```
- The role trust policy uses the **`pods.eks.amazonaws.com`** service principal. You use the same template for all clusters.
- The SDK gets credentials from the `AWS_CONTAINER_CREDENTIALS_FULL_URI` env var. EKS adds this variable automatically.

### IRSA vs Pod Identity
| | IRSA | Pod Identity |
|---|---|---|
| Trust principal | OIDC federated | `pods.eks.amazonaws.com` |
| OIDC provider | Required, per cluster | Not needed |
| Cross-account | Complex (trust per cluster) | One role, reusable |
| Cross-cluster portability | Role tied to cluster OIDC | Same role works everywhere |
| Session tags | Limited | Richer (namespace, SA, cluster as tags) |
| SDK requirement | Web Identity support | Container credentials support |
| Fargate | Supported | **Not supported** |
| Windows nodes | Supported | **Not supported** (Linux EC2 nodes only) |

**Rule of thumb**: Use Pod Identity for new clusters. Do not migrate existing IRSA unless you want simpler cross-account access.

---

## 6. VPC CNI (amazon-vpc-cni-k8s)

The VPC CNI plugin is the default pod network on EKS. Each pod gets a real IP address from your VPC. This makes networking simple, but you can run out of IP addresses.

### The model
- Pods get **real VPC IPs** from the node's subnet. There is no overlay and no encapsulation.
- Each node has **multiple ENIs**. Each ENI has one primary IP and some secondary IPs.
- Pros: native routing, security groups (SGs) work, low latency, VPC flow logs see pod IPs.
- Cons: **IP exhaustion**, and ENI limits for each instance type.

### Max pods per node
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
- Why: to save VPC IPs in the node subnet, or to put pods in a larger or secondary CIDR range.
- How: set `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true`. Create one `ENIConfig` Custom Resource Definition (CRD) per AZ. It lists the subnet and SGs.
- The node's primary ENI stays in the original subnet for the node itself.
- **Secondary ENIs and pods go to the ENIConfig subnet.**
- In custom networking, pods do **not use the first ENI's IPs**. You lose some capacity.

### Security Groups for Pods (SGP)
- SGP gives specific SGs to pods, not only the node SG.
- It uses **branch ENIs** through VPC trunking. Only Nitro instances with trunking support it.
- Enable: `ENABLE_POD_ENI=true`.
- A pod annotation or a `SecurityGroupPolicy` CRD selects the pods.
- **It reduces pod density**, because branch ENIs are counted differently. Watch capacity.

### IPv6
- `IP_FAMILY=ipv6` gives dual-stack or IPv6-only.
- It solves IP exhaustion permanently. But the full VPC and subnets need IPv6 configuration. Workloads must support IPv6.

### Network Policy (new, ~1.25+)
- The VPC CNI has built-in NetworkPolicy support. It uses an eBPF-based agent.
- Enable: `ENABLE_NETWORK_POLICY=true`. You do not need Calico or Cilium only for policy.
- It has fewer features than Cilium. It has no L7 policies and no FQDN policies.

### Common VPC CNI failures
| Symptom | Likely cause |
|---|---|
| Pods stuck `ContainerCreating`, "failed to assign an IP" | The subnet has no free IPs, or the ENI limit is reached |
| Very slow pod startup during scale events | EC2 API throttling on ENI/IP attach |
| "InvalidParameterValue: Security group does not belong to VPC" | Wrong SG in ENIConfig |
| Pods cannot talk across AZs | Route tables or Network ACLs (NACLs); or bad custom networking configuration |
| `aws-node` CrashLoopBackOff | IAM permissions missing. Attach `AmazonEKS_CNI_Policy` through IRSA, not the node role |

**Best practice**: run `aws-node` itself with **IRSA**, not with the node role. Then the node does not need CNI permissions.

---

## 7. Karpenter

Karpenter adds and removes nodes based on the pods that wait to run. It is faster and more flexible than Cluster Autoscaler on EKS.

### What it is
Karpenter is an open-source node provisioner. On EKS it replaces Cluster Autoscaler (CA). Providers also exist for other clouds, for example Azure.

### Why not Cluster Autoscaler
- CA scales **ASGs that you define first**. You select the instance types in advance. Each ASG has one size.
- Karpenter reads the pending pods. It selects **any instance type that fits** and calls EC2 `RunInstances` directly.
- Karpenter is faster because it does not go through an ASG. It packs pods more densely, supports spot natively, and uses mixed fleets.

### v1 API (GA 2024)
- **NodePool**: which nodes are allowed (requirements, disruption, limits, weight).
- **EC2NodeClass**: the AWS-specific template (AMI family, subnets, SGs, user data, IAM role, block device).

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

### Disruption / Consolidation
Disruption is how Karpenter removes or replaces nodes. It saves cost and keeps nodes up to date.

- `WhenEmpty`: remove nodes that run only DaemonSet pods.
- `WhenEmptyOrUnderutilized` (it was `WhenUnderutilized` in v1beta1): also repack pods if a smaller or cheaper node can hold the workload.
- **Drift**: when the NodePool or NodeClass changes, Karpenter marks existing nodes as drifted. Then it replaces them gradually.
- **Expiration**: `spec.template.spec.expireAfter` forces node rotation, for AMI updates or compliance.
- **Budgets**: limit the rate of disruption (`nodes: "10%"` or cron windows).
- To opt out a pod, set `karpenter.sh/do-not-disrupt: "true"`.

### Spot integration
- Karpenter uses the **price-capacity-optimized** allocation strategy. It gives fewer interruptions and a good price.
- **Interruption queue** (Amazon SQS): it receives EC2 Spot Interruption Notices and Scheduled Events. Karpenter drains nodes before the interruption (~2 min warning).
- Setup: create the SQS queue and EventBridge rules. Pass the queue to the `--interruption-queue` flag of the Karpenter controller.

### Karpenter gotchas
| Mistake | Result or fix |
|---|---|
| **Requirements too specific** | Fewer instance options, so capacity problems. Let Karpenter choose from a wide set. |
| **No `topology.kubernetes.io/zone` constraint** with EBS PVCs | Pods go to the wrong AZ and the volume mount fails. Use `topologySpreadConstraints` and a `WaitForFirstConsumer` StorageClass. |
| **No taints on special node pools** | General workloads go to GPU nodes and use them all. |
| **IAM** | The controller needs many EC2 permissions (RunInstances, TerminateInstances, DescribeSubnets/SGs, CreateTags, PassRole). Use IRSA or Pod Identity. |
| **Version mismatch** with EKS | Check the compatibility matrix. |
| Subnet/SG **discovery by tags** (`karpenter.sh/discovery: <cluster>`) | If you forget the tag, Karpenter creates no nodes. |
| DaemonSets ignored | DaemonSets use node capacity. If you ignore them, pods stay pending after scale-up. |

### Karpenter vs Cluster Autoscaler (quick)
| | CA | Karpenter |
|---|---|---|
| Provisioning path | ASG (indirect) | Direct EC2 API |
| Instance diversity | Per ASG | Per pod, dynamic |
| Spot | Yes, but tied to the ASG | Native, diversified |
| Scale-up latency | ~2–5 min | ~30–60s |
| Consolidation | No (scale-down only) | Yes, active repacking |
| Config surface | ASG + CA flags | CRDs (NodePool, EC2NodeClass) |

---

## 8. Key EKS Add-ons

Add-ons are cluster components that AWS can install and update for you. Each add-on has its own version, so you must upgrade it with the cluster.

- Manage them through the EKS API (`aws eks create-addon`) or Terraform.
- Each add-on version is pinned to the cluster version. You upgrade add-ons independently.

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

### AWS Load Balancer Controller (not a first-party add-on — install it with Helm)
This controller creates AWS load balancers from Kubernetes objects.

- **Ingress** creates an Application Load Balancer (ALB). It uses `alb.ingress.kubernetes.io/*` annotations and `IngressClass: alb`.
- A **Service of type LoadBalancer** with `service.beta.kubernetes.io/aws-load-balancer-type: external` creates a Network Load Balancer (NLB).
- Two target modes:
  - **instance**: sends traffic to the NodePort through kube-proxy. This adds a hop. You lose the client IP unless you set `externalTrafficPolicy: Local`.
  - **ip**: sends traffic directly to the pod IP. It needs the VPC CNI. This mode is preferred.
- **TargetGroupBinding** CRD: refers to target groups (TGs) that already exist, for example LBs that CDK or Terraform manage.
- Annotations set WAF, certificate (`aws-load-balancer-ssl-cert`), scheme, subnets and SGs.

---

## 9. Storage on EKS

EKS uses Container Storage Interface (CSI) drivers for AWS storage. Each storage type has different rules for AZs and sharing.

### EBS CSI
- EBS volumes are **locked to one AZ**.
- Use `volumeBindingMode: WaitForFirstConsumer` in the StorageClass. Then EKS creates the PV in the AZ where the pod is scheduled.
- StatefulSets + EBS + a zonal ASG mismatch cause the classic stuck-pending pod.
- Prefer **gp3**. It sets IOPS and throughput separately and is cheaper than gp2.
- Snapshots work through VolumeSnapshot CRDs.

### EFS CSI
- EFS is **RWX and multi-AZ**. Use it for shared config and assets, not for databases.
- Create **Access Points** for each workload (UID/GID isolation). Do not give access to the whole file system root.
- There is no dynamic provisioning at the file system level. Dynamic provisioning works only at the Access Point level.

### FSx for Lustre
- For high-performance computing (HPC) and machine learning (ML). Scratch or persistent; can link to S3.

### Instance store
- Ephemeral NVMe disks on some instance types (`i3`, `i4i`, `m5d`, `r5d`, etc.).
- Use them through `local-path-provisioner`, or with manual `hostPath` and a DaemonSet that formats the disks.
- High IOPS and no extra cost. They are good for cache and scratch data.

---

## 10. Networking Gotchas (EKS-specific)

These problems are specific to EKS networking. Interviewers often ask about them.

- **IMDSv2 hop limit**: the default is 1.
  - A pod on the host network can reach the Instance Metadata Service (IMDS).
  - A pod on the pod network needs a hop limit ≥ 2. This is a **security risk**.
  - Prefer IRSA or Pod Identity. **Block IMDS access from pods** completely with an `iptables` rule. Also set `AWS_EC2_METADATA_DISABLED=true` so the SDK does not call IMDS.
- **kube-proxy + security groups**: in the default VPC CNI mode, pods share the node SG. Use SGP for tighter control.
- **An NLB keeps the client IP only with `externalTrafficPolicy: Local`** and the `ip` target mode. Otherwise the client IP is the node IP.
- **Cross-AZ traffic costs money**, also for pod-to-pod traffic. To keep traffic in one AZ, use:
  - `topology.kubernetes.io/zone` and `topologySpreadConstraints`;
  - **Topology Aware Routing** (`service.kubernetes.io/topology-mode: Auto`).
- **VPC endpoints**: create them for ECR (api + dkr), S3 gateway, STS, EC2, Logs, etc. They cut NAT costs a lot in private subnets.
- **conntrack table exhaustion** on nodes with high queries per second (QPS): raise `net.netfilter.nf_conntrack_max`. Watch `nf_conntrack_count`.
- **DNS**: the CoreDNS default of 2 replicas is often too small. Scale it by node count. Use **NodeLocal DNSCache** for high-QPS clusters.

---

## 11. Upgrades

An EKS upgrade has a fixed order. If you skip a step or a version, workloads can break.

### Order of operations
1. **Read the release notes and find deprecated APIs** (`kubent`, audit logs).
2. **Upgrade the control plane**: `aws eks update-cluster-version`. Upgrade one minor version at a time. Do not skip.
3. **Upgrade the add-ons**: VPC CNI, CoreDNS, kube-proxy, EBS CSI. Use versions that support the new Kubernetes version.
4. **Upgrade the data plane**:
   - Managed Node Groups: `aws eks update-nodegroup-version` (rolling, respects PodDisruptionBudgets (PDBs)).
   - Self-managed: change the AMI in the launch template, then roll the nodes.
   - Karpenter: change the AMI in EC2NodeClass. Drift replaces the nodes.
5. **Verify**: workloads are Ready. There are no deprecated API errors in the audit logs.

### Skew policy (AWS)
- The kubelet can be up to 3 minor versions behind the control plane (since 1.28).
- Always upgrade one minor version at a time. **Do not skip.**

### Things that break during upgrades
- Removed APIs. For example, `policy/v1beta1 PodDisruptionBudget` is gone in 1.25.
- Pod Security Policy (PSP) was removed in 1.25. Migrate to Pod Security Admission.
- Dockershim is gone in 1.24. EKS AMIs use containerd, so this does not affect them. Custom AMIs can still have problems.
- VPC CNI versions: new features need a recent CNI version before the upgrade.

---

## 12. EKS-Specific Troubleshooting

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

---

## 13. Staff-Level Probing Questions

These are deep questions that interviewers use for senior roles. Each answer is short and gives the main points.

### "Walk me through what happens when a pod with IRSA calls S3."
1. The pod starts. The webhook has added a projected SA token (audience `sts.amazonaws.com`) and env vars.
2. The SDK reads `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE`.
3. The SDK calls `sts:AssumeRoleWithWebIdentity` with the token. STS validates the token against the OIDC provider. STS returns temporary credentials (1h).
4. The SDK caches the credentials and uses them to sign the S3 request.
5. S3 evaluates the role's permission policy and allows or denies.
6. Near expiry, the SDK assumes the role again. The kubelet rotates the token file every hour (projected volume).

### "Why did my Karpenter nodes not scale up?"
Check in this order:
- `kubectl describe pod`: what is the unschedulable reason? (Insufficient resources, no matching tolerations, or affinity.)
- Are the NodePool `requirements` too strict? (For example only `c5.large`, with no capacity.)
- Did the NodePool reach its `limits`? (`cpu: 1000` used.)
- Are the `EC2NodeClass` subnet/SG discovery tags missing?
- Are Karpenter IAM permissions missing? Check the controller logs.
- Is there EC2 capacity in the AZ? Look for `InsufficientInstanceCapacity` for spot.
- Do the subnets have free IPs?

### "Your EKS cluster runs out of pod IPs. What now?"
Immediate options:
- **Prefix delegation mode** on the VPC CNI. It gives the biggest gain with little disruption.
- **Custom networking** to take pod IPs from a separate, larger CIDR.
- An **IPv6** cluster. This needs a rebuild or a design from day one.
- **Secondary VPC CIDRs** (for example 100.64.0.0/16, the CG-NAT range). Associate them with the VPC and add subnets.

Long term:
- Size the subnets correctly in the cluster design (a `/19` minimum per AZ).
- Use fewer, larger nodes (prefix delegation with bigger instance types, 110 pod cap).
- Plan IP address management (IPAM) and CIDR growth before launch.

### "Compare IRSA and Pod Identity. When do you pick which?"
- **New cluster, simple case**: Pod Identity. No OIDC, a simpler trust policy, and associations managed by API.
- **Fargate workloads**: IRSA, because Pod Identity does not support Fargate.
- **Existing IRSA setup**: keep it, unless you have cross-account or cross-cluster problems.
- **Reuse of a role across accounts**: Pod Identity is better (one role trust).

### "How do you do blue/green for an EKS cluster?"
This is blue/green for the whole cluster, not only for one deployment.
- Create a new cluster next to the old one, at the new version.
- Copy workloads to both clusters with GitOps (ArgoCD/Flux).
- Shift traffic with **Route53 weighted records** or **Global Accelerator** in front of the ALB/NLB of both clusters.
- Data layer: keep it outside the cluster (RDS, DynamoDB), or use cross-cluster replication for stateful data.
- Rollback: change the DNS weights back.
- Cost: about 2x during the switchover. For risky version jumps, this is better than an in-place upgrade.

### "Spot nodes: how do you keep workloads stable?"
- Use **NTH (AWS Node Termination Handler)** or the Karpenter interruption queue.
- Mixed NodePools: critical workloads on on-demand (PriorityClass), batch jobs on spot.
- Set **PDBs** for every deployment.
- Use **many instance types and AZs** to diversify Spot pools. Karpenter does this natively.
- Use the `price-capacity-optimized` allocation strategy. (`priority-capacity-optimized` is not a real EC2 strategy name.)
- **Checkpoint** long-running work, or design the work so it can be interrupted.

### "How does the AWS Load Balancer Controller work internally?"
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

### "Audit & compliance — what is your baseline on EKS?"
- Control plane audit logs → CloudWatch → security information and event management (SIEM).
- **GuardDuty for EKS** (audit log monitoring) and **GuardDuty Runtime Monitoring** (eBPF agent).
- **IAM Access Analyzer** for all IRSA and Pod Identity roles.
- Secrets: **KMS envelope encryption** for etcd. External Secrets Operator → Secrets Manager.
- **Pod Security Admission** that enforces the `restricted` baseline.
- **Image scanning**: ECR enhanced scanning (Inspector) or Trivy in CI.
- **Network policy** for least-privilege pod-to-pod traffic.
- **Inspector** on nodes and container images.
- CIS EKS Benchmark checks (kube-bench).

### "What is your EKS multi-account strategy?"
- Use one cluster per account. This limits the blast radius (prod / staging / dev / sandbox).
- Use **AWS Organizations + Control Tower** for guardrails.
- Use **IAM Identity Center** (formerly SSO) for human access, mapped through Access Entries.
- Use cross-account Pod Identity associations for central workloads (observability, CI).
- Use Terraform or Crossplane for accounts, and GitOps for clusters.

---

## 14. Quick Reference — Annotations You Will Be Asked About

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

---

## 15. Glossary

- **ASG (Auto Scaling group)** — an EC2 feature that keeps a group of identical instances at a set size.
- **AZ (Availability Zone)** — an isolated data center group inside an AWS region.
- **Branch ENI** — a network interface for one pod, attached through a trunk ENI. SGP uses it.
- **CIDR** — a block of IP addresses, for example `/19`.
- **Consolidation** — Karpenter replaces or removes nodes to pack pods more densely and save cost.
- **CRD (Custom Resource Definition)** — a way to add new object types to the Kubernetes API.
- **Drift** — a node no longer matches its NodePool or EC2NodeClass. Karpenter replaces it.
- **ENI (Elastic Network Interface)** — a virtual network card on an EC2 instance.
- **Envelope encryption** — data is encrypted with a data key, and KMS encrypts that data key.
- **IMDS (Instance Metadata Service)** — a local endpoint on each EC2 instance. It gives instance data and credentials.
- **ipamd** — the IP address management daemon of the VPC CNI. It attaches ENIs and IPs.
- **IRSA** — IAM Roles for Service Accounts. Pods get IAM roles through an OIDC token.
- **Nitro** — the modern EC2 hardware platform. Some CNI features need it.
- **OIDC (OpenID Connect)** — an identity protocol. IAM trusts the cluster's OIDC issuer for IRSA.
- **PDB (PodDisruptionBudget)** — limits how many pods of an app can be down at the same time.
- **Pod Identity** — the newer EKS way to give IAM roles to pods through an agent and the EKS API.
- **Prefix delegation** — the VPC CNI gives `/28` IP blocks to ENIs instead of single IPs.
- **SGP (Security Groups for Pods)** — gives security groups to single pods.
- **Spot** — spare EC2 capacity at a lower price. AWS can take it back with a 2-minute warning.
- **STS (Security Token Service)** — the AWS service that issues temporary credentials.
- **Trust policy** — the part of an IAM role that says who can assume the role.
- **VPC (Virtual Private Cloud)** — your private network in AWS.
- **Warm pool** — free IPs or ENIs that the VPC CNI keeps ready for new pods.
