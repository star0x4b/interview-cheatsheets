# Kubernetes Interview Cheatsheet (Staff DevOps/SRE)

This sheet explains the main parts of Kubernetes (K8s) and how they work together. It is for interview preparation. Each section starts with a short explanation, then gives the details. Terms are explained in the glossary at the end.

---

## Contents

1. [Control Plane Components](#1-control-plane-components)
2. [Node Components](#2-node-components)
3. [Core Workload Resources](#3-core-workload-resources)
4. [Config & Storage](#4-config--storage)
5. [Networking](#5-networking)
6. [Scheduling](#6-scheduling)
7. [Probes & Graceful Lifecycle](#7-probes--graceful-lifecycle)
8. [Resource Management & QoS](#8-resource-management--qos)
9. [Autoscaling](#9-autoscaling)
10. [Security](#10-security)
11. [Observability](#11-observability)
12. [Troubleshooting Quick Reference](#12-troubleshooting-quick-reference)
13. [Staff-level Deep Dives (likely probing questions)](#13-staff-level-deep-dives-likely-probing-questions)
14. [Useful One-Liners & Patterns](#14-useful-one-liners--patterns)
15. [Glossary](#15-glossary)

---

## 1. Control Plane Components

The control plane is the "brain" of the cluster. It stores the desired state and makes decisions. Worker nodes run the actual applications.

### kube-apiserver
- It is the **only** component that talks to etcd. All other components talk to the apiserver.
- It gives a REST API and a watch API. A watch is a long-lived HTTP stream that sends changes as they occur.
- Each request goes through this pipeline: **authentication → authorization (RBAC) → mutating admission → schema validation → validating admission → etcd write**.
- It is stateless. You can run many copies behind a load balancer (LB).
- **API Priority & Fairness (APF)** protects it from overload. APF uses flowschemas and prioritylevels to put requests in queues.

### etcd
- etcd is a distributed key-value (KV) store. It keeps all cluster data.
- It uses the **Raft consensus** algorithm. Use an odd number of members (3, 5 or 7). A cluster of N members continues to work if `(N-1)/2` members fail.
- etcd is very sensitive to disk latency. Use a fast local SSD. Do not share the disk with other workloads.
- Default ports: 2379 (client), 2380 (peer).
- Backup: `etcdctl snapshot save`. **This is your only disaster recovery (DR) path.**
- Default database size limit is 8 GiB. Compact and defragment it regularly.

### kube-scheduler
- It watches for pods that have an empty `spec.nodeName` (pods with no node yet).
- It works in phases: **Filter** removes nodes that cannot run the pod (resources, taints, affinity, volume topology). **Score** ranks the remaining nodes (spread, image locality, balance). **Bind** assigns the pod to the best node.
- You can extend it with scheduling framework plugins. Many schedulers can run at the same time. A pod selects one with `schedulerName`.

### kube-controller-manager
- One binary runs many controllers: Deployment, ReplicaSet, Node, Endpoint(Slice), ServiceAccount, Job, Namespace, PV, GC (garbage collection), and others.
- Each controller runs a **control loop**: read the desired state, read the actual state, find the difference, act to remove it.
- Controllers are idempotent and level-triggered. This means they act on the current state, not on single events. If they miss an event, they still fix the state later.
- Only one copy is active at a time. It gets leadership with a lease lock in `kube-system`.

### cloud-controller-manager
- It connects Kubernetes to a cloud provider. The cloud code lives outside the core Kubernetes code ("out-of-tree").
- It runs three controllers: the node controller (node lifecycle from the cloud), the route controller, and the service controller (cloud load balancers).

---

## 2. Node Components

Every worker node runs these components. They start containers and connect them to the network.

### kubelet
- The kubelet is the main agent on each node. It watches the apiserver for pods that are assigned to its node.
- It talks to the container runtime through the **Container Runtime Interface (CRI)**, which uses gRPC.
- It runs probes, reports NodeStatus, and evicts pods when the node is under resource pressure.
- It also runs static pods from `--pod-manifest-path`. kubeadm uses static pods to run the control plane.

### kube-proxy
- It makes Service virtual IPs (VIPs) work on every node. It does **not** do Layer 7 (L7) routing or TLS.
- Modes:
  - **iptables** (default): uses DNAT chains. The rule count grows with services (O(n)). It becomes slow above about 5k services.
  - **IPVS**: uses hash tables. It is better at large scale.
  - **nftables**: the modern replacement for iptables mode (beta or GA, depending on the version).
  - **eBPF** (Cilium): replaces kube-proxy completely.

### Container Runtime
- The default is **containerd**. **CRI-O** is the other common option. Kubernetes removed dockershim in 1.24.
- Images follow the OCI standard. A low-level runtime starts the container: runc, crun, gVisor, or Kata.

### Image Pull Speed
- Large images make pod start slow. This also slows autoscaling, because new nodes must pull every image first.
- The kubelet pulls images one at a time by default (`serializeImagePulls: true`). Set it to `false` and set `maxParallelImagePulls` to pull in parallel.
- Lazy loading (image streaming) starts the container before the full image is downloaded. Examples: GKE Image Streaming, the AWS SOCI snapshotter, eStargz.
- Other options: smaller images, pre-pulled images in the node image, and a registry mirror near the cluster.
- Details are in [docker-cheatsheet.md](docker-cheatsheet.md).

---

## 3. Core Workload Resources

A workload resource tells Kubernetes how to run your pods. Select the resource that matches the type of application.

| Resource | Use case | Key traits |
|---|---|---|
| **Pod** | The smallest unit | Containers share network, IPC and volumes. A `pause` container holds the shared namespaces. The IP changes when the pod is replaced. |
| **ReplicaSet** | Keep N copies | Usually a Deployment owns it. You seldom use it directly. |
| **Deployment** | Stateless apps | RollingUpdate (`maxSurge`/`maxUnavailable`) or Recreate. Roll back with `kubectl rollout undo`. |
| **StatefulSet** | Stateful apps | Stable name (`pod-0`), stable PVC, ordered operations. Needs a headless Service. |
| **DaemonSet** | One pod per node | Log agents, monitoring agents, CNI, kube-proxy. |
| **Job** | Run until done | `parallelism` and `completions`; `backoffLimit` sets the retry count. |
| **CronJob** | Jobs on a schedule | `concurrencyPolicy`: Allow / Forbid / Replace. |

### Pod Lifecycle Phases
`Pending → Running → Succeeded | Failed` (and `Unknown`). Conditions: `PodScheduled`, `Initialized`, `ContainersReady`, `Ready`.

---

## 4. Config & Storage

Pods get configuration from ConfigMaps and Secrets. Pods get disk space from volumes.

### ConfigMap / Secret
- A Secret is **base64-encoded, not encrypted** by default. Turn on **encryption at rest** with a KMS provider.
- If you mount it as a volume, the file updates automatically after some time (the kubelet sync period). If you use it as an environment variable, the value is **fixed when the pod starts**.
- The size limit is about 1 MiB (the etcd value limit).
- External options: External Secrets Operator (ESO), Vault Agent, CSI Secrets Store.

### Storage
- Volume types: `emptyDir` (lives as long as the pod), `hostPath` (a path on the node; a security risk), `PV`/`PVC`, `projected`.
- A **StorageClass** creates volumes on demand (dynamic provisioning). It names a CSI driver and its parameters.
- Access modes: **RWO** (ReadWriteOnce), **ROX** (ReadOnlyMany), **RWX** (ReadWriteMany), **RWOP** (ReadWriteOncePod).
- Reclaim policy: **Retain** or **Delete**. (Recycle is deprecated.)
- **Container Storage Interface (CSI)** is the standard. The old in-tree drivers are deprecated.
- Pods get cloud storage credentials through pod identity: **IRSA** (AWS), **Workload Identity** (GCP), **AAD Workload Identity** (Azure).

---

## 5. Networking

Kubernetes gives each pod an IP address. Services give a stable address in front of a changing set of pods.

### Kubernetes Networking Model (the 3 rules)
1. Every pod gets its own IP.
2. A pod can reach all pods on all nodes **without NAT**.
3. Agents on a node (for example, the kubelet) can reach all pods on that node.

### Service Types
| Type | What it does |
|---|---|
| **ClusterIP** | Internal virtual IP. This is the default. |
| **NodePort** | Opens a port (30000–32767) on every node. |
| **LoadBalancer** | Creates a cloud load balancer in front of the NodePort. |
| **ExternalName** | Returns a DNS CNAME. There is no proxy. |
| **Headless** (`clusterIP: None`) | DNS returns the pod IPs directly. StatefulSets use it. |

### Service Internals
- A Service is a stable virtual IP plus a label selector.
- **EndpointSlices** list the pod IPs behind the Service. Each slice holds up to 100 endpoints by default. They replaced Endpoints for large clusters.
- kube-proxy watches Services and EndpointSlices. Then it programs iptables, IPVS or nftables rules.
- `externalTrafficPolicy: Local` keeps the client IP. It sends traffic only to pods on the node that received it. This can cause uneven load.
- `internalTrafficPolicy: Local` does the same for traffic inside the cluster.

### Ingress
- Ingress routes Layer 7 HTTP(S) traffic. It needs an **Ingress Controller** (nginx, Traefik, HAProxy, ALB, Contour). `IngressClass` selects the controller.
- **Gateway API** replaces Ingress. It splits roles (GatewayClass / Gateway / HTTPRoute). It has better routing and can reference objects in other namespaces.

### NetworkPolicy
- By default, all pods can talk to all pods. When a policy selects a pod, all traffic that the policy does not allow is denied for that pod.
- Policies are **additive**. Each policy adds allowed traffic (an allow-list).
- The CNI plugin must support policies. **Calico** and **Cilium** do. **Flannel** does not by default.
- Selectors: `podSelector`, `namespaceSelector`, `ipBlock`. Rules are for ingress and egress, with ports.

### CNI Comparison
The Container Network Interface (CNI) plugin gives pods their network.

| CNI | Highlights |
|---|---|
| **Calico** | NetworkPolicy, BGP or VXLAN, mature, has an eBPF option. |
| **Cilium** | eBPF, L7 policy, high performance, can replace kube-proxy, Hubble for observability. |
| **Flannel** | Simple VXLAN overlay. No NetworkPolicy. |
| **AWS VPC CNI** | Pod IPs come from the VPC. The number of IPs per ENI is limited. |

### CoreDNS
- CoreDNS is the cluster DNS. It resolves `<svc>.<ns>.svc.cluster.local`.
- Pods have `ndots:5` in `resolv.conf`. Because of this, an external lookup first tries up to 5 internal names that fail. Tune `dnsConfig` or remove search domains for apps that do many lookups.
- Scale CoreDNS with HPA. NodeLocal DNSCache decreases the load on the apiserver and CoreDNS.

---

## 6. Scheduling

These settings control which node a pod goes to.

### Placement Knobs
- `nodeSelector`: the node must have an exact label.
- **nodeAffinity**: `requiredDuringSchedulingIgnoredDuringExecution` (hard rule) or `preferred…` (soft rule). Operators: `In`, `NotIn`, `Exists`, `Gt`, `Lt`.
- **podAffinity / podAntiAffinity**: put pods near other pods, or away from them, by pod labels in a topology key (for example, a zone).
- **Taints + Tolerations**: a taint keeps pods away from a node. Only pods with a matching toleration can go there. Effects: `NoSchedule`, `PreferNoSchedule`, `NoExecute` (also evicts running pods).
- **topologySpreadConstraints**: spread pods evenly across zones or nodes. Settings: `maxSkew`, `whenUnsatisfiable: DoNotSchedule | ScheduleAnyway`.

### Priority & Preemption
- A `PriorityClass` gives pods a priority. A higher-priority pod can evict lower-priority pods. `system-cluster-critical` and `system-node-critical` are reserved.

---

## 7. Probes & Graceful Lifecycle

Probes tell Kubernetes if a container is healthy. The termination flow lets a pod finish its work before it stops.

| Probe | What happens when it fails |
|---|---|
| **Liveness** | The kubelet restarts the container. |
| **Readiness** | Kubernetes removes the pod from the Service endpoints. |
| **Startup** | The other two probes stay off until this probe succeeds. Use it for slow-starting apps. |

- Probe types: `httpGet`, `tcpSocket`, `exec`, `grpc`.
- **Termination flow**: the pod is removed from endpoints → the `preStop` hook runs → SIGTERM → wait `terminationGracePeriodSeconds` (default 30s) → SIGKILL.
- Endpoint removal and SIGTERM occur **at the same time**, not one after the other. Add a short `preStop sleep`. This lets the pod finish requests that are in progress.

---

## 8. Resource Management & QoS

Requests and limits control how much CPU and memory a container can use. They also set the Quality of Service (QoS) class.

### QoS Classes
| Class | Condition | Eviction order |
|---|---|---|
| **Guaranteed** | requests == limits for all containers (CPU and memory) | Last |
| **Burstable** | requests are set and lower than limits, or only some resources are set | Middle |
| **BestEffort** | nothing is set | First |

- **CPU above limit**: the kernel throttles the container (CFS). It does not kill it.
- **Memory above limit**: the kernel kills the container (OOMKilled).
- **Requests** control scheduling. **Limits** control cgroup enforcement.
- cgroup v2 gives better memory accounting and PSI-based eviction signals.

### Governance
- **ResourceQuota** (per namespace): limits the total CPU, memory, and object counts.
- **LimitRange**: sets default, minimum and maximum values for pods, containers and PVCs in a namespace.

---

## 9. Autoscaling

Autoscalers add or remove capacity when the load changes. Some scale pods, some scale nodes.

| Tool | What it scales | Notes |
|---|---|---|
| **HPA** (Horizontal Pod Autoscaler) | Number of pods | Needs metrics-server. Uses CPU, memory, or custom metrics (Prometheus Adapter, KEDA). |
| **VPA** (Vertical Pod Autoscaler) | Pod requests/limits | Auto mode restarts pods. Do not use it with HPA on the same resource. |
| **Cluster Autoscaler** | Nodes (through cloud ASG/MIG) | Adds nodes when pods cannot be scheduled. Removes nodes that are underused. |
| **Karpenter** | Nodes, directly | Faster. Packs pods well. Uses spot capacity. No ASG between it and the cloud (originally AWS). |
| **KEDA** | HPA from event sources | Can scale to zero. Uses queues, streams, cron. |

---

## 10. Security

Kubernetes security has layers: who can call the API (RBAC), what objects are allowed (admission), and what pods can do (Pod Security).

### RBAC
Role-Based Access Control (RBAC) gives permissions to users and service accounts.
- **Role** applies to one namespace. **ClusterRole** applies to the whole cluster.
- A **RoleBinding** can reference a ClusterRole. This lets you reuse it in one namespace.
- Subjects: `User`, `Group`, `ServiceAccount`.
- Verbs: `get, list, watch, create, update, patch, delete, deletecollection`. Also subresources (`pods/exec`, `pods/log`).

### Admission Controllers
Admission controllers check or change objects before the apiserver stores them.
- Order: **mutating → schema validation → validating**.
- Dynamic: `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`.
- Policy as code: **OPA/Gatekeeper**, **Kyverno**.
- **ValidatingAdmissionPolicy** uses CEL rules inside the apiserver (GA 1.30). It does not need a webhook.

### Pod Security
- **Pod Security Standards (PSS)** have three levels: Privileged / Baseline / Restricted.
- **Pod Security Admission (PSA)** enforces them with namespace labels: `pod-security.kubernetes.io/enforce=restricted`. Also `audit` and `warn`.
- Kubernetes removed PodSecurityPolicy in 1.25.

### Workload Identity
- Use **IRSA** (AWS), **Workload Identity** (GCP), or **AAD Workload Identity** (Azure). Do not keep long-lived cloud credentials in Secrets.
- How it works: the pod gets a projected service account token with an audience. The cloud provider exchanges it for short-lived credentials.

---

## 11. Observability

Observability tells you what the cluster and the apps do. Use metrics, logs, traces, audit logs and events.

- **Metrics**: Prometheus scrapes them. metrics-server is only the source for HPA. Do not use it for long-term storage.
- **Logs**: Fluent Bit / Fluentd / Vector send logs to Loki / ELK / a cloud logging service. Apps write to stdout/stderr. The container runtime writes this output to log files on the node.
- **Traces**: OpenTelemetry sends traces to Jaeger or Tempo.
- **Audit**: `kube-apiserver --audit-policy-file`. Audit logs are important for security. They also show deprecated API calls before an upgrade.
- **Events**: they are kept for a short time (1h by default). Use `kubectl get events --sort-by='.lastTimestamp'`.

---

## 12. Troubleshooting Quick Reference

Start with `describe` and `events`. They show the reason for most problems.

### Commands
```bash
kubectl get pods -o wide
kubectl describe pod <name>
kubectl logs <pod> [-c container] [--previous]
kubectl exec -it <pod> -- sh
kubectl get events --sort-by='.lastTimestamp'
kubectl top pods / nodes
kubectl debug -it <pod> --image=busybox --target=<container>      # ephemeral containers
kubectl debug node/<node> --image=busybox                          # node shell
kubectl get --raw /metrics                                         # apiserver metrics
kubectl auth can-i <verb> <resource> --as=<user>                   # RBAC test
```

### Common Pod States
| State | Likely cause |
|---|---|
| **Pending** | No node can take the pod (resources, taints, affinity, PVC not bound, PSA rejected it) |
| **ContainerCreating** (stuck) | Volume mount problem, image pull problem, CNI has no free IPs |
| **ImagePullBackOff** | Wrong image or tag, missing imagePullSecret, registry auth problem |
| **CrashLoopBackOff** | The app crashes. Run `logs --previous` |
| **OOMKilled** | The container used more memory than its limit |
| **Evicted** | The node had memory or disk pressure. Check the node conditions |

### Node Issues
- `NotReady`: the kubelet is down, the CNI is broken, or the node has disk or memory pressure.
- Use `kubectl cordon / drain / uncordon`. A **PodDisruptionBudget (PDB) blocks a drain** if the drain removes too many pods.

---

## 13. Staff-level Deep Dives (likely probing questions)

### "Walk me through what happens on `kubectl apply -f deploy.yaml`."
1. kubectl compares the file with the `last-applied-configuration` annotation (3-way merge). With Server-Side Apply, the apiserver does this with field ownership.
2. kubectl sends an HTTPS request to the apiserver: **authn → authz (RBAC) → mutating admission → OpenAPI/schema validation → validating admission → etcd write**.
3. The Deployment controller sees the change through a watch. It creates or updates a ReplicaSet.
4. The ReplicaSet controller creates Pods until the count matches the desired replicas.
5. The scheduler filters and scores nodes. Then it binds the pod to a node.
6. The kubelet on that node reads the pod spec. CRI pulls the image, CSI attaches volumes, CNI sets up networking. Then the containers start.
7. The kubelet runs probes and updates PodStatus.
8. The EndpointSlice controller adds the pod IP to matching Services. kube-proxy updates the data plane.

### "How is a Service actually implemented?"
- A Service is not a process. It is a stable virtual IP plus a selector.
- The EndpointSlice controller watches pods that match the selector. It writes EndpointSlice objects.
- kube-proxy watches Services and EndpointSlices. It writes iptables/IPVS/nftables/eBPF rules. These rules DNAT the virtual IP to a pod IP.

### "What's the difference between Endpoints and EndpointSlices?"
- Endpoints: one object per Service. Every pod change rewrites the full object. At scale, this causes an **O(n²) write storm**.
- EndpointSlices: split into parts (default 100 endpoints per slice). This decreases changes and control-plane load. GA since 1.21. kube-proxy uses them by default since 1.19.

### "How does a rolling update avoid downtime?"
- The Deployment creates a new ReplicaSet. It scales it up (within `maxSurge`) and scales the old one down (within `maxUnavailable`).
- **Readiness probes** control traffic. A new pod gets traffic only when it is Ready.
- `minReadySeconds` prevents flapping (pods that switch fast between ready and not ready).
- To drain connections: use a `preStop` sleep and `terminationGracePeriodSeconds`.

### "Why can a pod stay Pending forever?" — check in this order
1. No node has enough CPU or memory (`kubectl describe node`).
2. Taints without a matching toleration.
3. `nodeSelector` / `nodeAffinity` / `podAntiAffinity` does not match.
4. The PVC cannot bind (no matching PV or StorageClass).
5. The `imagePullSecret` is missing in the namespace.
6. Pod Security Admission rejected the pod (check events).
7. A `ResourceQuota` or `LimitRange` blocks it.
8. APF rejects the create request (overload).

### "etcd went down in a 3-node cluster — what happens?"
- 1 of 3 down: quorum stays. The cluster works.
- 2 of 3 down: quorum is lost. The apiserver becomes read-only or unavailable. **Workloads continue to run**, because the kubelet does not need etcd. But there is no scheduling, no status update, and no scaling.
- Recovery: restore from a snapshot, or rebuild from a healthy member.

### "How do you upgrade a cluster safely?"
- Upgrade the **control plane first**. Go one minor version at a time. Do not skip versions.
- Find deprecated APIs: use audit logs and `kubectl convert` / `kube-no-trouble (kubent)`.
- Back up etcd before the apiserver upgrade.
- Drain nodes one at a time. Respect PDBs. Upgrade the kubelet and the runtime. Then uncordon.
- Check the version skew policy. Since 1.28, the kubelet can be up to 3 minor versions older than the apiserver.

### "What are you watching when running K8s at scale?"
- **apiserver**: `apiserver_request_duration_seconds`, APF queue depth, watch count.
- **etcd**: `etcd_disk_wal_fsync_duration_seconds`, database size, leader changes.
- **scheduler**: `scheduler_pending_pods`, scheduling latency.
- **kubelet**: PLEG relist latency, runtime errors, volume mount errors.
- **CoreDNS**: error rate, request latency, cache hit ratio.
- **Nodes**: PSI pressure, kubelet eviction signals, conntrack table usage.

### "Scale ceilings & common bottlenecks"
- Default limits guidance: **5,000 nodes, 150k pods, 300k containers, 100 pods/node**.
- Usual bottlenecks: etcd write latency, apiserver watch fan-out, kube-proxy iptables O(n), CoreDNS queries per second, the conntrack table, and cloud API rate limits for load balancers and ENIs.

### "How do you design multi-tenancy?"
- Soft isolation: namespaces + RBAC + ResourceQuota + LimitRange + NetworkPolicy + PSA.
- Stronger isolation: separate node pools (with taints), virtual clusters (vCluster, Capsule), or **fully separate clusters**. A separate cluster is the only true isolation boundary in Kubernetes.

### "Stateful workloads — what goes wrong?"
- A PVC can be tied to one zone (topology constraint).
- With `OrderedReady`, a StatefulSet rollout stops if one pod does not become Ready.
- Set `volumeBindingMode: WaitForFirstConsumer` in the StorageClass. This creates the volume only after the scheduler selects a node, so the volume and the pod are in the same zone.
- Backup and restore is the **application's job**, not the job of Kubernetes. Use Velero or an operator-specific tool.

---

## 14. Useful One-Liners & Patterns

```bash
# Show everything in a namespace
kubectl get all,cm,secret,ingress,pvc -n <ns>

# Diff before apply
kubectl diff -f manifest.yaml

# Server-side apply (owns fields, better than client-side)
kubectl apply --server-side -f manifest.yaml

# What API versions exist?
kubectl api-resources
kubectl explain deployment.spec.strategy

# Who am I / what can I do?
kubectl auth whoami
kubectl auth can-i --list -n <ns>

# Find top resource consumers
kubectl top pods -A --sort-by=memory

# Port-forward to debug without exposing
kubectl port-forward svc/<svc> 8080:80

# Copy files in/out
kubectl cp <pod>:/path/in/pod ./local -c <container>
```

---

## 15. Glossary

- **Operator / Controller / CRD**: a Custom Resource Definition (CRD) adds a new object type to the API. A controller makes the real state match that object. An operator is one or more controllers plus CRDs for one application (the Operator pattern).
- **Finalizers**: they block deletion until a cleanup controller removes them. They are a common cause of resources stuck in "Terminating".
- **Owner references & garbage collection**: when you delete an owner, Kubernetes deletes its children (foreground, background, or orphan mode).
- **Level-triggered reconciliation**: controllers act on the state they see, not on events. Because of this, the system repairs itself.
- **Server-Side Apply**: the apiserver records which client owns each field. Many controllers can safely manage the same object.
- **Ephemeral containers**: temporary containers that you add to a running pod for debugging (`kubectl debug`).
- **Downward API**: gives pod metadata (name, namespace, labels, resources) to the container through environment variables or a volume.
- **DNAT**: Destination NAT. It changes the destination IP of a packet.
- **PDB (PodDisruptionBudget)**: the minimum number of pods that must stay up during voluntary disruptions, such as a drain.
- **PSI**: Pressure Stall Information. A Linux kernel signal that shows how long tasks wait for CPU, memory or I/O.
- **Quorum**: the majority of members that must agree before etcd accepts a write.
