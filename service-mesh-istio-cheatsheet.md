# Service Mesh / Istio Interview Cheatsheet (Staff DevOps/SRE)

This sheet explains what a service mesh does and how Istio works. It is for interview preparation. It also compares Istio with Linkerd, Cilium Service Mesh and Consul where the difference is important. Terms are explained in the glossary at the end.

---

## Contents

1. [What Is a Service Mesh (and When Do You Need One)](#1-what-is-a-service-mesh-and-when-do-you-need-one)
2. [Istio Architecture](#2-istio-architecture)
3. [Istio CRDs — What to Know Well](#3-istio-crds--what-to-know-well)
4. [Sidecar Injection](#4-sidecar-injection)
5. [mTLS & Identity](#5-mtls--identity)
6. [Traffic Management Patterns](#6-traffic-management-patterns)
7. [Gateways (North-South Traffic)](#7-gateways-north-south-traffic)
8. [Observability](#8-observability)
9. [Performance & Resource Overhead](#9-performance--resource-overhead)
10. [Mesh Comparison (Staff-level, short)](#10-mesh-comparison-staff-level-short)
11. [Operations](#11-operations)
12. [Common Failure Modes](#12-common-failure-modes)
13. [Staff-level Probing Questions](#13-staff-level-probing-questions)
14. [Quick Reference — Ports](#14-quick-reference--ports)
15. [Glossary](#15-glossary)

---

## 1. What Is a Service Mesh (and When Do You Need One)

A service mesh moves **common Layer 4 and Layer 7 (L4/L7) network functions out of application code** and into the infrastructure. Examples are mutual TLS (mTLS), retries, timeouts, traffic shaping, observability and authorization.

How it works: a **sidecar proxy** (or an extended Berkeley Packet Filter (eBPF) or node agent) intercepts all pod traffic. A **control plane** sends configuration to all proxies.

### Signs that you need a mesh
- You have dozens of microservices or more, and you need mTLS everywhere (zero trust).
- You must shift traffic (canary, blue/green, mirror) without a new deployment.
- You need L7 authorization based on service identity, not only on IP or pod.
- You need the same golden signals for services in different languages (Java/Go/Python/Node).

### Signs that you **do not** need one
- You have only a few services. An SDK or an API gateway costs less. (SDK: software development kit.)
- Your team cannot operate a mesh. Mesh failures are hard to debug, and control-plane outages spread.
- The path is sensitive to latency. Each sidecar hop adds about 1–3 ms at p99.

### Alternatives that solve **part** of the problem
- **API gateway** (Kong, Ambassador, Gloo): north-south traffic only.
- **NetworkPolicy + CoreDNS**: L3/L4 segmentation.
- **eBPF Container Network Interface (CNI) plugin with L7** (Cilium without mesh mode): some L7 visibility and policy, without sidecars.

---

## 2. Istio Architecture

Istio has a control plane (istiod) and a data plane (Envoy proxies). istiod tells each proxy how to route and secure traffic.

### Modern Istio (1.5+, unified control plane)

```
                 ┌─────────────── Control Plane ───────────────┐
                 │  istiod: Pilot + Citadel + Galley + Sidecar │
                 │         Injector merged into ONE binary     │
                 └──────────────────┬──────────────────────────┘
                                    │ xDS (gRPC) push
         ┌──────────────────────────┼──────────────────────────┐
         ▼                          ▼                          ▼
   ┌──────────┐                ┌──────────┐               ┌──────────┐
   │ Envoy    │   ◀── mTLS ──▶ │ Envoy    │ ◀── mTLS ──▶  │ Envoy    │
   │ sidecar  │                │ sidecar  │               │ sidecar  │
   └────┬─────┘                └────┬─────┘               └────┬─────┘
        │                           │                          │
     app:8080                    app:8080                    app:8080
```

### istiod responsibilities
- **Pilot**: converts Istio Custom Resource Definitions (CRDs) into Envoy xDS configuration. xDS is the family of Envoy discovery APIs. It sends this configuration to all sidecars.
- **Citadel**: issues workload certificates in SPIFFE (Secure Production Identity Framework for Everyone) format. These certificates are SVIDs (SPIFFE Verifiable Identity Documents). It rotates them about every 24h.
- **Galley**: validates and distributes configuration.
- **Sidecar injector**: a mutating admission webhook. It adds the `istio-proxy` container to pods.

### Data plane = Envoy
- Envoy is an L7 proxy written in C++. The **xDS APIs** configure it at runtime: LDS (listeners), RDS (routes), CDS (clusters), EDS (endpoints), SDS (secrets).
- An init container adds `iptables` rules. These rules send all pod traffic through Envoy (transparent interception).
- Each sidecar is a full Envoy instance. It uses about 50–100 MB RAM and about 50m CPU when idle.

### Ambient Mode (GA Nov 2024)
**Ambient mode is Istio without sidecars.** It has two layers:
- **ztunnel** (one per node, as a DaemonSet): handles L4 — mTLS, identity, simple authorization. It is written in Rust.
- **waypoint proxy** (an Envoy Deployment per namespace or per service account): handles L7. Deploy it only if you need L7 features.

Benefits:
- No sidecar injection. Pods do not restart when you add them to the mesh or remove them.
- Much lower resource use for workloads that need only L4.
- Apps do not share memory and CPU limits with the proxy.

Trade-offs:
- It is newer, and fewer teams run it in production.
- L7 features (retries, fault injection) need a waypoint.
- Some advanced Envoy features (WebAssembly (WASM) filters, some protocols) are still easier with sidecars.

---

## 3. Istio CRDs — What to Know Well

You configure Istio with CRDs. Interviewers expect you to know what each one does and its main fields.

### Traffic management

| CRD | Purpose | Key fields |
|---|---|---|
| **VirtualService** | L7 routing rules (how traffic is matched and sent) | `hosts`, `http`, `match`, `route.destination`, `weight`, `retries`, `timeout`, `fault`, `mirror` |
| **DestinationRule** | Policies applied **after** routing (per destination) | `host`, `subsets` (label selectors), `trafficPolicy` (loadBalancer, connectionPool, outlierDetection, tls) |
| **Gateway** | Edge configuration: binds Envoy to ports on an ingress or egress gateway | `selector`, `servers.port`, `servers.hosts`, `tls` |
| **ServiceEntry** | Adds an external service to the mesh registry | `hosts`, `ports`, `resolution`, `location` (MESH_INTERNAL vs MESH_EXTERNAL) |
| **Sidecar** | Limits what a sidecar knows about (smaller xDS configuration) | `egress.hosts`, `ingress` |
| **WorkloadEntry** | Adds a non-Kubernetes workload (VM) to the mesh | `address`, `labels`, `serviceAccount` |

### Security

| CRD | Purpose |
|---|---|
| **PeerAuthentication** | Sets the mTLS mode (STRICT / PERMISSIVE / DISABLE) for a namespace or a workload |
| **RequestAuthentication** | Validates JSON Web Tokens (JWTs) on inbound requests |
| **AuthorizationPolicy** | L7 authorization: who can call what, with which method/path/header/JWT claim |

### Telemetry

| CRD | Purpose |
|---|---|
| **Telemetry** | Overrides per workload or namespace for metrics, access logs and tracing (sampling rate, custom dimensions) |

### Minimal example: canary 10%

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: reviews }
spec:
  host: reviews
  subsets:
    - name: v1
      labels: { version: v1 }
    - name: v2
      labels: { version: v2 }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: reviews }
spec:
  hosts: [reviews]
  http:
    - route:
        - destination: { host: reviews, subset: v1 }
          weight: 90
        - destination: { host: reviews, subset: v2 }
          weight: 10
```

---

## 4. Sidecar Injection

Injection adds the Envoy sidecar to each pod automatically. If injection fails, the pod is not in the mesh.

### How it works
1. Label the namespace: `istio-injection=enabled` (or use a revision tag `istio.io/rev=<rev>`).
2. The mutating webhook `sidecar-injector.istio.io` intercepts pod creation.
3. The webhook changes the pod spec:
   - It adds the `istio-init` init container. This container sets `iptables` rules that send traffic to ports `15001` (outbound) and `15006` (inbound).
   - It adds the `istio-proxy` sidecar container (Envoy + pilot-agent).
   - It projects the service account (SA) token. This token is the source of the SPIFFE identity.

### Troubleshooting injection
```bash
# Is the namespace labeled?
kubectl get ns <ns> --show-labels

# Was the pod actually injected? (should have 2/2 containers)
kubectl get pod <pod> -n <ns>

# Inspect the injected config
kubectl get pod <pod> -n <ns> -o yaml | grep -A5 istio-proxy

# Skip injection for a specific pod
metadata:
  annotations:
    sidecar.istio.io/inject: "false"
```

### Revision-based upgrades (canary control plane)
- Install the new istiod next to the old one: `istioctl install --revision=1-22`.
- Label namespaces with the new revision: `istio.io/rev=1-22`.
- Restart workloads to get the new sidecar version.
- Uninstall the old revision when you are done: `istioctl uninstall --revision=1-21`.

**Do not use `istio-injection=enabled` and a revision label together.** The label without a revision takes priority.

---

## 5. mTLS & Identity

Istio gives every workload a cryptographic identity. Sidecars use it for mTLS, and policies use it to allow or deny calls.

### SPIFFE identities
- Every workload gets an identity in this form: `spiffe://<trust-domain>/ns/<ns>/sa/<sa-name>`.
- The identity comes from the pod's **ServiceAccount**. It is bound to a short-lived certificate that istiod's certificate authority (CA) issues.
- **AuthorizationPolicies match on this identity**, not on the pod IP and not on labels.

### PeerAuthentication modes
| Mode | Behavior |
|---|---|
| **STRICT** | Accepts only mTLS; rejects plaintext |
| **PERMISSIVE** | Accepts both mTLS and plaintext (the default; good for migration) |
| **DISABLE** | No mTLS — plaintext only |

Scope: the whole mesh (in `istio-system`), one namespace, or one workload (with a selector).

### Migration pattern (plaintext to mTLS)
1. Install Istio and inject sidecars. The default is PERMISSIVE, so nothing breaks.
2. Make sure that mTLS is used between injected pods (Kiali, `istioctl x authz`).
3. Add `PeerAuthentication: STRICT` to one namespace at a time.
4. Look for callers without a sidecar: external systems, pods without the label, health checkers.
5. Set STRICT for the whole mesh last.

### AuthorizationPolicy example

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: allow-frontend, namespace: prod }
spec:
  selector:
    matchLabels: { app: api }
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/prod/sa/frontend"]
      to:
        - operation:
            methods: [GET, POST]
            paths: [/v1/*]
```

Istio evaluates policies in this order: CUSTOM, then DENY, then ALLOW. A matching DENY always wins over ALLOW. ALLOW rules are **additive**. If at least one ALLOW policy applies to a workload and no ALLOW rule matches, Istio denies the request. If no ALLOW policy applies, Istio allows the request.

---

## 6. Traffic Management Patterns

These patterns change how requests flow between services without a change to the application code.

### Canary deployment (weighted routing)
Use a VirtualService with two subsets. Shift the weight over time. See the example in section 3.

### Header-based routing (dark launch / selected users)
```yaml
http:
  - match:
      - headers:
          x-debug-user: { exact: "true" }
    route:
      - destination: { host: reviews, subset: v2 }
  - route:
      - destination: { host: reviews, subset: v1 }
```

### Retries & timeouts
```yaml
http:
  - route:
      - destination: { host: api }
    timeout: 10s
    retries:
      attempts: 3
      perTryTimeout: 2s
      retryOn: 5xx,reset,connect-failure,refused-stream
```
**Risk of a retry storm**: retries multiply across clients and call chains. Keep `perTryTimeout` short and `attempts` low (2–3). Retry only **idempotent** methods.

### Circuit breaker / outlier detection (DestinationRule)
```yaml
trafficPolicy:
  connectionPool:
    tcp: { maxConnections: 100 }
    http:
      http2MaxRequests: 1000
      maxRequestsPerConnection: 10
  outlierDetection:
    consecutive5xxErrors: 5
    interval: 10s
    baseEjectionTime: 30s
    maxEjectionPercent: 50
```
Envoy temporarily removes unhealthy endpoints from the load-balancing pool. This decreases latency, because requests do not go to dead instances.

### Fault injection (chaos testing)
```yaml
http:
  - fault:
      delay: { percentage: { value: 10 }, fixedDelay: 5s }
      abort: { percentage: { value: 5 }, httpStatus: 500 }
    route:
      - destination: { host: reviews }
```

### Traffic mirroring (shadow traffic)
```yaml
http:
  - route:
      - destination: { host: reviews, subset: v1 }
    mirror: { host: reviews, subset: v2 }
    mirrorPercentage: { value: 100 }
```
v2 gets a copy of the requests, but Envoy discards its responses. Use this to test new code with real traffic. Users are not affected.

### Locality / zone-aware load balancing
```yaml
trafficPolicy:
  loadBalancer:
    localityLbSetting:
      enabled: true
      distribute:
        - from: us-east-1/us-east-1a/*
          to: { "us-east-1/us-east-1a/*": 80, "us-east-1/us-east-1b/*": 20 }
```
This decreases the cost of traffic between Availability Zones (AZs). Use it with Envoy's health-based failover for resilience.

---

## 7. Gateways (North-South Traffic)

A gateway is an Envoy at the edge of the mesh. It controls traffic that enters the mesh (ingress) or leaves it (egress).

### Istio ingress gateway
It is an Envoy pod with the label `istio: ingressgateway`, at the edge of the mesh. A cloud load balancer (NLB/ALB) sends traffic to it.

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata: { name: my-gw, namespace: istio-system }
spec:
  selector: { istio: ingressgateway }
  servers:
    - port: { number: 443, name: https, protocol: HTTPS }
      hosts: ["api.example.com"]
      tls:
        mode: SIMPLE
        credentialName: api-tls   # refers to a K8s TLS Secret
---
apiVersion: networking.istio.io/v1
kind: VirtualService
spec:
  hosts: ["api.example.com"]
  gateways: [my-gw]
  http:
    - route:
        - destination: { host: api.prod.svc.cluster.local }
```

### Gateway API (the Kubernetes-native successor)
- Istio supports the Kubernetes Gateway API (`gateway.networking.k8s.io`) and also its own Gateway CRD.
- Gateway API works across meshes and ingress controllers. Istio-specific features still need `VirtualService` or extension points.
- For new installs: think about Gateway API for north-south traffic, and keep VirtualService for east-west traffic.

### Egress gateway
An egress gateway sends outbound traffic (to external APIs) through a dedicated Envoy. Use it for:
- Central audit and logging of external calls.
- A fixed source IP (some external APIs accept only allowlisted source IPs).
- Compliance: one clear control point for all outbound traffic.

It needs the `REGISTRY_ONLY` outbound traffic policy and a `ServiceEntry` for every external host. It is a lot of operational work. Most teams do not use it unless compliance requires it.

---

## 8. Observability

Istio automatically creates metrics, logs and traces for every call between services. Metrics need no change to the application code. Tracing needs a small change (see below).

### Metrics (Prometheus)
`istio_requests_total`, `istio_request_duration_milliseconds`, `istio_request_bytes`, `istio_response_bytes`, and the TCP equivalents.

Labels: `source_workload`, `destination_service`, `response_code`, `reporter` (source/destination), `connection_security_policy` (mTLS or not), and others.

From these metrics you get **RED metrics (Rate/Errors/Duration)** for every service.

### Access logs (Envoy)
Enable them with the `Telemetry` CRD. They are off by default, because they are expensive in large meshes.

### Distributed tracing
- Envoy takes part in tracing. It propagates **B3 or W3C traceparent** headers.
- **Apps must still propagate the headers** on their downstream calls. Istio cannot know which inbound request caused which outbound call.
- The default sampling rate is usually 1%. Change it with the `Telemetry` CRD or the mesh config.
- Backends: Jaeger, Zipkin, Tempo, Lightstep. Istio exports traces through OpenTelemetry.

### Dashboards
- **Kiali**: service graph, animated traffic flow, mTLS status, configuration validation. It is good to show in an interview.
- **Grafana**: ready-made Istio dashboards (`istio-mesh`, `istio-service`, `istio-workload`).

---

## 9. Performance & Resource Overhead

A mesh adds latency and uses CPU and memory. Know the approximate costs and how to decrease them at scale.

| Dimension | Typical cost |
|---|---|
| Latency per hop | ~1–3 ms p99 (sidecar in, out) |
| Sidecar memory | ~40–100 MB per pod |
| Sidecar CPU | ~50m idle; increases with requests per second (RPS) |
| Control plane (istiod) | 1–2 GB, ~1 CPU per ~1000 sidecars |

### Scale tuning
- Use the **`Sidecar` CRD** to limit what each sidecar sees. In large meshes, this makes the xDS configuration much smaller.
  ```yaml
  apiVersion: networking.istio.io/v1
  kind: Sidecar
  metadata: { name: default, namespace: prod }
  spec:
    egress:
      - hosts: ["./*", "istio-system/*"]
  ```
  Without it, every sidecar gets the configuration for every Service in the cluster.
- **Discovery selectors**: limit istiod to specific namespaces.
- **Scale istiod horizontally**: it is a Deployment, so you can add replicas. Each sidecar connects to one replica, so the push load is spread across replicas.
- **Ambient mode**: removes the per-pod Envoy cost completely for workloads that need only L4.

---

## 10. Mesh Comparison (Staff-level, short)

Several meshes exist. They differ in data plane, complexity and features.

| | **Istio** | **Linkerd** | **Cilium Service Mesh** | **Consul Connect** |
|---|---|---|---|---|
| Data plane | Envoy (C++) sidecar or ambient ztunnel+waypoint | linkerd2-proxy (Rust) sidecar | eBPF + optional Envoy | Envoy sidecar |
| Complexity | High; many features | Low; opinionated | Low (L4), moderate (L7 via Envoy) | Moderate; multi-platform |
| mTLS | SPIFFE | Automatic, simple | Built-in | Built-in, certificates from the Consul CA |
| L7 features | Extensive | Basic | Through Envoy integration | Through Envoy |
| Multi-cluster | Strong (primary-remote, multi-primary) | Yes (multicluster extension) | Cluster mesh | Federation |
| VM / non-K8s | Yes (WorkloadEntry) | Yes (since 2.15, mesh expansion) | No | Yes (first-class) |
| CNCF status | Graduated | Graduated | Graduated (Cilium) | Not CNCF |

**When to select which mesh:**
- **Linkerd**: you want mTLS, retries and golden signals with little operational work. Select it by default if you do not need the Istio feature set.
- **Istio**: you need fine traffic control, multi-cluster, JWT authorization, VM integration, or you already use Envoy at the edge.
- **Cilium Service Mesh**: you already run Cilium CNI and want mTLS/L4 without the cost of sidecars. Its L7 features are still developing.
- **Consul**: mixed infrastructure (VMs + Kubernetes + other platforms), or you already use the HashiCorp tools.

---

## 11. Operations

This section gives the install commands, the daily debugging commands, and a safe upgrade procedure.

### Installation
```bash
# istioctl profile-based install
istioctl install --set profile=default
# Profiles: default, demo, minimal, ambient, empty, preview, openshift

# Or the operator / Helm — Helm is recommended for GitOps
helm install istio-base istio/base -n istio-system --create-namespace
helm install istiod istio/istiod -n istio-system
helm install istio-ingress istio/gateway -n istio-ingress --create-namespace
```
Note: Istio deprecated the in-cluster operator in 1.23 and removed it in 1.24. Use `istioctl` or Helm.

### Everyday debugging commands
```bash
# Mesh-wide analysis (config validity, common mistakes)
istioctl analyze -A

# What config is Envoy actually running?
istioctl proxy-config listeners <pod> -n <ns>
istioctl proxy-config routes <pod> -n <ns>
istioctl proxy-config clusters <pod> -n <ns>
istioctl proxy-config endpoints <pod> -n <ns>
istioctl proxy-config secret <pod> -n <ns>         # certs / SDS

# Is this sidecar in sync with istiod?
istioctl proxy-status
# Output: SDS / CDS / LDS / EDS / RDS status per proxy

# Dump full Envoy config for deep dives
kubectl exec <pod> -c istio-proxy -- pilot-agent request GET config_dump

# Envoy stats
kubectl exec <pod> -c istio-proxy -- pilot-agent request GET stats | grep -i upstream_rq

# Which AuthorizationPolicy applies to a pod?
istioctl x authz check <pod>.<ns>

# Version / compatibility
istioctl version
```

### Upgrade strategy (canary, the safe one)
1. Install the new revision: `istioctl install --revision=1-22 -f values.yaml`.
2. Make sure that the new istiod runs next to the old one.
3. Label one test namespace with `istio.io/rev=1-22`. Restart its pods.
4. Check metrics and logs, and run `istioctl analyze`.
5. Move the revision label to the other namespaces, a few at a time.
6. Remove the old revision last: `istioctl uninstall --revision=1-21`.

---

## 12. Common Failure Modes

Use this table to go from a symptom to a likely cause and the place to look.

| Symptom | Cause | Where to look |
|---|---|---|
| Pod not injected (1/1 containers) | Namespace label missing, webhook failed, pod has `sidecar.istio.io/inject: "false"` | `kubectl describe pod`, check webhook status |
| Service reachable but all requests 503 | AuthorizationPolicy denies, or no destination endpoints | `istioctl proxy-config endpoints`, `x authz check` |
| 404 from ingress gateway | Gateway host and VirtualService host do not match | `istioctl proxy-config routes istio-ingressgateway` |
| Sudden increase in 5xx after rollout | Wrong retry and timeout settings; retry storm | Envoy stats `upstream_rq_retry`; lower `attempts` |
| Latency +50 ms after install | Expected sidecar overhead, plus default tracing sampling | Profile; adjust connection pools; check if logs are on |
| mTLS broken between namespaces | PeerAuthentication STRICT + a caller without a sidecar | `istioctl x authz`, check injection, set PERMISSIVE for a short time |
| Certificates expired, handshakes fail | istiod down or CA not reachable; clock skew | `istioctl proxy-config secret`, check istiod logs |
| xDS config push slow or large | Each sidecar sees every Service in the cluster | Add a `Sidecar` CRD to limit the scope |
| Control plane CPU spike | Frequent config changes, too many CRDs, too many endpoints | Scale istiod, split by revision, decrease config scope |
| Egress to external API fails | No ServiceEntry + outbound policy REGISTRY_ONLY | Add a `ServiceEntry` or change the policy to `ALLOW_ANY` |

---

## 13. Staff-level Probing Questions

These are deep questions that interviewers ask at staff level. Each answer is a short model answer.

### "Walk me through what happens when service A calls service B in an Istio mesh."
1. App A sends a request to `http://b.prod.svc.cluster.local`.
2. The `iptables` rules (from `istio-init`) redirect the outbound connection to the **Envoy sidecar on port 15001**.
3. The sidecar matches the request against its **LDS/RDS** configuration. It selects the cluster `outbound|80||b.prod.svc.cluster.local`.
4. The sidecar gets the healthy endpoints from **EDS** and load-balances (round-robin by default).
5. The sidecar starts **mTLS** to B's sidecar. It presents A's SPIFFE certificate (from SDS).
6. B's sidecar receives the connection on port 15006. It terminates TLS and validates A's identity.
7. B's sidecar checks the **AuthorizationPolicy**. It allows or denies the call by source principal, path, method and headers.
8. If the call is allowed, the sidecar forwards it in plaintext to the app container on its real port.
9. The response goes back through the same chain.
10. Both sidecars send metrics, traces and access logs.

### "How do you onboard a namespace to Istio with zero downtime?"
- Install Istio with PERMISSIVE mTLS as the default (it is the default).
- Label the namespace `istio.io/rev=<rev>`. In production, do not use the label without a revision.
- Do a rollout restart of the workloads. The pods come back with a sidecar.
- Check mTLS in Kiali, or with `istio_requests_total` where `connection_security_policy="mutual_tls"`.
- When all traffic uses mTLS, apply `PeerAuthentication: STRICT` to the namespace.
- Look for external callers outside the mesh. They start to fail under STRICT.

### "Canary deployment using Istio — how?"
- Two Deployments (`reviews-v1`, `reviews-v2`), one Service, different `version` labels.
- A `DestinationRule` with two subsets on `version`.
- A `VirtualService` with weighted routes: 95/5 → 80/20 → 50/50 → 0/100.
- Automate it with Flagger or Argo Rollouts. They change the VirtualService weights based on metrics (success rate, p99 latency). They roll back automatically if the metrics are bad.

### "Biggest operational problems when you run Istio at scale?"
- **Too much xDS configuration** when every sidecar sees every Service. Use the `Sidecar` CRD or discovery selectors.
- **Control plane failure impact**: if istiod is down, it cannot push new configuration. The existing configuration continues to work, because sidecars keep their last xDS configuration.
- **Certificate rotation**: certificates last 24h by default. If istiod is down for longer, workloads cannot get new certificates, and outages occur.
- **Sidecar version skew** during upgrades: Envoy and istiod versions must be compatible. Use revision-based canary upgrades.
- **Start-up race**: if the app starts before istio-proxy is ready, outbound traffic fails. Set `holdApplicationUntilProxyStarts: true`.
- **Graceful shutdown**: the sidecar must stop after the app. Set `EXIT_ON_ZERO_ACTIVE_CONNECTIONS=true`, or use a preStop drain.
- **PodDisruptionBudgets (PDBs)**: protect istiod itself too.

### "When would you NOT use a sidecar mesh?"
- **Paths where latency is critical** (high-frequency trading, real-time bidding). 1–3 ms is important there.
- **Very large scale**, where the per-pod cost becomes too high. Think about **ambient mode** or an eBPF-based mesh (Cilium).
- **Few services**: the complexity is larger than the benefit. An API gateway and mTLS in an SDK can be enough.
- **Mixed fleet outside Kubernetes** where you cannot put a sidecar everywhere. WorkloadEntry and Consul can help here.

### "Ambient vs sidecar — when to pick ambient?"
- Many pods with mostly L4 needs (mTLS + identity + basic authorization): ambient uses fewer resources.
- Pods change often: ambient removes the injection and restart cycle.
- You need every Envoy feature or WASM extensions: keep sidecars.
- Mixed: use ambient for most workloads, and sidecars for the workloads that need them. Istio supports both at the same time.

### "Istio vs Linkerd — what are the strengths of each?"
- **Linkerd**: a Rust proxy (smaller resource use and smaller attack surface). It is opinionated, ready for production with default settings, and much simpler to operate. You spend about 10% of the time on the mesh that Istio needs.
- **Istio**: more traffic management (mirroring, fault injection, detailed header-based routing), multi-cluster models, VM onboarding, WASM extensions, and SPIFFE support for mixed environments. In return, it is more complex.
- Select Linkerd if you want mTLS, retries and RED metrics. Select Istio if you need the extra controls and have the team to operate it.

### "How is identity established and enforced?"
- The pod has a ServiceAccount. The kubelet mounts a projected SA token. istio-proxy uses the token to request a certificate from istiod.
- istiod validates the SA token with the Kubernetes TokenReview API. Then it issues a SPIFFE certificate (`spiffe://cluster.local/ns/<ns>/sa/<sa>`), signed by the mesh CA.
- The sidecar uses the certificate as the client certificate for outbound mTLS and as the server certificate for inbound mTLS.
- AuthorizationPolicies match on the SPIFFE principal, not on the IP.
- Rotation: pilot-agent gets a new certificate before expiry and sends it to Envoy through SDS. No restart is necessary.

### "External services — how do you get Istio to handle them cleanly?"
- The default outbound policy is `ALLOW_ANY` (passthrough). It works, but you get no visibility.
- Stricter: `REGISTRY_ONLY`. It blocks all external traffic unless a `ServiceEntry` declares the host.
- For each external dependency, create a `ServiceEntry` (adds it to the registry). Optionally add a `DestinationRule` for TLS origination (the sidecar starts TLS to the external host). Optionally route through an egress gateway (for compliance).
- In practice, most teams start with ALLOW_ANY. Then they add ServiceEntries for services that they want to observe or control.

---

## 14. Quick Reference — Ports

Istio uses these ports on each sidecar and on istiod.

| Port | Purpose |
|---|---|
| **15001** | Envoy outbound listener (iptables redirect) |
| **15006** | Envoy inbound listener (iptables redirect) |
| **15090** | Envoy Prometheus metrics |
| **15020** | pilot-agent merged metrics endpoint (Envoy + app) |
| **15021** | Health check endpoint |
| **15000** | Envoy admin interface (debug) |
| **15012** | istiod xDS (mTLS) |
| **15014** | istiod monitoring |

---

## 15. Glossary

- **eBPF**: a Linux kernel feature that runs small, safe programs in the kernel. Cilium uses it for networking.
- **East-west / north-south**: traffic between services in the cluster / traffic that enters or leaves the cluster.
- **Golden signals**: latency, traffic, errors and saturation of a service.
- **mTLS (mutual TLS)**: TLS where both the client and the server present a certificate.
- **Outlier detection**: Envoy removes endpoints that return too many errors from the load-balancing pool for a time.
- **pilot-agent**: the process in the `istio-proxy` container that starts Envoy and manages its certificates.
- **RED metrics**: Rate, Errors, Duration.
- **Revision**: a deployed istiod version. It allows side-by-side upgrades.
- **ServiceEntry**: the registration of an external service (an API that you call).
- **Sidecar CRD**: limits what a sidecar sees. It is not the sidecar container.
- **SPIFFE / SVID**: Secure Production Identity Framework for Everyone / SPIFFE Verifiable Identity Document (the certificate itself).
- **TLS origination**: the sidecar starts a TLS connection to an external host for the app.
- **Waypoint**: the L7 Envoy proxy in ambient mode, per namespace or per SA.
- **WorkloadEntry**: the registration of a VM or external workload in the mesh.
- **xDS**: the family of Envoy discovery APIs (LDS/RDS/CDS/EDS/SDS).
- **Zero trust**: a security model where no call is trusted only because of its network location.
- **ztunnel**: the per-node L4 proxy in ambient mode, written in Rust.
