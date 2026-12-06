# Observability, Alerting and Incident Response Cheatsheet (Senior DevOps/SRE)

This sheet covers how to see what production systems do and how to act when they fail. It covers metrics, logs, traces, Application Performance Monitoring (APM), Service Level Objectives (SLOs), alert design, incident response and postmortems. It is for interview preparation for a Senior DevOps or Site Reliability Engineering (SRE) role with on-call duty (for example, Level 2 (L2) support). Terms are explained in the glossary at the end.

## Contents

[1. Signals](#1-observability-signals-and-how-they-connect) · [2. Metrics and Prometheus](#2-metrics-and-prometheus) · [3. PromQL](#3-promql-essentials) · [4. Logs](#4-logs) · [5. Traces and OpenTelemetry](#5-traces-and-opentelemetry) · [6. APM](#6-apm) · [7. Measurement methods](#7-methods-red-use-four-golden-signals) · [8. Service levels and error budgets](#8-sli-slo-sla-and-error-budgets) · [9. Burn-rate alerts](#9-burn-rate-alerts) · [10. Alerting and Alertmanager](#10-alerting-design-and-alertmanager) · [11. Dashboards](#11-dashboards) · [12. Incident response](#12-incident-response) · [13. Postmortems](#13-postmortems) · [14. On-call health](#14-on-call-health) · [15. Troubleshooting](#15-troubleshooting-quick-reference) · [16. Interview questions](#16-interview-questions) · [17. Glossary](#17-glossary)

## 1. Observability Signals and How They Connect

Observability is the ability to understand the internal state of a system from its outputs. Monitoring tells you *that* something is wrong. Observability helps you find *why*, also for failures you did not predict.

| Signal | What it answers | Cost profile | Typical tools |
|---|---|---|---|
| **Metrics** | Is it broken? How much? Trends over time | Cheap per data point. Cost grows with label cardinality | Prometheus, Mimir, Thanos, VictoriaMetrics, CloudWatch |
| **Logs** | What exactly happened in this event? | Expensive per GB (ingest, index, store) | Loki, OpenSearch/ELK (Elasticsearch, Logstash, Kibana), CloudWatch Logs, Cloud Logging |
| **Traces** | Where in the call chain did time or errors go? | Expensive. Usually sampled | Jaeger, Grafana Tempo, AWS X-Ray, vendor APM |
| **Profiles** | Which function uses the CPU or memory? | Low overhead with continuous sampling profilers | Grafana Pyroscope, Parca, vendor profilers |
| **APM** | All of the above, joined per service, with a UI | Vendor pricing. Can grow fast | Datadog, New Relic, Elastic APM |

### How the signals connect
The value is in moving from one signal to the next in a few clicks. Use shared IDs and shared labels for this.

- **Trace ID in logs**: write `trace_id` and `span_id` in every structured log line. Then you can jump from a log line to its trace, and from a trace to its logs.
- **Exemplars**: an exemplar is a sample trace ID that is stored next to a metric value. A latency spike on a histogram panel then links to one real slow trace. Prometheus can need exemplar storage turned on as a feature flag. Check your version.
- **Shared resource labels**: use the same `service`, `env`, `cluster` and `version` labels in metrics, logs and traces. OpenTelemetry calls these resource attributes (`service.name`, `deployment.environment.name`).
- **Typical flow**:
  `alert → dashboard → exemplar → trace → logs for that trace_id → profile of the slow span`

## 2. Metrics and Prometheus

A metric is a number measured over time. Prometheus is the open-source standard for metrics in Kubernetes. It is important because most alerts and SLOs use metrics.

### The Prometheus model
- **Pull model**: Prometheus scrapes an HTTP `/metrics` endpoint on each target at a fixed interval (often 15s–60s).
- **Time series**: a metric name plus a unique set of labels. Example: `http_requests_total{service="api", method="GET", code="200"}`.
- **Storage**: a local Time Series Database (TSDB) on disk. It is not built for long retention or high availability (HA).
- **Service discovery**: Prometheus finds targets from Kubernetes, Amazon Elastic Compute Cloud (EC2), Consul and others.
- **Pushgateway**: only for short batch jobs that end before a scrape.
- **remote_write**: Prometheus sends samples to a long-term store. Agent mode does only scrape and `remote_write`.

### Metric types
| Type | Behavior | Use it for | Query with |
|---|---|---|---|
| **Counter** | Only goes up. Resets to 0 on restart | Requests, errors, bytes | `rate()`, `increase()` |
| **Gauge** | Goes up and down | Memory use, queue depth, temperature | Raw value, `avg_over_time()` |
| **Histogram** | Counts observations in buckets (`_bucket`, `_sum`, `_count`) | Latency, request size. You can aggregate it across pods | `histogram_quantile()` |
| **Summary** | Calculates quantiles in the client | Single-instance latency | Do not aggregate quantiles across pods |

- Prefer histograms to summaries. You cannot average percentiles from many pods. You can add histogram buckets.
- Select bucket boundaries near your SLO threshold. For example, if the SLO is 300 ms, have a bucket at `0.3`.
- Newer Prometheus versions support native histograms. They have automatic buckets and lower cost. Check that your version and backend support them.

### Labels and cardinality
Cardinality is the number of unique time series. Each new label value creates a new series. High cardinality is a common cause of Prometheus memory problems and high bills.

- **Do not** use unbounded values as labels: user ID, email, request ID, full URL path, trace ID, timestamps.
- **Do** use bounded values: `method`, `code` (or a code class like `5xx`), `route` template (`/users/:id`), `service`, `env`.
- Series count = product of the label value counts. 10 routes × 5 methods × 10 codes × 50 pods = 25,000 series for one metric.
- Find the worst metrics with `topk(10, count by (__name__) ({__name__=~".+"}))` or the TSDB status page.
- Fix it: drop labels with `metric_relabel_configs`, use recording rules to pre-aggregate, or set `sample_limit` per scrape job.

### Recording rules
A recording rule runs a query on a schedule and saves the result as a new series. Use it for expensive queries that dashboards and alerts run often. Section 9 shows a full example.

- Naming convention: `level:metric:operations` (for example `service:http_requests:rate5m`).

### Long-term storage and scale
One Prometheus server is a single point of failure and keeps data for only days or weeks. These systems add HA, a global view and long retention.

| Tool | How it works | Trade-offs |
|---|---|---|
| **Thanos** | Sidecar uploads TSDB blocks to object storage (Amazon S3, Google Cloud Storage (GCS)). Querier joins many Prometheus servers. Compactor downsamples | Adds to existing Prometheus. Many components to run |
| **Grafana Mimir** | Prometheus sends with `remote_write`. Horizontally scalable, multi-tenant, object storage | Strong at large scale. More components to run. Fits a Grafana stack |
| **VictoriaMetrics** | Single binary or cluster. Accepts `remote_write`. Own query language MetricsQL (PromQL-compatible) | Low resource use and simple to run. Smaller ecosystem |
| **Managed** | Amazon Managed Service for Prometheus, Google Cloud Managed Service for Prometheus, Grafana Cloud | No servers to run. Usage-based pricing |

### kube-prometheus-stack
This Helm chart installs a full monitoring stack for Kubernetes. Many Amazon Elastic Kubernetes Service (EKS) and Google Kubernetes Engine (GKE) clusters use it or a managed equivalent.

- Contents: Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics, default dashboards and alert rules.
- Custom Resource Definitions (CRDs): `ServiceMonitor` and `PodMonitor` (what to scrape), `PrometheusRule` (recording and alert rules), `AlertmanagerConfig`.
- The Prometheus Operator selects these objects by label. A missing label (often `release: <helm-release>`) is a common reason that a `ServiceMonitor` is ignored.

## 3. PromQL Essentials

PromQL is the query language of Prometheus. Grafana, alert rules and many managed backends use it.

| Function | Use | Note |
|---|---|---|
| `rate(c[5m])` | Per-second average rate of a counter | Handles counter resets. Use a window of at least 4× the scrape interval |
| `irate(c[5m])` | Rate from the last two samples | Spiky. Use for fast graphs, not for alerts |
| `increase(c[1h])` | Total increase over the window | Equals `rate × window`. Result can be a non-integer |
| `sum by (x) (...)` | Aggregate and keep only label `x` | `without (x)` keeps all labels except `x` |
| `histogram_quantile(q, ...)` | Percentile from histogram buckets | Always keep `le` in the `by` clause |
| `avg_over_time(g[10m])` | Smooth a gauge | Also `max_over_time`, `min_over_time` |
| `absent(m)` | Returns 1 when a series is missing | Detects a dead exporter or a broken scrape |
| `predict_linear(g[6h], 4*3600)` | Linear forecast | "Disk full in 4 hours" alerts |

```promql
# Error ratio (5xx / all) per service
sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
/
sum by (service) (rate(http_requests_total[5m]))

# p99 latency per service (keep "le" in the aggregation)
histogram_quantile(0.99,
  sum by (service, le) (rate(http_request_duration_seconds_bucket[5m])))

# Errors in the last 24 hours
sum(increase(http_requests_total{code=~"5.."}[24h]))

# Disk will be full within 4 hours
predict_linear(node_filesystem_avail_bytes{fstype!="tmpfs"}[6h], 4*3600) < 0

# A scrape target is down
up{job="api"} == 0
```

- Common mistakes: `rate()` on a gauge, `sum()` before `rate()` (always rate first), averaging percentiles, and a window shorter than two scrapes.

## 4. Logs

A log is a timestamped record of one event. Logs give the details that metrics do not have. They are also the most expensive signal at scale, so control volume.

### Structured logging
- Write logs as JSON, one object per line, to stdout/stderr. Do not write free-text logs that you must parse with regex.
- Include these fields: `timestamp`, `level`, `service`, `env`, `message`, `trace_id`, `span_id`, and a request or tenant ID.
- Do not log secrets, tokens, passwords or full personal data. Mask them in the app or in the pipeline.
- Use levels correctly. Turn off `DEBUG` in production by default. Make the level changeable at runtime.

```json
{"timestamp":"2026-03-04T10:15:02Z","level":"error","service":"checkout","env":"prod","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"00f067aa0ba902b7","message":"payment provider timeout","provider":"psp-a","duration_ms":3012}
```

### Collectors and pipelines
A collector reads logs on each node, adds metadata and sends them to a backend. It usually runs as a DaemonSet.

| Collector | Strengths | Notes |
|---|---|---|
| **Fluent Bit** | Very small (C), fast, many outputs, standard on EKS | Limited transform logic. Lua for complex cases |
| **Vector** | Rust, fast, strong transform language (Vector Remap Language, VRL), disk buffers | One tool for logs and metrics |
| **OpenTelemetry (OTel) Collector** | One agent for logs, metrics and traces. Vendor-neutral (OpenTelemetry Protocol, OTLP) | Log support is newer than for traces |

- Add Kubernetes metadata (namespace, pod, labels) in the collector.
- Use disk buffers and backpressure. They prevent log loss when the backend is slow.
- Drop or sample noisy logs (health checks, debug) before they reach the backend. This is the cheapest cost control.

### Loki vs OpenSearch/ELK
| | Grafana Loki | OpenSearch / ELK |
|---|---|---|
| Index | Only labels. Log text is compressed chunks in object storage | Full-text inverted index on every field |
| Cost | Low storage and low ops cost | High: CPU, RAM and disk for indexes |
| Query speed | Fast on label filters. Slow for "grep everything" over long ranges | Fast full-text search and aggregations |
| Best for | Kubernetes app logs, debugging with trace IDs, cost-sensitive teams | Security analytics, search, ad-hoc analysis, compliance |
| Cardinality risk | High-cardinality labels break Loki. Keep labels few and bounded | Mapping explosion with many dynamic fields |

### Retention and cost
- Set retention per log type: debug and access logs for days, app logs for weeks, audit logs for the time the law requires.
- Move old data to cheaper tiers: hot → warm → cold → object storage (S3/GCS) → delete.
- Measure GB per day per service. Show the owners their cost. Teams then fix noisy logs.
- Turn repeated log lines into metrics (a counter) when you only need the count.

### OpenSearch/ELK ingestion tuning (short)
- **Bulk API**: send documents in batches, not one by one. Tune batch size by testing.
- **`refresh_interval`**: increase it (for example `30s`) for log indexes. Use `-1` during a large reload.
- **Replicas**: set `number_of_replicas` to 0 during an initial bulk load. Set it back after.
- **Shards**: avoid many small shards. Each shard uses heap. Use rollover to keep shards at a target size.
- **Lifecycle**: use Index State Management (ISM) in OpenSearch or Index Lifecycle Management (ILM) in Elasticsearch for rollover, warm tiers and delete.
- **Mappings**: set explicit mappings. Turn off dynamic mapping for unknown fields to prevent a mapping explosion.
- **Watch**: indexing latency, write thread pool rejections (`429`), Java Virtual Machine (JVM) heap pressure, and cluster status (red/yellow).

## 5. Traces and OpenTelemetry

A trace shows one request as it moves through many services. Each step is a span with a start time, a duration, attributes and a status. Traces find the slow or failing service in a microservice call chain.

### OpenTelemetry (OTel)
OpenTelemetry is the vendor-neutral standard for telemetry. It has APIs, Software Development Kits (SDKs), the OTLP wire protocol and the Collector.

- **SDK**: lives in the app. It creates spans, metrics and logs. Auto-instrumentation adds spans for HTTP, gRPC, database and queue clients without code changes.
- **Collector**: a separate process with a pipeline: **receivers → processors → exporters**.
- **Deployment patterns**: an agent (DaemonSet or sidecar) near the app, plus a gateway (Deployment) for central processing.
- **Benefit**: instrument once, then change the backend (Tempo, Jaeger, Datadog, X-Ray) by a Collector config change.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:
processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
  batch: {}
exporters:
  otlp:
    endpoint: tempo-distributor:4317
    tls:
      insecure: true
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp]
```

### Context propagation
Context propagation passes the trace ID from one service to the next. Without it, each service creates a separate, broken trace.

- The standard is World Wide Web Consortium (W3C) Trace Context. It uses the `traceparent` HTTP header: `00-<trace-id>-<parent-span-id>-<flags>`.
- `tracestate` carries vendor data. `baggage` carries user key-value pairs to all downstream services.
- For queues (Amazon Simple Queue Service (SQS), Kafka), put the context in message attributes or headers. Then the consumer continues the trace.
- Common break points: a proxy that drops headers, async jobs, thread pools, and old libraries that use B3 or vendor headers.

### Sampling: head vs tail
Sampling keeps only part of the traces. It controls cost.

| | Head sampling | Tail sampling |
|---|---|---|
| Decision time | At the first span, before the result is known | After the trace ends (Collector waits for all spans) |
| Where | SDK (for example `parentbased_traceidratio`) | OTel Collector `tail_sampling` processor |
| Keeps errors and slow traces? | No, only by chance | Yes, with policies (status = ERROR, latency > X) |
| Cost and complexity | Cheap and simple | Needs memory. All spans of a trace must reach the same Collector (use the load-balancing exporter by trace ID) |

- A common mix: head sampling at a low ratio for normal traffic, plus tail sampling that keeps 100% of errors and slow traces.
- Calculate span metrics before sampling. Then RED (Rate, Errors, Duration) metrics stay accurate when traces are sampled.

## 6. APM

Application Performance Monitoring (APM) is a product that joins traces, metrics, logs and profiles per service. It adds a service map, error tracking and code-level views.

### What APM adds over raw signals
- A service map from traces, and RED metrics per endpoint with no extra work.
- Error grouping with stack traces, and deploy markers ("errors started after version X").
- Slow database queries, external call breakdown, and profiles linked to spans.
- Real User Monitoring (RUM) and synthetic checks.

### Vendor vs open source
| Option | Strengths | Weaknesses |
|---|---|---|
| **Datadog** | Very complete, fast setup, strong UI and integrations | Cost grows fast with hosts, custom metrics and log volume. Lock-in to its agent features |
| **New Relic** | Full platform with APM, logs, infrastructure and browser monitoring | Usage-based pricing. Model the cost at your data volume |
| **Elastic APM** | Good if you already run Elasticsearch. Accepts OTel data | You run and tune the cluster yourself (unless you use Elastic Cloud) |
| **Open source (OTel + Prometheus/Mimir + Loki + Tempo + Grafana + Pyroscope)** | No license fees, no lock-in, full control | You run it. Needs platform team time. UI is less polished |

- **Trade-off**: a vendor costs money; open source costs engineering time. Compare the license cost with the cost of 1–2 engineers who run the stack.
- **Neutral path**: instrument with OpenTelemetry. Then you can change the backend later without code changes.
- **Cost controls on vendors**: limit custom metric tags, sample traces, exclude noisy logs, and set index retention per log type.

## 7. Methods: RED, USE, Four Golden Signals

These methods tell you what to measure first. They give each dashboard and alert a clear purpose.

| Method | For | Signals |
|---|---|---|
| **RED** | Request-driven services (APIs) | **R**ate, **E**rrors, **D**uration |
| **USE** | Resources (CPU, memory, disk, network, connection pools) | **U**tilization, **S**aturation, **E**rrors |
| **Four golden signals** (Google SRE book) | User-facing systems | Latency, Traffic, Errors, Saturation |

- Use RED (or golden signals) for alerts. They measure what users feel.
- Use USE to find the cause after an alert. For example, the CPU is saturated, or the database connection pool is full.
- Measure latency of successful and failed requests separately. Fast errors can hide slow success.
- Saturation is the "how full" signal: queue depth, thread pool use, memory pressure, PSI (Pressure Stall Information).

## 8. SLI, SLO, SLA and Error Budgets

These terms turn "is the service reliable?" into numbers. Teams use them to decide between new features and reliability work.

| Term | Meaning | Example |
|---|---|---|
| **SLI** (Service Level Indicator) | A measured ratio: good events / valid events | Share of requests with status < 500 and latency < 300 ms |
| **SLO** (Service Level Objective) | Internal target for the SLI over a window | 99.9% of requests are good over 30 days |
| **SLA** (Service Level Agreement) | Contract with customers, with penalties | 99.5% monthly uptime, else service credits |
| **Error budget** | 1 − SLO. The amount of failure that is allowed | 0.1% of requests in 30 days |

- Make the SLA looser than the SLO. The SLO then warns you before you break the contract.
- Measure the SLI as near to the user as possible: load balancer or API gateway, not the pod.
- Do not set 100%. Users cannot see the difference above a point, and each extra 9 costs a lot.

### Error budget in time (30-day window)
| SLO | Allowed bad time per 30 days |
|---|---|
| 99% | 7.2 hours |
| 99.5% | 3.6 hours |
| 99.9% | 43.2 minutes |
| 99.95% | 21.6 minutes |
| 99.99% | 4.32 minutes |

### Error budget policy
- Budget remains: ship features and take risks.
- Budget is used up: freeze risky releases and spend the time on reliability work until the budget recovers.
- The policy must be agreed in writing with product owners before an incident, not during it.

## 9. Burn-Rate Alerts

A burn rate is how fast the service uses its error budget. A burn rate of 1 uses the full budget in exactly the SLO window. A burn rate of 14.4 uses a 30-day budget in about 2 days.

- **Why**: an alert on "error ratio > 0.1% for 5 minutes" is noisy. An alert on the 30-day average is too slow. Burn-rate alerts are fast for big problems and quiet for short spikes.
- **Multiwindow**: each alert checks a long window and a short window. The long window proves the problem is significant. The short window proves it is still happening, so the alert resolves quickly after a fix.
- **Formula**: burn rate = budget share used × (SLO period ÷ long window). Threshold = burn rate × (1 − SLO).

### Standard thresholds (SLO period 30 days, from the Google SRE Workbook)
| Budget used | Long window | Short window | Burn rate | Action |
|---|---|---|---|---|
| 2% | 1h | 5m | 0.02 × 720 / 1 = **14.4** | Page |
| 5% | 6h | 30m | 0.05 × 720 / 6 = **6** | Page |
| 10% | 3d | 6h | 0.10 × 30 / 3 = **1** | Ticket |

### Example: SLO 99.9% availability over 30 days (error budget 0.001)

```yaml
groups:
  - name: api-slo-ratios
    rules:
      - record: job:slo_errors_per_request:ratio_rate5m
        expr: sum by (job) (rate(http_requests_total{job="api",code=~"5.."}[5m])) / sum by (job) (rate(http_requests_total{job="api"}[5m]))
      - record: job:slo_errors_per_request:ratio_rate30m
        expr: sum by (job) (rate(http_requests_total{job="api",code=~"5.."}[30m])) / sum by (job) (rate(http_requests_total{job="api"}[30m]))
      - record: job:slo_errors_per_request:ratio_rate1h
        expr: sum by (job) (rate(http_requests_total{job="api",code=~"5.."}[1h])) / sum by (job) (rate(http_requests_total{job="api"}[1h]))
      - record: job:slo_errors_per_request:ratio_rate6h
        expr: sum by (job) (rate(http_requests_total{job="api",code=~"5.."}[6h])) / sum by (job) (rate(http_requests_total{job="api"}[6h]))
      - record: job:slo_errors_per_request:ratio_rate3d
        expr: sum by (job) (rate(http_requests_total{job="api",code=~"5.."}[3d])) / sum by (job) (rate(http_requests_total{job="api"}[3d]))
  - name: api-slo-alerts
    rules:
      - alert: APIErrorBudgetBurnFast
        expr: |
          (
            job:slo_errors_per_request:ratio_rate1h{job="api"} > (14.4 * 0.001)
            and
            job:slo_errors_per_request:ratio_rate5m{job="api"} > (14.4 * 0.001)
          )
          or
          (
            job:slo_errors_per_request:ratio_rate6h{job="api"} > (6 * 0.001)
            and
            job:slo_errors_per_request:ratio_rate30m{job="api"} > (6 * 0.001)
          )
        labels:
          severity: critical
        annotations:
          summary: "API is burning its 30-day error budget fast"
          runbook_url: "https://runbooks.example.com/api/error-budget-burn"
      - alert: APIErrorBudgetBurnSlow
        expr: |
          job:slo_errors_per_request:ratio_rate3d{job="api"} > (1 * 0.001)
          and
          job:slo_errors_per_request:ratio_rate6h{job="api"} > (1 * 0.001)
        labels:
          severity: warning
        annotations:
          summary: "API error budget burn is slow but steady"
          runbook_url: "https://runbooks.example.com/api/error-budget-burn"
