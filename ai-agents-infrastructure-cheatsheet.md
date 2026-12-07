# AI Agents Infrastructure Cheatsheet (Senior DevOps, AWS + GCP + Kubernetes)

This sheet covers the platform that runs Artificial Intelligence (AI) agents. An AI agent is a program in which a Large Language Model (LLM) calls tools in a loop to complete a goal. The sheet looks at runtimes, state, tools, sandboxes, identity, security, observability and cost. It is for DevOps, Site Reliability Engineering (SRE) and platform interviews. The cloud examples use Amazon Web Services (AWS) and Google Cloud Platform (GCP). Model serving, Graphics Processing Units (GPUs) and the LLM gateway are in [ai-ml-infrastructure-cheatsheet.md](ai-ml-infrastructure-cheatsheet.md).

---

## Contents

1. [What an agent is (infrastructure view)](#1-what-an-agent-is-infrastructure-view)
2. [Reference architecture](#2-reference-architecture)
3. [Where to run agents](#3-where-to-run-agents)
4. [State, memory and durable execution](#4-state-memory-and-durable-execution)
5. [Tools and MCP](#5-tools-and-mcp)
6. [Agent-to-agent: A2A](#6-agent-to-agent-a2a)
7. [Sandboxes for code execution](#7-sandboxes-for-code-execution)
8. [Identity and access](#8-identity-and-access)
9. [Security](#9-security)
10. [Observability](#10-observability)
11. [Limits, scaling and cost](#11-limits-scaling-and-cost)
12. [Releases and evaluation](#12-releases-and-evaluation)
13. [Troubleshooting](#13-troubleshooting)
14. [Interview questions](#14-interview-questions)
15. [Glossary](#15-glossary)

---

## 1. What an Agent Is (Infrastructure View)

A normal LLM app sends one prompt and gets one answer. An agent repeats a loop: the model selects a tool, the runtime calls it, and the result goes back to the model. For the platform, this changes the workload type.

```
user goal → [ model → tool call → tool result ]×N → final answer
```

### Terms used in this sheet
- **Run**: one execution of the agent loop for one user request. A run has many steps.
- **Step**: one model call, plus the tool calls that the model asks for.
- **Session**: one conversation with one user. A session contains many runs. Its history is the short-term memory.
- **Task**: only the protocol object with this name in MCP and A2A (see sections 5 and 6).

### How an agent differs from a normal web service

| Property | Normal API request | Agent run |
|---|---|---|
| Duration | Milliseconds | Seconds to hours |
| Cost per request | Small and fixed | Large and variable (tokens × steps) |
| Path | Fixed by code | Selected by the model at run time |
| State | Usually stateless | Session history, checkpoints, memory |
| Side effects | Known in advance | Any tool the agent can call |
| Code it runs | Your code | Can run model-generated code |
| Main bottleneck | CPU, database | LLM rate limits and latency |

The platform must answer five questions. Where does the run execute? Where is its state? What can it touch? Who is it acting for? How do we see and stop it?

---

## 2. Reference Architecture

Each component has one job. You can buy a managed version or run your own version of most of them.

```
client → API / chat front end → run queue → agent workers ─┬→ LLM gateway → model providers
                                                           ├→ tool layer (MCP servers, APIs)
                                                           ├→ sandbox (code, browser)
                                                           └→ state store (sessions, checkpoints, memory)
                 all components → traces, metrics, audit log
```

| Component | Job | Examples |
|---|---|---|
| Front end / API | Authenticates the user. Starts a run. Streams progress. | Your API, chat UI, Slack bot |
| Run queue | Decouples long runs from HTTP requests. Gives retries and back-pressure. | Amazon Simple Queue Service (SQS), Pub/Sub, Kafka, Redis streams |
| Agent workers | Execute the loop. Mostly I/O-bound. | Pods with LangGraph, Strands Agents, Google Agent Development Kit (ADK), OpenAI Agents SDK, Claude Agent SDK |
| LLM gateway | One place for provider keys, budgets, rate limits, fallback | See [AI/ML sheet, section 8](ai-ml-infrastructure-cheatsheet.md#8-llm-api-usage-gateway-limits-cost) |
| Tool layer | Exposes internal systems to agents with auth and audit | MCP servers, internal APIs, an MCP gateway |
| Sandbox | Isolates model-generated code and browsing | gVisor, Kata Containers, Firecracker microVMs, managed code interpreters |
| State store | Session history, checkpoints, long-term memory | PostgreSQL, Redis, DynamoDB, Firestore, a vector database |
| Retrieval | Finds documents to add to the prompt | OpenSearch, pgvector, Vertex AI Vector Search |
| Observability | Traces of each run, token cost, audit of tool calls | OpenTelemetry (OTel), Langfuse, LangSmith, Arize Phoenix |

Retrieval-Augmented Generation (RAG) is the pattern of adding retrieved documents to the prompt. Agents often call retrieval as one more tool.

---

## 3. Where to Run Agents

You can run agent code on your own Kubernetes cluster or on a managed agent runtime. The choice is about control, isolation and how much you must build.

### Self-hosted on Kubernetes
- Run agent workers as a Deployment. Scale them on queue depth, not CPU (see section 11).
- Run untrusted code in a separate sandbox pod with a strong runtime (see section 7).
- Use the same platform tools as other services: GitOps, Horizontal Pod Autoscaler (HPA) or Kubernetes Event-Driven Autoscaling (KEDA), NetworkPolicy, workload identity.
- `kagent` is a Cloud Native Computing Foundation (CNCF) project that defines agents and tools as Kubernetes resources.

### Managed runtimes

| Cloud | Service | Parts |
|---|---|---|
| AWS | Amazon Bedrock AgentCore | Runtime (serverless host for any framework and model), Gateway (turns APIs and Lambda functions into MCP tools), Memory, Identity, Code Interpreter, Browser, Observability |
| GCP | Vertex AI Agent Engine. Newer docs call it Gemini Enterprise Agent Platform. | Agent Runtime, Sessions, Memory Bank. ADK is the open-source framework. |
| Google Kubernetes Engine (GKE) | Agent Sandbox | Managed version of the Kubernetes Agent Sandbox project, with gVisor |

The AgentCore parts are modular. You can use one part, such as Gateway or Identity, with agents that run elsewhere.

### Self-hosted vs managed

| Factor | Self-hosted on Kubernetes | Managed runtime |
|---|---|---|
| Control of network and data | Full | Limited to the provider's options |
| Session isolation | You build it (sandbox pods, gVisor) | Built in (for example, one microVM per session in AgentCore Runtime) |
| Long runs | No limit, but you handle restarts | Provider limits on run time and payload |
| Work to operate | High | Low |
| Lock-in | Low | Higher: memory, identity and gateway APIs are provider-specific |
| Cost model | Nodes, always on | Pay per use |

A common middle path: run agents on Kubernetes, and use managed parts only for the hard pieces, such as code interpreters or credential vaults.

---

## 4. State, Memory and Durable Execution

An agent run can last a long time and call slow tools. If a worker restarts in the middle, the run must continue and must not repeat side effects. State design decides this.

### Types of state

| State | Lifetime | Where to keep it |
|---|---|---|
| Run checkpoint (current step, tool results so far) | One run | PostgreSQL, Redis, DynamoDB; framework checkpointers (for example, LangGraph) |
| Session history (messages) | One conversation | PostgreSQL, DynamoDB, Firestore, managed Sessions |
| Long-term memory (facts about a user or project) | Many sessions | Vector database or key-value store; managed Memory (AgentCore Memory, Memory Bank) |
| Files and artifacts | Varies | Object storage (S3, Cloud Storage) |

### Rules
- Keep workers stateless. Write a checkpoint after every step. Any worker can then continue the run.
- Use durable execution for long or important runs. A durable execution engine records each step and replays from the last good step after a crash. Examples: Temporal, AWS Step Functions, LangGraph with a persistent checkpointer.
- Make every tool call with side effects idempotent. Pass an idempotency key, for example `run_id + step_number`. A replay then does not create a second ticket or a second payment.
- Scope long-term memory per user or tenant. One user's memory must never appear in another user's prompt.
- Treat memory as untrusted input. An attacker can write false facts into memory that change later runs (memory poisoning).
- Set retention on session history and memory. They often contain Personally Identifiable Information (PII).
- Keep the context window small. Summarize old messages (compaction) when the history grows. Long context costs more and gives worse answers.

---

## 5. Tools and MCP

A tool is a function the model can ask the runtime to call. The Model Context Protocol (MCP) is the open standard to connect agents to tools and data. An MCP server exposes tools. The MCP client in the agent calls them.

MCP and A2A are now projects of the Agentic AI Foundation (AAIF), which is part of the Linux Foundation.

### MCP basics
- Messages use JSON-RPC 2.0 (a request/response format in JavaScript Object Notation (JSON)).
- Server features: **tools** (actions), **resources** (data to read), **prompts** (templates).
- The protocol version is a date string, for example `2026-07-28`. Clients and servers agree on one version.
- **Transports**:
  - `stdio`: the client starts the server as a local subprocess. The server has the same rights as the user. It is good for developer machines, not for shared services.
  - Streamable HTTP: the server has one HTTP endpoint, for example `/mcp`, that accepts POST. This is the transport for remote, shared servers.
  - The older HTTP+SSE transport (Server-Sent Events) is deprecated. Do not build new servers on it.

### Streamable HTTP: what changed in revision 2026-07-28
Revision 2026-07-28 made the transport stateless. Many servers still run older revisions, so check which revision a server uses.

| Item | Older revisions (2025) | Since revision 2026-07-28 |
|---|---|---|
| Sessions | `Mcp-Session-Id` header; the server keeps session state | No protocol sessions. Servers ignore `Mcp-Session-Id`. |
| Load balancing | Needs session affinity or a shared session store | Any replica can serve any request |
| GET stream for server messages | Yes | Removed. Servers return 405 to GET and DELETE. |
| Response | JSON or an SSE stream on the POST | Same: `application/json` or `text/event-stream` |
| Broken stream | Resume with `Last-Event-ID` | No resume. The client sends the request again with a new ID. |
| Routing headers | `MCP-Protocol-Version` | Also `Mcp-Method` on all requests, and `Mcp-Name` on `tools/call`, `resources/read`, `prompts/get` |

The `Mcp-Method` and `Mcp-Name` headers are important for infrastructure. A gateway or load balancer can route, rate-limit or block one tool without reading the JSON body.

The same revision deprecated the Roots, Sampling and Logging features. It moved long-running tasks to an extension (`io.modelcontextprotocol/tasks`) with polling through `tasks/get`.

### Authorization for remote MCP servers
- A protected MCP server is an OAuth 2.1 resource server. An authorization server issues its tokens.
- The server publishes Protected Resource Metadata (Request for Comments (RFC) 9728) at `/.well-known/oauth-protected-resource`. The client finds the authorization server from it.
- The client sends a `resource` parameter (Resource Indicators, RFC 8707). The token is then valid for this one server only (audience binding).
- The server must accept only tokens issued for itself. It must not pass the client's token to an upstream API (token passthrough). To call an upstream API, it gets its own token, for example with token exchange (RFC 8693).
- Authorization in MCP is optional. A server without auth on an internal network is still an open door for every agent that can reach it.
- `stdio` servers do not use this flow. They get credentials from environment variables.

### Running MCP servers in production
- Run remote MCP servers like any internal API: Deployment, Service, readiness probe, Transport Layer Security (TLS), autoscaling.
- Put an MCP gateway in front of many servers. It gives one endpoint, one auth check, an allowlist of servers and tools, and one audit log. Examples: AgentCore Gateway, Envoy AI Gateway, Kong AI Gateway.
- SSE responses are long-lived. Set load balancer idle timeouts longer than the longest tool call. Turn off response buffering in proxies, for example `proxy_buffering off` in NGINX. The Amazon Elastic Kubernetes Service (EKS) and GKE timeouts are in [aws-eks-cheatsheet.md](aws-eks-cheatsheet.md#from-the-internet-to-a-pod-on-eks-the-full-path) and [gcp-bigquery-cheatsheet.md](gcp-bigquery-cheatsheet.md#from-the-internet-to-a-pod-on-gke-the-full-path).
- Because a broken stream is not resumed, tools with side effects must be idempotent.
- Keep a registry of approved MCP servers. Pin their versions. A third-party server is code that runs with your credentials.
- Tool descriptions go into the model's prompt. A malicious server can hide instructions in a description (tool poisoning). Review descriptions when you approve or upgrade a server.

---

## 6. Agent-to-Agent: A2A

Agent2Agent (A2A) is an open protocol for one agent to call another agent, often from a different team or vendor. MCP connects an agent to tools. A2A connects an agent to other agents.

- A2A v1.0 is the first stable version (2026).
- Each agent publishes an **Agent Card** at `/.well-known/agent-card.json`. The card describes the agent's skills, endpoint and auth. Older guides use `/.well-known/agent.json`.
- v1.0 supports signed Agent Cards. The caller can then verify who published the card.
- Work is a **task** with a lifecycle (for example, submitted, working, input required, completed, failed). The caller can stream updates or poll.
- Transports: JSON-RPC over HTTP, gRPC and REST.

### Infrastructure points
- Treat every remote agent as an external API. Authenticate it, set timeouts, and rate-limit it.
- Do not trust the content another agent returns. It is untrusted input for your model.
- Pass a trace context (W3C `traceparent`) across agents. Without it, you cannot follow one user request across several agents.
- Limit call depth. Agent A calls B, and B calls A, creates a loop that costs money until a limit stops it.

---

## 7. Sandboxes for Code Execution

Many agents write and run code, or open web pages. This code comes from a model that can read attacker content. Run it as untrusted code, never in the agent worker itself.

### Isolation levels

| Level | Technology | Isolation | Start time |
|---|---|---|---|
| Container only | runc (normal containers) | Weak. The kernel is shared. | Fast |
| User-space kernel | gVisor (`runsc`) | Strong. Intercepts system calls. | Fast |
| MicroVM | Kata Containers, Firecracker | Strongest. Own kernel per sandbox. | Slower |
| Managed | AgentCore Code Interpreter, hosted sandbox services | Provider-managed | Fast |

### Agent Sandbox for Kubernetes
Agent Sandbox (`kubernetes-sigs/agent-sandbox`) is a Kubernetes Special Interest Group (SIG) Apps project for isolated, stateful, single-pod sandboxes. It uses a pluggable runtime through `RuntimeClass`, usually gVisor or Kata. The project is still in development, so check the current fields before use.

- `Sandbox`: one isolated pod with a stable identity and optional persistent storage.
- `SandboxTemplate`: a reusable sandbox definition.
- `SandboxClaim`: a request for a sandbox from a template.
- `SandboxWarmPool`: pre-started sandboxes, so a claim gets one in under a second.

```yaml
apiVersion: agents.x-k8s.io/v1beta1
kind: Sandbox
metadata:
  name: run-1234
  namespace: agent-sandboxes
spec:
  podTemplate:
    spec:
      runtimeClassName: gvisor          # strong isolation
      automountServiceAccountToken: false
      containers:
      - name: python
        image: python:3.12-slim
        resources:
          limits: { cpu: "1", memory: 1Gi }
```

### Sandbox rules
- Use a strong runtime (gVisor or a microVM). Do not run model code in a normal container.
- Give the sandbox no cloud credentials and no Kubernetes service account token.
- Deny network egress by default. Allow only what the task needs, through an egress proxy with an allowlist.
- Set CPU, memory, disk and time limits. Kill the sandbox at the end of the run.
- Use one sandbox per run or per session. Never share one between users.
- Use a warm pool when start time matters.

### Default-deny egress for sandboxes

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sandbox-egress
  namespace: agent-sandboxes
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:                                 # DNS only
    - namespaceSelector:
        matchLabels: { kubernetes.io/metadata.name: kube-system }
      podSelector:
        matchLabels: { k8s-app: kube-dns }
    ports:
    - { protocol: UDP, port: 53 }
    - { protocol: TCP, port: 53 }
  - to:                                 # the egress proxy with the allowlist
    - namespaceSelector:
        matchLabels: { kubernetes.io/metadata.name: egress-proxy }
    ports:
    - { protocol: TCP, port: 3128 }
```

A NetworkPolicy works only when the cluster's Container Network Interface (CNI) plugin enforces it.

---

## 8. Identity and Access

An agent acts for a user, but it runs as a workload. The platform must keep two identities clear: who the agent is, and which user it acts for.

| Identity | What it is | How to get it |
|---|---|---|
| Workload identity | The agent service itself | AWS Identity and Access Management (IAM) Roles for Service Accounts (IRSA) or EKS Pod Identity on AWS. Workload Identity Federation for GKE on GCP. |
| User-delegated identity | The agent acting for one user | OAuth tokens for that user, with limited scopes. Token exchange (on-behalf-of). A credential vault such as AgentCore Identity. |

### Rules
- Do not give the agent one powerful service account that every user shares. Any user can then make the agent do anything that account can do (confused deputy).
- Call user-facing systems (tickets, email, documents) with the user's delegated token. The agent can then see only what the user can see.
- Give each tool the smallest scope. Make tools read-only by default. Make write tools separate and narrow.
- Require human approval for actions that are destructive, expensive or external: delete, deploy, payment, sending a message.
- Use short-lived tokens. Keep refresh tokens in a vault, not in the prompt, the session history or logs.
- Log every tool call with: run ID, user, agent version, tool, arguments, result status. This is the audit log.

---

## 9. Security

Agents have the risks of LLM apps plus the risks of automation with credentials. Prompt injection is the main risk: text in a web page, email, file or tool result gives the model new instructions. The basics are in the [AI/ML sheet, section 12](ai-ml-infrastructure-cheatsheet.md#12-security).

### The "lethal trifecta"
An agent is at high risk when it has all three of these:
1. Access to private data.
2. Exposure to untrusted content (web pages, emails, issues, files from outside).
3. A way to send data out (HTTP calls, email, links, image URLs).

An attacker can then use injected text to steal the data. Remove at least one of the three for each agent. Egress control is usually the easiest one for the platform to remove.

### OWASP Top 10 for Agentic Applications (2026)
The Open Worldwide Application Security Project (OWASP) published this list in December 2025.

| ID | Risk | Platform control |
|---|---|---|
| ASI01 | Agent goal hijacking | Input isolation, least privilege, human approval |
| ASI02 | Tool misuse and exploitation | Narrow tools, argument validation, rate limits |
| ASI03 | Identity and privilege abuse | Delegated user tokens, no shared superuser account |
| ASI04 | Agentic supply chain vulnerabilities | Approved MCP server registry, pinned versions, image scanning |
| ASI05 | Unexpected code execution | Sandboxes with strong runtimes and no credentials |
| ASI06 | Memory and context poisoning | Per-user memory, validation, retention |
| ASI07 | Insecure inter-agent communication | Authenticated A2A, signed Agent Cards, treat replies as untrusted |
| ASI08 | Cascading failures | Step, depth and budget limits; circuit breakers |
| ASI09 | Human-agent trust exploitation | Clear approval prompts that show the real action |
| ASI10 | Rogue agents | Monitoring of behavior, kill switch, audit log |

### Controls checklist
- Egress allowlist for agent workers and sandboxes.
- An allowlist of MCP servers and tools for each agent.
- Validate tool arguments on the server side. Never trust the model to send safe values.
- Content filters or guardrails on input and output (for example, Bedrock Guardrails or Model Armor).
- A kill switch: a flag that stops all runs of an agent version at once.
- Red-team tests for prompt injection in the evaluation suite (see section 12).

---

## 10. Observability

You cannot debug an agent from logs of single requests. One run has many model calls and tool calls, selected at run time. Use traces with one root span per run.

### Trace structure (OpenTelemetry GenAI conventions)
The OTel GenAI semantic conventions define agent spans. Their status is still Development, so names can change.

```
invoke_agent support-agent          (root span for the run)
├── chat <model>                    (one model call: tokens, latency)
├── execute_tool search_tickets     (one tool call: arguments, status)
├── chat <model>
└── execute_tool create_ticket
```

Useful attributes: `gen_ai.operation.name`, `gen_ai.agent.name`, `gen_ai.tool.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`.

### Metrics to watch

| Metric | Why |
|---|---|
| Run success rate | Main quality signal for users |
| Run duration p50 / p95 | User experience; timeout tuning |
| Steps per run, tool calls per run | A sudden rise often means a loop or a worse model |
| Tokens and cost per run, per team, per agent version | Budget and chargeback |
| Tool error rate and latency, per tool | Finds the broken dependency |
| Runs stopped by a limit (steps, time, budget) | Loops and runaway runs |
| Human approval wait time | Can be the slowest part of the run |
| LLM 429 rate | Provider limits; capacity planning |

### Rules
- Put the run ID and session ID on every span, log line and tool call.
- Propagate trace context into MCP servers and remote agents.
- Prompts and tool results often contain PII. Redact or sample them. Restrict who can read full traces.
- Tools: Langfuse, LangSmith, Arize Phoenix, Datadog LLM Observability, AgentCore Observability (built on CloudWatch and OTel). Send the same OTel data to your normal stack too.

---

## 11. Limits, Scaling and Cost

An agent decides how many steps to take. Without limits, one bad run can loop for hours and spend a large budget. Limits are a reliability control and a cost control.

### Limits for every run
- Maximum steps (model calls).
- Maximum tool calls, and maximum calls per tool.
- Maximum tokens and maximum cost.
- Maximum wall-clock time.
- Maximum sub-agent depth.
- Per-user and per-tenant concurrency.

When a run reaches a limit, stop it, save the state, and return a clear message. Count limit hits as a metric.

### Scaling
- Do not keep an HTTP request open for a long run. Accept the request, put the run on a queue, and return a run ID. Stream progress with SSE or WebSocket, or let the client poll.
- Agent workers wait for the LLM most of the time. CPU is low. Scale on queue depth, not CPU.
- The real limit is often the provider's tokens per minute. More workers do not help when the gateway returns 429.
- For graceful shutdown, give pods a long `terminationGracePeriodSeconds`, or checkpoint and let another worker continue. With checkpoints, Spot nodes are safe for workers.

### Scale workers on queue depth (KEDA)

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: agent-worker
spec:
  scaleTargetRef:
    name: agent-worker                  # the Deployment
  minReplicaCount: 1
  maxReplicaCount: 50                   # keep under the LLM rate limit
  triggers:
  - type: aws-sqs-queue
    metadata:
      queueURL: https://sqs.eu-west-1.amazonaws.com/111122223333/agent-runs
      queueLength: "5"                  # runs per replica
      awsRegion: eu-west-1
    authenticationRef:
      name: keda-aws
```

KEDA scales a Deployment on external metrics, such as queue length.

### Cost controls
- Use a small, cheap model for simple steps (routing, classification). Use a large model only for hard steps.
- Use prompt caching for the long system prompt and tool definitions. They repeat in every step.
- Give the agent only the tools it needs. Every tool definition adds tokens to every step.
- Compact long histories.
- Report cost per successful run, not only cost per token. A cheap model that needs more steps can cost more.

---

## 12. Releases and Evaluation

An agent's behavior depends on the prompt, the model, the tool set and the tool descriptions. A change to any of them is a release. A model upgrade by the provider is also a release.

- Version them together as one agent version. Pin the model version. Do not use a "latest" alias in production.
- Keep an evaluation suite: a set of real tasks with expected results. Run it in Continuous Integration (CI) for every change.
- Score with exact checks where you can (the right tool was called, the right ticket was created). Use an LLM as a judge only for free text.
- Add prompt-injection and unsafe-action tests to the suite.
- Roll out with a canary: send a small percent of runs to the new version. Compare success rate, steps, cost and errors. Roll back on regression.
- Run new tools in a read-only or dry-run mode first.
- Record the agent version on every trace, so you can compare versions.

---

## 13. Troubleshooting

| Symptom | Likely cause | Check / fix |
|---|---|---|
| Run never ends, cost grows | Loop: the same tool call repeats | Trace: repeated `execute_tool` spans. Add step and repeat-call limits. |
| Many 429 errors | Provider tokens-per-minute limit | Gateway metrics. Lower worker concurrency. Add fallback models. Request more quota. |
| Tool created twice | Retry or replay without idempotency | Add idempotency keys (`run_id + step`) to tool calls |
| Run fails after a deploy | Worker killed in the middle of a run | Checkpoint per step. Longer grace period. Resume from the queue. |
| Streaming stops after about 60 s | Load balancer or proxy idle timeout; proxy buffering | Raise idle timeouts. Turn off buffering. Send keep-alive events. |
| MCP calls fail across replicas (older servers) | Server keeps session state; no affinity | Session affinity or a shared session store. Or upgrade to revision 2026-07-28. |
| MCP 401 / 403 | Token audience is wrong; missing `resource` parameter | Check the token `aud` claim against the server URL |
| Agent sees another user's data | Shared service account or shared memory | Delegated user tokens; per-user memory scope |
| Quality dropped, no code change | Provider changed the model behind an alias | Pin model versions. Run the evaluation suite on a schedule. |
| Sandbox can reach the internet | No NetworkPolicy, or the CNI does not enforce it | Test egress from a sandbox pod. Check the CNI. |

---

## 14. Interview Questions

### "How do you run AI agents in production on Kubernetes?"
Separate the parts. The API accepts a run and puts it on a queue. Stateless workers execute the loop and write a checkpoint after each step. All model calls go through an LLM gateway with budgets and rate limits. Tools are MCP servers behind a gateway with auth and an allowlist. Model-generated code runs in gVisor sandboxes with no credentials and default-deny egress. Every run is one trace with the run ID, user and agent version. Workers scale on queue depth.

### "What is MCP, and what does it change for the platform team?"
MCP is the standard protocol between agents and tools. For the platform, an MCP server is one more internal API. It needs a Deployment, TLS, OAuth 2.1 auth, rate limits and audit. Since revision 2026-07-28, Streamable HTTP is stateless, so any replica can serve any request. The `Mcp-Method` and `Mcp-Name` headers let a gateway control single tools. The platform also keeps a registry of approved servers, because each server is code that runs with company credentials.

### "MCP vs A2A?"
MCP connects an agent to tools and data. A2A connects an agent to another agent, often owned by another team. A2A agents publish an Agent Card at `/.well-known/agent-card.json` and exchange tasks. For both, authenticate the caller, set timeouts, and treat the returned content as untrusted.

### "An agent runs model-generated code. How do you make it safe?"
Never run it in the agent worker. Use a sandbox with a strong runtime: gVisor or a microVM. Give it no cloud credentials and no service account token. Deny egress, or allow only an egress proxy with an allowlist. Set CPU, memory and time limits. Use one sandbox per run and delete it at the end. Use a warm pool if start time is a problem.

### "How do you stop an agent from leaking data through prompt injection?"
You cannot fully prevent injection in the model, so limit what it can do. Check the lethal trifecta: private data, untrusted content and a way out. Remove one, usually the way out, with egress control. Use delegated user tokens so the agent sees only the user's data. Require human approval for external or destructive actions. Log every tool call.

### "Your LLM bill doubled this month. Where do you look?"
Look at cost per run and steps per run, by agent version and team. A rise in steps usually means a loop, a worse prompt, or a new model that needs more steps. Check limit hits and repeated tool calls in traces. Then fix: step and budget limits, prompt caching, smaller models for simple steps, fewer tool definitions.

### "A worker pod restarts in the middle of a run. What happens?"
With good design, nothing is lost. The run is still on the queue, or a lease expires. Another worker loads the last checkpoint and continues from that step. Tool calls with side effects use idempotency keys, so a repeated call does not do the action twice. Without checkpoints, the run starts again and can repeat side effects.

### "Managed agent runtime or self-hosted?"
Managed runtimes (AgentCore, Agent Engine) give session isolation, memory, identity and code sandboxes with little work. They have limits and more lock-in. Self-hosted gives full control of network and data but you must build isolation and state. Many teams self-host the workers and buy the hard parts, such as code interpreters or a credential vault.

---

## 15. Glossary

- **A2A (Agent2Agent)**: open protocol for one agent to call another agent.
- **AAIF (Agentic AI Foundation)**: Linux Foundation group that hosts MCP and A2A.
- **Agent**: a program in which an LLM calls tools in a loop to complete a goal.
- **Agent Card**: JSON document that describes an A2A agent's skills, endpoint and auth.
- **Checkpoint**: saved state of a run after a step. Another worker can continue from it.
- **Compaction**: summarizing old messages to keep the context window small.
- **Confused deputy**: a service with high rights that does an action for a caller who does not have those rights.
- **Context window**: the maximum number of tokens the model can read in one call.
- **Durable execution**: an engine records each step and replays from the last good step after a crash.
- **Egress proxy**: a proxy that all outbound traffic must use. It allows only listed destinations.
- **gVisor**: a user-space kernel that isolates containers. Its runtime is `runsc`.
- **Human-in-the-loop**: a person must approve a step before the agent continues.
- **Idempotency key**: a unique key sent with a request, so a repeat of the request has no extra effect.
- **JSON-RPC**: a simple remote procedure call format in JSON. MCP and A2A use it.
- **Lethal trifecta**: private data, untrusted content and a way to send data out, all in one agent.
- **MCP (Model Context Protocol)**: open protocol between agents and tools or data sources.
- **Memory poisoning**: an attacker writes false data into agent memory to change later runs.
- **MicroVM**: a small virtual machine with its own kernel that starts fast (for example, Firecracker).
- **Prompt injection**: text in input data that gives the model new instructions.
- **RAG (Retrieval-Augmented Generation)**: adding retrieved documents to the prompt.
- **Run**: one execution of the agent loop for one user request.
- **Session**: one conversation with one user. It contains many runs.
- **SSE (Server-Sent Events)**: HTTP response that streams events from server to client.
- **Step**: one model call plus the tool calls it asks for.
- **Token exchange**: OAuth flow (RFC 8693) that swaps one token for another, for example for an upstream API.
- **Token passthrough**: a server forwards the client's token to another API. MCP forbids it.
- **Tool**: a function the model can ask the runtime to call.
- **Tool poisoning**: hidden instructions in a tool description from a malicious server.
- **Warm pool**: sandboxes or pods started in advance, so a request gets one fast.
