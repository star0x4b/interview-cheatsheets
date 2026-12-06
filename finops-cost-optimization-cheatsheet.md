# FinOps and Cloud Cost Optimization Cheatsheet (Senior DevOps)

This sheet explains how to see, control and decrease cloud costs on Amazon Web Services (AWS), Google Cloud Platform (GCP), Kubernetes (K8s), Cloudflare and Hetzner. It is for interview preparation for a Senior DevOps role. Each section starts with a short explanation, then gives the details. Prices change often, so this sheet gives concepts and not price numbers. Terms are explained in the glossary at the end.

---

## Table of Contents

1. [The FinOps Framework](#1-the-finops-framework)
2. [Tagging and Labeling](#2-tagging-and-labeling)
3. [Visibility Tools](#3-visibility-tools)
4. [Commitment Discounts](#4-commitment-discounts)
5. [Compute: Rightsizing, Spot, ARM](#5-compute-rightsizing-spot-arm)
6. [Kubernetes Cost](#6-kubernetes-cost)
7. [Storage](#7-storage)
8. [Network and Data Transfer](#8-network-and-data-transfer)
9. [Databases and Search](#9-databases-and-search)
10. [BigQuery Cost](#10-bigquery-cost)
11. [Observability Cost](#11-observability-cost)
12. [When Hetzner Makes Sense](#12-when-hetzner-makes-sense)
13. [Presenting Savings to Management](#13-presenting-savings-to-management)
14. [Troubleshooting a Cost Spike](#14-troubleshooting-a-cost-spike)
15. [Interview Questions](#15-interview-questions)
16. [Glossary](#16-glossary)

---

## 1. The FinOps Framework

FinOps (Financial Operations) is a practice where engineering, finance and business share responsibility for cloud spend. The goal is not the lowest bill. The goal is the most business value for each unit of money.

### Phases (the FinOps Foundation lifecycle)
The three phases repeat in a loop. Teams can be in different phases for different services.

| Phase | Question | Typical work |
|---|---|---|
| **Inform** | Where does the money go? | Tagging, cost allocation, dashboards, budgets, unit cost, forecasts |
| **Optimize** | How do we spend less for the same value? | Rightsizing, commitments, Spot, storage tiers, delete waste |
| **Operate** | How do we keep it this way? | Policies, guardrails in Continuous Integration / Continuous Delivery (CI/CD), anomaly alerts, regular reviews, cost Key Performance Indicators (KPIs) |

### Roles
The FinOps team owns tools, reports and commitment purchases. Engineering teams own the cost of their services and make the changes. Finance owns budgets and forecasts. Leadership sets targets and decides trade-offs.

Maturity levels are **Crawl** (some tags, monthly report), **Walk** (most spend allocated, managed commitments) and **Run** (unit economics, automated policies).

### Unit Economics
A unit cost connects cloud spend to a business metric. It shows if growth is efficient.
- Examples: cost per 1,000 API requests, cost per active customer, cost per Artificial Intelligence (AI) inference, cost per GB processed.
- A total bill that grows is not always bad. If the unit cost goes down, the platform scales efficiently.
- Formula: `unit cost = allocated cloud cost / business units in the same period`.

### Showback vs Chargeback
| Model | What it does | When to use |
|---|---|---|
| **Showback** | Shows each team its cost. No money moves. | Start here. It builds awareness with low friction. |
| **Chargeback** | Bills the cost to the team's budget (internal invoice). | Mature organizations with accurate allocation. |

- Shared costs (support, networking, shared clusters, observability) need a split rule: even split, proportional to usage, or fixed percentages.
- Do not start chargeback before allocation is accurate. Wrong bills destroy trust in the data.

---

## 2. Tagging and Labeling

Tags (AWS) and labels (GCP, Kubernetes) are key-value pairs on resources. They are the base of cost allocation. Without them you cannot say which team or product spends the money.

### Minimum tag set
| Key | Example | Why |
|---|---|---|
| `team` | `payments` | Owner for showback and alerts |
| `service` | `checkout-api` | Cost per service |
| `env` | `prod`, `staging`, `dev` | Find non-production waste |
| `cost-center` | `cc-1234` | Finance mapping |
| `managed-by` | `terraform` | Find resources created by hand in the console |

### Rules
- Use one naming convention (lowercase, kebab-case) on all clouds. GCP labels accept only lowercase letters, numbers, `_` and `-`.
- Activate the tags as **cost allocation tags** in AWS Billing. Tags that are not activated do not appear in cost reports.
- Some costs cannot be tagged (some data transfer, support fees). Use account or project structure for them.
- Account or project structure is the strongest allocation method. Use one AWS account or GCP project per team and environment where practical.

### Enforcement with Terraform `default_tags`
The AWS provider adds these tags to every resource it creates.

```hcl
provider "aws" {
  region = "eu-central-1"

  default_tags {
    tags = {
      team        = var.team
      service     = var.service
      env         = var.env
      managed-by  = "terraform"
    }
  }
}
```

- The `google` provider has `default_labels` with the same purpose.
- Add a policy check in CI that fails a plan without required tags. Tools: Open Policy Agent (OPA)/Conftest, Checkov, tflint.

### Enforcement with policy
- **AWS Tag Policies** (AWS Organizations): standardize tag keys and allowed values.
- **Service Control Policy (SCP)**: deny resource creation without a tag.
- **GCP Organization Policy** and custom constraints: limit regions, machine types and other settings.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyRunInstancesWithoutTeamTag",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "Null": { "aws:RequestTag/team": "true" }
      }
    }
  ]
}
```

- An SCP is a hard block. Test it in a sandbox Organizational Unit (OU) first. A wrong SCP can stop deployments.

In Kubernetes, put `team` and `service` labels on namespaces and pods. Require them with a Kyverno or Gatekeeper policy.

---

## 3. Visibility Tools

You cannot optimize what you cannot see. These tools show where the money goes and alert on changes.

### AWS
| Tool | Use |
|---|---|
| **Cost Explorer** | Interactive charts. Group by service, account, tag, usage type. Includes a forecast. |
| **Data Exports (CUR 2.0)** | The Cost and Usage Report (CUR) gives line-item data to Amazon Simple Storage Service (S3). Query it with Athena or load it into a Business Intelligence (BI) tool. Data Exports also supports the FOCUS format. |
| **Cost Anomaly Detection** | Machine learning (ML) finds unusual spend per service, account or tag. It sends alerts through email or Simple Notification Service (SNS). |
| **Budgets** | Alert at a threshold (actual or forecast). Budget actions can apply an Identity and Access Management (IAM) policy or SCP, or stop instances. |
| **Compute Optimizer** | Rightsizing advice for Elastic Compute Cloud (EC2), Auto Scaling groups, Elastic Block Store (EBS), Lambda, Elastic Container Service (ECS) on Fargate, and Relational Database Service (RDS). |
| **Trusted Advisor / Cost Optimization Hub** | Idle resources, unused Elastic IPs, low-use instances, commitment advice in one place. |

- Use the `line_item_usage_type` column in CUR to find data transfer and Network Address Translation (NAT) costs. Cost Explorer groups them too broadly.

### GCP
| Tool | Use |
|---|---|
| **Cloud Billing reports** | Charts by project, service, stock keeping unit (SKU), label |
| **Billing export to BigQuery** | Standard or detailed (resource-level) usage cost. Use it for all serious analysis. |
| **Budgets and alerts** | Threshold alerts. They can publish to Pub/Sub for automation. |
| **Recommender** | Idle virtual machines (VMs), rightsizing, commitment advice |

Example: net cost by service and `team` label for one invoice month. Credits (for example free tier and promotions) are negative values, so add them to get the net cost.

```sql
SELECT
  service.description AS service,
  (SELECT value FROM UNNEST(labels) WHERE key = 'team') AS team,
  ROUND(SUM(cost)
    + SUM(IFNULL((SELECT SUM(c.amount) FROM UNNEST(credits) AS c), 0)), 2) AS net_cost
FROM `my-billing-project.billing.gcp_billing_export_v1_XXXXXX_XXXXXX_XXXXXX`
WHERE invoice.month = '202611'
GROUP BY service, team
ORDER BY net_cost DESC
LIMIT 50;
```

- Filter on `_PARTITIONTIME` or `usage_start_time` for daily queries. This decreases the bytes the query scans.

### Kubernetes: Kubecost and OpenCost
A cloud bill shows the cost of nodes, not the cost of each team in a shared cluster. These tools split node cost into namespaces, labels and workloads.

| Tool | Notes |
|---|---|
| **OpenCost** | Open source, Cloud Native Computing Foundation (CNCF) incubating project. Allocation by namespace, label, pod. Uses cloud price APIs. |
| **Kubecost** | Commercial product built on OpenCost (IBM acquired it in 2024). Adds savings advice, reconciliation with the cloud bill, multi-cluster views. |

- Allocation uses `max(request, usage)` for each pod. Idle node capacity shows as a separate "idle" cost. Decide who pays for idle capacity: the platform team or a proportional split.

Third-party platforms (Vantage, CloudZero, Finout, Apptio Cloudability) combine AWS, GCP, Kubernetes and Software as a Service (SaaS) spend in one view.

---

## 4. Commitment Discounts

A commitment is a promise to use (or spend) a fixed amount for 1 or 3 years. In return you get a large discount. Commitments are usually the biggest single saving, but a wrong commitment is a cost you cannot cancel.

### AWS
| Option | Covers | Flexibility |
|---|---|---|
| **Compute Savings Plans** | EC2, Fargate, Lambda | Any instance family, size, region, operating system (OS). Commit to $/hour. |
| **EC2 Instance Savings Plans** | EC2 in one family and one region | Larger discount, less flexible |
| **Database Savings Plans** (Dec 2025) | Aurora, RDS, DynamoDB, ElastiCache, DocumentDB, Neptune and others | Any engine, family, size, region. 1-year term. Cannot be combined with RDS RIs on the same usage. |
| **SageMaker Savings Plans** | SageMaker AI usage | Any instance in SageMaker |
| **Reserved Instances (RIs)** | RDS, ElastiCache, OpenSearch, Redshift, EC2 | Fixed to a type (and region). Standard RIs can be sold on the RI Marketplace (EC2 only). |

- Payment options: All Upfront, Partial Upfront, No Upfront. More upfront gives a larger discount.
- For EC2, Savings Plans replace most uses of RIs. Use RIs for OpenSearch and other services that have no Savings Plan.
- Capacity: RIs in one Availability Zone (AZ) reserve capacity. Savings Plans do not. Use On-Demand Capacity Reservations if you need guaranteed capacity.

### GCP
| Option | Covers | Notes |
|---|---|---|
| **Resource-based CUDs** | vCPU, memory, graphics processing unit (GPU), local solid-state drive (SSD) in one region | Committed use discount (CUD) on resources, not on spend. Shared across projects in a billing account if you turn on sharing. |
| **Spend-based CUDs (Compute Flexible CUDs)** | Compute Engine, Google Kubernetes Engine (GKE), Cloud Run across machine families and regions | Commit to a spend per hour. Since January 2026 a new model shows the discount as a lower price, not as a credit. |
| **Spend-based CUDs (other services)** | Cloud SQL, Memorystore, others | Service-specific |
| **Sustained use discounts (SUDs)** | Some machine families | Automatic. No commitment. |

### Coverage vs Utilization
| Metric | Meaning | Target |
|---|---|---|
| **Coverage** | % of eligible usage that a commitment covers | High enough to save, not 100% |
| **Utilization** | % of the purchased commitment that you actually use | Near 100%. Unused commitment is wasted money. |

### How much to commit
1. Look at the hourly usage for the last 30–90 days. Find the stable baseline (the minimum that is always on).
2. Remove workloads that you plan to delete, migrate or move to Spot.
3. Commit to 70–80% of the baseline first. Cover the rest with On-Demand and Spot.
4. Buy in small steps (for example monthly). This "laddering" spreads expiry dates and decreases risk.
5. Prefer flexible commitments (Compute Savings Plans, Flexible CUDs) when the architecture can change.
6. Use 3-year terms only for very stable workloads. The discount is larger, but the risk is larger too.

- Do rightsizing **before** you commit. Otherwise you commit to waste.

---

## 5. Compute: Rightsizing, Spot, ARM

Compute is usually the largest part of the bill. Three levers give most of the savings: correct size, cheaper capacity type, cheaper CPU architecture.

### Rightsizing
- Use the 95th percentile (p95) of CPU and memory over 2–4 weeks, not the average.
- EC2 does not report memory by default. Install the CloudWatch agent so Compute Optimizer can use memory data.
- Move to the newest instance generation. It usually gives better price-performance.
- Stop or schedule non-production instances outside working hours (for example with Instance Scheduler).
- Delete idle resources: unattached EBS volumes, unused Elastic IPs, idle load balancers, old Amazon Machine Images (AMIs).

### Spot and preemptible capacity
Spot capacity uses spare cloud capacity at a large discount. The cloud can take it back with short notice.

| Cloud | Name | Notice |
|---|---|---|
| AWS | Spot Instances | 2-minute interruption notice (plus a rebalance recommendation) |
| GCP | Spot VMs (preemptible VMs is the older name) | About 30 seconds |

Good for: stateless web/API pods with many replicas, CI runners, batch jobs, data processing, dev environments.
Bad for: single-instance databases, stateful workloads without replication, long jobs without checkpoints.

Rules for safe Spot use:
- Use many instance types and many AZs. This decreases the chance that all capacity goes at once.
- Use the `price-capacity-optimized` allocation strategy on AWS.
- Handle interruption: AWS Node Termination Handler or Karpenter interruption handling (with a Simple Queue Service (SQS) queue).
- Set PodDisruptionBudgets (PDBs) and keep a base of On-Demand capacity for critical services.

### Karpenter with Spot (EKS)
Karpenter creates nodes on Elastic Kubernetes Service (EKS) that fit the pending pods. It can mix Spot and On-Demand and consolidate nodes.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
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
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
  limits:
    cpu: "1000"
```

- When both capacity types are allowed, Karpenter prefers Spot. It uses On-Demand when Spot is not available.
- `limits` stops an uncontrolled scale-up from creating unlimited cost.
- Use disruption budgets to control how many nodes Karpenter replaces at one time.

### Graviton / ARM
- AWS Graviton (ARM64) instances usually give better price-performance than x86 instances of the same size. GCP has Axion and Ampere-based (Tau T2A) machines.
- Build multi-architecture container images (`docker buildx build --platform linux/amd64,linux/arm64`).
- Check native dependencies, base images and agents (security, Application Performance Monitoring (APM)) for ARM support.
- Move in steps: start with stateless services. Compare latency and error rate before and after.
- Managed services (RDS, ElastiCache, OpenSearch) also have Graviton instance types. This change is often easy.

---

## 6. Kubernetes Cost

In Kubernetes you pay for nodes, but teams ask for pod requests. The gap between requests, real usage and node capacity is the main waste.

### Requests vs usage
- The scheduler reserves capacity by **requests**, not by usage. A pod that requests 2 CPU and uses 0.2 CPU still blocks 2 CPU.
- Measure the gap: `sum(requests) / sum(usage)` per namespace. A ratio above 2 is a strong signal.
- Over-requested memory is the most common waste. Under-requested memory causes OOMKilled pods (killed for running out of memory) and evictions.

### Tools and actions
| Problem | Action |
|---|---|
| Requests too high | Use Vertical Pod Autoscaler (VPA) in `Off` (recommendation) mode. Apply the advice through Git. |
| Too many replicas at night | Horizontal Pod Autoscaler (HPA) or Kubernetes Event-driven Autoscaling (KEDA) with a correct minimum. Scale dev to zero at night. |
| Nodes half empty (bad bin packing) | Karpenter consolidation or Cluster Autoscaler scale-down. Use fewer, larger node types where practical. |
| Idle nodes | Check what blocks scale-down: PDBs with `maxUnavailable: 0`, pods with local storage, `safe-to-evict: "false"` annotations, DaemonSets. |
| Many small clusters | Consolidate clusters. Each cluster has fixed costs: control plane fee, add-ons, monitoring, NAT, load balancers. |
| Expensive add-ons | Check the resource use of DaemonSets (log agents, security agents). They run on every node. |

### VPA in recommendation mode
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: checkout-api
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout-api
  updatePolicy:
    updateMode: "Off"
```

- Read the advice with `kubectl describe vpa checkout-api`. Use the `target` value, plus a safety margin.
- Do not let VPA and HPA scale on the same metric (CPU or memory).

### Reliability guardrails
- Keep CPU limits off or high for latency-sensitive services. CPU throttling causes latency.
- Keep memory limit equal to (or close to) the memory request.
- Keep headroom for zone failure if your Service Level Objective (SLO) needs it. With 3 AZs, two zones must carry the full load.
- Spread replicas with `topologySpreadConstraints` before you move them to Spot.

---

## 7. Storage

Storage cost grows slowly and nobody deletes old data. Lifecycle rules and correct storage classes give savings without code changes.

### S3
| Feature | Use |
|---|---|
| **Lifecycle rules** | Move objects to cheaper classes after N days. Expire old objects, old versions and incomplete multipart uploads. |
| **Intelligent-Tiering** | Moves objects between access tiers automatically. Good when the access pattern is unknown. |
| **Storage Lens** | Organization-wide view of bucket size, growth, and lifecycle use |

- Intelligent-Tiering charges a small monitoring fee per object. Objects smaller than 128 KB are not tiered. It is a bad fit for many tiny objects.
- Glacier classes have minimum storage durations and retrieval fees. Do not use them for data that you read often.
- Versioned buckets keep all old versions. Add a `NoncurrentVersionExpiration` rule.
- Add `AbortIncompleteMultipartUpload` to every bucket. Incomplete uploads are invisible in normal listings but you pay for them.

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "logs" {
  bucket = aws_s3_bucket.logs.id

  rule {
    id     = "logs-tiering"
    status = "Enabled"
    filter {}

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    expiration {
      days = 365
    }
    noncurrent_version_expiration {
      noncurrent_days = 30
    }
    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }
}
```

### EBS
- Change **gp2 to gp3**. gp3 is cheaper per GB and gives a baseline of 3,000 input/output operations per second (IOPS) and 125 MB/s independent of size. You can change it online with no downtime.
- Find unattached volumes (`State = available`) and delete them after a snapshot if needed.
- Clean up old snapshots and AMIs. Use Amazon Data Lifecycle Manager or AWS Backup with retention rules.
- Snapshot archive tier is cheaper for snapshots that you keep for a long time and seldom restore.

### Logs
- CloudWatch Logs groups have "Never expire" retention by default. Set a retention on every log group.
- Use the Infrequent Access log class for logs that you seldom query.
- GCP Cloud Logging: use exclusion filters and set bucket retention. Route long-term logs to Cloud Storage.

---

## 8. Network and Data Transfer

Data transfer is the cost that surprises teams most often. It is hard to see in the bill and depends on architecture, not on instance size.

### Common AWS charges
| Charge | Notes | Fix |
|---|---|---|
| **NAT Gateway** | Hourly fee plus a per-GB processing fee on all traffic through it | Use Virtual Private Cloud (VPC) endpoints for AWS services. Do not send heavy traffic (image pulls, S3) through NAT. |
| **Cross-AZ traffic** | Charged in both directions inside one region | Topology-aware routing, keep services that talk a lot in one AZ where safe |
| **Internet egress** | Per GB, cheaper at high volume | CDN offload, compression, caching |
| **Inter-region** | Per GB | Replicate only what you need |
| **Public IPv4 addresses** | Hourly charge for each public IPv4 address | Remove unused Elastic IPs, use IPv6 or private subnets |

### VPC endpoints
- **Gateway endpoints** for S3 and DynamoDB are free. Add them to every VPC with private subnets.
- **Interface endpoints** (PrivateLink) for Elastic Container Registry (ECR), Security Token Service (STS), CloudWatch, SQS and others have an hourly and per-GB fee. They are cheaper than NAT when traffic is high.
- EKS nodes in private subnets pull images from ECR. Without endpoints this traffic goes through NAT.

### Cross-AZ traffic in Kubernetes
- Service traffic goes to any pod in any AZ by default.
- Use Topology Aware Routing (`service.kubernetes.io/topology-mode: Auto`) or the Service field `trafficDistribution` (`PreferClose`, renamed `PreferSameZone` in 1.34).
- Kafka, databases and replicated stores create cross-AZ traffic by design. Use rack-aware or follower-fetching settings where available.
- Use VPC Flow Logs with AZ fields to find the sources with the most traffic.

### CDN offload and egress
- Serve static assets and cacheable API responses through a Content Delivery Network (CDN) such as CloudFront or Cloudflare. Origin egress decreases when the cache hit ratio goes up.
- Data transfer from AWS origins to CloudFront is free. CloudFront egress is often cheaper than direct EC2 or S3 egress.
- **Cloudflare R2** has no egress (data transfer to the internet) fees. You pay for storage and operations (Class A writes, Class B reads). It is a good fit for public downloads, media and datasets that many clients read.
- Moving data out of S3 to R2 costs S3 egress once. Plan migrations with this one-time cost.

---

## 9. Databases and Search

Managed databases are expensive per CPU, and teams often size them for peak load. Check instance size, storage type, and commitments.

### RDS and Aurora
- Rightsize with Performance Insights / Database Insights and CloudWatch (CPU, freeable memory, connections).
- Move to Graviton instance classes (for example `r7g`, `r8g`) where the engine version supports them.
- Use **Database Savings Plans** or **RDS Reserved Instances** for the stable baseline.
- Stop dev databases at night or use Aurora Serverless v2. Remove old manual snapshots.

### Aurora I/O-Optimized vs Aurora Standard
| Configuration | You pay for | Best when |
|---|---|---|
| **Aurora Standard** | Instances + storage + each I/O request | I/O cost is less than 25% of total Aurora spend |
| **Aurora I/O-Optimized** | Higher instance and storage price, no I/O charge | I/O cost is 25% or more of total Aurora spend |

- You can switch to I/O-Optimized once every 30 days. You can switch back to Standard at any time.
- Check the I/O share in Cost Explorer (usage type contains `Aurora:StorageIOUsage`) before you change.

### OpenSearch
- OpenSearch has Reserved Instances. Database Savings Plans do not cover it.
- Size by data: shard size of about 10–50 GB, and a heap that fits the shard count.
- Use UltraWarm and cold storage for old indices. Use Index State Management (ISM) to move and delete indices.
- Drop unused fields and replicas in dev (keep at least 1 replica in production). Use Graviton and gp3.

---

## 10. BigQuery Cost

BigQuery charges for compute (bytes scanned or slots) and for storage. Bad queries can cost a lot very fast. Full details are in [`gcp-bigquery-cheatsheet.md`](gcp-bigquery-cheatsheet.md).

- **On-demand** pricing charges per TB scanned. **Capacity** pricing (Editions with slot reservations and autoscaling) charges per slot-hour.
- Partition and cluster large tables. Require a partition filter (`require_partition_filter`).
- Do not use `SELECT *`. BigQuery is columnar, so you pay for each column you read.
- Set custom quotas (bytes per day per user or project) and `maximum_bytes_billed` on jobs.
- Long-term storage (no change for 90 days) is cheaper automatically. Compare logical and physical storage billing per dataset.
- Find expensive queries in `INFORMATION_SCHEMA.JOBS` (`total_bytes_billed`, `total_slot_ms`).

---

## 11. Observability Cost

Observability vendors charge by volume: GB of logs, number of metric series, number of hosts, number of spans. Cost grows faster than traffic if nobody controls it.

### Logs
- Drop debug logs in production. Sample repetitive info logs.
- Drop or sample health-check and access logs at the agent (Fluent Bit, Vector, OpenTelemetry Collector).
- Use tiers: hot index for 7–15 days, cheap archive (S3, Google Cloud Storage (GCS)) for compliance.
- Set a log budget per team. Show the top log producers every week.

### Metrics and cardinality
Cardinality is the number of unique time series. Each new label value creates new series.
- Do not use high-cardinality labels: user ID, request ID, full URL, pod IP.
- Find the top series counts: `topk(10, count by (__name__)({__name__=~".+"}))`.
- Drop unused metrics with `metric_relabel_configs` or at the collector.
- Use recording rules and aggregation for dashboards over long periods.

For traces, use head sampling for high-volume services. Use tail sampling to keep errors and slow requests.

---

## 12. When Hetzner Makes Sense

Hetzner offers cloud servers and dedicated servers for a much lower price than the hyperscalers. The saving is real for some workloads, but you take over work that managed services do for you.

Good fits: CI runners, batch and data processing, steady GPU workloads, high-egress services, dev and test environments. Details are in [cloudflare-hetzner-cheatsheet.md](cloudflare-hetzner-cheatsheet.md).

### Hidden costs
- **Ops time**: you run databases, queues, Kubernetes control planes, backups and upgrades yourself.
- **No managed services**: no equivalent of RDS, SQS, OpenSearch Service, IAM, or managed Kubernetes from Hetzner (check current offers).
- **Network to AWS/GCP**: ingress to AWS is usually free, but each GB that Hetzner pulls from AWS pays AWS egress.
- **Fewer regions and AZs**: plan high availability across locations yourself.
- **Compliance and support**: different support model, fewer certifications for some industries.
- **Migration and tooling**: second Terraform provider, second monitoring setup, VPN between providers.

### Decision rule
Compare total cost of ownership (TCO), not instance price. TCO = infrastructure + engineer time + risk. Move a workload when it is steady, stateless or easy to rebuild. The saving must be larger than the extra ops cost.

---

## 13. Presenting Savings to Management

Management decides on money, risk and time. Show each proposal in their terms, not in instance types.

### One-page format for each initiative
| Field | Example |
|---|---|
| Problem | NAT Gateway cost grew to X/month because image pulls go through NAT |
| Proposal | Add ECR and S3 VPC endpoints |
| Annual saving | X per year (range: low / expected) |
| One-time cost | 3 engineer-days |
| Risk | Low. Rollback: remove the endpoint route. |
| Effect on reliability / speed | None |
| Payback period | Less than 1 month |

### Tips
- Rank initiatives by saving / effort. Do the easy, high-saving items first to build trust.
- Show a trend chart and a unit cost, not only a total.
- State trade-offs clearly: "Spot saves X, and adds interruption risk. We protect it with PDBs and an On-Demand base."
- Report realized savings after the change. Use the bill, not the estimate.
- Separate **cost avoidance** (spend that did not happen) from **cost reduction** (lower bill than before).

---

## 14. Troubleshooting a Cost Spike

Use this flow when the bill grows unexpectedly. Find the source first, then decide if the growth is expected.

Compare the period with the previous one by service, account, usage type and tag. Then check these common causes:

| Symptom in the bill | Likely cause |
|---|---|
| `NatGateway-Bytes` up | New service pulls data through NAT, missing VPC endpoint |
| `DataTransfer-Regional-Bytes` up | New cross-AZ traffic (new replica, misrouted service) |
| EC2 up, no traffic growth | Autoscaling minimum raised, Spot fallback to On-Demand, Karpenter limits missing |
| EBS snapshots up | Backup policy without retention |
| CloudWatch up | New debug logs, high-cardinality custom metrics, `GetMetricData` calls from a tool |
| S3 requests up | A code loop that lists or reads objects, missing cache |
| Savings Plans coverage down | Commitment expired, or usage moved to a family the plan does not cover |

---

## 15. Interview Questions

### "The AWS bill grew 30% last month. What do you do?"
- I do not cut anything first. I find the source.
- I compare month over month in Cost Explorer, grouped by service, account, usage type and tag.
- I check anomaly alerts, deployment history and expired commitments in the same window.
- I compare with business metrics. If traffic grew 30%, the unit cost is flat and the growth is expected.
- If not, I find the owner through tags and fix the cause (for example a missing VPC endpoint or a log loop).
- Then I add a guardrail: a budget alert, an anomaly monitor, or a policy so it does not happen again.

### "How do you cut EKS costs without hurting reliability?"
- Measure first: requests vs usage per namespace with Kubecost or OpenCost.
- Rightsize requests with VPA recommendations. Apply them through Git, not in auto mode.
- Use Karpenter with consolidation, many instance types, Graviton, and Spot for stateless workloads.
- Keep an On-Demand base for critical services. Protect them with PDBs and topology spread.
- Cover the stable baseline with Compute Savings Plans.
- Remove waste: idle dev clusters, NAT traffic for image pulls, cross-AZ traffic, oversized DaemonSets.
- Watch SLOs during each change. Roll back if error rate or latency goes up.

### "How do you build a cost culture?"
- Make cost visible to engineers: per-team dashboards, weekly reports, cost in pull requests (for example Infracost).
- Give ownership: tags and accounts per team, showback first.
- Set goals as unit cost, not only total cost.
- Celebrate savings publicly. Do not blame teams for past spend.
- Add guardrails, not gates: budgets, anomaly alerts, policies for tags and instance types.
- Hold a monthly review with engineering, finance and product.

### "Savings Plans or Reserved Instances?"
- Compute Savings Plans for EC2, Fargate and Lambda, because they follow the workload across families and regions. RIs for OpenSearch.
- For RDS and Aurora I compare Database Savings Plans (flexible, 1-year) with RDS RIs. I commit only to the baseline after rightsizing.

### "Utilization of your Savings Plan dropped to 80%. Why, and what do you do?"
- Usage dropped below the commitment: a migration to Graviton/Spot, a deleted workload, or a move to a service the plan does not cover.
- A Savings Plan cannot be cancelled. I move eligible usage under the plan (for example On-Demand workloads that I planned to put on Spot).
- I stop buying new commitments until utilization recovers. I review the forecast before the next purchase.

### "NAT Gateway is the third biggest item on the bill. How do you fix it?"
- I find the top sources with VPC Flow Logs and the `NatGateway-Bytes` usage type.
- I add the S3 and DynamoDB gateway endpoints (free) and interface endpoints for ECR, STS and CloudWatch.
- I use a pull-through cache or image cache for public registries.
- I check that each AZ uses its own NAT Gateway, so traffic does not cross AZs.

### "When do you move a workload to Hetzner?"
- When it is steady, stateless or easy to rebuild, and does not need managed AWS services. CI runners and batch jobs are the best examples.
- I calculate TCO: server cost, plus engineer time, plus VPN and monitoring, plus migration.
- I keep stateful core systems on managed services unless the saving is very large and the team has the skills.

### "How do you allocate the cost of a shared Kubernetes cluster?"
- I use OpenCost or Kubecost (`max(request, usage)` per pod). Idle capacity and add-ons get a written, agreed split rule. I start with showback.

### "How do you control observability cost?"
- I find the top producers (log GB by service, series by metric name). I drop debug and health-check logs at the agent.
- I remove high-cardinality labels and unused metrics, use trace sampling, and give each team a weekly budget report.

### "Leadership wants 20% cost reduction this quarter. How do you plan it?"
- I list all initiatives with saving, effort and risk. I rank by saving per effort.
- Easy items first: idle resources, gp2 to gp3, log retention, VPC endpoints, dev schedules.
- Medium: rightsizing, Graviton, Spot, commitments for the baseline.
- Long term: architecture changes (caching, data transfer, consolidation).
- I state the risk of each item. If 20% needs risky changes, I explain the trade-off and propose a safer target.

---

## 16. Glossary

- **Bin packing**: placing pods on nodes so that few resources stay empty.
- **Cardinality**: the number of unique time series of a metric (one series for each label combination).
- **Chargeback**: billing the cloud cost to the budget of the team that used it.
- **Commitment**: a 1- or 3-year promise to use or spend a fixed amount, in return for a discount.
- **Coverage**: the share of eligible usage that a commitment covers.
- **Egress**: data that leaves a cloud network (to the internet or another region). Usually charged per GB.
- **FOCUS (FinOps Open Cost and Usage Specification)**: a common format for billing data from different clouds.
- **Laddering**: buying commitments in small steps over time, so they do not all expire together.
- **NAT Gateway**: a managed service that lets private resources reach the internet. It charges per hour and per GB.
- **Rightsizing**: changing a resource to the smallest size that still meets the performance need.
- **Showback**: showing each team its cost without billing it.
- **Spot**: spare cloud capacity at a large discount that the cloud can take back with short notice.
- **TCO (Total Cost of Ownership)**: all costs of a solution, including people time and risk.
- **Utilization**: the share of a purchased commitment that you actually use.
- **VPC endpoint**: a private connection from a VPC to an AWS service, without NAT or the internet.