```

- A 3-day `rate()` over raw data is expensive. In production, build long windows from shorter recording rules, or use a tool that generates the rules (Sloth, Pyrra).
- Low-traffic services give noisy ratios. Add a minimum request count, or use synthetic traffic.

## 10. Alerting Design and Alertmanager

Each alert interrupts a person. A good alert is urgent, actionable and about user impact. Noisy alerts train people to ignore pages. Then they miss the real incident.

### Rules for good alerts
- **Alert on symptoms, not causes.** Page on "users get errors" (symptom). Do not page on "CPU is 90%" (possible cause). Show causes on dashboards.
- **Every page must be actionable.** If no person must act now, it is a ticket or a dashboard item, not a page.
- **Every alert has a runbook.** Put `runbook_url` in the annotations. The runbook says what the alert means, how to check it, and how to mitigate.
- **Every alert has an owner** (a team label) and a severity.
- **Use `for:`** (for example `for: 5m`) to ignore short spikes. Do not use it to hide a real flapping problem.
- **Page on SLO burn rate** for services that have SLOs. Keep cause-based alerts only for things that break without user symptoms first: disk filling, certificate expiry, backup failure.

### Alert severity levels
| Severity | Meaning | Delivery | Response time |
|---|---|---|---|
| `critical` | User impact now, or very soon | Page (for example PagerDuty) 24/7 | Minutes |
| `warning` | Problem that can wait for working hours | Ticket or team chat channel | Same or next business day |
| `info` | Context only | Dashboard or log. No notification | None |

- Alert severity is about the signal. Incident severity (section 12) is about business impact. A `critical` alert often opens an incident, and the Incident Commander sets the incident severity.

### Alertmanager
Alertmanager receives alerts from Prometheus. It groups, deduplicates, routes and silences them, then sends notifications.

- **Grouping** (`group_by`): one notification for many related alerts (for example, 50 pods of one service).
- **Inhibition**: a higher-level alert mutes lower-level alerts. Example: "cluster down" mutes "pod down" in the same cluster.
- **Silences**: mute alerts for a time window by matchers (planned maintenance). Always add an author, a comment and an end time.
- **Routing**: a tree of routes. The first match wins. Set `continue: true` to also check the next routes.

```yaml
route:
  receiver: default-slack
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: ['severity="critical"']
      receiver: pagerduty-oncall
    - matchers: ['severity="warning"']
      receiver: team-slack
      repeat_interval: 12h
    - matchers: ['alertname="Watchdog"']
      receiver: deadman-heartbeat
      group_interval: 1m
      repeat_interval: 1m

