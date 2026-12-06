# Platform Engineer Interview Preparation
### Multi-cluster Kubernetes, Cloud Foundry, Workflow Orchestration & SAP-flavored Platform Mesh

> Audience: a senior DevOps or platform engineer who prepares for a Staff or Senior Platform Engineer interview. The topics are Kubernetes (K8s), Cloud Foundry (CF), Concourse and Landscape Setup Service (LSS), and SAP Gardener. It also covers SAP Business Technology Platform (BTP), openMCP (Managed Control Plane), and workflow orchestration at large scale. Hard terms are in the glossary at the end.

---

## Table of Contents

1. [Decoding SAP Platform Job Descriptions](#1-decoding-sap-platform-job-descriptions)
2. [Platform Engineering Foundations](#2-platform-engineering-foundations)
3. [Platform Orchestration & the Platform Mesh Idea](#3-platform-orchestration--the-platform-mesh-idea)
4. [Multi-cluster Kubernetes Management](#4-multi-cluster-kubernetes-management)
5. [SAP Gardener Deep Dive](#5-sap-gardener-deep-dive)
6. [Cloud Foundry Deep Dive](#6-cloud-foundry-deep-dive)
7. [Concourse & LSS — Pipeline Orchestration](#7-concourse--lss--pipeline-orchestration)
8. [SAP BTP Architecture](#8-sap-btp-architecture)
9. [openMCP — Managed Control Plane](#9-openmcp--managed-control-plane)
10. [Workflow Orchestration Engines](#10-workflow-orchestration-engines)
11. [Lifecycle Automation Across Distributed Systems](#11-lifecycle-automation-across-distributed-systems)
12. [Distributed Systems Concepts You Must Own](#12-distributed-systems-concepts-you-must-own)
13. [Integration Patterns: Kubernetes ↔ Non-Kubernetes](#13-integration-patterns-kubernetes--non-kubernetes)
14. [Architecture Best Practices](#14-architecture-best-practices)
15. [Common Pitfalls and Workarounds](#15-common-pitfalls-and-workarounds)
16. [Interview Questions You Should Be Ready For](#16-interview-questions-you-should-be-ready-for)
17. [Hands-on Topics to Refresh](#17-hands-on-topics-to-refresh)
18. [Final Advice for the Interview](#18-final-advice-for-the-interview)
19. [Glossary](#19-glossary)

---

## 1. Decoding SAP Platform Job Descriptions

This sheet has two parts. The general sections (platform engineering, multi-cluster, workflow orchestration, distributed systems) apply to any platform role. The SAP sections (Gardener, Cloud Foundry, Concourse, BTP, openMCP) apply to SAP-based platforms.

A Job Description (JD) for an SAP platform role often uses SAP-specific words. These words show the architecture that the team works on.

| Keyword in JD | What it really means |
|---|---|
| **Platform orchestration** | You control the lifecycle of the platform components themselves (provision, configure, upgrade, decommission). It is not only about the apps that run on them. |
| **Multi-cluster management** | You manage fleets of Kubernetes clusters (probably Gardener Shoots). Policy, networking and identity must be the same on all clusters. |
| **Cloud Foundry** | SAP BTP uses CF a lot. You will connect CF and Kubernetes. |
| **LSS / Concourse** | SAP uses Concourse a lot for "landscape" pipelines. LSS usually means *Landscape Setup Service*: pipelines that create whole environments and manage their lifecycle. |
| **SAP BTP / Gardener / MCP** | The platform stack. BTP is the umbrella. Gardener is SAP's Kubernetes-as-a-Service. MCP (openMCP) is SAP's "platform mesh" that manages many control planes. |
| **Platform mesh** | A control plane of control planes. Each tenant gets its own Kubernetes-style API, but does not own a real cluster. |
| **Workflow orchestration (beyond pipeline usage)** | They want a person who can design and write orchestrators. Using Jenkins or Concourse jobs is not enough. |
| **State synchronization** | You move the source of truth between many control planes (Git ↔ K8s API ↔ CF API ↔ external systems). You also fix drift between them. |

**Interview signal**: platform roles want a *systems thinker* who sees Kubernetes as a platform, not only a person who writes YAML. Be ready to talk about controllers, reconciliation, declarative APIs, and CAP (Consistency, Availability, Partition tolerance) trade-offs.

---

## 2. Platform Engineering Foundations

This section gives the main ideas and principles of platform engineering that interviewers expect you to know.

### What "platform engineering" actually means at this level

Platform engineering builds an **internal product** for other engineers. The product is a runtime with fixed, recommended choices (a "paved path"). It hides cloud primitives behind golden paths.

Key mental models:

- **The platform is a product**, not a project. It has users (dev teams), Service Level Objectives (SLOs), a roadmap, support, and versions.
- **Inner loop vs outer loop**: the inner loop is the developer's local code and test cycle. The outer loop is build, deploy, run, and observe. Platform engineers own the outer loop and make it invisible to developers.
- **Cognitive load reduction** is the success metric (from the book *Team Topologies*). If a dev team must read 30 pages of docs to deploy, the platform has failed.
- **Self-service with guardrails**: users give declarative inputs. The platform enforces the invariants (rules that must always be true).

### The "control plane" mindset

Modern platforms are **control planes**: declarative APIs plus controllers that reconcile the desired state. This is the Kubernetes operator pattern, used for anything (databases, content delivery networks (CDNs), DNS, CF apps, AWS accounts).

The Kubernetes "API + controller + etcd" pattern is now the common base for *any* platform. Because of this, Crossplane, Cluster API, Gardener, and openMCP all use Kubernetes as their base layer.

### Key principles

| Principle | Practical implication |
|---|---|
| **Declarative > Imperative** | Users describe outcomes. Controllers make them real. The design makes operations idempotent (safe to repeat). |
| **Reconciliation loops** | Always move the observed state to the desired state (observed → desired). The loop survives failure and restart. |
| **Eventual consistency** | Components become consistent over time, not at once. Design backoff, retries, and a visible "pending" state. |
| **Level-triggered, not edge-triggered** | React to the current state, not to events. If the system misses an event, it must still work. |
| **Single source of truth** | Select one source, usually Git or the K8s API. Treat all other copies as projections of it. |
| **API versioning is sacred** | When a tenant depends on an API, it is harder to remove than a database schema. |

---

## 3. Platform Orchestration & the Platform Mesh Idea

Platform orchestration creates and manages whole platforms, not only apps. A platform mesh puts one API in front of many platforms.

### What "platform orchestration" means

The levels of orchestration:

1. **Container orchestration**: Kubernetes schedules pods. This problem is solved.
2. **Workload orchestration**: deploy apps the same way across clusters and regions (ArgoCD, Flux, Spinnaker).
3. **Platform orchestration**: provision and manage the lifecycle of *the platforms themselves*. Examples: a new Gardener Shoot, CF Space, or database. Another example is a new namespace with full Role-Based Access Control (RBAC), network policies and observability. Many systems must act together.
4. **Mesh / fleet orchestration**: treat *N* platforms as one logical platform. One API provides a capability anywhere.

### Platform Mesh

A *platform mesh* is **one declarative API in front of many different platforms**. A tenant says "I need a workspace with a database, a queue, and a runtime". The mesh decides which Kubernetes cluster, CF org, and cloud account to use.

Real implementations:
- **Crossplane**: extends one Kubernetes API to provision AWS, GCP, Azure and Software as a Service (SaaS) resources through providers.
- **openMCP (SAP)**: gives each tenant a "Managed Control Plane" (a thin Kubernetes API). The tenant declares its needs there, and controllers send the work to the real targets.
- **Cluster API + GitOps**: declare clusters as YAML. Controllers reconcile them.

### Mental model: layers of control planes

```
Tenant CRDs       (e.g. "Workspace", "AppService", "Database")
      │
Managed Control Plane API   ← what the tenant sees
      │
Orchestrator controllers    (translate intent to multiple backends)
      │
┌─────┴─────────┬───────────────┬──────────────┐
Gardener API    CF API         Cloud APIs       LSS pipelines
(provision K8s) (provision     (provision        (provision
                 CF spaces)     IaaS)            landscapes)
      │
Workload control planes (the Shoot K8s API, the CF Space)
      │
Actual workloads
```

Control planes on top of control planes: this is the **main architectural shape** of large SAP-style platforms.

### Orchestrator design patterns

- **Operator / controller pattern**: own a Custom Resource Definition (CRD), watch it, and reconcile it against an external system. Write idempotent reconcile loops.
- **Workflow engine**: use it for steps that you cannot reconcile (one-shot provisioning, ordered teardown).
- **Saga pattern**: use it for distributed transactions across systems that cannot share a database.
- **Event sourcing + projections**: use them to audit platform actions.

---

## 4. Multi-cluster Kubernetes Management

Large platforms run many clusters, not one. This section explains why, which tools manage the fleet, and how state stays in sync.

### Why multi-cluster

One cluster is one large blast radius (the area that a single failure can damage). Reasons to use many clusters:

1. **Blast radius isolation**: control-plane bugs, etcd problems, or bad upgrades must not stop everything.
2. **Tenancy**: strong isolation per team or customer. "Hard" multi-tenancy in one cluster is very difficult.
3. **Compliance and data residency**: the General Data Protection Regulation (GDPR), the German Federal Data Protection Act (BDSG), and sovereign cloud requirements.
4. **Cloud / region diversity**: a multi-cloud strategy, or low latency per region.
5. **Scaling limits**: etcd performance, scheduler throughput, and network policies at large scale.
6. **Upgrade safety**: move the platform forward step by step, not in one "big-bang" upgrade.

### The four common approaches

| Approach | What it does | Strengths | Trade-offs |
|---|---|---|---|
| **Cluster API (CAPI)** | Declarative cluster provisioning with Kubernetes CRDs and infrastructure providers. | Standard, open, many providers. Focus on Day-0. | Day-2 operations (upgrades, add-ons) are mostly your problem. |
| **Gardener** | Hosted control planes ("Kubeception") with Garden, Seed and Shoot layers. | Covers Day-0 and Day-2. Extensions for everything. Proven at SAP scale (10k+ clusters). | Hard to learn, fixed design choices, more components to operate. |
| **Karmada / KubeFed-style federation** | One API layer that schedules workloads across many clusters. | One API for app deployment. | State sync is complex. Eventual consistency causes surprises. Federation has often been difficult in the past. |
| **GitOps fleet (ArgoCD ApplicationSets, Flux + Helm controller)** | Clusters are targets that sync from Git. | Simple, observable, easy to audit. | It cannot provision clusters. Use it together with CAPI or Gardener. |

### Common multi-cluster concerns and where they live

- **Identity**: federated identity with OpenID Connect (OIDC), workload identity with SPIFFE/SPIRE, and service accounts per cluster.
- **Networking**: the Multi-Cluster Services (MCS) API, service mesh federation (Istio multi-primary or external control plane, Linkerd multi-cluster), and Cilium ClusterMesh.
- **DNS**: ExternalDNS per cluster or central. Multi-cluster service discovery.
- **Storage**: seldom federated. Each cluster owns its Container Storage Interface (CSI) driver. The application must replicate data across clusters.
- **Policy**: Open Policy Agent (OPA) with Gatekeeper, or Kyverno. GitOps pushes policy to every cluster. Keep one central policy registry.
- **Observability**: collectors in each cluster send data to a central long-term store (Thanos, Mimir, Loki) with tenant labels.
- **Secrets**: External Secrets Operator pulls from a central secret store (Vault, AWS Secrets Manager (SM), GCP SM).

### Patterns

- **Hub-and-spoke**: one management cluster and many workload clusters. ArgoCD usually runs in the hub.
- **Per-environment clusters**: separate dev, stage and prod by cluster, not only by namespace.
- **Per-tenant clusters**: strong isolation, but expensive. Gardener makes them cheaper with Kubeception.
- **Regional clusters with global routing**: anycast or Global Server Load Balancing (GSLB) in front. The application replicates the data.

### State synchronization across clusters

Multi-cluster platform interviews often ask about this topic. The approaches:

1. **Pull-based GitOps**: each cluster reconciles from Git. It is simple and scales. But a synchronized change across all clusters is slow.
2. **Push-based**: a controller in the hub writes to the API of each cluster. It is fast. But the hub credentials give a large blast radius.
3. **Federated API**: one API in front of many clusters (Karmada). The design is clean, but debugging is harder.
4. **Event-driven**: a central event bus with consumers in each cluster. Good for integration with non-K8s systems.

To make state converge, use **idempotency**, **generation/observedGeneration tracking**, and **status fields with detailed conditions**. Do not trust event delivery. Also reconcile on a timer.

---

## 5. SAP Gardener Deep Dive

Gardener is SAP's open-source Kubernetes-as-a-Service. It is almost certain to come up in the interview.

### Garden / Seed / Shoot — the botanical model

- **Garden cluster**: the top-level control plane of control planes. It hosts the Gardener API server (an aggregated API server), the controller manager, and the scheduler. Gardenlets connect to it. Users talk to *this* cluster to declare `Shoot` resources.
- **Seed cluster**: hosts the *control planes* of many Shoot clusters as normal Kubernetes workloads. For example, etcd runs as a StatefulSet and kube-apiserver as a Deployment. One Seed can host the control planes of many Shoots.
- **Shoot cluster**: the cluster that the user actually uses. It has worker nodes but *no dedicated master virtual machines (VMs)*. Its API server is a pod inside a Seed.

The name for this is **Kubeception**: "Kubernetes manages Kubernetes". Because of it, Gardener can scale cheaply to many thousands of clusters. Control planes share the Seed infrastructure and do not each need their own master VMs.

### Why Gardener wins at scale

1. **Resource efficiency**: control planes are pods. The scheduler packs them tightly onto nodes.
2. **High availability (HA) with no extra work**: `kube-apiserver` is a Deployment and etcd is a StatefulSet. Normal Kubernetes self-healing applies.
3. **Homogeneity**: Gardener's API gives the *same* bill of materials on AWS, Azure, GCP, OpenStack, and on-prem. This is critical for a multi-cloud enterprise like SAP.
4. **Extension model**: provider plugins exist for infrastructure (provider-aws, provider-azure, etc.), networking (calico, cilium), operating system (OS, for example Garden Linux), DNS, and more. Each one is a Kubernetes-style controller.

### Key components to know

- **Gardener API server**: adds `Shoot`, `Seed`, `CloudProfile`, `Project`, and other types to the API of the Garden cluster.
- **Gardener Controller Manager**: reconciles resources that are not Shoots (Projects, Quotas).
- **Gardener Scheduler**: assigns a Shoot to a Seed.
- **Gardenlet**: an agent that runs *in each Seed*. It reconciles the Shoots whose control planes live in that Seed. It copies the kubelet pattern, one level higher.
- **Extensions**: out-of-tree providers that use the extension API. You must understand them if Gardener is in scope.

### Day-2 operations Gardener handles for you

- **Kubernetes version upgrades**: for control plane and workers, inside maintenance windows.
- **OS image updates**: Garden Linux or distro images. `MachineDeployment` rolls them out through the Machine Controller Manager (similar to CAPI).
- **etcd backups and restore**: etcd-druid manages the etcd lifecycle, snapshots included.
- **Certificate rotation**: Gardener rotates all kubeconfig and service certificates.
- **Auto-healing**: Gardener replaces failed nodes automatically.
- **Cluster auto-scaling**: the standard cluster-autoscaler, with machine providers that know Gardener.

### Gardener interview talking points

- "Gardener gives you *homogeneous* clusters across hyperscalers. That is the architectural insight."
- "With Kubeception, one Seed can host the control planes of dozens or hundreds of Shoots. The cost per cluster drops a lot."
- "Day-2 is what makes Gardener different from raw Cluster API."
- Know the names: **Garden, Seed, Shoot, Gardenlet, Gardener API server, extensions, MachineDeployment**.

---

## 6. Cloud Foundry Deep Dive

Cloud Foundry is the *original* Platform as a Service (PaaS) abstraction: `cf push` gives you a working app. SAP BTP's CF environment runs many SAP customer apps. CF was in the SAP stack before Kubernetes.

### Concepts

- **Org / Space / App / Service**: the tenancy hierarchy.
  - **Org**: the top-level tenant boundary.
  - **Space**: an environment or team scope inside an org (like a namespace with more features).
  - **App**: a running workload (12-factor process model).
  - **Service Instance**: a backing service (database, queue). A **Service Broker** binds it to apps through the Open Service Broker (OSB) API.
- **Buildpacks**: turn source code into a runnable droplet. You do not need a Dockerfile. The platform owns the base image and its security patches. This is the main advantage of CF over raw K8s.
- **Droplet**: the immutable artifact that staging produces. This is what actually runs.
- **Routes**: DNS and path mappings to apps. CF owns ingress.

### The classic CF architecture (Diego-based)

| Component | Role |
|---|---|
| **Cloud Controller** | The API entry point. It receives `cf push` and stores app state. |
| **UAA** | User Account and Authentication: the OAuth2/OIDC identity provider for CF. |
| **Diego BBS** (Bulletin Board System) | The desired-state store. It keeps data in a SQL database (MySQL or PostgreSQL). Older versions used etcd. |
| **Diego Brain** | The scheduler. It places `LRP` (Long Running Process) and `Task` instances on cells. |
| **Cells (Diego Cells)** | Worker VMs that run app containers with Garden (the CF container runtime). |
| **Gorouter** | Layer 7 (L7) router. It sends traffic from the external load balancer (LB) to the correct cell and container. |
| **Loggregator / Doppler / Firehose** | Stream logs and metrics. |
| **Service Brokers** | Provision backing services through the **Open Service Broker API**. |

### cf-for-k8s and Korifi — CF on Kubernetes

The CF ecosystem is moving onto Kubernetes:

- **cf-for-k8s**: the earlier project. It kept Cloud Controller and UAA. **Eirini** replaced Diego and runs CF apps as K8s pods. **Istio** replaced gorouter. **kpack** (buildpacks as a K8s controller) did the staging.
- **Korifi**: the current direction. It is a more Kubernetes-native rewrite. CF concepts (Org, Space, App, Route) are CRDs, and controllers reconcile them into K8s primitives.

This is important for SAP platform roles, because many of them do exactly this work: **connecting CF and Kubernetes**. cf-for-k8s and Korifi are the path forward. But many SAP landscapes still run classic Diego CF in production.

### Integration touchpoints between CF and Kubernetes

- **Service brokers**: a K8s app uses a CF-brokered service through the OSB API and the K8s Service Catalog (or through the SAP BTP Service Operator).
- **Identity**: federate UAA with Kubernetes OIDC, or the other way around.
- **Networking**: expose CF routes to K8s services across different ingress paths.
- **Observability**: pull Loggregator data into a central logging stack on K8s.
- **Continuous Integration / Continuous Delivery (CI/CD)**: one pipeline deploys a Multi-Target Application (MTA) that contains both a CF app and K8s workloads.

---

## 7. Concourse & LSS — Pipeline Orchestration

SAP and the CF world use Concourse a lot for CI/CD. LSS pipelines on Concourse build and upgrade whole landscapes.

### Concourse fundamentals

Concourse is a CI/CD system. Its design is different from Jenkins and GitLab, so it is useful to understand it:

- **Pipelines are declarative YAML**, not code. There is no imperative `Jenkinsfile` logic.
- **Three primitives**: `resources`, `jobs`, `tasks`.
  - **Resource**: a versioned external thing (git repo, S3 bucket, time trigger, semver). Concourse *checks* a resource to find versions, *gets* it into a build, or *puts* a new version.
  - **Job**: a sequence of tasks, with inputs, outputs and triggers.
  - **Task**: an isolated unit of work. It runs in a container with declared inputs and outputs.
- **Strong reproducibility**: every task runs in a container image with declared inputs. There are no mutable workspaces.
- **Visual**: the pipeline graph is the source of truth. You can see how versions move across jobs.

### Why SAP uses Concourse heavily

- Declarative pipelines work well with declarative infrastructure (BOSH, Gardener).
- Resource versions match BOSH and CF deployments naturally.
- It works well for long-running, multi-stage **landscape** lifecycle pipelines.

### LSS — Landscape Setup Service

In SAP, "LSS" usually means **Landscape Setup / Landscape Service**. It provisions entire SAP landscapes and manages their lifecycle (BTP regions, customer subaccounts, full-stack environments). Teams often build it as **Concourse pipelines** that drive BOSH, Gardener, Terraform, and other tools.

> Note: different SAP teams use "LSS" in slightly different ways. If they ask, define it carefully. Ask the interviewer for their specific definition.

What LSS-style pipelines do:

1. Provision Infrastructure as a Service (IaaS) with Terraform or cloud APIs.
2. Bootstrap a Gardener landscape, or extend it (a new Seed).
3. Configure DNS, identity, and observability for each landscape.
4. Run smoke tests and roll forward.
5. Handle upgrades: a coordinated rollout across many components.

### "Pipeline orchestration beyond pipeline usage"

Senior platform roles make a clear difference between *using* pipelines and *orchestrating* them. What they expect from a senior engineer:

- Write Concourse resource types (custom integrations).
- Build meta-pipelines (pipelines that generate pipelines).
- Coordinate state across pipelines (semver promotion, fan-out and fan-in).
- Connect pipelines with controllers. For example, a controller puts a request into Concourse and reconciles the status back.
- Know when *not* to use pipelines. Long-running reconciliation belongs in a controller. One-shot orchestration belongs in a workflow engine or a pipeline.

### Concourse vs Argo Workflows vs Tekton

| Tool | Best at | Native to K8s? |
|---|---|---|
| **Concourse** | Long-lived CD pipelines, BOSH/CF integration, deterministic builds. | No (its own VMs/workers). |
| **Argo Workflows** | Workflows as a directed acyclic graph (DAG) in K8s, machine learning (ML) pipelines, data jobs. | Yes (CRDs). |
| **Tekton** | Reusable, composable CI tasks as K8s objects. | Yes (CRDs). |
| **Jenkins** | Legacy CI, very large plugin ecosystem. | No. |

---

## 8. SAP BTP Architecture

SAP Business Technology Platform is the umbrella for SAP's cloud runtimes and services. The job is in or near BTP.

### The runtimes (environments)

| Environment | Tech | Use case |
|---|---|---|
| **Cloud Foundry** | Open-source CF | Java, Node, Python and Go apps. The historical default. |
| **Kyma** | Managed Kubernetes (built on Gardener) + Istio + serverless | Cloud-native extensions, event-driven apps, workloads for expert K8s users. |
| **ABAP** | "Steampunk" | ABAP-based extensions for S/4HANA. |
| **Neo** | Legacy proprietary | Being shut down (sunset). |

### Multi-cloud Foundation

BTP runs on AWS, Azure, GCP, and Alibaba. The *Multi-Cloud Foundation* is the layer that hides the differences between hyperscalers. Because of it, BTP services look the same everywhere. Gardener is a core part of this layer.

### Subaccounts, Directories, Global Account

- **Global Account**: the billing boundary and the top of the organization.
- **Directory**: a group of subaccounts (similar to an org).
- **Subaccount**: the runtime tenancy unit. Each subaccount maps to one CF Org, one Kyma instance, or both.
- **Entitlements & Quotas**: which services a subaccount can use, and how much.

### Service Brokers and the SAP BTP Service Operator

- BTP services (HANA Cloud, Destination Service, Connectivity, AI services, etc.) are provisioned through the **Open Service Broker API**.
- The **SAP BTP Service Operator** is a Kubernetes operator. A Kyma or K8s workload declares `ServiceInstance` and `ServiceBinding` custom resources (CRs). The operator reconciles them against BTP. This is a textbook example of the K8s ↔ non-K8s bridge that SAP platform roles often describe.

### Kyma's role

Kyma is Kubernetes with a fixed set of preinstalled components:
- Istio (service mesh).
- NATS JetStream (eventing).
- Serverless functions.
- API Gateway.
- Application Connectivity (connects to S/4HANA and other SAP systems).

It is a *managed extension surface* for SAP customers.

---

## 9. openMCP — Managed Control Plane

openMCP gives each tenant its own Kubernetes API without a real cluster. It is one of the newest parts. Expect questions about it if "MCP" is in a JD.

### The idea

Give each tenant its own Kubernetes API, but not an actual cluster. The tenant gets a **ManagedControlPlane (MCP)**: a thin Kubernetes API endpoint with selected components installed (Crossplane, Landscaper, custom operators). The platform's shared infrastructure runs it.

### Core CRDs

- **Project**: a logical group (org, department).
- **Workspace**: an environment-like group inside a Project (dev, stage, prod).
- **ManagedControlPlane**: the actual API endpoint that the tenant uses.
- **Crossplane** / **Landscaper**: you can install them into an MCP. They give it the ability to provision resources.

### Two deployment modes

- **Dedicated cluster setup**: each MCP has its own real K8s cluster behind it.
- **Single/shared cluster setup**: many MCPs share infrastructure (a "nodeless" cluster pattern). Each tenant gets its own API server.

### What problems it solves

1. Tenants want a **declarative API** to describe their needs ("I want a workspace with X, Y, Z services").
2. The platform team wants to **install controllers per tenant**, without giving tenants root access on a shared cluster.
3. It makes the platform mesh idea real: **one tenant API, many backend systems**. Crossplane providers and Landscaper components installed into the MCP do this.

### Why this matters for the interview

If a JD names "platform mesh" and "MCP" together, the team probably builds or operates *exactly this kind of system*. Be ready to:

- Explain why a thin K8s API per tenant is better than a shared multi-tenant cluster (isolation, separate RBAC, audit, blast radius).
- Compare it to vCluster, kcp (which inspired parts of it), and traditional namespace-based multi-tenancy.
- Explain why Crossplane is the natural partner (declare cloud resources as CRs in the MCP).

---

## 10. Workflow Orchestration Engines

**Pipelines** (CI/CD, deterministic builds) and **workflows** are different things. A workflow is a long-running business or platform process with state, retries, fan-out, and human approvals.

### Argo Workflows

- DAG-based or step-based workflows as Kubernetes CRDs.
- Each step is a container.
- Built-in artifact passing (through S3-compatible storage).
- Supports `WorkflowTemplate`, `ClusterWorkflowTemplate`, parameters, conditional steps, retries, suspend/resume, and exit handlers.
- Good for: data and ML pipelines, complex provisioning workflows, fan-out/fan-in over many K8s objects.
- Be careful: thousands of concurrent workflows put pressure on etcd. At scale, the controller is a single point of contention. Newer versions decrease this with sharding.

### Tekton

- Composable building blocks: `Task` and `Pipeline` as CRDs.
- Other CD systems can embed it (for example JenkinsX, Shipwright).
- It has fewer features than Argo Workflows by default (no suspend, simpler retries). But its primitive model is cleaner.

### Temporal (and Cadence, its predecessor)

- A **code-first** workflow engine. You write workflows in Go, Java, Python or TypeScript. The engine makes them durable.
- The most important feature is **deterministic replay**. After a failure, the engine runs the workflow code again and replays the event history to rebuild the state.
- You write what looks like normal code with `await`s. It survives process restarts, crashes, and sleeps of many days.
- Activities (the work with side effects) retry independently, with configurable policies.
- Very good for: long-running orchestration, sagas, business processes, and anything with retries, timeouts and compensations.
- Not native to K8s. The server can run in K8s, but it is a separate system.

### When to use which

| Need | Pick |
|---|---|
| Build / test / deploy code | Concourse, Jenkins, Tekton, GitHub Actions |
| K8s-native DAG, ML or data pipelines | Argo Workflows |
| Long-running, stateful, code-first orchestration (sagas, business workflows) | Temporal / Cadence |
| Continuous reconciliation of desired vs actual | Kubernetes operator (controller-runtime) |
| One-shot landscape provisioning | Concourse + Terraform / Gardener Shoot CRs |

### "Beyond pipeline usage"

What they expect from a senior engineer:

- Select the correct engine for the problem.
- Put retry, idempotency, and compensation into the workflow design.
- Design workflows that keep their state when the engine restarts. Use Temporal-style durable workflows, or store state in the CRD status.
- Prevent "workflow soup": orchestration logic spread across pipelines, controllers, and scripts with no source of truth.

---

## 11. Lifecycle Automation Across Distributed Systems

Lifecycle automation covers a system from design to decommission. Most of the hard work, and most interview depth, is in Day-2.

### Day-0 / Day-1 / Day-2

- **Day-0**: design and choices. Which cluster, which CF org, which region.
- **Day-1**: provisioning. Create the system.
- **Day-2**: run it for its whole life. Upgrades, scaling, patches, certificate rotation, recovery, and decommissioning.

In senior interviews, **the depth is in Day-2**. Anyone can write `terraform apply`. Few people can design certificate rotation across 500 clusters with no downtime.

### Lifecycle patterns

- **GitOps as the lifecycle bus**: every change to the platform is a Git commit, and controllers converge. You get audit, rollback, and review with no extra work.
- **Operators for stateful Day-2**: etcd-druid, postgres-operator, kafka-operator. Each one contains the operational knowledge to run that system.
- **Maintenance windows**: Gardener has them as a built-in concept. You declare when disruption is allowed, and the platform schedules upgrades.
- **Canary platform rollouts**: upgrade Seed clusters first, then a percentage of Shoots, then the rest. This is the canary idea from app deployments, applied to platform components.
- **Backwards/forwards compatibility**: during a rolling upgrade, controllers must accept both old and new CRD versions. Use conversion webhooks.
- **Decommission as a first-class verb**: tenant offboarding must reverse every Day-1 step in dependency order. Use saga-style compensations.

### State management across distributed lifecycle

- **CRD status fields** for observable state.
- **Conditions** (`Ready`, `Progressing`, `Degraded`) with a reason and a message.
- **Generation / observedGeneration** to find drift.
- **Finalizers** to prevent half-deleted resources.
- **Owner references** for cascading deletion.
- **Workflow-engine state** stored externally (etcd, a relational database (RDBMS)) and shown in the status.

### Failure handling

- **Idempotency everywhere**. A reconcile must be safe to run two times.
- **Backoff with jitter**. This prevents a thundering herd (many clients that retry at the same moment).
- **Circuit breakers** between systems. If the CF API is down, do not loop forever.
- **Compensating actions** when only part of an operation succeeds. Use the saga pattern.
- **Quarantine and human escalation**: after N retries, page a person. Do not fail silently.

---

## 12. Distributed Systems Concepts You Must Own

Interviewers will ask about these concepts. Have clear, short definitions ready.

### CAP theorem (and PACELC)

- **CAP**: during a network partition, you must choose between **C**onsistency and **A**vailability.
- **PACELC** is the more complete version. In a **P**artition, choose **A** or **C**. **E**lse (normal operation), choose **L**atency or **C**onsistency.
- In the real world, most "AP" systems still try for strong consistency when there is no partition. The choice changes with conditions.

### Consistency models

| Model | What it means |
|---|---|
| **Strong / linearizable** | All operations seem to occur in one global order. Expensive (needs consensus). |
| **Sequential** | Operations from each client appear in the order the client sent them. There is no global wall-clock order. |
| **Causal** | Related operations appear in order. Concurrent operations can appear in different orders. |
| **Eventual** | If there are no new writes, all replicas become equal. Cheapest. |
| **Read-your-writes** | A client always sees its own writes. |

Kubernetes etcd is **strongly consistent (linearizable reads)** through Raft. Most platform integrations that you write are **eventually consistent**, because they cross system boundaries.

### Consensus protocols

- **Raft**: leader-based and easier to understand. etcd, Consul, and CockroachDB use it.
- **Paxos / Multi-Paxos**: older. Spanner and Chubby use it.
- Quorum: a cluster of `2f+1` nodes survives `f` failures. A write needs `f+1` nodes.

### Leader election

- You need it when only one actor can change state at a time (for example, a Kubernetes controller).
- Implementations: leases (the Kubernetes `Lease` API), ZooKeeper ephemeral nodes, Consul sessions, and others.
- Always assume that the leader can lose its lease at any moment. Write defensive code: read the state again before you act.

### State synchronization

- **Two-way sync** (mirror state between systems) is *hard*. You must resolve conflicts.
- **One-way sync with a single source of truth** is much simpler. Select the source and push derived state outward.
- **Reconciliation** is the K8s answer: move observed state to desired state, idempotently and level-triggered. You can use it in other systems too.
- **CRDTs** (Conflict-free Replicated Data Types) are for real multi-master setups.

### Distributed transactions and sagas

- Two-phase commit (2PC) and three-phase commit (3PC) do not work well across the systems we integrate. Cloud APIs do not support them.
- **Saga pattern**: a sequence of local transactions. Each one has a compensating action. On failure, run the compensations in reverse order.
- **Orchestration sagas**: a central coordinator runs the steps and the compensations.
- **Choreography sagas**: services react to events. There is no central coordinator.

### Time, ordering, and idempotency

- Wall-clock time is not reliable across machines. If you need ordering, use **logical clocks** (Lamport clocks, vector clocks).
- Use **idempotency keys** to get at-most-once effects over at-least-once transports.
- Always assume **at-least-once delivery** for a queue or event stream that you do not fully control.

### Failure modes to know by name

- **Split-brain**: two leaders both think that they are in charge.
- **Network partition**: one half of the cluster cannot see the other half.
- **Slow node** (gray failure): worse than a crash. The node still answers, but slowly, and it slows down all other nodes.
- **Cascading failure**: retry storms, thread pool exhaustion, timeouts that pile up. Prevent it with circuit breakers, bulkheads, and load shedding.

---

## 13. Integration Patterns: Kubernetes ↔ Non-Kubernetes

Platform roles often list this as a core skill. These five standard patterns connect Kubernetes to systems outside it.

### Pattern 1: Operator-mediated integration

A Kubernetes operator owns a CRD (for example `CloudFoundryApp`). It reconciles the CRD by calling the CF Cloud Controller API. For the user, CF apps look like any other K8s object.

- **Pros**: one declarative model. Works with GitOps. K8s events give an audit trail.
- **Cons**: custom code for each integration. You own the reconciliation logic.
- **Examples**: SAP BTP Service Operator, AWS Controllers for Kubernetes (ACK), Crossplane providers, the `cf-operator` family.

### Pattern 2: Open Service Broker API (OSB)

A standard API to provision and bind services. A workload (in K8s or CF) declares that it needs a service. A broker provisions it, and bindings inject the credentials.

- **Pros**: cross-platform. K8s and CF both use OSB.
- **Cons**: limited. It can only provision, bind, unbind, and deprovision.
- **Examples**: the SAP BTP Service Operator uses OSB internally. AWS Service Broker, GCP Service Broker.

### Pattern 3: Crossplane

Crossplane is a general form of the operator pattern. It is a *generic* control plane that uses **Providers** to manage external systems (AWS, GCP, Azure, GitHub, SaaS, even CF). You combine primitives with a `Composition` and expose them as Composite Resources (XRs). XRs are your own abstractions on top.

- **Pros**: for most things, you write no custom controller code. One uniform model. A very good fit for the platform-mesh idea.
- **Cons**: the composition language is a new thing to learn. Debugging problems across resources can be difficult.

### Pattern 4: Event-driven integration

The K8s system and the non-K8s system both publish to and subscribe from an event bus (NATS, Kafka, EventBridge, SAP Event Mesh). Each side reacts to the events of the other side.

- **Pros**: loose coupling. Scales horizontally.
- **Cons**: delivery is at-least-once, so consumers must be idempotent. It is hard to reason about the global state.
- **Native in Kyma**: NATS JetStream is built in for exactly this use.

### Pattern 5: API gateways and façades

A central API gateway (Kong, APISIX, Istio gateway, SAP API Management) puts K8s and non-K8s services behind one uniform interface. The gateway handles identity.

- **Pros**: consumers do not depend on the backend topology. Authentication is in one place.
- **Cons**: one more stateful component. The gateway is on the critical path.

### Cross-cutting concerns

| Concern | Approach |
|---|---|
| **Identity** | Federate OIDC providers. Use SPIFFE/SPIRE for workload identity across boundaries. |
| **Secrets** | Central store (Vault, cloud SM) + sync to each platform (External Secrets Operator, CF service bindings, BTP Credential Store). |
| **Networking** | Egress controls per platform. Private connectivity (PrivateLink, Virtual Private Cloud (VPC) peering, SAP Cloud Connector) to non-K8s targets. |
| **Observability** | OpenTelemetry is the common standard. Trace IDs pass across K8s ↔ CF ↔ external systems. |
| **Audit** | Log every cross-platform action with a correlation ID. Use a central audit store. |

---

## 14. Architecture Best Practices

These are the rules that senior platform engineers apply. Use them to justify your choices in design questions.

### General platform architecture

- **Select one source of truth and keep it.** Usually Git for desired state and the K8s API for observed state.
- **API stability is a feature.** Treat tenant-facing CRDs like a public REST API. Give them versions and deprecate them slowly.
- **Keep controllers focused.** One controller per CRD. Combine controllers; do not put many jobs in one.
- **Status is documentation.** Rich conditions and detailed `status` fields make platforms easy to debug.
- **Isolate tenants by default**, and make sharing opt-in. It is easier to relax isolation than to add it later.
- **Make failure observable**. Every reconcile failure must create an event, a metric, and a log with a correlation ID.

### Multi-cluster

- **Identity first.** Federation works only if there is one identity. Plan OIDC and workload identity before anything else.
- **Network model second.** Select a service mesh or the multi-cluster services API early, so that you keep your options open.
- **Use Gardener (or CAPI) for cluster lifecycle.** Do not build your own tool.
- **Do not federate stateful workloads** unless you have a very good reason. Most databases want their own cluster.

### Workflow & orchestration

- **Reconcile vs orchestrate.** Use reconciliation for continuous convergence to desired state. Use workflows for ordered one-shot processes.
- **Idempotency is the contract.** Both must accept retries.
- **Backoff with jitter.** Never retry at once. Never let all clients retry at the same time.
- **Bounded queues, bounded concurrency.** If not, one stuck system blocks all the others.

### Lifecycle

- **Maintenance windows are mandatory** at scale. Tenants must know about them.
- **Backwards-compatible by default.** Old clients must continue to work through upgrades.
- **Practice failure.** Run game days with chaos tests. Reboot a random Seed cluster. Crash a random CF cell.

### Security and governance

- **Policy as code** (OPA/Gatekeeper, Kyverno), pushed everywhere through GitOps.
- **Just-in-time access**, with no static admin credentials. Log every break-glass (emergency) access.
- **Tenant blast radius**: assume that a tenant is hostile. The minimum is network policies, resource quotas, and separate namespaces. Separate clusters are better.

---

## 15. Common Pitfalls and Workarounds

These are frequent mistakes in platform work and how to avoid them. Interviewers like to hear that you know them from experience.

### Multi-cluster

| Pitfall | Workaround |
|---|---|
| Sharing etcd across regions for "global state" | Do not do this. Use eventual consistency. Keep etcd local. Centralize through application-level replication. |
| Cluster federation as a default | Federate only what you must (identity, observability). Do not federate workloads unless you understand the failure modes. |
| ArgoCD on the same cluster as everything else | Use hub-and-spoke: ArgoCD on a dedicated management cluster. Then ArgoCD cannot break itself. |
| Manual cluster provisioning ("ClickOps") comes back | Make the declarative path faster than the manual one. If not, people use the manual path. |

### Kubernetes-as-platform

| Pitfall | Workaround |
|---|---|
| Too many CRDs with no versioning policy | Start with v1alpha1, plan conversion webhooks, and document deprecation. |
| Controllers that change everything they see | Use predicates and label selectors to limit the reconcile scope. |
| Reconcile loops with no exponential backoff | Use the built-in rate limiter of controller-runtime, and tune it. |
| One controller that does five things | Split it into focused controllers. Connect them with owner references. |

### Workflow orchestration

| Pitfall | Workaround |
|---|---|
| Workflow engine state in pods (lost on crash) | Use durable engines (Temporal) or status in CRDs. |
| Pipelines as the system of record | Pipelines run *against* the system of record (Git, K8s API). They are not the record. |
| Long workflows that hold resources | Use suspend/resume. Do not keep containers running while you wait. |
| Hidden dependencies between pipelines | Make dependencies explicit with versioned resources or artifacts. |

### Cloud Foundry ↔ Kubernetes

| Pitfall | Workaround |
|---|---|
| Different identity domains | Federate UAA and K8s OIDC early. One identity per person. |
| Different secret stores | One central secret store. Operators project it into both platforms. |
| Different observability stacks | OpenTelemetry or one standard log format. One backend. |
| Treating Korifi/cf-for-k8s as a drop-in CF replacement | They are not. Test compatibility carefully for production apps. |

### Distributed systems

| Pitfall | Workaround |
|---|---|
| Assuming exactly-once delivery | Design idempotent consumers. Always. |
| Ordering by wall-clock time | Use logical clocks or versioned resources. |
| Synchronous chains across many systems | Break them with queues. Use async communication. |
| No timeouts | Every external call must have a timeout. No exceptions. |
| Retry storms after an outage | Backoff with jitter, circuit breakers, and load shedding. |

### Gardener-specific

| Pitfall | Workaround |
|---|---|
| Treating a Shoot like a normal cluster that you "own" | You do not own the control plane. Respect the contracts of Gardener. |
| Skipping maintenance windows | They have a purpose. Without them, you get unscheduled disruption. |
| Custom extensions that you do not contribute back | They are hard to maintain. Use the extension API and contribute upstream. |

---

## 16. Interview Questions You Should Be Ready For

Each question has a short model answer. Use the answer as a starting point and add examples from your own work.

### Conceptual

1. **What is the difference between container orchestration and platform orchestration?**
   - Container orchestration schedules pods on nodes. Platform orchestration provisions and manages whole platforms (clusters, CF spaces, databases) across many systems.
2. **Explain Gardener's Garden/Seed/Shoot model. Why is it better than clusters with dedicated master VMs?**
   - The Garden holds the API, Seeds host control planes as pods, and Shoots have only worker nodes. Control planes share Seed capacity, so each cluster costs less.
3. **What does "Kubeception" give you operationally?**
   - Kubernetes runs the control planes. You get tight packing of pods on nodes, self-healing, and standard rollouts for kube-apiserver and etcd, with no extra work.
4. **How do you design a system where each tenant provisions a database, a message queue, and a namespace through one declarative API?**
   - Give each tenant a CRD or an MCP. Controllers or Crossplane compositions reconcile it into the real backends. Report progress in status conditions.
5. **CAP theorem in practice: give an example where you chose A over C, or C over A.**
   - Example: a GitOps fleet is AP. Clusters keep working from their last sync during a Git outage, and they converge later.
6. **What is the difference between a workflow engine (Argo/Temporal) and a controller (operator)? When do you select each?**
   - A controller reconciles continuously and is level-triggered. A workflow engine runs ordered one-shot steps with retries and compensations.
7. **What does "eventual consistency" mean for a platform user, and how do you make it observable?**
   - The result is not immediate. Show `Ready`/`Progressing` conditions, observedGeneration, and events so the user sees the progress.
8. **How do you federate identity across Kubernetes, Cloud Foundry, and a cloud provider?**
   - Use one OIDC identity provider for people, federated with UAA and cloud Identity and Access Management (IAM). Use SPIFFE/SPIRE or cloud workload identity for workloads.

### Design / open-ended

1. **Design a multi-cluster Kubernetes platform across three cloud providers. Cover identity, networking, observability, GitOps, secrets, and disaster recovery (DR).**
   - Cover: Gardener or CAPI, OIDC first, hub-and-spoke ArgoCD, central Thanos/Mimir/Loki, External Secrets Operator, and per-region data replication.
2. **Design a system that provisions thousands of customer Kubernetes clusters and manages their lifecycle. The upgrade cadence is weekly, with zero downtime.**
   - Cover: Gardener Shoots, maintenance windows, canary rollouts (Seeds, then Shoots in waves), and automatic stop on failed health checks.
3. **Design the integration between a Kubernetes-based control plane and a Cloud Foundry environment. A tenant must declare apps in either runtime from one API.**
   - Cover: a `CloudFoundryApp` CRD with an operator that calls the Cloud Controller API, OSB for services, federated identity, and rich status.
4. **Design a workflow orchestration system that survives engine restarts. A tenant must be able to cancel a provisioning request cleanly while it runs.**
   - Cover: a durable engine (Temporal) or state in CRD status, idempotent steps, and saga compensations that run in reverse when the tenant cancels.
5. **You have 50 Seed clusters that manage 5,000 Shoots. A new Kubernetes version is out. How do you roll it forward safely?**
   - Upgrade Seeds first, then Shoots in canary waves inside maintenance windows. Watch metrics, and stop on errors.
6. **A platform mesh exposes a `ManagedControlPlane` CRD to tenants. What happens when a tenant creates one? Where is the state, and who reconciles what?**
   - The platform controller creates the API server and installs Crossplane or Landscaper. The state is in the platform's etcd, and the tenant's resources reconcile inside the MCP.

### Practical / pitfall-shaped

1. **A controller is stuck in a reconcile loop. How do you debug it?**
   - Read the controller logs and events. Check whether it changes the object it watches. Check predicates, the rate limiter, and status-only updates.
2. **A CF service broker provisions a service, but the binding never appears in K8s. Where do you look first?**
   - Look at the `ServiceBinding` status and the operator logs. Then check the broker response and the target namespace for the secret.
3. **ArgoCD reports "Synced", but the workload is not running. What is happening?**
   - "Synced" means only that the manifests match Git. Check the health status, pod events, image pulls, quotas, and admission rejections.
4. **etcd in one Seed cluster is at 90% disk. What do you do *right now*, and what do you do *long-term*?**
   - Now: take a snapshot, then compact and defragment. Long term: find the object growth, add alerts, and move Shoot control planes to other Seeds.
5. **A tenant says that their Shoot's API server is slow. How do you triage when you do not own the control plane VM (because Gardener does)?**
   - Check the kube-apiserver pod and etcd in the Seed: metrics, resource limits, and request volume. Look for a noisy client in the Shoot.
6. **A workflow has been "Running" for 48 hours with no progress. Where is the state, and how do you make it move again?**
   - Find the state in the engine history or the CRD status. Find the blocked step, fix its cause, and then retry or compensate.

### Behavioral / scope

1. **Tell me about a platform component that you owned end-to-end, from CRD design through Day-2.**
   - Cover: the API design, versions, status, upgrades, incidents, and what you changed after them.
2. **A dev team does not use the golden path of the platform. How do you handle it?**
   - Ask why first. Usually the path is missing a feature or is too slow. Fix the path so it is the easiest option.
3. **You find that a "stable" platform API is used differently than documented. How do you deprecate it?**
   - Measure the real use, add a new version with conversion, announce a timeline, help the users migrate, then remove the old version.
4. **Describe a time when you designed for a 10x increase in scale.**
   - Give the numbers before and after, the bottleneck you found, and the trade-off you accepted.

---

## 17. Hands-on Topics to Refresh

This list puts topics in order of priority. If you have little time, start with Tier 1.

### Tier 1 (must-have fluency)

- **Kubernetes API mechanics**: aggregated API servers, CRDs, conversion webhooks, admission webhooks, controllers, finalizers, owner references.
- **controller-runtime / kubebuilder** basics. Know the structure even if you do not write Go every day: `Reconcile()`, predicates, indexes, status updates with conditions.
- **Gardener concepts**: Garden, Seed, Shoot, Gardenlet, extensions, maintenance windows.
- **GitOps patterns**: ArgoCD ApplicationSets, Flux Kustomizations, app-of-apps, sync waves.
- **Helm vs Kustomize**: the trade-offs, and when to use each.

### Tier 2 (broad familiarity)

- **Cloud Foundry**: cf push, Diego concepts, OSB API, cf-for-k8s/Korifi.
- **Concourse**: resources, jobs, and tasks. How to read a pipeline YAML.
- **Crossplane**: providers, compositions, composite resources, claims.
- **SAP BTP basics**: Global Account and Subaccount, CF and Kyma environments, BTP Service Operator.
- **Workflow engines**: Argo Workflows DAGs. Temporal's deterministic-replay model.

### Tier 3 (be able to discuss)

- **Service mesh**: Istio control plane, mutual TLS (mTLS), traffic policy, multi-cluster Istio.
- **OPA/Gatekeeper or Kyverno** for policy.
- **OpenTelemetry**: traces, metrics, logs, and the collector model.
- **Vault** or cloud secret managers. External Secrets Operator.
- **Distributed systems papers and concepts**: Raft basics. The consistency approach of Spanner, Calvin, and CockroachDB, at a high level.

### Quick refresh exercises

- Draw a Gardener architecture diagram from memory: Garden cluster, Seed clusters, Shoot clusters, control plane components inside a Seed, and where the Gardenlet runs.
- Draw a "platform mesh" architecture: tenant CRD → ManagedControlPlane → Crossplane providers → cloud APIs and K8s clusters.
- Plan a CRD for `CloudFoundryApp` and the operator that reconciles it through the CF API. Where does it store credentials? How does it handle CF rate limits? What is in `status`?
- Compare cf-for-k8s and Korifi. What stayed the same, what changed, and why?

---

## 18. Final Advice for the Interview

These tips help you show senior-level thinking during the conversation itself.

- If you do not know an SAP-internal acronym, say so and ask for context. This is a senior signal: "I want to answer for *your* definition, because LSS and MCP mean different things in different teams."
- Use **systems-thinking words**: source of truth, reconciliation, idempotency, blast radius, eventual consistency, bounded concurrency. Senior platform engineers use these words.
- For design questions, **state the trade-off clearly** before you select a side. Example: "I select hub-and-spoke over federation. At this scale, debuggability is more important than one uniform API." This is better than only naming the answer.
- Give real numbers from your past work: cluster counts, pipeline counts, latency budgets, blast-radius incidents. Specific facts are always better than general statements.
- For Day-2 questions, first explain **how you find out that something is wrong** (observability). Then explain how you fix it.

Good luck.

---

## 19. Glossary

| Term | Meaning |
|---|---|
| **ACK** | AWS Controllers for Kubernetes: operators that manage AWS resources from K8s. |
| **Blast radius** | The part of a system that one failure or one bad change can damage. |
| **BOSH** | The CF tool that deploys and manages VMs and the software on them. |
| **Break-glass** | Emergency admin access that you use only in an incident, with full logging. |
| **BTP** | (SAP) Business Technology Platform: the umbrella platform. |
| **Bulkhead** | Isolated pools of resources, so one failing part cannot use up all capacity. |
| **CAP** | Consistency, Availability, Partition tolerance. During a partition, you can keep only C or A. |
| **CAPI** | Cluster API: an upstream K8s project for declarative cluster lifecycle. |
| **CF** | Cloud Foundry. |
| **Circuit breaker** | A guard that stops calls to a failing system for some time, so the failure does not spread. |
| **Control plane** | The components that store desired state and make decisions (API, controllers, store). |
| **CRD** | Custom Resource Definition (Kubernetes): adds a new object type to the K8s API. |
| **CRDT** | Conflict-free Replicated Data Type: data that many replicas can change and then merge with no conflicts. |
| **DAG** | Directed Acyclic Graph: steps with dependencies and no loops. |
| **Day-0 / Day-1 / Day-2** | Design / first provisioning / operation for the rest of the system's life. |
| **Drift** | A difference between the declared state and the real state of a system. |
| **etcd** | The strongly consistent key-value store of Kubernetes. |
| **Finalizer** | A K8s marker that blocks deletion until a controller finishes cleanup. |
| **Gardener** | SAP's open-source Kubernetes-as-a-Service. |
| **GitOps** | An operational pattern: Git is the source of truth, and controllers converge to it. |
| **Golden path** | The supported, recommended way to do a task on the platform. |
| **Gray failure** | A component that is slow or partly broken but still answers, so health checks miss it. |
| **Hyperscaler** | A very large public cloud provider, such as AWS, Azure or GCP. |
| **Idempotent** | You can run the operation many times, and the result is the same as one time. |
| **JD** | Job Description. |
| **Jitter** | A small random delay added to retries, so clients do not retry all at the same time. |
| **Kubeception** | Gardener's pattern: Kubernetes manages Kubernetes. |
| **Kyma** | SAP's managed Kubernetes runtime (built on Gardener) with Istio, serverless, and eventing. |
| **Landscape** | (SAP) A complete set of systems and environments for one region or purpose. |
| **Load shedding** | Rejecting some requests on purpose when overloaded, to protect the rest. |
| **LSS** | Landscape Setup Service: pipelines (often Concourse) that manage the lifecycle of whole SAP landscapes. |
| **MCP** | Managed Control Plane (SAP's openMCP project). Do not confuse it with Mirantis MCP or the OpenShift "Machine Config Pool". The context tells you which one. |
| **MCS API** | Multi-Cluster Services API: an upstream K8s SIG (Special Interest Group) project for cross-cluster service discovery. |
| **MTA** | Multi-Target Application: SAP packaging for apps that span CF + DB + UI + K8s. |
| **NATS** | A lightweight open-source messaging system. JetStream adds persistence to it. |
| **OIDC** | OpenID Connect: an identity layer on top of OAuth2. |
| **Operator / controller** | A controller reconciles one resource type. An operator is controllers plus CRDs for one system. |
| **OSB API** | Open Service Broker API: a standard to provision backing services. |
| **PACELC** | The extended form of CAP: in a Partition choose A or C, Else choose Latency or C. |
| **Quorum** | The majority of members that must agree before a write is accepted. |
| **Raft** | A consensus algorithm (etcd uses it). |
| **RBAC** | Role-Based Access Control: permissions given through roles. |
| **Reconciliation** | A loop that compares desired and observed state and acts to remove the difference. |
| **Saga** | A pattern for distributed "transactions" with local steps plus compensations. |
| **Seed cluster** | (Gardener) A K8s cluster that hosts Shoot control planes as pods. |
| **Shoot cluster** | (Gardener) The K8s cluster that the end user uses. |
| **SLO** | Service Level Objective: the reliability target for a service. |
| **SPIFFE/SPIRE** | A workload identity standard (SPIFFE) and its reference implementation (SPIRE). |
| **Tenant** | A team or customer that uses the shared platform, isolated from other tenants. |
| **Thundering herd** | Many clients that act or retry at the same moment and overload a system. |
| **UAA** | User Account and Authentication: the identity service of Cloud Foundry. |
| **XR** | Composite Resource (Crossplane): your own abstraction built from many managed resources. |
