# AWS Core Services Cheatsheet (Senior DevOps/SRE)

This sheet covers the core Amazon Web Services (AWS) services outside Kubernetes. Topics: networking, identity, compute, databases, queues, storage, search, monitoring and the Domain Name System (DNS). It is for interview preparation for a senior DevOps role. Each service has the same parts: what and why, key settings, then reliability, scaling, cost, security and common failures. Amazon Elastic Kubernetes Service (EKS) is not in this sheet. See `aws-eks-devops-cheatsheet.md` and `eks-aws-interview-cheatsheet.md`. Terms are explained in the glossary at the end.

## Table of Contents
1. [VPC and Networking](#1-vpc-and-networking)
2. [IAM](#2-iam)
3. [EC2](#3-ec2)
4. [RDS and Aurora](#4-rds-and-aurora)
5. [SQS](#5-sqs)
6. [S3](#6-s3)
7. [Amazon OpenSearch Service](#7-amazon-opensearch-service)
8. [CloudWatch (short)](#8-cloudwatch-short)
9. [Route 53 (short)](#9-route-53-short)
10. [Interview Questions](#10-interview-questions)
11. [Glossary](#11-glossary)

> Prices and limits change often. Check the AWS pricing or quotas page before you quote a number.

---

## 1. VPC and Networking

A Virtual Private Cloud (VPC) is your private network in one AWS Region. Every Amazon Elastic Compute Cloud (EC2) instance, database and load balancer lives in it. Network design controls security, availability and a large part of the bill.

### Building blocks
| Part | What it does | Key facts |
|---|---|---|
| **VPC** | Private IP space for one Region | Classless Inter-Domain Routing (CIDR) block from /16 to /28. Plan it so it does not overlap other VPCs or on-premises networks. |
| **Subnet** | Part of the VPC in **one** Availability Zone (AZ) | AWS reserves 5 IPs in each subnet. "Public" or "private" depends only on the route table. |
| **Route table** | Sends traffic by destination prefix | The most specific prefix wins. Each subnet has exactly one route table. |
| **Internet Gateway (IGW)** | Two-way internet access | A public subnet has `0.0.0.0/0 → igw-…`. Instances also need a public IP. |
| **NAT Gateway** | Outbound-only internet for private subnets | Network Address Translation (NAT). Zonal by default: deploy one per AZ. |
| **VPC endpoint** | Private path to AWS services, no internet | Gateway type or Interface type (see below). |
| **Security group (SG)** | Firewall on each Elastic Network Interface (ENI) | Stateful. Allow rules only. Can reference other SGs. |
| **Network access control list (NACL)** | Firewall on the subnet | Stateless. Allow **and** deny rules, checked in number order. |

Typical subnet tiers in 3 AZs: `public (ALB, NAT GW) → private (apps, EKS nodes) → isolated (databases, OpenSearch)`. ALB is the Application Load Balancer.

### NAT Gateway and its cost
- You pay per hour for each NAT Gateway, plus a fee for **every GB processed**. In us-east-1 both are about $0.045 (per hour and per GB).
- Internet egress and cross-AZ transfer are charged on top of the processing fee.
- A private subnet that sends traffic to a NAT Gateway in another AZ pays cross-AZ fees and loses AZ isolation.
- **Regional NAT Gateway** (November 2025) attaches to the VPC, not a subnet. It expands across AZs automatically (`--availability-mode regional`). It bills per hour for each active AZ.
- Common hidden costs: image pulls from public registries and Amazon S3 (Simple Storage Service) traffic.
- Also: logs and metrics sent to AWS APIs, and third-party APIs with many calls.

### Gateway vs Interface endpoints
| | Gateway endpoint | Interface endpoint (PrivateLink) |
|---|---|---|
| Services | **S3 and DynamoDB only** | Most AWS services, and your own services |
| How | A route in the route table (prefix list) | An ENI with a private IP in your subnet |
| Cost | **Free** | Per hour per AZ, plus per GB |
| Access from on-premises or peered VPC | No | Yes |
| Policy | Endpoint policy | Endpoint policy + security group |

### Security groups vs NACLs
| | Security group | NACL |
|---|---|---|
| Level | ENI (instance, pod, RDS) | Subnet |
| State | Stateful: return traffic is allowed | Stateless: allow return traffic yourself (ephemeral ports 1024–65535) |
| Rules | Allow only | Allow and deny, numbered, first match wins |
| Typical use | Main control. Reference SGs, not IPs. | Coarse blocks, for example deny a bad CIDR |

### Connecting VPCs
- **VPC peering**: one-to-one, not transitive, no overlapping CIDRs. No hourly fee. Use it for a few VPCs.
- **Transit Gateway (TGW)**: a regional hub for many VPCs and VPN or Direct Connect links. It supports transitive routing and route tables per attachment. It charges per attachment hour and per GB.
- **PrivateLink**: exposes one service, not a whole network. It works with overlapping CIDRs.
- Cross-VPC patterns for EKS are in `aws-eks-devops-cheatsheet.md`.

| Aspect | Notes |
|---|---|
| Reliability | Use 3 AZs. Use one zonal NAT Gateway per AZ, or a Regional NAT Gateway. Keep each AZ's route to its own NAT. |
| Scaling | Plan CIDRs for growth. EKS pods use VPC IPs. You can add secondary CIDRs later. |
| Cost | NAT processing, cross-AZ transfer, interface endpoints per AZ, TGW per GB. |
| Security | Private subnets by default. SG-to-SG references. VPC Flow Logs for audit. Endpoint policies. |
| Common failures | Missing route to NAT. NACL blocks ephemeral ports. Subnet runs out of IPs. Overlapping CIDRs block peering. |

---

## 2. IAM

AWS Identity and Access Management (IAM) decides who can call which API on which resource. Most security incidents and many "access denied" tickets come from IAM. A senior engineer must explain the evaluation logic clearly.

### Identities and policies
| Item | Meaning |
|---|---|
| **User** | Long-lived identity with access keys. Avoid for humans and continuous integration (CI) jobs. Use IAM Identity Center for humans. |
| **Role** | Identity with no long-term keys. You assume it and get temporary credentials from AWS Security Token Service (STS). |
| **Identity-based policy** | Attached to a user, group or role. Says what this identity can do. |
| **Resource-based policy** | Attached to a resource (S3 bucket, Amazon SQS (Simple Queue Service) queue, AWS Key Management Service (KMS) key). Has a `Principal`. |
| **Trust policy** | The resource policy of a role. Says **who can assume** the role. |
| **Permission boundary** | The maximum permissions a user or role can have. It grants nothing. |
| **Service Control Policy (SCP)** | AWS Organizations guardrail for accounts. It grants nothing. It does not apply to the management account. |
| **Resource Control Policy (RCP)** | Organizations guardrail on resources (for example S3, KMS) in member accounts. |
| **Session policy** | Passed when you assume a role. It limits that session. |

### Policy evaluation logic
1. By default, everything is **denied** (implicit deny).
2. An **explicit `Deny`** in any policy wins. Nothing can override it.
3. SCPs and RCPs must allow the action, if they apply.
4. Permission boundaries and session policies must allow it, if they exist.
5. An identity-based **or** resource-based policy must allow it.

- **Same account**: an allow in the identity policy **or** the resource policy is enough. Exceptions: KMS key policies and role trust policies must allow explicitly.
- **Cross-account**: **both** sides must allow. The caller's identity policy and the resource policy in the other account.
- Effective permissions = identity policy ∩ permission boundary ∩ SCP ∩ session policy.

### OIDC federation for CI (no static keys)
OpenID Connect (OIDC) lets a CI job swap its signed token for short-lived AWS credentials. You create an IAM OIDC identity provider and a role with a strict trust policy. Example trust policy statement for GitLab CI:

```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::111122223333:oidc-provider/gitlab.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "gitlab.com:aud": "https://gitlab.com",
      "gitlab.com:sub": "project_path:my-group/infra:ref_type:branch:ref:main"
    }
  }
}
```

- Always restrict `sub` to the project and branch. Without it, **any** GitLab project can assume the role.
- Use separate roles for plan (read-only) and apply (write), and for each environment.
- GitHub Actions works the same way with `token.actions.githubusercontent.com:sub`. Pods on EKS use IAM Roles for Service Accounts (IRSA) or EKS Pod Identity. See the EKS sheets.

| Aspect | Notes |
|---|---|
| Reliability | IAM is global and eventually consistent. A new role or policy can take some seconds to work. |
| Scaling | Use roles per workload, not shared users. Policy size has limits; use managed policies and tags (attribute-based access control, ABAC). |
| Cost | IAM is free. |
| Security | Least privilege. No access keys for humans or CI. Multi-factor authentication (MFA). IAM Access Analyzer for unused and external access. CloudTrail for audit. |
| Common failures | Explicit deny in an SCP. Missing KMS key policy grant. `sub` condition with a wildcard that is too wide. Boundary blocks a new action. |

---

## 3. EC2

Amazon EC2 gives virtual machines (instances). EKS nodes, databases on RDS and OpenSearch nodes all run on EC2 types. The choice of family and purchase option has the largest effect on compute cost.

### Instance families
| Family | Use | Example |
|---|---|---|
| **M** | General purpose | `m7g`, `m7i` |
| **C** | Compute-heavy (APIs, batch) | `c7g`, `c7i` |
| **R / X** | Memory-heavy (caches, databases) | `r7g`, `x2idn` |
| **T** | Burstable with CPU credits. Only for low, spiky load. | `t4g` |
| **I / D** | Fast local NVMe storage | `i4i` |
| **P / G / Trn / Inf** | GPU or ML accelerators | `g5`, `p5` |

- Suffixes: `g` = Graviton (ARM, cheaper per performance), `a` = AMD, `i` = Intel, `d` = local NVMe, `n` = more network.

### Purchase options
| Option | Discount vs On-Demand | Commitment | Use for |
|---|---|---|---|
| **On-Demand** | None | None | Spiky or unknown load |
| **Compute Savings Plans** | Up to 66% | $/hour for 1 or 3 years | Steady base. Covers EC2, Fargate, Lambda, any family or Region. |
| **EC2 Instance Savings Plans** | Up to 72% | $/hour, one family in one Region | Very stable fleet |
| **Reserved Instances (RIs)** | Up to 72% | 1 or 3 years, fixed attributes | Older model; still used for RDS, OpenSearch |
| **Spot** | Up to 90% | None. AWS can take it back with a 2-minute notice. | Stateless, fault-tolerant: CI runners, batch, EKS workers |

- Cover the steady base with Savings Plans. Run peaks on On-Demand. Run interruptible work on Spot.
- For Spot, use many instance types and AZs, and the `price-capacity-optimized` allocation strategy.

### Auto Scaling Group (ASG) and launch templates
- A **launch template** holds the Amazon Machine Image (AMI), instance type, user data, instance metadata settings and tags. It has versions. Launch configurations are legacy.
- An **ASG** keeps `min ≤ desired ≤ max` instances across AZs. It replaces unhealthy ones.
- Health checks: EC2 status, or Elastic Load Balancing (**ELB**) health checks (better for web apps).
- Scaling policies: target tracking (for example CPU 50%), step, scheduled, predictive.
- **Mixed instances policy**: On-Demand base + Spot, many types. **Capacity Rebalancing** replaces Spot instances at risk early.
- **Instance refresh** rolls out a new launch template version. **Lifecycle hooks** run drain or bootstrap steps. **Warm pools** cut start time.

### EBS volume types
Amazon Elastic Block Store (EBS) is network block storage for one AZ.

| Type | Performance | Use |
|---|---|---|
| **gp3** | 3,000 input/output operations per second (IOPS) and 125 MiB/s baseline at any size. Provision up to 80,000 IOPS, 2,000 MiB/s, 64 TiB (since September 2025). | Default for almost everything |
| **gp2** | IOPS grows with size (burst credits) | Legacy. Migrate to gp3: it is cheaper and faster. |
| **io2 Block Express** | Highest IOPS, sub-ms latency, higher durability, Multi-Attach | Critical databases on EC2 |
| **st1 / sc1** | HDD, throughput-optimized / cold | Big sequential reads, archives |

- Snapshots are incremental and stored in S3. A volume restored from a snapshot is slow on first read; use Fast Snapshot Restore when it matters.

### Nitro, IMDSv2, placement groups
- **Nitro System**: AWS moves network, storage and security to dedicated cards. Benefits: near bare-metal performance, NVMe EBS, Elastic Network Adapter (ENA) networking, Nitro Enclaves.
- **IMDSv2**: the Instance Metadata Service (IMDS) gives instance credentials. Version 2 needs a session token. It blocks most server-side request forgery (SSRF) attacks.
  - Set `HttpTokens=required`. Keep the hop limit at 1 so containers cannot reach IMDS (pods use IRSA or Pod Identity).

```bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

| Placement group | What | Use |
|---|---|---|
| **Cluster** | Instances close together in one AZ | Low latency, high-performance computing (HPC). One AZ is a single point of failure. |
| **Spread** | Each instance on separate hardware (max 7 per AZ) | Few critical instances |
| **Partition** | Groups of instances on separate racks | Kafka, Cassandra, HDFS |

| Aspect | Notes |
|---|---|
| Reliability | ASG across 3 AZs. ELB health checks. Spot diversification. Do not store state on the instance. |
| Scaling | Target tracking. Warm pools for slow boot. Check vCPU quotas per family before big events. |
| Cost | Graviton, gp3, Savings Plans, Spot, right-sizing (Compute Optimizer), delete unattached EBS and old snapshots. |
| Security | IMDSv2 required. No SSH keys; use AWS Systems Manager (SSM) Session Manager. EBS encryption by default. |
| Common failures | `InsufficientInstanceCapacity`. T-instance runs out of CPU credits. Spot reclaim without drain. EBS throughput limit, not IOPS, is the real bottleneck. |

---

## 4. RDS and Aurora

Amazon Relational Database Service (RDS) runs managed MySQL, PostgreSQL, MariaDB, Oracle and SQL Server. Aurora is the AWS-built engine with a shared, distributed storage layer. The database is often the hardest part to scale and the slowest to recover.

### Multi-AZ vs read replicas
| | Multi-AZ (instance) | Multi-AZ DB cluster | Read replica |
|---|---|---|---|
| Purpose | High availability | High availability + read scaling | Read scaling, disaster recovery (DR) |
| Replication | Synchronous | Semi-synchronous | Asynchronous (lag) |
| Standby readable? | No | Yes (2 readers) | Yes |
| Failover | Automatic, DNS points to standby | Automatic, faster | Manual promotion |
| Cross-Region | No | No | Yes |

- Multi-AZ is not a backup. A bad `DELETE` is replicated at once. Read replicas have lag. Do not send reads that must see the latest write to a replica.

### Aurora architecture
- Compute and storage are separate. Storage keeps **6 copies in 3 AZs**. A write needs 4 of 6. A read needs 3 of 6.
- One writer and up to 15 Aurora Replicas share the **same** storage. Replica lag is usually milliseconds.
- Endpoints: **cluster** (writer), **reader** (load-balanced across replicas), **custom**, **instance**.
- Storage grows automatically up to 128 TiB, or 256 TiB on newer engine versions (2025).
- Failover promotes a replica, usually in under 30 seconds. Set failover priority tiers.
- **Serverless v2** scales in Aurora Capacity Units (ACUs). **Global Database** replicates to other Regions and promotes fast. **I/O-Optimized** storage has no per-I/O fee. Use it when I/O is a large part of the bill.

### Operations
| Topic | Key facts |
|---|---|
| **Backups / PITR** | Automated backups, retention up to 35 days. Point-in-time recovery (PITR) restores to a **new** instance, to any second, usually up to the last 5 minutes. Manual snapshots stay until you delete them. Copy them to another Region or account with AWS Backup. |
| **Parameter groups** | Engine settings. Aurora has cluster and instance parameter groups. You cannot edit the default group. Static parameters need a reboot ("pending-reboot"). |
| **RDS Proxy** | Managed connection pool. It protects the DB from connection storms (Lambda, many pods). It keeps client connections open during failover, so failover is faster. Watch for session **pinning**. |
| **Failover behaviour** | The endpoint DNS name points to the new primary. Apps that cache DNS (Java Virtual Machine, JVM) keep using the old IP. Use a low DNS time to live (TTL), retries, RDS Proxy or the AWS Advanced JDBC Wrapper. |
| **Performance Insights** | Shows DB load as average active sessions, wait events and top SQL. Its console reached end of life in mid-2026. It moved to **CloudWatch Database Insights** (Standard and Advanced modes). The API stays. |
| **Storage autoscaling** | RDS (not Aurora) grows storage up to `MaxAllocatedStorage`. It runs when free space is under 10% for 5 minutes. It waits 6 hours between changes. |
| **Blue/green deployments** | AWS makes a synced copy (green) with replication. You change and test green. Switchover usually takes under a minute. Use for major upgrades and schema or parameter changes. |
| **Major version upgrade** | You plan and start it. Versions past standard support move to paid Extended Support. Test on a restored snapshot first. Upgrade extensions. Run `ANALYZE` after a PostgreSQL upgrade. Prefer blue/green for low downtime. |

| Aspect | Notes |
|---|---|
| Reliability | Multi-AZ or Aurora with a replica in another AZ. Backups + PITR. Cross-Region snapshot copies or Global Database for DR. Test restores. |
| Scaling | Vertical: bigger instance (short outage, or failover-based). Reads: replicas + reader endpoint. Connections: RDS Proxy. Writes: shard or move hot data elsewhere. |
| Cost | Right-size (memory first). Graviton classes. Reserved Instances or Database Savings Plans (December 2025, 1-year). Old engine versions cost extra under Extended Support. Aurora I/O-Optimized when I/O is high. |
| Security | Private subnets, SG from apps only. Encryption at rest with KMS (set at create time). TLS in transit. IAM DB auth or Secrets Manager rotation. |
| Common failures | Max connections reached. Storage full. Replica lag. Long transactions block vacuum (PostgreSQL). Failover looks long because the app caches DNS. |

---

## 5. SQS

Amazon Simple Queue Service (SQS) is a managed message queue. It separates producers from consumers, so a slow consumer does not break the producer. It is pull-based: consumers poll for messages.

### Standard vs FIFO
| | Standard | FIFO (first in, first out) |
|---|---|---|
| Delivery | **At least once**. Duplicates are possible. | Exactly-once processing inside a 5-minute deduplication window |
| Order | Best effort | Strict, per `MessageGroupId` |
| Throughput | Nearly unlimited | 300 transactions/s per API action (×10 with batches). High-throughput mode gives much more; the limit depends on the Region. |
| Use | Most workloads | Order matters: payments, state changes per entity |

### Key settings
| Setting | Default / range | Notes |
|---|---|---|
| Visibility timeout | 30 s, max 12 h | Message is hidden after a receive. Set it longer than the worst processing time. Extend it with `ChangeMessageVisibility`. |
| Message retention | 4 days, 1 min to 14 days | After this, SQS deletes the message. |
| Max message size | 1 MiB (since August 2025) | Larger payloads: put them in S3 and send a pointer. |
| Receive wait time (long polling) | 0 s, max 20 s | Set to 20 s. It cuts empty receives and cost. |
| Delivery delay | 0 s, max 15 min | Delay queue. |
| Batch size | Up to 10 messages per call | Use batches for send, receive and delete. |

### DLQ and redrive
- A dead-letter queue (DLQ) holds messages that failed too many times. The **redrive policy** sets `maxReceiveCount`. The DLQ must be the same type (FIFO to FIFO) in the same account and Region.
- For a standard queue, retention counts from the **original** enqueue time. Set DLQ retention longer than the source queue.
- Alarm on DLQ depth > 0. Fix the bug, then move the messages back (redrive).

```bash
aws sqs set-queue-attributes --queue-url "$Q" --attributes '{
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:eu-west-1:111122223333:orders-dlq\",\"maxReceiveCount\":\"5\"}",
  "ReceiveMessageWaitTimeSeconds": "20",
  "VisibilityTimeout": "120"
}'
aws sqs start-message-move-task --source-arn arn:aws:sqs:eu-west-1:111122223333:orders-dlq
```

### At-least-once and idempotency
Duplicates occur when a consumer is slower than the visibility timeout, crashes before delete, or the delete call fails. Design every consumer to be **idempotent**: processing the same message twice gives the same result.
- Use an idempotency key (message ID or business ID). Store processed keys in a table with a unique constraint or a conditional write.
- Use upserts, not inserts. Delete the message only after the work is committed.
- FIFO deduplication covers only 5 minutes and only the send side. It does not replace idempotent consumers.

### Scaling consumers with KEDA
Kubernetes Event-driven Autoscaling (KEDA) scales a Deployment on queue depth, not on CPU. It can scale to zero.

```yaml
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: aws-pod-identity
spec:
  podIdentity:
    provider: aws
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: orders-worker
spec:
  scaleTargetRef:
    name: orders-worker
  minReplicaCount: 0
  maxReplicaCount: 50
  triggers:
    - type: aws-sqs-queue
      authenticationRef:
        name: aws-pod-identity
      metadata:
        queueURL: https://sqs.eu-west-1.amazonaws.com/111122223333/orders
        queueLength: "20"      # target messages per pod
        awsRegion: eu-west-1
```

- `queueLength` is the target per pod: 200 messages and `queueLength: "20"` gives 10 pods.
- Set `maxReplicaCount` from what the downstream (database, API) can take. More consumers can overload it.
- By default KEDA uses the KEDA operator's own role. That role needs `sqs:GetQueueAttributes` on the queue.
- Set `identityOwner: workload` to use the app's role. Older KEDA versions use `provider: aws-eks`.

### SQS vs SNS vs Kinesis vs Kafka
Amazon Simple Notification Service (SNS) pushes messages to many subscribers. Amazon MSK is Managed Streaming for Apache Kafka.

| | SQS | SNS | Kinesis Data Streams | Kafka / Amazon MSK |
|---|---|---|---|---|
| Model | Queue, pull | Pub/sub, push (fan-out) | Ordered log with shards | Ordered log with partitions |
| Consumers | One group competes for messages | Many subscribers | Many apps, each with its own position | Many consumer groups |
| Replay | No (message deleted) | No | Yes, within retention | Yes, within retention |
| Ordering | FIFO only | FIFO topics only | Per shard | Per partition |
| Ops effort | None | None | Low (shards or on-demand) | High (brokers, partitions) |
| Use | Task queues, buffering | Fan-out, notifications | Streaming, analytics on AWS | High-volume event streaming, ecosystem |

- Common pattern: **SNS → many SQS queues** (fan-out with a buffer per consumer).

| Aspect | Notes |
|---|---|
| Reliability | Messages are stored in many AZs. DLQ for poison messages. Alarm on `ApproximateAgeOfOldestMessage`. |
| Scaling | Scale consumers on `ApproximateNumberOfMessagesVisible` (KEDA). Batches. More message groups for FIFO. |
| Cost | Per request; each 64 KB chunk counts as one request. Long polling and batches cut cost. |
| Security | Queue policy, server-side encryption (SSE-SQS or SSE-KMS), VPC interface endpoint. |
| Common failures | Duplicates (visibility timeout too short). Poison message loops without DLQ. Messages expire before processing. KMS key policy blocks the producer. |

---

## 6. S3

Amazon Simple Storage Service (S3) is object storage with very high durability. It holds backups, logs, artifacts, data lakes and static files. The main risks are public data leaks and a bill that grows without limits.

### Storage classes
| Class | Use | Min. storage time |
|---|---|---|
| **Standard** | Hot data | None |
| **Intelligent-Tiering** | Unknown or changing access | None. Small monitoring fee per object. |
| **Standard-IA** (Infrequent Access) | Rare access, fast retrieval | 30 days |
| **One Zone-IA** | Rare access, data you can rebuild | 30 days |
| **Glacier Instant Retrieval** | Archive, read in milliseconds | 90 days |
| **Glacier Flexible Retrieval** | Archive, minutes to hours | 90 days |
| **Glacier Deep Archive** | Compliance archive, up to 12 h | 180 days |
| **Express One Zone** | Very low latency, one AZ | — |

- IA and Glacier classes have retrieval fees. Small objects in IA classes are billed as 128 KB.

### Lifecycle, versioning, replication
- **Lifecycle rules**: move objects to cheaper classes, expire them, expire **noncurrent versions**, and abort incomplete multipart uploads.
- **Versioning**: keeps every version. A delete adds a delete marker. You can suspend versioning, but you cannot turn it off. Without a noncurrent-version rule, the cost grows forever.
- **Object Lock**: write once, read many (WORM). Use it for backups that ransomware must not delete.
- **Replication**: Cross-Region (CRR) or Same-Region (SRR). Both buckets need versioning. Only new objects replicate; use S3 Batch Replication for existing objects. Replication Time Control (RTC) gives a 15-minute target.

### Encryption and access
| Option | Notes |
|---|---|
| **SSE-S3** | AWS-managed keys. The default for all new objects since January 2023. |
| **SSE-KMS** | Your KMS key: audit in CloudTrail, key policy control. Each request calls KMS. Turn on **S3 Bucket Keys** to cut KMS cost and throttling. |
| **Block Public Access** | On by default for new buckets. Keep it on at the account level. |
| **Bucket policy** | Resource policy. Common rules: deny without TLS (`aws:SecureTransport`), allow only from a VPC endpoint (`aws:SourceVpce`). |
| **Object Ownership** | "Bucket owner enforced" turns off access control lists (ACLs). It is the default for new buckets. |

### Performance and consistency
- S3 has **strong read-after-write consistency** for all operations (since December 2020).
- Each prefix supports at least **3,500 PUT/COPY/POST/DELETE** and **5,500 GET/HEAD** requests per second. S3 scales by splitting prefixes over time.
- A sudden spike gives `503 Slow Down`. Spread keys over many prefixes and retry with backoff. Large files: multipart upload, byte-range GETs. Use CloudFront for many reads.

### Presigned URLs
- A presigned URL gives time-limited access to one object without AWS credentials. Anyone with the URL can use it.
- The URL is valid only while the signing credentials are valid. With IAM user keys the maximum is 7 days. With a role, the session expiry ends it earlier. Keep expiry short and log access.

| Aspect | Notes |
|---|---|
| Reliability | Data is stored in many AZs (except One Zone classes). Versioning + Object Lock + replication against deletes and Regional outages. |
| Scaling | Per-prefix request rates. Retries with backoff for 503. |
| Cost | Lifecycle rules, Intelligent-Tiering, delete noncurrent versions and incomplete uploads. Gateway endpoint instead of NAT. S3 Storage Lens to find waste. |
| Security | Block Public Access, no ACLs, least-privilege bucket policies, SSE-KMS for sensitive data, CloudTrail data events, Macie for personally identifiable information (PII). |
| Common failures | Public bucket. `AccessDenied` from KMS key policy or SCP. Versioned bucket cost grows. Too many requests on one prefix. Lifecycle to IA for tiny or short-lived objects costs more. |

---

## 7. Amazon OpenSearch Service

Amazon OpenSearch Service runs managed OpenSearch (a fork of Elasticsearch) clusters called **domains**. Teams use it for log search and full-text search. Most incidents come from bad shard sizing, memory pressure and disk space, not from AWS.

### Domain architecture
| Part | Role | Advice |
|---|---|---|
| **Data nodes** | Store shards, run index and search | Size by data volume, shard count and heap |
| **Dedicated master (cluster manager) nodes** | Keep the cluster state | Use **3**, in 3 AZs. Always in production. |
| **Multi-AZ** | Spread nodes and replicas over AZs | 3 AZs for production. "Multi-AZ with Standby" keeps one AZ as standby. |
| **Shards** | An index is split into primary shards; each primary has replica copies | Primary count is fixed at index creation (change it only with reindex, split or shrink). Replica count can change at any time. |

### Sizing rules
- **Shard size**: 10–30 GiB for search-heavy indices, 30–50 GiB for logs.
- **Shards per node**: at most 25 per GiB of JVM heap. The per-node limit is 1,000 up to OpenSearch 2.15. From 2.17, it is 1,000 per 16 GiB of heap, up to 4,000.
- **JVM heap**: the service gives about half of the node RAM to the heap, up to 32 GiB.
- **Replicas**: at least 1 in production. Replicas give availability and more search capacity, but double the storage.
- **Storage**: keep free space above 25%. Plan for replicas, indexing overhead and growth.

### Storage tiers and ISM
| Tier | Backing | Use |
|---|---|---|
| **Hot** | EBS or instance store on data nodes | Recent data, writes, fast search |
| **UltraWarm** | S3 with a local cache, read-only | Older data that you still query |
| **Cold** | S3, detached | Rare access. Move to UltraWarm to search it. Cheapest. |

Index State Management (ISM) moves indices between tiers and deletes them on a schedule. Rollover needs a write alias (`plugins.index_state_management.rollover_alias`) or a data stream.

```json
{
  "policy": {
    "description": "logs: hot 7d, warm until 90d, then delete",
    "default_state": "hot",
    "states": [
      { "name": "hot",
        "actions": [{ "rollover": { "min_size": "30gb", "min_index_age": "1d" } }],
        "transitions": [{ "state_name": "warm", "conditions": { "min_index_age": "7d" } }] },
      { "name": "warm",
        "actions": [{ "warm_migration": {} }],
        "transitions": [{ "state_name": "delete", "conditions": { "min_index_age": "90d" } }] },
      { "name": "delete", "actions": [{ "delete": {} }] }
    ],
    "ism_template": { "index_patterns": ["logs-*"], "priority": 100 }
  }
}
```

### Common performance problems and fixes
| Problem | Signs | Cause | Fix |
|---|---|---|---|
| **Too many shards** | High heap, slow cluster state updates, master CPU high | Daily index per service with 5 primaries; tiny shards | Rollover by size, fewer primaries, shrink, merge small indices, delete old ones |
| **Mapping explosion** | Cluster state grows, master slow, `Limit of total fields [1000]` errors | Dynamic mapping on free-form JSON keys | `dynamic: false` or `strict`, `flat_object` type, fix the log format. Do not just raise `index.mapping.total_fields.limit`. |
| **Heap pressure** | `JVMMemoryPressure` > 75% for long, long garbage collection (GC) pauses, circuit breaker errors | Too many shards, big aggregations, `fielddata` on text fields | Fewer shards, larger nodes, `keyword` fields for aggregations, limit aggregation size |
| **Slow queries** | High search latency, `ThreadpoolSearchRejected` | Leading wildcards, deep pagination, scripts, large time ranges | Search slow logs, Profile API, filter context, `search_after`, shorter ranges, more replicas |
| **Indexing rejected** | `ThreadpoolWriteRejected`, 429 errors | Bulk too large or too many clients, hot shard | Bulk 5–15 MiB, backoff, larger `refresh_interval`, more primaries spread over nodes |
| **Disk full** | Writes blocked, index read-only | Disk over the flood-stage watermark, or `FreeStorageSpace` at 0 | Delete or move old indices, add storage, then remove `index.blocks.read_only_allow_delete` |
| **Yellow cluster** | `ClusterStatus.yellow` = 1 | Replica shards not assigned. Too few nodes for replicas, disk watermark, a node just left. | `_cluster/allocation/explain`. Add a node or space. Set replicas to fit node count. |
| **Red cluster** | `ClusterStatus.red` = 1 | At least one **primary** shard not assigned. Data is missing. | Find the index. Fix the node or disk. If the shard is lost, restore from snapshot or delete the index. Automated snapshots stop while red. |

```text
GET _cluster/health
GET _cat/indices?v&health=yellow
GET _cat/shards?v&h=index,shard,prirep,state,unassigned.reason
GET _cluster/allocation/explain
GET _cat/nodes?v&h=name,heap.percent,disk.used_percent,cpu
```

| Aspect | Notes |
|---|---|
| Reliability | 3 dedicated masters, 3 AZs, at least 1 replica, automated + manual snapshots to S3. Config changes use blue/green: keep spare capacity. |
| Scaling | Scale out data nodes. Size shards. Use UltraWarm and cold for old data. Auto-Tune for JVM settings. |
| Cost | Retention with ISM, UltraWarm/cold, Reserved Instances, Graviton, the right instance family, fewer replicas on old data. |
| Security | VPC domain, fine-grained access control, encryption at rest and node-to-node, TLS only, SAML or IAM for users. |
| Common failures | All rows in the table above. Also: a single-AZ domain loses data with the AZ; writes are blocked when heap pressure stays very high. |

---

## 8. CloudWatch (short)

Amazon CloudWatch collects metrics, logs and alarms for AWS services. Most AWS alerting starts here. For depth (Prometheus, traces, application performance monitoring), see `observability-alerting-incident-response-cheatsheet.md`.

- **Metrics**: namespace + metric name + dimensions. Most AWS services send 1-minute data. EC2 basic monitoring is 5 minutes; detailed monitoring is 1 minute.
- **Alarms**: static threshold, anomaly detection, or **composite** (combine alarms to cut noise). Use "M of N datapoints" to ignore short spikes. Set missing-data handling on purpose.
- **Logs**: log groups and streams. **Default retention is "never expire"**: set retention on every group. Logs Insights for queries. Metric filters turn log patterns into metrics. Subscription filters send logs to other tools.
- **Cost traps**: custom metrics with high-cardinality dimensions (each combination is a new metric), log ingestion per GB, many `GetMetricData` calls from external tools. The Infrequent Access log class is cheaper for logs you seldom query.

| Service | Key alarm metrics |
|---|---|
| RDS | `CPUUtilization`, `FreeableMemory`, `FreeStorageSpace`, `DatabaseConnections`, `ReplicaLag` |
| SQS | `ApproximateAgeOfOldestMessage`, `ApproximateNumberOfMessagesVisible` (on the DLQ too) |
| OpenSearch | `ClusterStatus.red`, `ClusterStatus.yellow`, `JVMMemoryPressure`, `FreeStorageSpace`, `ClusterIndexWritesBlocked` |
| NAT Gateway | `BytesOutToDestination`, `ErrorPortAllocation` |

---

## 9. Route 53 (short)

Amazon Route 53 is the AWS DNS service. It hosts zones, routes traffic by policy and checks endpoint health. DNS is part of every failover plan.

- **Hosted zones**: public (internet) or private (attached to VPCs).
- **Alias record**: like a CNAME, but it works at the zone apex (`example.com`) and queries to AWS targets are free.
- **Routing policies**: simple, weighted (canary, blue/green), latency, failover (active-passive), geolocation, geoproximity, multivalue, IP-based.
- **Health checks**: HTTP, HTTPS or TCP checks from many locations, or based on a CloudWatch alarm. Failover records use them.
- **TTL**: lower it (for example to 60 s) some time **before** a migration. Clients cache the old answer until the TTL ends.
- **Resolver endpoints**: inbound and outbound endpoints for hybrid DNS between the VPC and on-premises.
- You can delegate a subdomain to Route 53 while the parent zone stays at another provider, for example Cloudflare.

---

## 10. Interview Questions

### "RDS CPU is at 100% at 3am. What do you do?"
1. Check the impact first: error rate, latency, connections. Page the owner if users are affected.
2. Open Database Insights (Performance Insights). Find the top SQL and wait events.
3. Check what runs at 3am: batch jobs, cron, backups, analytics queries, a recent deploy.
4. Mitigate: stop or throttle the job, kill the query that uses the most CPU, or move reads to a replica.
5. If the load is real growth, scale up (a Multi-AZ failover-based change is short).
6. Afterwards: add an index, fix the query, schedule the job on a replica, and alert on DB load, not only CPU.

### "SQS messages are processed twice. Why, and how do you fix it?"
Standard queues are at-least-once, so duplicates are expected. Common causes: processing takes longer than the visibility timeout, the consumer crashes before delete, or the delete fails. Fix: make the consumer idempotent with an idempotency key and a conditional write. Set the visibility timeout above the worst processing time, or extend it while working. Use FIFO only if you also need strict order.

### "The OpenSearch cluster is yellow. What do you check?"
Yellow means all primaries are assigned but some replicas are not. Run `_cluster/allocation/explain`. Common causes: a node left, disk over the high watermark, or more replicas than nodes allow. Fix the cause: add a node or storage, delete old indices, or lower replicas. Yellow is a warning, but one more node failure can make it red.

### "How do you cut NAT Gateway cost?"
1. Find the traffic: VPC Flow Logs and Cost Explorer by usage type.
2. Add **S3 and DynamoDB gateway endpoints**. They are free.
3. Add interface endpoints for heavy AWS APIs (Elastic Container Registry (ECR), CloudWatch Logs, STS) when their cost is below the NAT processing fee.
4. Use ECR or its pull-through cache for container images.
5. Keep traffic in the same AZ as its NAT Gateway to avoid cross-AZ fees.
6. Trade-off: fewer NAT Gateways save hourly fees but lose AZ isolation. More cost actions: `finops-cost-optimization-cheatsheet.md`.

### "RDS Multi-AZ or read replicas?"
Multi-AZ is for availability: a synchronous standby and automatic failover. Read replicas are for read scaling and cross-Region DR, with async lag. Production usually needs Multi-AZ. Add replicas only when reads are the bottleneck and the app accepts lag.

### "Aurora or RDS PostgreSQL?"
Aurora gives faster failover, up to 15 low-lag replicas, storage that grows itself, and Global Database. RDS can be cheaper for small or steady databases, and it follows community PostgreSQL more closely. Check I/O cost: high-I/O workloads can be cheaper on Aurora I/O-Optimized.

### "The app took 5 minutes to recover after a 60-second RDS failover. Why?"
The app or the JVM cached the old DNS answer, or the connection pool kept dead connections. Fix: low DNS cache TTL in the JVM, pool validation, retries, and RDS Proxy or the AWS Advanced JDBC Wrapper.

### "How do you do a PostgreSQL major version upgrade with little downtime?"
Use RDS blue/green deployments. Restore a snapshot and test the upgrade first. Check extensions and deprecated features. Upgrade green, run `ANALYZE`, test, then switch over. Have a rollback plan: the old blue environment stays until you delete it.

### "How does CI get AWS access without static keys?"
Use OIDC federation. The CI job gets a signed token and calls `sts:AssumeRoleWithWebIdentity`. The trust policy restricts `aud` and `sub` to one project and branch. Use separate roles for plan and apply, and for each environment.

### "A user has `s3:GetObject` but gets AccessDenied. How do you debug?"
Check in this order:
1. An explicit deny in the bucket policy or an SCP.
2. A permission boundary or session policy.
3. The KMS key policy (for SSE-KMS objects).
4. The VPC endpoint policy.
5. Cross-account rules: both sides must allow.
6. Confirm with CloudTrail and the IAM policy simulator.

### "Do you run production on Spot?"
Yes, for stateless, fault-tolerant work behind a load balancer: EKS workers, CI runners, batch. Use many instance types, `price-capacity-optimized`, Capacity Rebalancing and a graceful drain. Keep an On-Demand base for capacity you always need. Do not put databases or single-instance services on Spot.

### "The S3 bill doubled. What do you look at?"
Use Storage Lens and Cost Explorer by usage type. Common causes:
- Noncurrent versions without a lifecycle rule, and incomplete multipart uploads.
- Request costs from an app that makes too many calls, and KMS request costs (turn on Bucket Keys).
- Data transfer through NAT instead of a gateway endpoint.

### "The SQS backlog grows. Do you add consumers?"
Find the bottleneck first. If the consumers are the limit, scale them with KEDA on queue depth. If the database or a downstream API is the limit, more consumers make it worse. Then cap `maxReplicaCount`, add batching, or scale the downstream. Alarm on the age of the oldest message, not only on queue depth.

---

## 11. Glossary

- **Circuit breaker (OpenSearch)**: a guard that rejects a request that needs too much heap.
- **Cluster state (OpenSearch)**: metadata about all indices, mappings and shard locations. Master nodes keep it.
- **Dead-letter queue (DLQ)**: a queue for messages that failed processing too many times.
- **Idempotent**: running an operation twice gives the same result as running it once.
- **JVM heap**: memory that the Java Virtual Machine gives to OpenSearch objects.
- **Mapping explosion**: too many fields in an index mapping. It makes the cluster state big and slow.
- **Poison message**: a message that fails every time it is processed. Without a DLQ it loops forever.
- **PrivateLink**: AWS technology behind interface endpoints. It gives private access to a service through an ENI.
- **Rollover**: OpenSearch starts a new index behind an alias when the current one is big or old enough.
- **Session pinning (RDS Proxy)**: the proxy ties a client to one DB connection, for example after a `SET` statement. Pooling then stops working.
- **Shard**: a part of an OpenSearch index. Primary shards hold the data; replicas are copies.
- **SSRF**: Server-side request forgery. An attack that makes a server send requests for the attacker, for example to IMDS.
- **Stateful / stateless firewall**: stateful remembers connections and allows return traffic; stateless checks each packet alone.
- **Visibility timeout**: the time a received SQS message stays hidden from other consumers.
- **Watermark (disk)**: disk usage levels at which OpenSearch stops placing shards or blocks writes.