inhibit_rules:
  - source_matchers: ['alertname="ClusterUnreachable"']
    target_matchers: ['severity=~"warning|critical"']
    equal: ['cluster']
  - source_matchers: ['severity="critical"']
    target_matchers: ['severity="warning"']
    equal: ['alertname', 'service']

receivers:
  - name: default-slack
    slack_configs:
      - api_url_file: /etc/alertmanager/secrets/slack-url
        channel: '#alerts'
  - name: team-slack
    slack_configs:
      - api_url_file: /etc/alertmanager/secrets/slack-url
        channel: '#team-alerts'
  - name: pagerduty-oncall
    pagerduty_configs:
      - routing_key_file: /etc/alertmanager/secrets/pd-routing-key
  - name: deadman-heartbeat
    webhook_configs:
      - url: 'https://heartbeat.example.com/ping/alertmanager'
```

- **Dead man's switch**: the `Watchdog` alert always fires. An external service pages you if it stops. This proves the alert pipeline works.
- **Silence by command line**: `amtool silence add alertname="DiskPressure" cluster="prod-eu" --duration=2h --comment="node replacement"`.

### Alert fatigue metrics
Measure the alert system like any other system. Track these numbers per team and per alert.

| Metric | Healthy direction |
|---|---|
| Pages per on-call shift (and per night) | Low. Google SRE guidance: at most about 2 incidents per 12-hour shift |
| Share of pages that needed action | Near 100% |
| Alerts that auto-resolved before anyone acted | Low (these are noise) |
| Top 10 noisiest alerts | Fix or delete them first |
| MTTA (Mean Time To Acknowledge) | Stable and short |

### Weekly alert review
- Review all pages from the last week in a short meeting with the on-call engineer.
- For each alert, decide: keep, tune the threshold or `for:`, change to a ticket, or delete.
- Delete alerts that nobody acted on for a long time.
- Track each decision as a ticket with an owner.

## 11. Dashboards

A dashboard helps a person answer one question fast. Too many unclear dashboards slow down an incident.

- **One main dashboard per service.** The service team owns it and keeps it in Git (dashboards as code: Grafana provisioning, Jsonnet, Terraform).
- **Top-down layout**: SLO and error budget at the top. Then RED metrics per endpoint. Then dependencies (database, cache, queues, external APIs). Then resources (USE) at the bottom.
- **Overview dashboard**: one row per service with SLO status. On-call engineers start here.
- Add template variables (`cluster`, `namespace`, `service`) instead of copies for each environment.
- Add deploy and config change annotations. Many incidents start with a change.
- Link each alert to its dashboard panel and runbook.

## 12. Incident Response

An incident is an unplanned event that reduces the service for users or puts it at risk. A clear process makes the response fast and calm. The first goal is to stop user impact. The root cause comes later.

### Support levels (a typical model)
| Level | Who | Duties |
|---|---|---|
| **L1** | Service desk, NOC (Network Operations Center), or automated triage | Receive reports and alerts, check known issues, run simple runbook steps, escalate to L2 |
| **L2** | On-call DevOps/SRE engineer | Investigate the platform and infrastructure, mitigate, coordinate, escalate to L3 or providers |
| **L3** | Service owners and senior engineers, vendor engineering | Deep fixes in code, data or architecture |

### L2 on-call duties
- Acknowledge pages within the agreed time (for example 5 minutes for `critical`). Assess the impact.
- Declare an incident with a severity when users are affected.
- Mitigate with known safe actions: rollback, scale out, failover, feature flag off, traffic shift.
- Escalate to L3 owners, other teams or cloud providers early when it is outside your control.
- Keep the incident channel and status updates current. Hand off open issues at the end of the shift.
- Start the postmortem and open follow-up tickets.

### Incident severity (SEV) levels
| Level | Example | Response |
|---|---|---|
| **SEV1** | Full outage, data loss, security breach, all customers affected | All needed responders, Incident Commander, public status page, updates every 30 min, executives informed |
| **SEV2** | Major feature down or strong degradation for many users | Incident Commander, on-call and owners, status page, updates every 30–60 min |
| **SEV3** | Minor feature degraded, workaround exists | On-call handles it in working hours |
| **SEV4** | Small issue, no user impact | Normal ticket |

- When you are not sure, declare a higher severity. It is easy to lower it later.

### Roles
| Role | Duties |
|---|---|
| **Incident Commander (IC)** | Leads. Sets priorities, assigns tasks, decides. Does not debug. |
| **Communications lead** | Writes status updates for stakeholders and customers. Protects responders from questions. |
| **Scribe** | Records the timeline: times, actions, decisions, findings. |
| **Operations / subject-matter experts** | Investigate and run the fixes. |

- In a small incident, one person can have all roles. In SEV1, separate them.

### First 15 minutes checklist
1. Acknowledge the page.
2. Check the impact: who is affected, how many, since when.
3. Open the SLO overview and service dashboard.
4. Declare an incident and set a severity.
5. Open an incident channel and a video bridge.
6. Assign the IC, communications and scribe roles.
7. Ask: "What changed?" Check deploys, config, feature flags, infrastructure and provider status pages.
8. Mitigate first: roll back, fail over, scale, or turn off the feature.
9. Send the first status update within 15 minutes.
10. Escalate if no progress after a set time (for example 30 minutes for SEV1).

### Mitigate first, then root cause
- Restore service with the fastest safe action. A rollback is usually faster than a forward fix.
- Collect evidence before you destroy it: logs, heap dumps, the pod spec, a disk snapshot. Cordon a node instead of deleting it.
- Find the root cause after the service is stable, in the postmortem.

### Communication templates
Send updates on a fixed schedule, even when there is no news. Say what you know, what you do, and when the next update comes.

```text
[INVESTIGATING] SEV2 - Checkout errors - 10:12 UTC
Impact: About 20% of checkout requests fail in EU. Other regions are normal.
Current action: We are investigating. A deploy at 09:58 is the first suspect.
Next update: 10:42 UTC or earlier.
IC: <name>  Channel: #inc-2026-0304-checkout

