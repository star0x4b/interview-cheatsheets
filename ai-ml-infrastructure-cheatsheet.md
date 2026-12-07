# AI/ML Infrastructure Cheatsheet (Senior DevOps, AWS + GCP)

This sheet covers the infrastructure that runs AI services and data pipelines. It looks at Machine Learning (ML) from the platform side: Graphics Processing Units (GPUs), serving, cost, storage, pipelines and observability. It is for DevOps interviews at companies that run AI workloads. The examples use Google Cloud Platform (GCP) and Amazon Web Services (AWS). Terms are explained in the glossary at the end. AI agents (runtimes, tools, sandboxes) are in [ai-agents-infrastructure-cheatsheet.md](ai-agents-infrastructure-cheatsheet.md).

---

## Contents

1. [ML lifecycle from the infrastructure view](#1-ml-lifecycle-from-the-infrastructure-view)
2. [GPUs on Kubernetes](#2-gpus-on-kubernetes)
3. [GPU sharing: MIG and time-slicing](#3-gpu-sharing-mig-and-time-slicing)
4. [GPU capacity and cost](#4-gpu-capacity-and-cost)
5. [Model serving](#5-model-serving)
6. [Autoscaling and cold start](#6-autoscaling-and-cold-start)
7. [Batch inference and pipelines](#7-batch-inference-and-pipelines)
8. [LLM API usage: gateway, limits, cost](#8-llm-api-usage-gateway-limits-cost)
9. [Data pipeline basics](#9-data-pipeline-basics)
10. [Storage for ML](#10-storage-for-ml)
11. [Observability for AI services](#11-observability-for-ai-services)
12. [Security](#12-security)
13. [Troubleshooting](#13-troubleshooting)
14. [Interview questions](#14-interview-questions)
15. [Glossary](#15-glossary)

---

## 1. ML Lifecycle from the Infrastructure View

The ML team owns the model. The platform team owns the systems that move data and models from one stage to the next. Know which stage needs which infrastructure.

`Data → Training → Registry → Serving → Monitoring → (retrain)`

| Stage | What happens | Infra you provide |
|---|---|---|
| **Data** | Collect, clean and version data; build features | Object storage, BigQuery, pipelines (Airflow/Composer), data quality checks |
| **Training** | Run jobs on GPUs; save checkpoints | GPU node pools, Spot capacity, fast shared storage, job queue |
| **Registry** | Store model versions with metadata | MLflow, SageMaker Model Registry, Vertex AI Model Registry; artifacts in S3/GCS |
| **Serving** | Answer requests (online) or score data (batch) | Kubernetes + KServe/vLLM/Triton, or managed endpoints; autoscaling |
| **Monitoring** | Watch latency, errors, cost, and model quality | Prometheus, DCGM (NVIDIA Data Center GPU Manager) exporter, tracing, token metrics |

- **Your scope**: availability, latency, throughput, GPU use, cost, security.
- **ML team scope**: model accuracy, data drift, model drift, retraining decisions. You give them the data and the dashboards.
- Treat a model like a release artifact: it has a version, an owner, a rollback path, and a promotion flow (staging → production).

---

## 2. GPUs on Kubernetes

Kubernetes does not see GPUs by default. A device plugin tells the kubelet how many GPUs a node has. Then pods can request them like CPU or memory.

### Building blocks
- **NVIDIA device plugin**: a DaemonSet. It advertises the `nvidia.com/gpu` resource on each GPU node.
- **NVIDIA GPU Operator**: installs and manages the full stack: driver, container toolkit, device plugin, DCGM exporter, Multi-Instance GPU (MIG) manager, GPU Feature Discovery. Use it on self-managed nodes or on Amazon Elastic Kubernetes Service (EKS) with a generic Amazon Machine Image (AMI).
- **Managed options**: EKS accelerated AMIs include the driver. Google Kubernetes Engine (GKE) installs the driver when you set `gpu-driver-version`.
- GPUs are **integer** resources. A pod requests `nvidia.com/gpu: 1` in `limits`. You cannot request 0.5 GPU without a sharing method (see section 3).

### Dedicated GPU node pools
- Put GPUs in their own node pool. **Taint** the nodes so that only GPU pods go there.
- Use the taint `nvidia.com/gpu:NoSchedule`. GKE adds this taint to GPU node pools automatically.
- A toleration only **permits** a pod on the node. Add a `nodeSelector` or affinity to **attract** it.
- Without a taint, normal pods fill the GPU node. The node stays up for a small pod and you pay for an idle GPU.

### Karpenter GPU NodePool (EKS)
Karpenter creates nodes directly from pending pods. A separate GPU NodePool keeps GPU nodes isolated and lets them scale to zero.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: gpu-inference
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: gpu
      taints:
        - key: nvidia.com/gpu
          effect: NoSchedule
      requirements:
        - key: karpenter.k8s.aws/instance-family
          operator: In
          values: ["g5", "g6"]
        - key: karpenter.k8s.aws/instance-gpu-count
          operator: In
          values: ["1"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
  limits:
    nvidia.com/gpu: 16
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 10m
```

- `limits` caps the total GPUs in the pool. This is a cost guard.
- `WhenEmpty` avoids moving running inference pods for consolidation. Long model loads make moves expensive.
- Make a second NodePool with `spot` for training and batch jobs.

### GKE GPU node pool
```bash
gcloud container node-pools create gpu-l4 \
  --cluster=ml-prod --region=europe-west4 \
  --machine-type=g2-standard-8 \
  --accelerator=type=nvidia-l4,count=1,gpu-driver-version=latest \
  --enable-autoscaling --min-nodes=0 --max-nodes=8
```

### Pod that requests a GPU
```yaml
spec:
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
  nodeSelector:
    karpenter.sh/nodepool: gpu-inference
  containers:
    - name: model
      image: vllm/vllm-openai:latest
      resources:
        limits:
          nvidia.com/gpu: 1
```

### GPU metrics with DCGM exporter
The DCGM exporter publishes GPU metrics for Prometheus. The GPU Operator installs it.

| Metric | Meaning |
|---|---|
| `DCGM_FI_DEV_GPU_UTIL` | Percent of time any kernel ran. Coarse: it can show 100% when the compute units are mostly idle. |
| `DCGM_FI_PROF_GR_ENGINE_ACTIVE` | Fraction of time the graphics/compute engine is active. A better "real use" signal. Needs profiling metrics on. |
| `DCGM_FI_PROF_SM_ACTIVE` | Streaming Multiprocessor (SM) activity. Shows how much of the chip does work. |
| `DCGM_FI_DEV_FB_USED` / `DCGM_FI_DEV_FB_FREE` | GPU memory (framebuffer) used and free. |
| `DCGM_FI_DEV_GPU_TEMP`, `DCGM_FI_DEV_POWER_USAGE` | Temperature and power. Power is a good proxy for real load. |
| `DCGM_FI_DEV_XID_ERRORS` | Hardware or driver errors (XID codes). Alert on them. |

- Do not trust `GPU_UTIL` alone. Compare it with `SM_ACTIVE` and power.
- GKE can collect DCGM metrics through Google Cloud Managed Service for Prometheus.

---

## 3. GPU Sharing: MIG and Time-Slicing

Many inference models use a small part of a large GPU. Sharing puts several pods on one GPU and increases utilization.

| Method | How it works | Isolation | Use for |
|---|---|---|---|
| **MIG** (Multi-Instance GPU) | Splits the GPU in hardware into fixed slices (for example `1g.10gb`). A100/H100 class GPUs, up to 7 slices. | Strong: own memory and compute per slice | Small models in production; multi-tenant |
| **Time-slicing** | The device plugin advertises N "replicas" of one GPU. Pods take turns. | None: no memory limit; one pod can use all memory | Dev, notebooks, light inference |
| **MPS** (Multi-Process Service) | Processes share the GPU at the same time | Partial | Many small concurrent processes |
| **One GPU per pod** | Default | Full | Large models, training |

- MIG resource names (mixed strategy): `nvidia.com/mig-1g.10gb`, `nvidia.com/mig-3g.40gb`.
- MIG profiles are fixed per node. Changing them needs the GPU to be empty. Plan the layout per node pool.
- With time-slicing, one pod can crash another with an out-of-memory (OOM) error. Limit memory inside the app (for example `--gpu-memory-utilization` in vLLM).

### Time-slicing with the GPU Operator
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: time-slicing-config
  namespace: gpu-operator
data:
  any: |-
    version: v1
    flags:
      migStrategy: none
    sharing:
      timeSlicing:
        resources:
          - name: nvidia.com/gpu
            replicas: 4
```
Point the `ClusterPolicy` (`devicePlugin.config.name`) at this ConfigMap. Each GPU then shows as 4 `nvidia.com/gpu`.

### GKE time-sharing
- Set `gpu-sharing-strategy=time-sharing` and `max-shared-clients-per-gpu=N` in the `--accelerator` flag of the node pool.
- Pods select these nodes with the labels `cloud.google.com/gke-gpu-sharing-strategy` and `cloud.google.com/gke-max-shared-clients-per-gpu`.
- GKE also supports MIG partitions with `gpu-partition-size`.

---

## 4. GPU Capacity and Cost

GPUs are the largest line on an AI cost report. They are also hard to get in some regions. Match the purchase model to the workload.

| Workload | Purchase model | Why |
|---|---|---|
| **Training** (can restart) | Spot (AWS) / Spot VMs (GCP) + checkpoints | Large discount; job resumes from the last checkpoint |
| **Batch inference** | Spot, with retries | Work is in small idempotent chunks |
| **Online serving** | On-demand base + Savings Plans / CUDs | Must not be interrupted; steady base load |
| **Big planned training run** | Reserved capacity for a fixed window | Guarantees the GPUs exist on the start date |
| **Dev / notebooks** | Small GPUs, time-slicing, auto-stop | People forget to stop them |

### Reserved capacity (names to know)
- **AWS On-Demand Capacity Reservations (ODCR)**: reserve capacity in one Availability Zone (AZ) for any length. You pay while it exists, used or not.
- **Amazon EC2 Capacity Blocks for ML**: reserve a block of GPU instances for a fixed future window. You pay up front. Check current limits for duration and size.
- **SageMaker training plans**: reserved capacity for SageMaker AI training. It is a separate product from Capacity Blocks.
- **GCP reservations**: reserve Compute Engine capacity in a zone. Combine with Committed Use Discounts (CUDs) for price.
- **GCP Dynamic Workload Scheduler (DWS)**: *flex-start* mode waits until all requested GPUs are free, then starts the job. *Calendar mode* reserves GPUs for a fixed future window. On GKE, queued provisioning uses the `ProvisioningRequest` resource.
- **Savings Plans (AWS) / CUDs (GCP)**: discount for a 1- or 3-year spend commitment. They give a lower price, not guaranteed capacity.

### Spot for training: rules
- Save **checkpoints** to object storage often (for example every 10–30 minutes). The cost of a lost run is the time since the last checkpoint.
- Handle the interruption notice. AWS gives a 2-minute warning. GCP Spot VMs get about 30 seconds.
- Catch SIGTERM in the training code. Write a final checkpoint if time permits.
- Use many instance types and AZs. This makes Spot capacity easier to find.
- Use a job controller that restarts the job: Kubernetes Job with `backoffLimit`, Kubeflow Training Operator, Ray, or a managed service.
- Multi-node training fails when one node goes. Prefer fewer, larger nodes, or elastic training (PyTorch elastic / `torchrun`).

### Idle GPU detection
- A GPU pod with near-zero use for hours is waste. Find it and report it to the owner team.
- Common causes: forgotten notebooks, over-provisioned `minReplicas`, a model that needs a small slice but holds a full GPU.

```promql
# GPUs with average utilization under 10% for the last 24 hours
avg by (Hostname, gpu) (avg_over_time(DCGM_FI_DEV_GPU_UTIL[24h])) < 10
```

- Label GPU workloads with `team` and `service`. Use the labels for cost allocation (Kubecost/OpenCost, AWS split cost allocation, GKE cost allocation).
- Set a time-to-live (TTL) or auto-stop on notebooks and dev jobs.

---

## 5. Model Serving

Serving turns a model file into an API with a latency target. The choice is between self-hosted on Kubernetes (more control, lower unit cost at scale) and managed endpoints (less work).

### Self-hosted options
| Tool | What it is | Strong point |
|---|---|---|
| **KServe** | Kubernetes Custom Resource Definition (CRD) `InferenceService` for model serving | Standard API, canary rollout, scale to zero (with Knative), many runtimes |
| **vLLM** | Large Language Model (LLM) inference engine | PagedAttention and continuous batching; high throughput; OpenAI-compatible API |
| **Triton Inference Server** (NVIDIA) | Multi-framework server (TensorRT, ONNX, PyTorch, Python) | Dynamic batching, many models per GPU, model ensembles |
| **Ray Serve** | Serving on a Ray cluster (KubeRay on Kubernetes) | Python pipelines with many models; scales each step separately |

- KServe can use vLLM or Triton as its runtime. You do not choose only one.
- For LLMs, vLLM is the usual default. Use Triton for classic models (vision, tabular) and mixed frameworks.

### Managed options
| Cloud | Service | Notes |
|---|---|---|
| AWS | **SageMaker AI endpoints** | Real-time, serverless, asynchronous, and batch transform modes. Autoscaling through Application Auto Scaling. |
| AWS | **Amazon Bedrock** | API for hosted foundation models. No servers. |
| GCP | **Vertex AI endpoints** | Online prediction on managed nodes, batch prediction, Model Garden. |

In April 2026 Google renamed Vertex AI to **Gemini Enterprise Agent Platform**. Many people and docs still use the name "Vertex AI".
| GCP | **Cloud Run with GPUs** | Serverless containers with a GPU. Scales to zero. Good for small or spiky models. |

### Self-hosted vs managed
| Factor | Self-hosted (Kubernetes) | Managed endpoint |
|---|---|---|
| Unit cost at high, steady load | Lower | Higher |
| Team effort | High (drivers, scaling, upgrades) | Low |
| Control (runtime, batching, GPU sharing) | Full | Limited |
| Fit with existing platform (Continuous Integration / Continuous Delivery (CI/CD), observability) | Good | Separate tooling |
| Time to first deploy | Slower | Faster |

### Rollout of a new model version
- Use canary or shadow traffic. Compare latency, error rate, and output quality before full rollout.
- Keep the old version loaded until the new one is stable. Rollback must not need a cold model load.

---

## 6. Autoscaling and Cold Start

GPU services scale slowly. A new node can take minutes, and loading a large model takes more minutes. Scale on the right signal and make start-up fast.

### Scale on the right metric
| Metric | Good for | Problem |
|---|---|---|
| CPU | Nothing on GPU services | The GPU is busy while CPU is low |
| `DCGM_FI_DEV_GPU_UTIL` | Rough signal | Saturates early; it does not show the queue |
| **Queue depth** (`vllm:num_requests_waiting`) | LLM servers | Best early signal of overload |
| **Concurrency / in-flight requests** | KServe/Knative, Ray Serve | Directly matches batch capacity |
| **KV cache use** (`vllm:kv_cache_usage_perc`; older: `vllm:gpu_cache_usage_perc`) | LLM servers | When it is near full, new requests wait |
| Latency (p95) | Last resort | It reacts late; the users already see slow responses |

- vLLM metric names change between versions. Check `/metrics` on your version.
- Use **KEDA** (Kubernetes Event-driven Autoscaling) with a Prometheus trigger, or the Horizontal Pod Autoscaler (HPA) with a custom metrics adapter.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: llm-server
spec:
  scaleTargetRef:
    name: llm-server
  minReplicaCount: 1
  maxReplicaCount: 8
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 600
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus.monitoring:9090
        query: sum(vllm:num_requests_waiting{model_name="llama"})
        threshold: "5"
```

- Use a long scale-down window (`stabilizationWindowSeconds`). Scale-up is expensive, so do not scale down on a short dip.
- KEDA `cooldownPeriod` applies only to the last step down to zero replicas.
- Keep `minReplicaCount` at 1 or more for user-facing models. Scale to zero only for internal or batch models.

### Cold start: where the time goes
`node start → driver ready → image pull → weights download → load to GPU → warm-up → Ready`

| Step | How to make it faster |
|---|---|
| Node start | Keep a small warm buffer (overprovisioning pods with low priority) |
| Image pull | Small images. Do not put weights in the image. Use image streaming (GKE) or Seekable OCI (SOCI, AWS). GKE secondary boot disks can preload images. |
| Weights download | Store weights in S3/GCS in the same region. Download in parallel. Use the `safetensors` format. |
| Weights reuse | Cache weights on local NVMe on the node (hostPath or a DaemonSet that pre-fetches). Use FSx for Lustre, Managed Lustre, or Hyperdisk ML for shared read-only weights. |
| Lazy loading | Mount buckets with Mountpoint for Amazon S3 or Cloud Storage FUSE CSI drivers. Files load when read. |
| Warm-up | Send test requests before Ready. Use a `startupProbe` with a long enough budget. |

- Store weights by version in object storage: `s3://models/<name>/<version>/`. The registry points to this path.
- A readiness probe must check that the model is loaded, not only that the HTTP port is open.

---

## 7. Batch Inference and Pipelines

Batch inference scores a large dataset on a schedule. It does not need low latency, so it can use Spot and run when capacity is free. Orchestrators chain the steps and retry failures.

| Tool | Where | Use for |
|---|---|---|
| **Apache Airflow** / **Cloud Composer** (GCP) / **MWAA** (Amazon Managed Workflows for Apache Airflow) | VMs or managed | Scheduled DAGs (Directed Acyclic Graphs) across many systems (BigQuery, S3, APIs) |
| **Argo Workflows** | Kubernetes | Container steps; fan-out over many pods; GPU steps |
| **Kubeflow Pipelines** | Kubernetes | ML-specific pipelines with experiment tracking |
| **Vertex AI Pipelines** / **SageMaker Pipelines** | Managed | ML pipelines without running the orchestrator |
| **Dataflow** (GCP) / **AWS Batch** | Managed | Large parallel data or batch jobs |

- Split the input into chunks. Each chunk is a retryable task with an idempotent output path.
- Airflow orchestrates. It must not do heavy compute in the scheduler or worker. Start pods or managed jobs from it.
- Put batch and online inference on different node pools. A batch job must not take GPUs from the live service.

---

## 8. LLM API Usage: Gateway, Limits, Cost

Many teams call external LLM APIs (OpenAI, Anthropic, Bedrock, Vertex AI). Without a central layer, nobody knows the cost, keys leak, and one team can use all the rate limit.

### LLM gateway
A gateway is a proxy between apps and LLM providers. Examples: LiteLLM, Cloudflare AI Gateway, Envoy AI Gateway, Kong AI Gateway.

| Function | Why |
|---|---|
| One API and one set of provider keys | Apps do not hold provider keys; you rotate keys in one place |
| Per-team virtual keys and budgets | Cost tracking and hard limits per team |
| Rate limits (requests and tokens per minute) | One team cannot use all the provider quota |
| Retries, fallback to another model or region | Higher availability; handles HTTP 429 and 5xx |
| Caching (exact or semantic) | Lower cost and latency for repeated prompts |
| Logging of tokens, latency, model, team | Observability and chargeback |
| PII redaction, prompt/response policy | Security and compliance |

### What to measure
- Input tokens, output tokens, and cost per request, per team, per model.
- Time to first token (TTFT) and total latency (p50/p95/p99).
- Error rate by type: 429 (rate limit), 5xx, timeouts, content filter.
- Cache hit ratio.
- Use OpenTelemetry GenAI semantic conventions or the gateway's own logs. Send them to the normal observability stack.

### Cost controls
- Use the smallest model that meets the quality target. Route simple tasks to cheap models.
- Use provider prompt caching for long, repeated system prompts.
- Use batch APIs for work that is not urgent. They are cheaper.
- Set budget alerts per team. Review the top spenders every week.
- For agents, also limit steps, tokens and cost per run. See [ai-agents-infrastructure-cheatsheet.md](ai-agents-infrastructure-cheatsheet.md#11-limits-scaling-and-cost).

---

## 9. Data Pipeline Basics

AI services depend on data pipelines. Bad or late data breaks models without an error message. Make pipelines idempotent, observable and easy to backfill.

### Batch vs streaming
| | Batch | Streaming |
|---|---|---|
| Latency | Minutes to hours | Seconds |
| Tools (GCP) | BigQuery scheduled queries, Dataflow batch, Composer | Pub/Sub + Dataflow, BigQuery streaming |
| Tools (AWS) | Glue, EMR, Athena, MWAA | Kinesis, MSK (Kafka), Lambda |
| Complexity | Lower | Higher: ordering, late data, exactly-once |
| Use when | Reports, training sets, daily features | Fraud, real-time features, alerts |

Start with batch. Move to streaming only when the business needs low latency.

### Core rules
- **Idempotency**: running the same job twice gives the same result. Overwrite a whole partition, or use `MERGE` with a key. Do not blindly append.
- **Partitioning**: partition by date. A rerun or backfill then touches only some partitions. In BigQuery, partitioning also lowers query cost.
- **Backfills**: run the same code for past dates. Use the logical date of the run, not "now". Limit parallelism so you do not overload sources or quotas.
- **Data quality**: check row counts, null rates, schema, freshness and value ranges. Tools: dbt tests, Great Expectations, Dataplex data quality (GCP), Glue Data Quality (AWS). Stop the pipeline on a failed check. Do not load bad data.
- **Freshness SLO**: "table X is updated by 06:00 UTC". Alert when it is late.
- **Lineage**: know which job writes which table. It helps in incidents.

---

## 10. Storage for ML

ML jobs read large datasets and write large checkpoints. Storage speed often limits GPU use. A GPU that waits for data is a waste of money.

| Storage | Cloud | Use for |
|---|---|---|
| **S3 / GCS** (object storage) | AWS / GCP | Source of truth for datasets, checkpoints, model weights. Cheap, durable. |
| **FSx for Lustre** | AWS | High-throughput shared file system for training. Can link to an S3 bucket. |
| **Managed Lustre** | GCP | Parallel file system for training and checkpoints |
| **Filestore** | GCP | Managed NFS (Network File System). Shared home dirs, smaller datasets. |
| **Amazon EFS** | AWS | Managed NFS. Simple shared files; not for high-throughput training. |
| **Hyperdisk ML** | GCP | Block disk that many nodes attach read-only. Good for model weights. |
| **Local NVMe** | Both | Fastest cache for data and weights. Data is lost when the node stops. |
| **Mountpoint for S3 / Cloud Storage FUSE** | AWS / GCP | Mount a bucket as files. Good for sequential reads. |

- Keep data and GPUs in the **same region**. Cross-region reads cost money and add latency.
- Use S3 lifecycle rules / GCS lifecycle rules on old checkpoints. They grow fast.
- Turn on versioning or object lock for model artifacts in production.

### Feature store (short)
- A feature store keeps the same features for training (offline, large history) and for serving (online, low-latency lookup).
- It prevents "training/serving skew": the model sees different feature values in production.
- Options: Vertex AI Feature Store, SageMaker Feature Store, Feast (open source, with Redis + BigQuery/S3).
- Infra concerns: online store latency and availability, offline store cost, sync jobs.

---

## 11. Observability for AI Services

Watch AI services like any other service, and add GPU and model signals. The platform team owns the service health. The ML team owns model quality.

| Layer | Signals |
|---|---|
| **Request (RED)** | Rate, errors, duration p50/p95/p99, TTFT and tokens per second for LLMs |
| **Queue** | Requests waiting, time in queue, rejected requests |
| **GPU** | `DCGM_FI_PROF_GR_ENGINE_ACTIVE`, `DCGM_FI_DEV_FB_USED`, power, temperature, XID errors |
| **Node/Kubernetes** | Pending GPU pods, node start time, image pull time, OOMKilled |
| **Cost** | GPU hours per service, cost per 1k requests, tokens per team |
| **Model quality** (ML team) | Drift, accuracy, feedback scores |

- Use p95/p99, not average. LLM latency depends on output length, so also track latency per output token.
- Build Service Level Objectives (SLOs) on latency and availability. Example: 99% of requests have TTFT under 1s.
- Alert on symptoms (latency, errors, queue growth). Use GPU metrics for capacity and diagnosis, not for paging.
- Trace the full request: gateway → app → retrieval (vector DB) → model server.

---

## 12. Security

AI systems handle sensitive data and expensive models. Apply normal cloud security, plus controls for data, prompts and model artifacts.

- **Access to data and models**: least-privilege Identity and Access Management (IAM) per workload. Use IAM Roles for Service Accounts (IRSA) / EKS Pod Identity (AWS) and Workload Identity Federation for GKE (GCP). Separate buckets for raw data, curated data and models.
- **Secrets**: keep LLM API keys in AWS Secrets Manager or GCP Secret Manager. Inject them with External Secrets Operator. Only the gateway holds provider keys.
- **PII** (Personally Identifiable Information): classify data. Mask or remove PII before training. Redact PII in prompt logs. Know which providers keep prompts and for how long.
- **Network**: model servers are internal. Use private endpoints (Virtual Private Cloud (VPC) endpoints, Private Service Connect) to reach managed AI APIs.
- **Supply chain**: scan model server images. Download models only from trusted sources. Prefer `safetensors` to pickle files, because pickle can run code on load.
- **Model artifacts**: models are intellectual property. Encrypt with KMS (Key Management Service). Log access.
- **Prompt injection**: this is an app-level risk. The platform can help with gateway policies and output filters. For agents with tools, see [ai-agents-infrastructure-cheatsheet.md](ai-agents-infrastructure-cheatsheet.md#9-security).

---

## 13. Troubleshooting

Most GPU problems are scheduling, driver, memory, or capacity problems. Check them in this order.

| Symptom | Likely cause | Check |
|---|---|---|
| GPU pod stays `Pending` | No GPU capacity, missing toleration, NodePool `limits` reached, quota | `kubectl describe pod`; Karpenter logs; cloud GPU quota |
| Node has no `nvidia.com/gpu` | Driver or device plugin not running | `kubectl describe node`; GPU Operator pods; `nvidia-smi` on the node |
| `CUDA out of memory` | Batch size or context too large; time-sliced neighbor | `DCGM_FI_DEV_FB_USED`; lower `--gpu-memory-utilization` or max context |
| Pod slow to become Ready | Large image, slow weight download | Image pull time in events; download throughput |
| Low GPU use, high latency | CPU preprocessing, data loader, small batches | `SM_ACTIVE` vs CPU; profile the app |
| Training job restarts often | Spot interruptions; no checkpoints | Interruption events; time between checkpoints |
| XID errors | Hardware or driver fault | `DCGM_FI_DEV_XID_ERRORS`; cordon and replace the node |

```bash
kubectl get nodes -L nvidia.com/gpu.product -o wide
kubectl describe node <node> | grep nvidia.com/gpu
kubectl -n gpu-operator get pods
kubectl exec -it <gpu-pod> -- nvidia-smi
```

---

## 14. Interview Questions

### "GPU nodes cost too much and utilization is 20%."
1. **Measure first.** Get utilization per service and per GPU with DCGM. Check `SM_ACTIVE`, not only `GPU_UTIL`. Find idle GPUs and their owners.
2. **Remove waste.** Stop idle notebooks and dev pods. Add TTLs. Lower `minReplicas` where traffic is low. Scale batch pools to zero.
3. **Right-size.** Move small models to smaller GPUs (for example L4 instead of A100). Use MIG for production or time-slicing for dev to pack several models per GPU.
4. **Increase work per GPU.** Use continuous batching (vLLM) or dynamic batching (Triton). Check that the GPU is not waiting for CPU or data.
5. **Buy smarter.** Spot for training and batch. Savings Plans/CUDs only for the steady base after right-sizing.
6. **Keep it fixed.** Add cost per team dashboards and an idle-GPU report.
- Trade-off: more sharing gives less isolation and less headroom for spikes. Keep a latency SLO to guard it.

### "Inference latency spikes when traffic grows."
1. Find where the time goes: queue time, model time, or network. Use traces and `vllm:num_requests_waiting`.
2. If the queue grows, the service lacks capacity. Scaling on CPU or GPU utilization is too late. Scale on queue depth or concurrency.
3. If new replicas take minutes, fix cold start. Use smaller images, cached weights, and a warm buffer.
4. If the KV cache is full, long prompts block others. Limit max tokens, add replicas, or use a bigger GPU.
5. Add admission control: rate limits per client and a 429 with retry, so the service degrades gracefully.
- Trade-off: a warm buffer costs money all the time. Size it from the traffic growth rate and node start time.

### "Design infra for a new AI service on GCP."
- **Clarify**: online or batch? Own model or external API? Latency SLO, traffic shape, data sensitivity, budget.
- **Serving**: GKE with a GPU node pool (L4 for most inference), vLLM behind KServe or a plain Deployment. For spiky low traffic, consider Cloud Run with GPUs or Vertex AI endpoints.
- **Scaling**: KEDA on queue depth; cluster autoscaler with a min of 1 node; DWS or reservations if GPUs are scarce in the region.
- **Weights**: GCS bucket by version; Hyperdisk ML or local SSD cache; image streaming.
- **Data**: BigQuery for analytics; Pub/Sub + Dataflow if streaming; Composer for batch.
- **Security**: Workload Identity, Secret Manager, private cluster, Private Service Connect to Google APIs.
- **Observability**: Managed Prometheus with DCGM and vLLM metrics, Cloud Trace, SLO on p95 latency.
- **Infrastructure as Code (IaC)**: Terraform modules for cluster, node pools, buckets and IAM. Same patterns as the AWS side.
- **Cost**: labels per team, budget alerts, Spot for batch.

### "Training job on Spot keeps failing."
1. Check why: Spot interruption, OOM, or an app error. Read events, node termination reasons and logs.
2. If interruptions: add checkpoints to object storage, and resume from the latest one at start.
3. Handle SIGTERM and write a final checkpoint.
4. Use more instance types and AZs. Spread the request to find capacity.
5. For multi-node jobs, use elastic training or fewer, larger nodes. One lost node stops the whole job.
6. If the deadline is fixed, move the run to on-demand or reserved capacity (Capacity Blocks, DWS calendar mode).
- Trade-off: frequent checkpoints cost I/O time. Pick an interval from the interruption rate.

### "MIG or time-slicing?"
- MIG gives hardware isolation and stable latency. Use it for production with several small models. It needs supported GPUs and fixed profiles.
- Time-slicing works on any NVIDIA GPU but has no memory isolation. Use it for dev and test.

### "Self-hosted LLM or external API?"
- External API: fast to start, no GPU operations, cost grows with tokens, data leaves your network.
- Self-hosted: fixed GPU cost, full control, data stays inside. It is cheaper only at high, steady volume, and needs a team to run it.
- Often both: an external API for most tasks, self-hosted for sensitive data or high-volume simple tasks. A gateway hides the difference from apps.

### "How do you give teams fair access to the LLM API?"
- Put a gateway in front. Give each team a virtual key with a token-per-minute limit and a monthly budget.
- Log tokens and cost per key. Alert at 80% of budget. Keep a shared reserve for incidents.

### "A daily pipeline ran twice and doubled the data. How do you prevent this?"
- Make the job idempotent. Write to a date partition with overwrite, or `MERGE` on a key.
- Add a data quality check on row counts before publishing. Use the logical run date for backfills.

### "Who owns model drift?"
- The ML team owns model quality and drift. The platform team gives them the data, the metrics pipeline and the alert routing.
- The platform team owns latency, availability, GPU capacity and cost.

---

## 15. Glossary

- **Backfill**: running a pipeline again for past dates to fill or fix data.
- **Checkpoint**: a saved state of a training job. The job can resume from it.
- **Continuous batching**: the server adds new requests to a running batch at each step. It increases GPU throughput for LLMs.
- **CUD (Committed Use Discount)**: GCP discount for a 1- or 3-year commitment.
- **DAG (Directed Acyclic Graph)**: a set of tasks with dependencies and no loops. Airflow pipelines are DAGs.
- **DCGM**: NVIDIA Data Center GPU Manager. The DCGM exporter gives GPU metrics to Prometheus.
- **Device plugin**: a Kubernetes component that advertises special hardware (such as GPUs) to the kubelet.
- **Drift**: the input data or the model results change over time, so model quality drops.
- **DWS (Dynamic Workload Scheduler)**: GCP feature that gets GPUs for a job when capacity is free (flex-start) or for a booked window (calendar mode).
- **Feature store**: a system that serves the same ML features for training and for online inference.
- **Idempotent**: running an operation many times gives the same result as running it once.
- **KServe**: a Kubernetes project for model serving with the `InferenceService` resource.
- **KV cache**: GPU memory that stores attention data for tokens already processed. Its size limits concurrent LLM requests.
- **LLM (Large Language Model)**: a model that generates text from a prompt.
- **MIG (Multi-Instance GPU)**: hardware split of one GPU into isolated slices.
- **MPS (Multi-Process Service)**: NVIDIA feature that lets several processes use one GPU at the same time.
- **ODCR (On-Demand Capacity Reservation)**: AWS reservation of instance capacity in one AZ.
- **PII (Personally Identifiable Information)**: data that identifies a person, such as name, email, or ID number.
- **SM (Streaming Multiprocessor)**: a compute unit in an NVIDIA GPU.
- **Spot**: spare cloud capacity at a large discount. The provider can take it back at short notice.
- **Time-slicing**: GPU sharing where pods take turns on one GPU, with no memory isolation.
- **TTFT (Time To First Token)**: the time from request to the first output token of an LLM.
- **XID error**: an NVIDIA driver error code that reports a GPU hardware or software fault.
