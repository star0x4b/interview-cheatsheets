# GCP and BigQuery Cheatsheet (Senior DevOps, AWS Background)

This sheet explains Google Cloud Platform (GCP) for an engineer who knows Amazon Web Services (AWS) well. It covers the GCP basics, then BigQuery in depth: architecture, cost, security and Terraform. It ends with scenario interview questions and a glossary.

---

## Table of Contents

1. [AWS to GCP Mapping](#1-aws-to-gcp-mapping)
2. [Resource Hierarchy and Billing](#2-resource-hierarchy-and-billing)
3. [IAM, Service Accounts and Org Policies](#3-iam-service-accounts-and-org-policies)
4. [VPC Networking](#4-vpc-networking)
5. [Compute Engine](#5-compute-engine)
6. [GKE](#6-gke)
7. [Cloud Storage (GCS)](#7-cloud-storage-gcs)
8. [Pub/Sub](#8-pubsub)
9. [Data Pipelines: Dataflow, Composer, Dataproc](#9-data-pipelines-dataflow-composer-dataproc)
10. [BigQuery Architecture and Data Layout](#10-bigquery-architecture-and-data-layout)
11. [BigQuery Pricing and Cost Control](#11-bigquery-pricing-and-cost-control)
12. [BigQuery Cost and Slot Analysis (SQL)](#12-bigquery-cost-and-slot-analysis-sql)
13. [BigQuery Loading, Access Control and Terraform](#13-bigquery-loading-access-control-and-terraform)
14. [AI Workloads: Agent Platform (Vertex AI) and GPUs](#14-ai-workloads-agent-platform-vertex-ai-and-gpus)
15. [Cloud Monitoring and Logging](#15-cloud-monitoring-and-logging)
16. [Troubleshooting Quick Reference](#16-troubleshooting-quick-reference)
17. [Interview Questions](#17-interview-questions)
18. [Glossary](#18-glossary)

---

## 1. AWS to GCP Mapping

Most AWS services have a GCP equivalent. The names are similar, but some basic models are different. Learn the "key difference" column first, because interviewers ask about it.

| AWS | GCP | Key difference |
|---|---|---|
| Organizations, Organizational Unit (OU), Account | Organization, Folder, Project | A project is the main boundary for billing, APIs, quotas and IAM. Projects are cheap; create many. |
| SCP (Service Control Policy) | Organization Policy + Identity and Access Management (IAM) deny policies | Org policies restrict resource configuration (for example, regions). Deny policies block permissions. |
| IAM role (assumed by workloads), AssumeRole | Service account (SA), SA impersonation | In GCP a "role" is only a set of permissions. The identity is the service account. |
| IAM Roles for Service Accounts (IRSA) / Elastic Kubernetes Service (EKS) Pod Identity | Workload Identity Federation for GKE | Same idea: a Kubernetes SA gets cloud permissions without keys. |
| Virtual Private Cloud (VPC), regional | VPC, global | One VPC spans all regions. Subnets are regional, not zonal. |
| Security Group / NACL | VPC firewall rules / firewall policies | Rules are stateful and apply per VM. Targets are network tags or service accounts. |
| NAT (Network Address Translation) Gateway | Cloud NAT | Managed, regional, attached to a Cloud Router. No NAT instances. |
| PrivateLink / VPC endpoints | Private Service Connect (PSC), Private Google Access | Private Google Access is a subnet setting, not an endpoint per service. |
| Transit Gateway | Network Connectivity Center (NCC), Shared VPC | Shared VPC often removes the need for a hub. |
| ELB (ALB/NLB) | Cloud Load Balancing | The global external Application Load Balancer uses one anycast IP for all regions. |
| Route 53 | Cloud DNS | Public and private zones. Routing policies (weighted, geolocation, failover with health checks). |
| EC2 (Elastic Compute Cloud) | Compute Engine (GCE) | Custom machine types. Sustained use discounts on some series. |
| Auto Scaling Group (ASG) | Managed Instance Group (MIG) | A regional MIG spreads VMs across zones. |
| EBS / EFS | Persistent Disk, Hyperdisk / Filestore | A regional Persistent Disk replicates across two zones. |
| EKS | GKE (Google Kubernetes Engine) | GKE Autopilot manages the nodes for you. |
| ECS / Fargate | Cloud Run | Cloud Run runs containers serverless and scales to zero. |
| Lambda | Cloud Run functions (old name: Cloud Functions) | Runs on Cloud Run infrastructure. |
| S3 (Simple Storage Service) | Cloud Storage (GCS) | Dual-region and multi-region buckets replicate data without a replication setup. |
| RDS (Relational Database Service) / Aurora | Cloud SQL / AlloyDB | AlloyDB is the PostgreSQL-compatible equivalent of Aurora. |
| DynamoDB | Firestore / Bigtable | Bigtable is for large wide-column workloads. |
| SQS (Simple Queue Service) + SNS (Simple Notification Service) | Pub/Sub | One service does both queue and fan-out. |
| Redshift / Athena | BigQuery | Serverless. Storage and compute are separate. |
| Glue / EMR / MWAA (Managed Workflows for Apache Airflow) | Dataflow / Managed Service for Apache Spark (formerly Dataproc) / Managed Service for Apache Airflow (formerly Cloud Composer) | Dataflow runs Apache Beam. The other two run Spark and Airflow. |
| OpenSearch | No native service | Use Elastic Cloud on GCP or self-host. |
| SageMaker | Gemini Enterprise Agent Platform (formerly Vertex AI) | Renamed in April 2026. Many docs still say "Vertex AI". |
| CloudWatch Metrics / Logs | Cloud Monitoring / Cloud Logging | Both are part of Google Cloud Observability. |
| CloudTrail | Cloud Audit Logs | Admin Activity logs are always on and free. |
| Cost Explorer / Cost and Usage Report (CUR) | Cloud Billing reports / Billing export to BigQuery | You analyze cost with SQL in BigQuery. |

---

## 2. Resource Hierarchy and Billing

The resource hierarchy controls where policies apply and who pays. IAM and org policies set at a high level are inherited by all resources below.

`Organization → Folder (can nest) → Project → Resources (VMs, buckets, datasets)`

- **Organization** is the root, tied to one Cloud Identity or Workspace domain. **Folders** group projects by environment or team.
- **Project**: the basic unit. It has a project ID (global, unique, cannot change), a project number and a display name.
- **Billing account**: pays for one or more projects. It is not part of the folder tree. Use a billing IAM role to control who can link projects.

### Why projects matter
- APIs are enabled per project. A new service often fails first with "API not enabled".
- Quotas are per project (and per region). For example, GPU quota and the BigQuery daily query quota.
- The default IAM boundary is the project. Separate projects limit the damage of a mistake or a breach.
- Costs are grouped by project in the billing export. Labels add more detail.
- Common pattern: one project per app per environment, plus shared projects for networking (Shared VPC host), logging and CI.

---

## 3. IAM, Service Accounts and Org Policies

Identity and Access Management (IAM) answers "who can do what on which resource". GCP IAM uses allow policies attached to resources. Policies are inherited down the hierarchy and are additive.

### Principals
Principal types: `user:alice@example.com`, `group:data-eng@example.com` (preferred for humans), `serviceAccount:etl@my-proj.iam.gserviceaccount.com`, `domain:example.com`, federated `principal://...` or `principalSet://...`, and public `allUsers` / `allAuthenticatedUsers` (block them with an org policy).

### Roles
| Type | Example | Use |
|---|---|---|
| **Basic** | `roles/owner`, `roles/editor`, `roles/viewer` | Too broad. Do not use in production. |
| **Predefined** | `roles/bigquery.dataViewer`, `roles/storage.objectAdmin` | Default choice. Google maintains them. |
| **Custom** | `projects/p/roles/ciDeployer` | Use when predefined roles give too much. You maintain the permission list. |

- A binding is `principal + role + optional condition`. IAM Conditions use Common Expression Language (CEL), for example a time limit or a resource name prefix.
- Allow policies cannot remove an inherited permission. Use an **IAM deny policy** for that.
- Check access with Policy Analyzer and Policy Troubleshooter.

### Service accounts: four ways to authenticate
| Method | How it works | Use it? |
|---|---|---|
| **Service account key** (JSON file) | A long-lived private key. Anyone with the file is the SA. | Avoid. Keys leak, and rotation is manual. |
| **Impersonation** | A principal with `roles/iam.serviceAccountTokenCreator` gets short-lived tokens for the SA (`--impersonate-service-account`). | Yes, for humans and Terraform runs. |
| **Workload Identity Federation (WIF)** | An external token (OpenID Connect (OIDC) or Security Assertion Markup Language (SAML), AWS, GitHub, EKS) is exchanged for a short-lived Google token. | Yes, for CI and workloads outside GCP. |
| **Attached SA / metadata server** | A VM, Cloud Run or GKE workload gets tokens from the metadata server. | Yes, inside GCP. |

### Workload Identity Federation for CI (GitHub Actions)
- Create a workload identity pool and an OIDC provider for `https://token.actions.githubusercontent.com`.
- Always set an attribute condition, for example on `assertion.repository`. Without it, any repository can try to use the provider.
- Grant roles to the `principalSet://` of the repository, or let it impersonate a deploy SA.
- In the workflow, the `google-github-actions/auth` action takes `workload_identity_provider` and `service_account`.

### Workload Identity Federation for GKE and for EKS
- **GKE**: turn on Workload Identity Federation for GKE. The pool is `PROJECT_ID.svc.id.goog`. You can grant roles directly to a Kubernetes ServiceAccount (KSA). You can also link the KSA to a Google SA.
- **EKS**: create a workload identity pool with an OIDC provider. The issuer is the EKS cluster OIDC issuer URL. Pods use a projected token and a credential configuration file. See question 2 in section 17.

```text
# Direct grant to a GKE Kubernetes ServiceAccount (namespace "etl", KSA "loader")
principal://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/PROJECT_ID.svc.id.goog/subject/ns/etl/sa/loader
```

### Organization policies
An org policy sets a constraint on resource configuration for an org, folder or project. It is a safety limit, not a permission.

| Constraint | Effect |
|---|---|
| `iam.disableServiceAccountKeyCreation` | No new SA keys |
| `iam.allowedPolicyMemberDomains` | IAM members only from your domains (blocks `allUsers`) |
| `gcp.resourceLocations` | Resources only in allowed regions (data residency) |
| `compute.vmExternalIpAccess` | No external IPs on VMs |
| `storage.uniformBucketLevelAccess` | Buckets must use IAM only, no ACLs |
| `compute.requireOsLogin` | SSH access through IAM (OS Login) |
| `iam.automaticIamGrantsForDefaultServiceAccounts` | Stops the default Compute SA from getting the Editor role |

- New organizations get some of these constraints by default ("secure by default").
- Use **VPC Service Controls** to put a perimeter around BigQuery and GCS. It blocks data exfiltration even with valid credentials.

---

## 4. VPC Networking

A GCP Virtual Private Cloud (VPC) is a global resource. Subnets are regional. This is the largest network difference from AWS.

| Concept | GCP behavior |
|---|---|
| VPC scope | Global. One VPC can have subnets in all regions. Routes are global. |
| Subnet scope | Regional. A subnet covers all zones in its region. |
| Mode | Auto mode creates a subnet in every region. Use **custom mode** in production. |
| Secondary ranges | Alias IP ranges. GKE uses them for pod and service IPs (VPC-native). |
| VPC Network Peering | Connects two VPCs. Not transitive. |
| Shared VPC | A **host project** owns the VPC. **Service projects** create resources in its subnets. Central network team, separate app teams. |

### Firewall rules
- Rules are **stateful**. Return traffic is allowed automatically.
- Every VPC has two implied rules: deny all ingress, allow all egress (lowest priority).
- Priority is 0–65535. A lower number wins.
- Target VMs by **network tag** or by **service account**. Service accounts are safer because only IAM controls them.
- **Network firewall policies** (global, regional) and **hierarchical firewall policies** (org, folder) give central control.

### Egress and private access
| Feature | Purpose |
|---|---|
| **Cloud NAT** | Outbound internet for VMs and nodes without external IPs. Regional, configured on a Cloud Router. Watch for port exhaustion; use dynamic port allocation. |
| **Private Google Access** | A subnet flag. VMs without external IPs can reach Google APIs (BigQuery, GCS). |
| **Private Service Connect (PSC)** | A private IP endpoint in your VPC for Google APIs or for a producer service. Like AWS PrivateLink. |
| **Private services access** | VPC peering to Google-managed services, for example Cloud SQL private IP. |

---

## 5. Compute Engine

Compute Engine runs virtual machines (VMs). Select the machine family for the workload, and use MIGs for scale and self-healing.

### Machine families
| Family | Series (examples) | Use |
|---|---|---|
| General-purpose | E2 (low cost), N2, N2D, N4, C3, C4, T2D | Web, apps, small databases |
| Compute-optimized | C2, C2D, H3 | High CPU per core, high-performance computing (HPC), gaming |
| Memory-optimized | M1, M2, M3 | SAP HANA, large in-memory databases |
| Accelerator-optimized | A2, A3, A4 (NVIDIA GPUs), G2 (L4) | AI training and inference |

- Machine type name: `n2-standard-8` (series, shape, vCPUs). Custom machine types let you set vCPU and memory.
- New series appear often. Check the current list before you name a series in a design.

### MIGs and instance templates
- An **instance template** is the VM blueprint. It cannot change; create a new version.
- A **MIG** creates identical VMs from a template. It is zonal or regional (multi-zone).
- **Autohealing** recreates VMs that fail a health check. **Autoscaling** uses CPU, load balancer usage or Cloud Monitoring metrics.
- **Rolling updates** replace VMs with a new template (`maxSurge`, `maxUnavailable`).

### Spot and preemptible VMs
- **Spot VMs** cost much less (Google states 60–91% off). Compute Engine can stop them at any time with about 30 seconds notice.
- Spot VMs have no maximum runtime. **Preemptible VMs** are the legacy version; they stop after 24 hours.
- Use them for batch, CI runners, and stateless GKE node pools. Do not use them for databases.

### Discounts
| Discount | How it works |
|---|---|
| **Sustained use discounts (SUDs)** | Automatic. More VM hours in a month give a lower price. Only some series (for example N1, N2, N2D). Not E2, N4 or C3. |
| **Resource-based committed use discounts (CUDs)** | Commit to vCPU, memory, GPU or local SSD in one region for 1 or 3 years. |
| **Compute flexible CUDs** (spend-based) | Commit to an hourly spend for 1 or 3 years. Covers Compute Engine, GKE and Cloud Run across regions and series. |

- CUDs can be shared across projects on the same billing account.
- Google moved spend-based CUDs to a new model in 2025–2026. Check your billing account settings for the current model.

---

## 6. GKE

Google Kubernetes Engine (GKE) is managed Kubernetes. Most EKS knowledge transfers. This section lists only the GKE differences.

| | GKE Standard | GKE Autopilot |
|---|---|---|
| Nodes | You manage node pools | Google manages nodes |
| Billing | Per node (VM) | Per pod resource requests |
| Control | Full (DaemonSets, privileged pods, custom kernels) | Restricted (no privileged pods by default) |
| Use | Special hardware, tuning, GPU control | Default for most stateless apps |

- **Node pools**: groups of nodes with the same config (machine type, Spot, GPU, taints). Like EKS managed node groups.
- **Regional cluster**: control plane and nodes in three zones. Use it for production. A zonal cluster has one control-plane zone.
- **Release channels**: Rapid, Regular, Stable, Extended. GKE upgrades the cluster automatically inside maintenance windows.
- **VPC-native networking**: pods get IPs from subnet secondary ranges. Plan these ranges early; they are hard to change.
- **Dataplane V2**: eBPF data plane (based on Cilium) with built-in NetworkPolicy.
- **Workload Identity Federation for GKE**: the GKE equivalent of IRSA. Pods get Google tokens from the GKE metadata server.

### From the Internet to a Pod on GKE (the full path)
This is the GKE version of the general path in [kubernetes-interview-cheatsheet.md](kubernetes-interview-cheatsheet.md#from-the-internet-to-a-pod-the-full-path). On GKE, Google Cloud Load Balancing does most of the hops. Know which object creates each resource and which setting can block traffic.

```
Client → Cloud DNS → anycast IP on the Google Front End (optional: Cloud Armor, Cloud CDN) → Application Load Balancer → NEG with pod IPs → pod
Client → regional IP → passthrough Network Load Balancer → node → pod          (Service type: LoadBalancer)
```

| Hop | What happens on GKE | Who creates it | What can block it |
|---|---|---|---|
| 1. DNS | A Cloud DNS A record points `app.example.com` to the load balancer IP. Reserve a static IP, so the address does not change when you re-create the Ingress or Gateway. | You, or ExternalDNS | Record points to an old IP |
| 2. Edge | A global Application Load Balancer runs on the Google Front End (GFE): one anycast IP for all regions. Cloud Armor (web application firewall (WAF) and distributed denial-of-service (DDoS) rules), Cloud CDN and Identity-Aware Proxy (IAP) attach here. | You, through BackendConfig (Ingress) or GCPBackendPolicy (Gateway) | Cloud Armor rules |
| 3. Load balancer | **Ingress** (`gce`) creates a classic Application Load Balancer. **Gateway** creates the newer Application Load Balancers (global, regional or internal). **`Service type: LoadBalancer`** creates a regional passthrough Network Load Balancer (Layer 4). Transport Layer Security (TLS) ends at the Application Load Balancer. | The GKE Ingress controller, the GKE Gateway controller, or the GKE service controller. All are managed by Google. | Certificate not active. Regional and internal Application Load Balancers need a proxy-only subnet. |
| 4. Firewall | Health checks come from `35.191.0.0/16` and `130.211.0.0/22`. GKE creates the firewall rules for them. | GKE | Firewall policies with higher priority that deny these ranges |
| 5. Backends | **Container-native load balancing**: the load balancer sends traffic to a network endpoint group (NEG) of pod IPs. It is the default for Ingress and Gateway on VPC-native clusters. **Instance groups** (older): traffic goes to a NodePort, then kube-proxy or Dataplane V2 sends it to a pod. | The NEG controller. It watches the Service endpoints. | Health check fails, wrong port |
| 6. Pod | The app answers on `containerPort`. GKE adds the readiness gate `cloud.google.com/load-balancer-neg-ready`, so a new pod gets traffic only when its endpoint is healthy. | Kubernetes, GKE | Readiness probe fails, NetworkPolicy blocks the traffic |

- The GKE Ingress controller selects an Ingress by the annotation `kubernetes.io/ingress.class: gce` (or `gce-internal`). It does not use the `ingressClassName` field. Ignore the deprecation warning.
- Gateway API is on by default in Autopilot. On Standard clusters, turn it on with `gcloud container clusters update CLUSTER --gateway-api=standard`.
- The Application Load Balancer gives the client IP in `X-Forwarded-For`. The passthrough Network Load Balancer does not change the packets, so the pod sees the client IP with `externalTrafficPolicy: Local`.

**Patterns on GKE**

| Pattern | Use it for | Trade-off |
|---|---|---|
| GKE Ingress (`gce`) | HTTP(S) apps on a global classic Application Load Balancer | Mature, but the Ingress API is frozen. Settings are split over annotations, BackendConfig and FrontendConfig. |
| GKE Gateway (`gke-l7-global-external-managed` and others) | New HTTP(S) setups: traffic splitting, header routing, cross-namespace routes, multi-cluster Gateways | Settings go in policy objects (HealthCheckPolicy, GCPBackendPolicy). Regional classes need a proxy-only subnet. |
| `Service type: LoadBalancer` | TCP, UDP or gRPC services that are not HTTP. Client IP without a proxy. | Regional. No TLS termination and no Cloud Armor rules for HTTP. |
| Passthrough load balancer in front of an in-cluster proxy | One load balancer for all apps, the same proxy setup on every cloud | You run and scale the proxy pods |

**Example: GKE Ingress with a managed certificate and Cloud Armor**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    kubernetes.io/ingress.class: gce                        # GKE uses the annotation, not ingressClassName
    kubernetes.io/ingress.global-static-ip-name: web-ip     # a reserved global static IP
    networking.gke.io/managed-certificates: web-cert
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
---
apiVersion: networking.gke.io/v1
kind: ManagedCertificate
metadata: { name: web-cert }
spec:
  domains: [app.example.com]
---
# Load balancer backend settings for the Service
apiVersion: cloud.google.com/v1
kind: BackendConfig
metadata: { name: web-backend }
spec:
  healthCheck: { type: HTTP, requestPath: /healthz, port: 8080 }
  securityPolicy: { name: web-armor }      # Cloud Armor policy
  timeoutSec: 60                           # default backend timeout is 30 s
  connectionDraining: { drainingTimeoutSec: 30 }
---
apiVersion: v1
kind: Service
metadata:
  name: web
  annotations:
    cloud.google.com/neg: '{"ingress": true}'                  # container-native load balancing
    cloud.google.com/backend-config: '{"default": "web-backend"}'
spec:
  type: ClusterIP
  selector: { app: web }
  ports: [{ port: 80, targetPort: 8080 }]
```

- A FrontendConfig (annotation `networking.gke.io/v1beta1.FrontendConfig`) sets the HTTPS redirect and the SSL policy.

**Example: GKE Gateway**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: public, namespace: infra }
spec:
  gatewayClassName: gke-l7-global-external-managed
  addresses: [{ type: NamedAddress, value: web-ip }]
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        options: { networking.gke.io/pre-shared-certs: web-ssl-cert }   # or Certificate Manager
      allowedRoutes: { namespaces: { from: All } }
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: web, namespace: shop }
spec:
  parentRefs: [{ name: public, namespace: infra }]
  hostnames: [app.example.com]
  rules:
    - backendRefs: [{ name: web, port: 80 }]
---
# Backend settings are policies that target the Service
apiVersion: networking.gke.io/v1
kind: HealthCheckPolicy
metadata: { name: web, namespace: shop }
spec:
  default:
    config: { type: HTTP, httpHealthCheck: { requestPath: /healthz, port: 8080 } }
  targetRef: { group: "", kind: Service, name: web }
---
apiVersion: networking.gke.io/v1
kind: GCPBackendPolicy
metadata: { name: web, namespace: shop }
spec:
  default: { securityPolicy: web-armor, timeoutSec: 60 }
  targetRef: { group: "", kind: Service, name: web }
```

**Example: Layer 4 passthrough Network Load Balancer**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-l4
  annotations:
    cloud.google.com/l4-rbs: "enabled"     # backend service-based load balancer
    # networking.gke.io/load-balancer-type: "Internal"   # for an internal load balancer
spec:
  type: LoadBalancer
  externalTrafficPolicy: Local             # keep the client IP; only nodes with ready pods get traffic
  selector: { app: web }
  ports: [{ port: 443, targetPort: 8443 }]
```

**Debug the GKE path**

```bash
dig +short app.example.com                                    # points to the reserved IP?
kubectl describe ingress web                                  # Events: sync errors. Annotation ingress.kubernetes.io/backends: HEALTHY/UNHEALTHY
kubectl describe gateway public -n infra                      # conditions Accepted and Programmed must be True
kubectl get managedcertificate web-cert                       # must be Active; DNS must point to the IP first
kubectl get svcneg -A                                         # NEGs that GKE created for Services
gcloud compute backend-services list
gcloud compute backend-services get-health BACKEND_SERVICE --global   # health per pod endpoint
kubectl get endpointslices -l kubernetes.io/service-name=web  # empty = wrong selector or no Ready pods
```

| Symptom | Common cause |
|---|---|
| Ingress has no address for some minutes | Normal: the load balancer takes several minutes. If it stays empty, read the Ingress events. |
| 502 and backends UNHEALTHY | Health check path does not return 200, wrong port, or firewall blocks `35.191.0.0/16` and `130.211.0.0/22` |
| Random 502 errors | The app keep-alive timeout is shorter than the load balancer keep-alive (600 s). Set the app timeout longer. |
| 504 or requests cut at 30 s | The backend service timeout is 30 s by default. Increase `timeoutSec`. |
| Certificate stays in Provisioning | DNS does not point to the load balancer IP yet, or a Certification Authority Authorization (CAA) DNS record blocks the certificate authority |
| The app sees the wrong client IP | Read `X-Forwarded-For` behind an Application Load Balancer. Use `externalTrafficPolicy: Local` with a passthrough load balancer. |

---

## 7. Cloud Storage (GCS)

Google Cloud Storage (GCS) is object storage, like S3. It is also the usual landing zone for files that you load into BigQuery.

| Storage class | Minimum storage duration | Use |
|---|---|---|
| Standard | None | Hot data |
| Nearline | 30 days | Access about once a month |
| Coldline | 90 days | Access about once a quarter |
| Archive | 365 days | Backups, compliance |

- **Location types**: region, dual-region, multi-region. Keep the bucket in the same location as the BigQuery dataset to load it.
- **Uniform bucket-level access**: IAM only, no object ACLs. Turn it on everywhere.
- **Autoclass** moves objects between classes based on access. **Lifecycle rules** delete or change the class by age or version count.
- **Soft delete** keeps deleted objects for a retention period (7 days by default). It adds storage cost on buckets with high churn.
- **Signed URLs** give temporary access without IAM. **HMAC keys** and the XML API give S3 compatibility for some tools.

---

## 8. Pub/Sub

Pub/Sub is a global, managed messaging service. It replaces both SQS and SNS: a topic fans out to many subscriptions, and each subscription works like a queue.

- **Topic** receives messages. **Subscription** delivers them to one consumer group.
- Subscription types: **pull**, **push** (HTTPS endpoint), **BigQuery** (writes directly to a table), **Cloud Storage** (writes files).
- Delivery is **at-least-once** by default. **Exactly-once delivery** is available for pull subscriptions.
- **Ordering keys** keep order for messages with the same key. The **ack deadline** is like the SQS visibility timeout.
- A **dead-letter topic** receives messages after N failed delivery attempts. It is like an SQS dead-letter queue (DLQ).
- **Seek** replays messages to a timestamp or a snapshot, if retention allows.
- Monitor `subscription/num_undelivered_messages` and `subscription/oldest_unacked_message_age` for backlog.

---

## 9. Data Pipelines: Dataflow, Composer, Dataproc

These services run most GCP data pipelines. Know when to use each one. Google renamed Cloud Composer and Dataproc in 2026; many docs and teams still use the old names.

| Service | What it is | Use when |
|---|---|---|
| **Dataflow** | Managed Apache Beam runner. Autoscaling workers. Batch and streaming with one model. | Streaming from Pub/Sub to BigQuery; extract, transform, load (ETL) with windowing and exactly-once processing |
| **Managed Service for Apache Airflow** (formerly Cloud Composer) | Managed Apache Airflow | Orchestration: schedule loads, run BigQuery SQL, call other services. Not for heavy data processing itself. |
| **Managed Service for Apache Spark** (formerly Dataproc and Serverless for Apache Spark) | Managed Spark clusters, plus a serverless option | You already have Spark jobs; move them from EMR with few changes |
| **Datastream** | Change data capture (CDC) from MySQL, PostgreSQL, Oracle | Replicate database changes into BigQuery |
| **Storage Transfer Service** | Managed copy from S3, HTTP, or other buckets into GCS | Bulk or scheduled S3 to GCS copy |
| **BigQuery Data Transfer Service** | Scheduled loads into BigQuery (S3, GCS, SaaS sources) | Simple scheduled file loads |

- Composer 3 is the current generation. Google set September 15, 2026 as the planned end of life for Composer 1 and Composer 2.0.x versions.
- Prefer ELT (extract, load, transform) over ETL: load raw data into BigQuery, then transform with SQL (for example dbt or Dataform).

---

## 10. BigQuery Architecture and Data Layout

BigQuery is a serverless data warehouse. Storage and compute are separate, so you pay for them separately and scale them separately. Good table design is the main lever for performance and cost.

### Architecture
- **Storage**: Colossus (distributed file system) holds data in Capacitor, a compressed columnar format.
- **Compute**: Dremel (the query engine) splits a query into stages. Each stage runs on many slots.
- **Network and shuffle**: the Jupiter network and an in-memory shuffle tier connect storage and compute.
- A **slot** is a unit of compute (CPU, memory, network) that BigQuery uses to run a query.
- Columnar storage means a query reads **only the columns it names**. `SELECT *` reads all columns.
- Data has a **location** (region or multi-region such as `US`, `EU`). A query cannot join datasets in different locations.

### Objects
- A project holds datasets. A dataset (location, default expiration, access control) holds tables, views, materialized views and routines.
- Table types: native, external (GCS, Bigtable, Google Drive), BigLake tables, and Omni tables (data in S3 or Azure).
- **Time travel**: query or restore a table as it was in the past (`FOR SYSTEM_TIME AS OF`). The window is 2–7 days (default 7). After it, a 7-day **fail-safe** period exists for recovery through support.

### Partitioning and clustering
| | Partitioning | Clustering |
|---|---|---|
| What | Splits the table into segments by one column | Sorts data inside each partition by up to 4 columns |
| Types | Time-unit column (`HOUR`, `DAY`, `MONTH`, `YEAR`), ingestion time (`_PARTITIONTIME`), integer range | Any common filter or join columns |
| Effect on cost | **Partition pruning**: the bytes estimate drops before the query runs | **Block pruning**: bytes drop at run time; the dry run shows an upper bound |
| Use | Date filters, data lifecycle (partition expiration) | High-cardinality filters (`customer_id`), many small partitions |

- Set `require_partition_filter = TRUE` on large tables. A query without a partition filter then fails.
- Do not create too many tiny partitions. Cluster instead, or partition by `MONTH`.
- BigQuery reclusters tables automatically. You do not pay for it.

```sql
CREATE TABLE analytics.events
  (event_ts TIMESTAMP NOT NULL, customer_id STRING, event_type STRING, payload JSON)
PARTITION BY DATE(event_ts)
CLUSTER BY customer_id, event_type
OPTIONS (require_partition_filter = TRUE, partition_expiration_days = 400);
```

### Materialized views
- A materialized view (MV) stores a precomputed result. BigQuery refreshes it **incrementally** when the base table changes.
- **Smart tuning**: BigQuery can rewrite a query on the base table to use the MV automatically.
- Use them for repeated dashboard aggregations. They decrease bytes scanned and slot use.
- Limits: not all SQL is supported (for example, some joins and functions). Refresh also costs compute.
- `max_staleness` lets queries use slightly old data, which is cheaper than a refresh on every query.

---

## 11. BigQuery Pricing and Cost Control

BigQuery charges separately for compute (queries) and storage. Most surprise bills come from compute on the on-demand model. Prices change and differ by region; check the pricing page for numbers.

### Compute pricing models
| Model | You pay for | Good for | Risk |
|---|---|---|---|
| **On-demand** | Bytes processed per query (per TiB) | Low or irregular use | One bad query or dashboard can cost a lot. Up to about 2,000 concurrent slots per project. |
| **Capacity (editions)** | Slot-hours, with autoscaling | Steady, heavy use; predictable cost | Queries wait when all slots are in use. The baseline costs money when it is idle. |

- You can mix models: some projects on-demand, some assigned to a reservation.
- The old flat-rate model is retired. Editions replaced it.

### Editions
| Edition | Target |
|---|---|
| **Standard** | Ad hoc, dev and test. Pay-as-you-go only. No BigQuery ML and no fine-grained (row and column) security. |
| **Enterprise** | Most production workloads. Security, governance and ML features. 1- or 3-year commitments. |
| **Enterprise Plus** | Mission-critical: higher availability, disaster recovery, strict compliance. |

Feature lists per edition change. Check the editions table before you select one.

### Reservations
- **Reservation**: a pool of slots for one edition in one location. It has a **baseline** (always paid) and an **autoscale maximum** (paid only when used).
- **Commitment**: a 1- or 3-year purchase of slots at a discount. It covers the baseline.
- **Assignment**: connects a project, folder or organization to a reservation for a job type (`QUERY`, `PIPELINE`, `ML_EXTERNAL`, `BACKGROUND`).
- **Idle slot sharing**: unused baseline slots go to other reservations in the same admin project.
- Common design: one reservation for ETL, one for business intelligence (BI) dashboards, ad hoc projects on-demand or on a small reservation.

### Storage pricing
| Item | Notes |
|---|---|
| Active vs long-term | A table or partition not changed for 90 days moves to long-term storage at about half the price. No performance change. |
| Logical vs physical billing | Set per dataset (`storage_billing_model`). Physical bills compressed bytes, but includes time travel and fail-safe bytes. Compare with `INFORMATION_SCHEMA.TABLE_STORAGE` first. |
| Streaming ingestion | Billed per volume (legacy streaming is more expensive than the Storage Write API). |
| Batch load jobs | Free (they use a shared slot pool). |

### Cost controls checklist
| Control | Scope | How |
|---|---|---|
| **Dry run** | Query | `bq query --dry_run` or the console validator. Shows bytes before you run. |
| **Maximum bytes billed** | Query or job | `--maximum_bytes_billed`. The query fails if it scans more. Set it in client libraries and BI tools. |
| **Custom quotas** | Project or user, per day | `QueryUsagePerDay` and `QueryUsagePerUserPerDay` (on-demand only). Since September 1, 2025, the project default is 200 TiB per day. |
| **Partition filter requirement** | Table | `require_partition_filter = TRUE` |
| **Budgets and alerts** | Billing account or project | Budgets **send alerts only**. They do not stop spend unless you add automation (Pub/Sub plus a function). |
| **Reservations with max slots** | Capacity | The autoscale maximum caps compute cost. |
| **Labels** | Jobs, datasets | Label jobs by team or pipeline for cost reports. |

### The `SELECT *` problem
- On-demand cost depends on **columns read**, not rows returned.
- `LIMIT` does **not** reduce bytes scanned on a normal table. The query still reads the full columns.
- `SELECT * EXCEPT (payload)` reads fewer columns. Better: name only the columns you need.
- Use the table **preview** (free) to look at the data, not `SELECT * LIMIT 10`.
- A `WHERE` on a non-partition, non-cluster column does not reduce bytes.

```bash
# Estimate before running
bq query --use_legacy_sql=false --dry_run \
  'SELECT customer_id FROM analytics.events WHERE DATE(event_ts) = "2026-12-01"'

# Hard limit: fail if more than 10 GB is billed
bq query --use_legacy_sql=false --maximum_bytes_billed=10000000000 \
  'SELECT customer_id FROM analytics.events WHERE DATE(event_ts) = "2026-12-01"'
```

---

## 12. BigQuery Cost and Slot Analysis (SQL)

`INFORMATION_SCHEMA.JOBS*` views keep job metadata for 180 days. Use them to find who and what uses bytes and slots. Always use the region qualifier and filter on `creation_time` (the partition column).

- `JOBS_BY_PROJECT` (alias `JOBS`): jobs in the current project. `JOBS_BY_ORGANIZATION`: all projects (needs org-level permission).
- `JOBS_TIMELINE*`: slot use per second for each job. Use it for slot-over-time graphs.
- For cost per team, `UNNEST(labels)` and group by the label value.
- For storage, query `INFORMATION_SCHEMA.TABLE_STORAGE`: `active_logical_bytes`, `long_term_logical_bytes`, `active_physical_bytes`, `time_travel_physical_bytes`.
- Exclude parent `SCRIPT` jobs. Their child jobs already contain the bytes and slots, so a sum counts them twice.

### Top users by bytes billed and slot-hours (last 30 days)
```sql
SELECT
  user_email,
  COUNT(*) AS jobs,
  ROUND(SUM(total_bytes_billed) / POW(1024, 4), 2) AS tib_billed,
  ROUND(SUM(total_slot_ms) / (1000 * 60 * 60), 1) AS slot_hours
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  AND job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
  AND state = 'DONE'
GROUP BY user_email
ORDER BY tib_billed DESC
LIMIT 20;
```

### Most expensive repeated queries (same query text, different literals)
```sql
SELECT
  query_info.query_hashes.normalized_literals AS query_hash,
  ANY_VALUE(query) AS sample_query,
  COUNT(*) AS runs,
  ROUND(SUM(total_bytes_billed) / POW(1024, 4), 2) AS tib_billed,
  ROUND(SUM(total_slot_ms) / (1000 * 60 * 60), 1) AS slot_hours
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
GROUP BY query_hash
ORDER BY tib_billed DESC
LIMIT 20;
```

### Average slots per hour by reservation (capacity model)
```sql
SELECT
  TIMESTAMP_TRUNC(period_start, HOUR) AS hour,
  reservation_id,
  ROUND(SUM(period_slot_ms) / (1000 * 60 * 60), 1) AS avg_slots
FROM `region-us`.INFORMATION_SCHEMA.JOBS_TIMELINE_BY_PROJECT
WHERE job_creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND (statement_type IS NULL OR statement_type != 'SCRIPT')
GROUP BY hour, reservation_id
ORDER BY hour;
```

### Billing export: BigQuery cost by SKU
A SKU (stock keeping unit) is one billing line item, for example "Analysis" or "Active Logical Storage".
Turn on **Cloud Billing export to BigQuery** (detailed usage cost) when you create the billing account. It is not backfilled for old months.
```sql
SELECT
  service.description AS service,
  sku.description AS sku,
  ROUND(SUM(cost), 2) AS cost
FROM `billing.gcp_billing_export_resource_v1_XXXXXX`
WHERE service.description LIKE 'BigQuery%'  -- also catches reservation (slot) charges
  AND usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY service, sku
ORDER BY cost DESC;
```

---

## 13. BigQuery Loading, Access Control and Terraform

The load method sets data freshness and cost. Access control has several layers, from project to column. Terraform manages datasets, tables and reservations, but a wrong change can delete data.

### Batch vs streaming loads
| Method | Latency | Cost | Notes |
|---|---|---|---|
| **Load job** (from GCS) | Minutes | Free (shared pool) | Best for files. Avro and Parquet keep the schema. |
| **Storage Write API** | Seconds | Cheaper than legacy streaming | Recommended streaming path. Default stream is at-least-once; committed streams with offsets give exactly-once. |
| **Legacy streaming** (`tabledata.insertAll`) | Seconds | Higher | Old API. Use the Storage Write API for new work. |
| **Pub/Sub BigQuery subscription** | Seconds | Pub/Sub cost | No code. Writes messages directly to a table. |
| **Dataflow** | Seconds | Worker cost | Transformations, windowing, dead-letter handling. |
| **External / BigLake tables** | Query time | Query cost | No load. Data stays in GCS (or S3 with Omni). |

### Access control layers
| Level | Mechanism |
|---|---|
| Project | `roles/bigquery.jobUser` lets a principal **run jobs** (and pay for them) in that project. |
| Dataset / table | `roles/bigquery.dataViewer`, `dataEditor`, `dataOwner` |
| Row | Row access policies (`CREATE ROW ACCESS POLICY ... FILTER USING (...)`) |
| Column | Policy tags from a taxonomy; `roles/datacatalog.categoryFineGrainedReader`; dynamic data masking |
| Share without base access | **Authorized views**, authorized datasets, authorized routines |
| Network | VPC Service Controls perimeter |

- A query needs two grants: **job permission** in the project that runs and pays (`jobUser`), and **data permission** on the dataset (`dataViewer`).
- An **authorized view** reads the source dataset with its own authorization. Users need access only to the view's dataset.

### BigQuery and Terraform
- Use `google_bigquery_dataset`, `google_bigquery_table`, `google_bigquery_reservation`, `google_bigquery_reservation_assignment`.
- IAM resources: `_iam_member` is **additive** (safe). `_iam_binding` is authoritative for one role. `_iam_policy` replaces the full policy.
- The `access` blocks on `google_bigquery_dataset` are **authoritative**. Do not mix them with `google_bigquery_dataset_iam_member` on the same dataset; they overwrite each other.
- `deletion_protection` on `google_bigquery_table` is `true` by default. Keep it in production.
- Schema changes: adding a nullable column is safe. Changing a type or partitioning forces a **replace** (data loss). Check `terraform plan` for "must be replaced".
- Do not manage table data or frequently changing schemas from ETL in Terraform. Ignore those fields with `lifecycle { ignore_changes = [schema] }` if a pipeline owns them.

```hcl
resource "google_bigquery_dataset" "analytics" {
  dataset_id                 = "analytics"
  location                   = "EU"
  delete_contents_on_destroy = false
  storage_billing_model      = "PHYSICAL"
  labels                     = { team = "data" }
}

resource "google_bigquery_table" "events" {
  dataset_id               = google_bigquery_dataset.analytics.dataset_id
  table_id                 = "events"
  deletion_protection      = true
  require_partition_filter = true
  clustering               = ["customer_id", "event_type"]

  time_partitioning {
    type  = "DAY"
    field = "event_ts"
  }

  schema = jsonencode([
    { name = "event_ts",    type = "TIMESTAMP", mode = "REQUIRED" },
    { name = "customer_id", type = "STRING",    mode = "NULLABLE" },
    { name = "event_type",  type = "STRING",    mode = "NULLABLE" },
  ])
}

resource "google_bigquery_reservation" "etl" {
  name          = "etl"
  location      = "EU"
  edition       = "ENTERPRISE"
  slot_capacity = 0 # baseline; autoscale only

  autoscale {
    max_slots = 400
  }
}

resource "google_bigquery_reservation_assignment" "etl_project" {
  reservation = google_bigquery_reservation.etl.id
  assignee    = "projects/my-etl-project"
  job_type    = "QUERY"
}
```

---

## 14. AI Workloads: Agent Platform (Vertex AI) and GPUs

For teams that run AI services, DevOps interviews ask about GPU capacity, quotas and cost, not about models.

- **Gemini Enterprise Agent Platform** is the new name (April 2026) for **Vertex AI**. It includes model endpoints, custom training jobs, pipelines, Model Garden, and Workbench notebooks.
- Managed endpoints are simple, but GKE gives more control and often a lower cost for steady inference.
- GPU machine series: A3 (NVIDIA H100), A3 Ultra (H200), A4 (B200), G2 (L4, inference). Google also offers TPUs (Tensor Processing Units).
- **GPU quota** is per region and per GPU type. Request it early. Capacity for new GPUs is often limited.
- **Dynamic Workload Scheduler (DWS)**: flex-start mode queues a job until GPUs are free. Calendar mode reserves GPUs for a fixed period.
- **Reservations** guarantee capacity for critical inference. Spot GPUs are cheap for training with checkpoints.
- Store models and datasets in GCS in the same region as the GPUs to avoid egress cost and latency.

---

## 15. Cloud Monitoring and Logging

Google Cloud Observability includes Cloud Monitoring, Cloud Logging, Cloud Trace and Error Reporting. It is the CloudWatch and CloudTrail equivalent.

- **Cloud Monitoring**: metrics, dashboards, alerting policies, uptime checks. **Managed Service for Prometheus** stores Prometheus metrics and supports PromQL.
- **Cloud Logging**: the **Log Router** sends logs through **sinks** to log buckets, BigQuery, GCS or Pub/Sub. Use an org-level aggregated sink for central security logs.
- **Exclusion filters** drop noisy logs before storage to cut cost. The `_Required` bucket (audit logs) cannot be excluded. **Log Analytics** queries log buckets with SQL.
- **Cloud Audit Logs**: Admin Activity (always on), Data Access (off by default for most services, but **on for BigQuery**), System Event, Policy Denied.
- Export audit logs to BigQuery for long retention and for cost and access investigations.

---

## 16. Troubleshooting Quick Reference

Most GCP and BigQuery errors name the missing permission, API or setting. Read the full error message first.

| Symptom | Likely cause | Check or fix |
|---|---|---|
| `API ... has not been used in project` | API not enabled | `gcloud services enable bigquery.googleapis.com` |
| `Access Denied: ... bigquery.jobs.create` | No `jobUser` in the billing/job project | Grant `roles/bigquery.jobUser` on the project that runs the query |
| `Access Denied: Table ...` | No data role on the dataset | Grant `roles/bigquery.dataViewer` on the dataset |
| `Not found: Dataset ... was not found in location` | Query location differs from the dataset location | Set the job location; keep datasets in one location |
| `Custom quota exceeded` | Daily query quota reached | Fix the query; raise `QueryUsagePerDay` only with approval |
| `Query exceeded limit for bytes billed` | `maximum_bytes_billed` protection | Add partition filters, select fewer columns |
| `Cannot query over table ... without a filter` | `require_partition_filter` | Add a `WHERE` on the partition column |
| Slow queries, slots waiting | Reservation at max, or skew in joins | Check `JOBS_TIMELINE`, execution graph, raise `max_slots` |
| Pod gets `403` from a Google API | Workload Identity not set up, wrong KSA, missing role | Check the KSA name and namespace in the IAM principal |

Useful commands: `bq show --format=prettyjson my-proj:analytics.events` (partitioning, clustering) and `bq show -j --location=EU <job_id>` (bytes, errors).

---

## 17. Interview Questions

**1. "The BigQuery bill doubled this month. Investigate."**
- Open the billing export. Split the BigQuery cost by SKU: on-demand analysis, editions slots, active storage, long-term storage, streaming.
- If **compute** grew: query `INFORMATION_SCHEMA.JOBS_BY_ORGANIZATION`. Group by user, project, label and `query_hashes`. Compare with last month.
- Typical causes: a dashboard that refreshes every minute, `SELECT *` on a wide table, a lost partition filter, or a too-frequent scheduled query.
- If **storage** grew: check `TABLE_STORAGE`. Look for time travel bytes on tables with daily full rewrites, missing partition expiration, or a switch to physical billing.
- If **streaming** grew: check for legacy `insertAll` use; move to the Storage Write API or batch loads.
- Fix and prevent: `maximum_bytes_billed` in BI tools, `require_partition_filter`, custom quotas, MVs for dashboards, job labels, budget alerts per project.

**2. "Connect a GKE workload to BigQuery without keys."**
- Turn on Workload Identity Federation for GKE on the cluster and the node pool.
- Create a Kubernetes ServiceAccount (KSA) for the workload.
- Grant `roles/bigquery.dataViewer` (or `dataEditor`) on the dataset to the KSA principal. Grant `roles/bigquery.jobUser` on the project that runs the jobs.
- The client library uses Application Default Credentials. It gets tokens from the GKE metadata server.
- Optional: link the KSA to a Google SA (`roles/iam.workloadIdentityUser`) if a service does not support direct principals.
- **From EKS**: create a workload identity pool and an OIDC provider with the EKS issuer URL. Map `google.subject` to the pod token `sub`. Mount a projected token with the pool audience, and set `GOOGLE_APPLICATION_CREDENTIALS` to a credential config file. Use an attribute condition to restrict which namespaces can use it.
- Block key creation with the org policy so nobody adds a key "for a quick test".

**3. "Design a pipeline from AWS S3 to BigQuery."**
- **Batch (most common)**: Storage Transfer Service copies S3 to GCS on a schedule. It can use an AWS IAM role with federated identity, so there are no AWS keys. Then a load job from GCS (free) goes into a partitioned table. Composer or an event trigger runs the load.
- **Simple**: BigQuery Data Transfer Service for S3 loads directly on a schedule. It needs an AWS access key ID and secret, so store and rotate them carefully.
- **Query in place**: BigQuery Omni or BigLake tables on S3. No copy, but compute runs in the AWS region with fewer features.
- **Streaming**: S3 events go to SQS, a consumer publishes to Pub/Sub, then a BigQuery subscription or Dataflow writes to the table.
- Discuss AWS egress cost (often the largest cost) and the file format (Parquet or Avro).
- Make loads idempotent per partition (`WRITE_TRUNCATE` per day). Plan for schema changes, a dead-letter path, the freshness service level agreement (SLA) and lag alerts.

**4. "What are the trade-offs of multi-cloud (AWS + GCP)?"**
- Benefits: best service per job (for example, BigQuery for analytics, AWS for core apps), better GPU access, negotiation power, less vendor lock-in.
- Costs: egress fees between clouds, two IAM models, two network models, more skills needed, duplicate tooling, and harder incident response.
- Make it work: Terraform modules per provider with shared conventions, keyless federation between clouds, and one observability stack.
- Add one FinOps view (both billing exports together) and clear ownership of which data lives where.
- Do not limit the design to features that both clouds share. Use managed services where they give clear value.

**5. "On-demand or editions for BigQuery?"**
- On-demand: simple, no idle cost, but cost follows bytes scanned and one bad query can cost a lot.
- Editions: cost follows slot-hours and is more predictable. Use a baseline with commitments for steady load and autoscaling for peaks.
- Method: calculate slot-hours from `JOBS_TIMELINE` and compare with on-demand cost from the billing export. Many teams use both: ETL on a reservation, ad hoc on on-demand with quotas.

**6. "Queries became slow after you moved to a reservation."**
- Slots are now limited. Check in `JOBS_TIMELINE` whether usage reaches `max_slots`, and whether large jobs take all slots.
- Separate ETL and BI into different reservations.
- Check the query plan: data skew, large joins, repeated scans. Partitioning, clustering and MVs reduce slot use.

**7. "Your Terraform plan wants to replace a BigQuery table. What do you do?"**
- Stop. A replace deletes the data. `deletion_protection` must stay `true`.
- Find the forcing change, for example partitioning or a column type change.
- Migrate with SQL instead: `CREATE TABLE ... AS SELECT` into a new table, switch readers, then import the new table into state.

**8. "Cut Compute Engine and GKE cost."**
- Right-size with recommender data. Use E2 or newer series where they fit.
- Spot VMs for batch, CI and stateless node pools with a fallback pool.
- Compute flexible CUDs for steady spend across Compute Engine, GKE and Cloud Run. Resource-based CUDs for stable VM fleets.
- Autopilot for spiky workloads, because you pay for pod requests, not idle nodes.
- Check Cloud NAT and egress costs. They are often hidden in network SKUs.

**9. "Walk through a request from the internet to a pod on GKE."**
- Cloud DNS resolves the hostname to a reserved anycast IP on the Google Front End. Cloud Armor and Cloud CDN can act here.
- The Application Load Balancer ends TLS. A GKE Ingress (`gce` annotation) or a Gateway created it.
- With container-native load balancing, the backend is a NEG of pod IPs, so traffic goes directly to the pod. Without NEGs, it goes to a NodePort, then to a pod.
- Firewall rules must allow the health check ranges. GKE adds a readiness gate, so only pods with healthy endpoints get traffic.
- For non-HTTP traffic, a `LoadBalancer` Service creates a regional passthrough Network Load Balancer.
- Details: [From the Internet to a Pod on GKE](#from-the-internet-to-a-pod-on-gke-the-full-path).

---

## 18. Glossary

- **Authorized view**: a view that can read a source dataset that its users cannot read directly.
- **Clustering**: sorting table data by up to 4 columns so queries read fewer blocks.
- **Commitment (BigQuery)**: a 1- or 3-year purchase of slots at a lower price.
- **CUD (committed use discount)**: a discount for a 1- or 3-year commitment on resources or spend.
- **Cloud Armor**: the Google Cloud web application firewall (WAF) and DDoS protection for load balancers.
- **Container-native load balancing**: the load balancer sends traffic directly to pod IPs through NEGs.
- **Fail-safe**: a 7-day period after time travel in which Google can still recover data.
- **GFE (Google Front End)**: the global Google edge that runs the external Application Load Balancers.
- **Host project / service project**: in Shared VPC, the project that owns the network and the projects that use it.
- **INFORMATION_SCHEMA**: system views with metadata about jobs, tables and storage.
- **KSA (Kubernetes ServiceAccount)**: the identity of a pod inside Kubernetes.
- **MIG (Managed Instance Group)**: a group of identical VMs with autoscaling and autohealing.
- **NEG (network endpoint group)**: a group of IP and port endpoints, for example pod IPs, that a load balancer uses as a backend.
- **Org policy**: a constraint on resource configuration, inherited down the hierarchy.
- **Partition pruning**: BigQuery skips partitions that the filter excludes.
- **Private Google Access**: a subnet setting that lets VMs without external IPs reach Google APIs.
- **Proxy-only subnet**: a subnet that regional Envoy-based load balancers use for their proxies.
- **PSC (Private Service Connect)**: a private endpoint in your VPC for a Google or third-party service.
- **Reservation**: a pool of BigQuery slots assigned to projects, folders or the organization.
- **Slot**: a unit of BigQuery compute.
- **Storage Write API**: the recommended BigQuery API for streaming and high-volume writes.
- **SUD (sustained use discount)**: an automatic discount for VMs that run for a large part of the month.
- **Time travel**: access to the previous state of a table for 2–7 days.
- **VPC Service Controls**: a security perimeter that blocks data movement out of selected services.
- **Workload Identity Federation (WIF)**: exchange of an external identity token for a short-lived Google token, without keys.