[MITIGATED] SEV2 - Checkout errors - 10:35 UTC
Impact: Errors stopped at 10:31 UTC after rollback of checkout v2.14.0.
Current action: We monitor the service. Root cause analysis continues.
Next update: 11:30 UTC or when resolved.

[RESOLVED] SEV2 - Checkout errors - 11:30 UTC
Duration: 09:58-10:31 UTC (33 minutes). About 20% of EU checkout requests failed.
Cause (preliminary): A configuration change in v2.14.0 reduced the payment client timeout.
Next steps: Postmortem by <date>. Link: <postmortem-url>
```

### Escalation to external providers (AWS, GCP, Cloudflare, Hetzner)
- Check the provider status page and your account health dashboard first (AWS Health Dashboard, Google Cloud Service Health, Cloudflare Status).
- Open a support case with the right severity. Your support plan sets the maximum case severity and the response time.
- Include: account or project ID, region or zone, resource IDs, start time in UTC, impact, request IDs, and what you already tried.
- Do not wait for the provider. Mitigate on your side: fail over to another region or zone, route traffic away, or use a different provider.
- Record the case ID and the provider's answers in the incident timeline.

## 13. Postmortems

A postmortem is a written review after an incident. It explains what happened, why, and what you change so it does not happen again. Without tracked actions, the same incident returns.

### Blameless culture
- Focus on systems and processes, not on people. Ask "why did the system let this happen?", not "who did it?".
- People then report errors openly. Hidden errors cause bigger incidents later.
- Blameless does not mean no accountability. Teams own the action items.

### Postmortem structure
1. Summary: what happened, impact, duration, severity.
2. Impact: users, requests, revenue, SLO budget used.
3. Timeline in UTC: detection, escalation, mitigation, resolution.
4. Root cause and contributing factors.
5. Detection: how we found out. Did an alert fire, or did a customer tell us?
6. What went well, what went badly, where we were lucky.
7. Action items with owner, priority and due date.

### 5 whys vs contributing factors
| | 5 whys | Contributing factors |
|---|---|---|
| Method | Ask "why?" again and again to find one root cause | List all conditions that made the incident possible or worse |
| Strength | Simple and fast | Fits complex systems, where failures have many causes |
| Risk | Stops at one cause or at "human error" | Can become a long list with no priority |

- Use 5 whys for a quick start. Then list contributing factors in technical, process and detection areas.

### Action items that are tracked
- Each action item is a ticket in the normal backlog, with one owner and a due date.
- Prefer actions that prevent or detect the problem: automation, guardrails, tests, alerts. Avoid weak actions like "be more careful".
- Review open postmortem actions weekly or monthly. Report the completion rate.
- Share postmortems widely. Look for patterns across many incidents (for example, "40% of incidents start with a config change").

## 14. On-Call Health

On-call must be sustainable. Tired engineers make mistakes and leave the team.

### Rotation and handoffs
- Have at least 6–8 engineers per rotation for 24/7 on-call (Google SRE guidance), or use a follow-the-sun model across time zones.
- Have a primary and a secondary on-call engineer.
- Do a written handoff at each shift change: open incidents, silences, risky changes in progress, and noisy alerts.
- Compensate on-call time and give rest after a bad night.

### Toil reduction
Toil is manual, repetitive and automatable work that grows with the service. It has no lasting value.

- Measure toil. Google SRE guidance: keep toil below 50% of SRE time.
- Automate frequent runbook steps. Then make them self-healing where it is safe.
- Fix the top sources of pages each sprint.
- Track on-call metrics: pages per shift, pages at night, MTTA, MTTR (Mean Time To Restore), and toil hours.

## 15. Troubleshooting Quick Reference

| Symptom | Check first |
|---|---|
| Prometheus out of memory (OOM) or slow | Cardinality (`prometheus_tsdb_head_series`), new labels, expensive queries without recording rules |
| `ServiceMonitor` scrapes nothing | Label selector of the Prometheus custom resource, port name in the Service, namespace selector, the `/targets` page |
| Alert never fires | Rule syntax with `promtool check rules`, `for:` too long, labels do not match the route, inhibited or silenced |
| Too many notifications | `group_by` too detailed, `repeat_interval` too short, missing inhibition |
| Gaps in logs | Collector buffer full, backend `429` rejections, multiline parsing, log rotation |
| Traces broken into pieces | Missing context propagation at a proxy, queue or async job |
| Tail sampling drops spans | Spans of one trace go to different Collectors. Use the load-balancing exporter |
| OpenSearch cluster yellow/red | Unassigned shards (`GET _cluster/allocation/explain`), disk watermark, node down |

```bash
promtool check rules rules.yaml
promtool check config prometheus.yml
amtool check-config alertmanager.yml
amtool alert query --alertmanager.url=http://localhost:9093
kubectl -n monitoring port-forward svc/prometheus-operated 9090
curl -s localhost:9090/api/v1/status/tsdb | jq '.data.seriesCountByMetricName[:10]'
```

## 16. Interview Questions

**Q: You are paged at 3 a.m. for high latency on an API. Walk through it.**
A: Acknowledge the page and open the runbook. Check impact first: the SLO dashboard, which endpoints, which regions, what share of users. Declare an incident if users are affected. Ask what changed: deploys, config, feature flags, traffic, provider status. Go top-down: RED metrics, then dependencies (database, cache, external APIs), then saturation (CPU throttling, connection pools, queue depth). Click an exemplar to read a slow trace and see which span is slow. Mitigate before root cause: roll back, scale out, shed load, or fail over. Escalate to the owner or provider if it is outside your control. Write the timeline and hand off with a postmortem ticket.

**Q: The team gets too many alerts. How do you fix it?**
A: Measure first: pages per shift, share that needed action, top 10 noisy alerts. Delete alerts that nobody acts on. Move cause-based alerts (CPU, memory) to dashboards or tickets. Page only on user symptoms, best as SLO burn-rate alerts. Fix Alertmanager: better `group_by`, inhibition rules, longer `repeat_interval`. Add `for:` to stop flapping. Require a runbook and an owner for each page. Hold a weekly alert review so the noise does not come back. The trade-off is a small risk of missing a cause before it becomes a symptom. Cover this with tickets for slow problems.

**Q: Design SLOs for a public API.**
A: Start with user journeys, not with infrastructure. Define two SLIs: availability (share of requests without a 5xx) and latency (share of requests faster than a threshold, for example 300 ms). Measure at the load balancer or gateway. Exclude invalid traffic like 4xx from clients. Pick targets from history and business needs, for example 99.9% over 30 days. Each extra 9 costs much more. Set the SLA looser than the SLO. Write an error budget policy with product owners. Alert with multiwindow multi-burn-rate rules: page at 14.4× and 6×, ticket at 1×. Review the targets each quarter.

**Q: How do you turn an incident into lasting improvements?**
A: Write a blameless postmortem within a few days. Include the timeline, impact, contributing factors and detection gaps. Make action items specific, with an owner, a priority and a due date. Put them in the normal backlog, not in a document. Prefer automation and guardrails over "be careful". Track completion and report it. Look for patterns across incidents, for example many incidents from config changes. Then fix the class of problem (for example, canary deploys for config). Update runbooks, alerts and dashboards with what you learned.

**Q: Prometheus memory doubled overnight. What do you do?**
A: Suspect cardinality. Check `prometheus_tsdb_head_series` and the TSDB status API for the top metrics and labels. Find the new label, often a user ID, a pod name in a long-lived metric, or a raw URL path. Drop or relabel it with `metric_relabel_configs`, or set `sample_limit` on the job. Fix the code to use a route template. Add an alert on series growth.

**Q: Loki or OpenSearch for logs? What are the trade-offs?**
A: Loki indexes only labels and keeps logs in object storage, so it is cheap and simple to run. It is slow for full-text search over long periods. OpenSearch indexes everything, so search and aggregations are fast, but it needs much more CPU, RAM, disk and tuning. For Kubernetes app logs with trace IDs, Loki is often enough. For security analytics or heavy ad-hoc search, use OpenSearch. Many teams use both, with a short retention in OpenSearch.

**Q: Head sampling or tail sampling for traces?**
A: Head sampling is cheap and simple, but it drops most errors and slow requests by chance. Tail sampling decides after the trace ends, so you keep all errors and slow traces. It needs Collector memory and routing of all spans of one trace to one Collector. A common design is a low head-sampling ratio plus tail-sampling rules for errors and latency. Generate RED metrics before sampling so they stay accurate.

**Q: How do you escalate to a cloud provider during an outage?**
A: Check the provider status page and your account health dashboard. Open a support case at the highest severity your plan allows. Give the account ID, region, resource IDs, UTC times, request IDs, impact and what you tried. Do not wait for the answer: fail over, route around, or degrade features. Record the case ID in the timeline, and include the provider in the postmortem.

## 17. Glossary

- **Actionable alert**: an alert that needs a human action now. If no action is needed, it is not a page.
- **Alert fatigue**: people ignore alerts because there are too many false or unimportant ones.
- **Burn rate**: how fast a service uses its error budget, relative to the SLO window. 1 = the budget lasts exactly the window.
- **Cardinality**: the number of unique time series (metric name plus label combinations).
- **Context propagation**: passing trace context (trace ID, span ID) between services in headers or message attributes.
- **Contributing factor**: one of the conditions that made an incident possible or worse.
- **Dead man's switch**: an alert that always fires. If it stops, the alert pipeline is broken.
- **SLI / SLO / SLA**: the measured indicator / the internal target / the contract with customers.
- **Error budget**: 1 − SLO. The amount of failure allowed in the SLO window.
- **Exemplar**: a sample trace ID stored with a metric data point. It links a metric to a trace.
- **Inhibition**: an Alertmanager rule that mutes some alerts while another alert fires.
- **MTTA / MTTR**: Mean Time To Acknowledge / Mean Time To Restore (or Recover).
- **OTLP**: OpenTelemetry Protocol. The standard wire format for sending telemetry.
- **Recording rule**: a Prometheus rule that saves a query result as a new series.
- **Runbook**: a document with the steps to check and mitigate a specific alert.
- **Saturation**: how full a resource is (queue depth, pool use, memory pressure).
- **Span**: one timed operation inside a trace.
- **Symptom alert**: an alert on what users feel (errors, latency). A cause alert is on an internal reason (CPU, disk).
- **Tail sampling**: the decision to keep a trace after it ends, based on its result.
- **Toil**: manual, repetitive, automatable work with no lasting value.
- **W3C Trace Context**: the standard HTTP headers (`traceparent`, `tracestate`) for trace propagation.
