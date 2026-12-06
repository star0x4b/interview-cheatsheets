# Kafka DevOps / SRE Field Manual

This manual is an operations reference for Apache Kafka, Confluent Platform and Strimzi. It is for an experienced DevOps or Site Reliability Engineering (SRE) engineer who will run Kafka in production. Each section starts with a short explanation, then gives the details. Hard terms are in the glossary at the end.

---

## Table of Contents

1. [Core Concepts](#1-core-concepts)
2. [Architecture Deep Dive](#2-architecture-deep-dive)
3. [ZooKeeper vs KRaft](#3-zookeeper-vs-kraft)
4. [Distribution Comparison: Apache vs Confluent vs Strimzi](#4-distribution-comparison-apache-vs-confluent-vs-strimzi)
5. [Installation & Deployment](#5-installation--deployment)
6. [Configuration Essentials](#6-configuration-essentials)
7. [Security](#7-security)
8. [Monitoring & Observability](#8-monitoring--observability)
9. [Day-2 Operations & Maintenance](#9-day-2-operations--maintenance)
10. [Patching & Version Upgrades](#10-patching--version-upgrades)
11. [Performance Tuning](#11-performance-tuning)
12. [Troubleshooting Playbook](#12-troubleshooting-playbook)
13. [Disaster Recovery & Multi-Region](#13-disaster-recovery--multi-region)
14. [Distribution-Specific Pitfalls](#14-distribution-specific-pitfalls)
15. [Interview Preparation](#15-interview-preparation)
16. [Quick Reference & Cheatsheets](#16-quick-reference--cheatsheets)
17. [Glossary](#17-glossary)

---

## 1. Core Concepts

This section gives the basic terms and guarantees of Kafka. Almost every operations decision depends on them.

### 1.1 What Kafka is

Kafka is a **distributed, append-only commit log** with a publish/subscribe (pub/sub) API on top. Three properties drive almost every design decision:

- **Durable**: Kafka writes data to disk. It copies the data to other brokers before it sends the acknowledgement.
- **Ordered**: order is strict inside one partition. There is no order across partitions.
- **Replayable**: consumers control their own position. Kafka does not delete data when a consumer reads it.

Do not think of Kafka as a queue. Kafka is a log. Consumers read at their own speed and can go back to older records.

### 1.2 Building blocks

| Term | Definition | Operational note |
|---|---|---|
| **Broker** | One Kafka server process | Stateful: it has assigned partitions and disk |
| **Topic** | A named stream of records | Logical only. Kafka splits it into partitions on disk |
| **Partition** | An ordered log that does not change; the unit of parallelism | Fixed to brokers. You cannot change its keys cheaply |
| **Replica** | A copy of a partition on another broker | One replica is the leader. The others are followers |
| **Leader** | The replica that handles all reads and writes | Kafka elects a new leader when a broker fails |
| **ISR** | In-Sync Replicas: replicas that are up to date with the leader | Only ISR members can become leader |
| **Offset** | The sequence ID of a record in a partition | The consumer's bookmark. Kafka stores it in `__consumer_offsets` |
| **Producer** | Writes records to topics | Selects the partition by key hash or round-robin |
| **Consumer** | Reads records from topics | In a group, each partition goes to only one consumer. One consumer can read many partitions |
| **Consumer Group** | A set of consumers that share the load of a topic | Kafka divides the partitions across group members |
| **Controller** | The node that manages cluster metadata | One elected broker in old ZooKeeper (ZK) mode. A quorum in KRaft |

### 1.3 The main mental model

Partitions are **the unit of parallelism, ordering and assignment**, all at the same time. Most Kafka operations questions come down to this: "How are the partitions placed, and which broker leads each one?"

- More partitions give more parallelism. They also give more files, more replication work, slower controller failover and longer rebalances.
- In practice, you **cannot change the partition count**. You can add partitions, but you cannot remove them. Adding partitions breaks key-based ordering.
- A consumer group has at most `N` active consumers, where `N = partition count`.

### 1.4 Delivery semantics

Delivery semantics tell you how many times a record can arrive. Select them based on how much loss or duplication the application accepts.

| Semantic | How | Cost |
|---|---|---|
| **At-most-once** | Auto-commit before processing | Data loss is possible |
| **At-least-once** | Commit after processing | Duplicates are possible. This is the default |
| **Exactly-once** (EOS) | Idempotent producer + transactions | About 20% less throughput, more complex |

Exactly-once semantics (EOS) work **inside one Kafka cluster only**. After data leaves Kafka, the application must handle duplicates.

### 1.5 Acknowledgements (`acks`)

The producer setting `acks` controls how many replicas must confirm a write. It is the main durability setting on the producer side.

- `acks=0`: the producer does not wait for a confirmation. Do not use it in production.
- `acks=1`: the leader confirms. You lose data if the leader fails before replication.
- `acks=all` (or `-1`): all ISR members confirm. This is the only safe choice for durability.

The durability baseline is `acks=all` + `min.insync.replicas=2` with a replication factor (RF) of 3. With these settings, the loss of one broker never causes data loss. If two brokers fail, the partition stops accepting writes. It does not risk corruption.

---

## 2. Architecture Deep Dive

This section explains how Kafka stores, copies and serves data. You need it to read metrics and fix problems.

### 2.1 Storage layout

Each partition is a directory on disk. It contains these files:

```
my-topic-0/
├── 00000000000000000000.log     # Records
├── 00000000000000000000.index   # Offset → byte position
├── 00000000000000000000.timeindex # Timestamp → offset
└── leader-epoch-checkpoint
```

Kafka splits the log into **segments**. A new segment starts after 1 GB or 7 days, whichever comes first (default). Kafka deletes or compacts old segments according to the retention policy.

**Retention policies:**
- `delete` (default): Kafka drops segments that are older than `retention.ms` or bigger than `retention.bytes`.
- `compact`: Kafka keeps the latest value for each key (for example, `__consumer_offsets`).
- `compact,delete`: both. Changelog topics use it.

### 2.2 Replication protocol

1. The producer sends to the **partition leader**.
2. The leader appends the record to its local log.
3. The followers fetch from the leader. This is a pull model, not a push model.
4. When all ISR members have the record, Kafka marks it as **committed**.
5. Consumers can see only committed records.

**High watermark (HW)**: the highest offset that all ISR members have. Consumers can read only up to the HW.

### 2.3 The controller

The controller manages the state of the whole cluster. This includes partition leadership, ISR changes, brokers that join or leave, and topic create and delete.

- In **ZooKeeper mode**, one broker is the elected controller. The state is in ZK.
- In **KRaft mode**, a quorum of controller nodes manages the state. They use a metadata log (`__cluster_metadata`) that Raft replicates.

When a broker fails, the controller moves the leadership of its partitions to other ISR members.

### 2.4 Consumer group coordination

Each group has a **group coordinator**. This is the broker that hosts the group's partition of `__consumer_offsets`. The coordinator does these tasks:
- It handles group members that join or leave.
- It starts a **rebalance** when the membership changes.
- It stores the committed offsets.

A **rebalance** assigns the partitions to the consumers again. Rebalances cause disruption, because all consumers pause. To reduce the impact:
- Use the **cooperative sticky assignor** (`cooperative-sticky`). Rebalances are incremental, so only the moved partitions pause.
- Use **static membership** (`group.instance.id`). A short consumer restart then does not start a rebalance.

### 2.5 The ecosystem

Kafka has a set of related tools around the core broker. Know what each one does, because you often operate them too.

| Component | Purpose | Notes |
|---|---|---|
| **Kafka Connect** | Plug-in connectors to and from external systems | Runs as a distributed worker cluster. Its configs are also stored in topics |
| **Kafka Streams** | Java Virtual Machine (JVM) library for stream processing | Runs inside your app. Uses Kafka for state (changelog topics) |
| **ksqlDB** | SQL on top of Kafka Streams | Confluent product. It has its own server |
| **Schema Registry** | Stores Avro, Protobuf and JSON schemas | First from Confluent. Open alternatives exist (Apicurio) |
| **MirrorMaker 2** | Replication between clusters | Built on Connect. Replaces MirrorMaker 1 (MM1) |
| **Cruise Control** | Automatic partition rebalancing | LinkedIn project. Strimzi includes it |

---

## 3. ZooKeeper vs KRaft

KRaft (Kafka Raft) is the largest architecture change in Kafka of the last few years. It removes ZooKeeper. Know this topic very well for interviews.

### 3.1 Why Kafka removed ZooKeeper

- You had to operate two distributed systems (Kafka + ZK). Each system had its own problems.
- Metadata operations were slow, because they waited for ZK znode writes.
- Controller failover had to read all metadata from ZK. With many partitions, this took minutes on large clusters.
- The controller's in-memory state and ZK were sometimes different.
- Clusters with 200k+ partitions were very hard to operate.

### 3.2 KRaft (Kafka Raft)

Kafka stores its own metadata in the internal topic `__cluster_metadata`. Raft replicates this topic among the **controller nodes**.

Roles in KRaft:
- **Controller-only nodes**: run the Raft quorum. They hold no data partitions.
- **Broker-only nodes**: hold data. They do no controller work.
- **Combined nodes**: do both. Use them only for small non-production clusters (see 3.5).

### 3.3 Practical differences

| Aspect | ZooKeeper | KRaft |
|---|---|---|
| External dependency | Yes (3+ ZK nodes) | No |
| Controller failover | Seconds to minutes | Sub-second |
| Max partitions (practical) | ~200k | Millions |
| Metadata access | RPC to ZK | Local snapshot on every broker |
| Operational complexity | High | Lower (one system) |
| Migration | N/A | One-way from ZK to KRaft |

### 3.4 Version timeline

- Kafka 2.8 (2021): KRaft preview.
- Kafka 3.3 (2022): KRaft is production-ready.
- Kafka 3.5: tools for ZK-to-KRaft migration.
- Kafka 3.9 (2024): the last release that supports ZK. It is the "bridge" release for migration.
- Kafka 4.0 (2025): **ZooKeeper is removed completely**.

A new cluster in 2026 uses KRaft. If you get an existing ZK cluster, plan its migration to KRaft.

### 3.5 KRaft pitfalls to know

- **Do not use combined mode in production.** Controller work can slow down the data path.
- **Controller quorum size**: 3 controllers survive 1 failure. 5 controllers survive 2 failures. Do not use 2 or 4: they give no extra majority benefit and add work.
- **Migration is one-way.** After you commit it, you cannot roll back.
- Early KRaft releases had bugs in metadata log compaction. Use a recent patch release (3.6+, better 3.7+ or 4.x).

---

## 4. Distribution Comparison: Apache vs Confluent vs Strimzi

You can run Kafka from three main distributions. They differ in cost, support, and how much work you must do yourself.

### 4.1 Apache Kafka (upstream)

**What it is:** the reference open-source distribution from the Apache Software Foundation. It is only a tarball. You add everything else yourself.

**Pros:**
- Free. There is no license complexity.
- Maximum flexibility.
- New features come here first.

**Cons:**
- You operate everything: ZK or KRaft, the Connect cluster, a Schema Registry alternative, and monitoring.
- No commercial support.
- No native Kubernetes (K8s) support. You build it yourself or use Strimzi.

**When teams select it:** cost-sensitive teams with strong platform engineering. It is also the base for everything else.

### 4.2 Confluent Platform / Confluent Cloud

**What it is:** the commercial distribution from the company that Kafka's original creators started. There are two types: self-managed Confluent Platform, and fully managed Confluent Cloud (Software as a Service, SaaS).

**What it adds to Apache Kafka:**
- **Schema Registry** (open source, but Confluent maintains it)
- **ksqlDB**
- **Confluent Control Center** (commercial UI)
- **Tiered Storage** (moves cold data to S3/GCS). Confluent had it first. Apache Kafka has it in early access from 3.6 and production-ready from 3.9.
- **Self-Balancing Clusters** (the Confluent equivalent of Cruise Control)
- **Replicator** (a commercial MirrorMaker 2 (MM2) alternative with a better user experience)
- **REST Proxy**
- **Role-Based Access Control (RBAC)** with LDAP and single sign-on (SSO) integration
- **Audit Logs**

**License warning:** the Confluent Community License (CCL) is not Apache 2.0. You **cannot offer a competing managed Kafka service** with their components, for example ksqlDB or Schema Registry. For most users this is not a problem. It is important for cloud vendors.

**Pros:**
- Enterprise support with a Service Level Agreement (SLA).
- Confluent tests all ecosystem parts together.
- Confluent Cloud removes all operations work.

**Cons:**
- Expensive, especially at scale. Confluent Cloud charges per partition-hour or per throughput.
- Risk of vendor lock-in with CCL-licensed components.
- Control Center is heavy. It adds one more stateful service to operate.

**When teams select it:** enterprises that want one vendor to call when there is a failure. Also teams without deep Kafka operations skills.

### 4.3 Strimzi (Kubernetes-native)

**What it is:** a Cloud Native Computing Foundation (CNCF) incubating operator that runs Apache Kafka on Kubernetes. It is the most widely used Kafka operator for K8s.

**What it gives:**
- Custom Resource Definitions (CRDs): `Kafka`, `KafkaTopic`, `KafkaUser`, `KafkaConnect`, `KafkaBridge`, `KafkaMirrorMaker2`, `KafkaRebalance`.
- The Cluster Operator manages broker pods, persistent volumes and certificates.
- The Topic Operator keeps `KafkaTopic` custom resources (CRs) and the real Kafka topics the same.
- The User Operator keeps `KafkaUser` CRs and the access control lists (ACLs) and credentials the same.
- Cruise Control integration for automatic rebalancing with the `KafkaRebalance` CR.
- A built-in TLS public key infrastructure (PKI). You can also use an external certificate authority (CA).

**Pros:**
- It runs pure Apache Kafka. There is no vendor lock-in.
- Declarative and GitOps-friendly. It works well with ArgoCD.
- Free and open source (Apache 2.0).
- Active community and regular releases.
- Very good for short-lived and dynamic environments.

**Cons:**
- You operate Kafka **on Kubernetes**. This adds one more failure domain.
- StatefulSet behavior and persistent volume management have their own problems.
- No commercial support from Strimzi. Red Hat sells it with support as "AMQ Streams".
- The Topic Operator can conflict with manual `kafka-topics.sh` changes. Select one method.

**When teams select it:** Kubernetes-native teams, multi-tenant platforms, and organizations that standardize on operators.

### 4.4 Decision matrix

| Criterion | Apache | Confluent Platform | Confluent Cloud | Strimzi |
|---|---|---|---|---|
| Cost | $ | $$$ | $$$$ | $ |
| Ops burden | High | Medium | None | Medium |
| K8s-native | No | Partial (cp-helm-charts) | N/A | Yes |
| Vendor lock-in | None | Moderate (CCL) | High | None |
| Newest features | First | Slightly behind | Slightly behind | Follows Apache |
| Enterprise support | Third-party | First-party | First-party | Red Hat (AMQ Streams) |
| Best for | Platform teams | Enterprises | Lean teams | K8s shops |

---

## 5. Installation & Deployment

This section shows how to install Kafka with each distribution. Each method gives a cluster with the same Kafka core.

### 5.1 Apache Kafka on VMs (KRaft mode)

Minimum cluster: 3 brokers + 3 controllers. For non-production, you can use 3 combined nodes.

```bash
# Download
wget https://downloads.apache.org/kafka/3.8.0/kafka_2.13-3.8.0.tgz
tar -xzf kafka_2.13-3.8.0.tgz
cd kafka_2.13-3.8.0

# Generate a cluster UUID (same on all nodes)
KAFKA_CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)

# Format storage on each node
bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties

# Start
bin/kafka-server-start.sh -daemon config/kraft/server.properties
```

Key config sections in `server.properties`:

```properties
process.roles=broker,controller          # or 'broker' / 'controller' separately
node.id=1                                # unique per node
controller.quorum.voters=1@host1:9093,2@host2:9093,3@host3:9093
listeners=PLAINTEXT://:9092,CONTROLLER://:9093
inter.broker.listener.name=PLAINTEXT
controller.listener.names=CONTROLLER
log.dirs=/var/lib/kafka/data
```

### 5.2 Confluent Platform

The easiest method is the `confluent-platform` package from apt or yum. You can also use Confluent's Ansible roles or its Helm chart (`cp-helm-charts`).

```bash
# Debian/Ubuntu
wget -qO - https://packages.confluent.io/deb/7.7/archive.key | sudo apt-key add -
sudo add-apt-repository "deb https://packages.confluent.io/deb/7.7 stable main"
sudo apt-get update && sudo apt-get install confluent-platform
```

The platform includes Kafka, ZK/KRaft, Schema Registry, Connect, ksqlDB, Control Center and REST Proxy. Each one is a separate systemd unit.

### 5.3 Strimzi on Kubernetes

Strimzi is the best match for a team that already works with Kubernetes. The steps are:

```bash
# Install the operator
kubectl create namespace kafka
kubectl apply -f 'https://strimzi.io/install/latest?namespace=kafka' -n kafka

# Deploy a cluster
kubectl apply -f - <<EOF
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: my-cluster
  namespace: kafka
spec:
  kafka:
    version: 3.8.0
    replicas: 3
    listeners:
      - name: plain
        port: 9092
        type: internal
        tls: false
      - name: tls
        port: 9093
        type: internal
        tls: true
        authentication:
          type: tls
      - name: external
        port: 9094
        type: loadbalancer
        tls: true
    config:
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
      default.replication.factor: 3
      min.insync.replicas: 2
    storage:
      type: jbod
      volumes:
        - id: 0
          type: persistent-claim
          size: 500Gi
          class: gp3
          deleteClaim: false
    resources:
      requests:
        memory: 8Gi
        cpu: "2"
      limits:
        memory: 8Gi
        cpu: "4"
  zookeeper:  # omit for KRaft via NodePool API
    replicas: 3
    storage:
      type: persistent-claim
      size: 10Gi
      class: gp3
  entityOperator:
    topicOperator: {}
    userOperator: {}
EOF
```

**Note:** Strimzi 0.46 and later supports only KRaft. The `zookeeper` section above works only on older Strimzi versions.

For KRaft on Strimzi, use the `KafkaNodePool` CRD (GA in Strimzi 0.40+). It defines separate broker and controller pools.

**Strimzi production checklist:**
- Use `StrimziPodSet` instead of StatefulSets. It is the default in modern versions and gives better control of rolling restarts.
- Use `jbod` storage with many volumes for parallel I/O, if your disks allow it.
- Set anti-affinity to spread brokers across nodes and availability zones (AZs).
- Use **dedicated node groups** for Kafka brokers. Do not share nodes with workloads that use a lot of resources.
- Set PodDisruptionBudgets. Strimzi creates them automatically.
- Pin the broker version in the CR. Let the operator do the upgrades.

### 5.4 Sizing baseline

Use this table as a starting point only. Measure your real workload and adjust.

| Workload | Brokers | CPU/broker | RAM/broker | Disk/broker | Network |
|---|---|---|---|---|---|
| Dev | 3 | 2 | 4 GB | 50 GB | 1 Gbps |
| Small prod (~10 MB/s) | 3 | 4 | 16 GB | 500 GB SSD | 1 Gbps |
| Medium (~100 MB/s) | 5-6 | 8 | 32 GB | 2 TB NVMe | 10 Gbps |
| Large (~1 GB/s) | 12+ | 16+ | 64 GB | 4 TB+ NVMe | 25 Gbps |

Size in this order: **network throughput → disk throughput → disk capacity → CPU → RAM**.

---

## 6. Configuration Essentials

This section lists the settings with the largest effect on safety and performance. Topic settings override broker defaults.

### 6.1 Broker configs that matter

```properties
# Identity
broker.id=1                              # or use broker.id.generation.enable=true
node.id=1                                # KRaft

# Storage
log.dirs=/data/kafka-1,/data/kafka-2     # JBOD — multiple disks, no RAID
log.segment.bytes=1073741824             # 1 GB segments
log.retention.hours=168                  # 7 days
log.retention.bytes=-1                   # unlimited by size (use one or the other)
log.cleaner.enable=true

# Replication
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false     # CRITICAL — never let out-of-sync replica become leader
auto.create.topics.enable=false          # CRITICAL — disable, force explicit topic creation

# Network
num.network.threads=8                    # = num CPU cores
num.io.threads=16                        # = 2x num CPU cores
socket.send.buffer.bytes=1048576
socket.receive.buffer.bytes=1048576
socket.request.max.bytes=104857600

# Replication tuning
num.replica.fetchers=4
replica.fetch.max.bytes=10485760
replica.lag.time.max.ms=30000

# Compression
compression.type=producer                # let producer decide; or set to lz4/zstd cluster-wide

# Group coordination
group.initial.rebalance.delay.ms=3000    # wait for late joiners before rebalancing
```

### 6.2 Topic configs

Topic-level configs override broker defaults. Set them when you create the topic, or later with `kafka-configs.sh --alter`.

```properties
retention.ms=604800000                   # 7 days
retention.bytes=-1
cleanup.policy=delete                    # or 'compact' or 'compact,delete'
min.insync.replicas=2
segment.bytes=1073741824
compression.type=producer
max.message.bytes=1048588                # ~1 MB; increase carefully
```

### 6.3 Producer configs

```properties
acks=all
enable.idempotence=true                  # implies acks=all, retries=Integer.MAX, max.in.flight=5
retries=2147483647
max.in.flight.requests.per.connection=5  # safe with idempotence; without it, set to 1 for ordering
compression.type=lz4                     # or zstd; trade CPU for network/disk
linger.ms=20                             # batch window
batch.size=131072                        # 128 KB
buffer.memory=67108864
delivery.timeout.ms=120000
```

### 6.4 Consumer configs

```properties
group.id=my-app
enable.auto.commit=false                 # commit manually after processing
auto.offset.reset=earliest               # or 'latest'
max.poll.records=500
max.poll.interval.ms=300000              # processing budget between polls
session.timeout.ms=45000
heartbeat.interval.ms=3000
partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
isolation.level=read_committed           # if producers use transactions
```

---

## 7. Security

Kafka security has three layers: encryption, authentication and authorization. Configure and check each layer separately.

### 7.1 Encryption (TLS)

Use Transport Layer Security (TLS) on all listeners to encrypt data in transit. Every production deployment must do this.

```properties
listeners=SSL://:9093
ssl.keystore.location=/etc/kafka/ssl/broker.keystore.jks
ssl.keystore.password=...
ssl.truststore.location=/etc/kafka/ssl/broker.truststore.jks
ssl.truststore.password=...
ssl.client.auth=required                 # for mTLS
ssl.endpoint.identification.algorithm=https
```

Encryption at rest: Kafka does **not** encrypt data on disk itself. Use one of these:
- Filesystem encryption (LUKS, AWS EBS encryption, GCP PD encryption)
- Disks that use a cloud provider Key Management Service (KMS)

### 7.2 Authentication

Authentication proves who the client is. Kafka supports TLS certificates and several Simple Authentication and Security Layer (SASL) mechanisms.

| Mechanism | When to use |
|---|---|
| **PLAINTEXT** | Dev only. Never in production |
| **SSL (mTLS)** | Strong and certificate-based, with no shared secrets. Preferred for service-to-service traffic |
| **SASL/PLAIN** | Username and password over TLS. Simple, but the credentials are in JAAS files |
| **SASL/SCRAM** (SHA-256/512) | Salted credentials. KRaft stores them in the metadata log (`__cluster_metadata`), not in a `__credentials` topic. ZK mode stores them in ZK. You can rotate them, and the broker has no plaintext passwords |
| **SASL/OAUTHBEARER** | Token-based. Works with Keycloak, Okta, Azure AD |
| **SASL/GSSAPI** (Kerberos) | Enterprises that already have AD/Kerberos |

### 7.3 Authorization (ACLs)

Authorization controls what an authenticated user can do. Kafka has a built-in ACL authorizer: StandardAuthorizer in KRaft, AclAuthorizer in ZK mode.

```bash
# Allow a user to produce to a topic
kafka-acls.sh --bootstrap-server localhost:9092 \
  --add --allow-principal User:alice \
  --operation Write --topic orders

# Allow consumer group + read
kafka-acls.sh --bootstrap-server localhost:9092 \
  --add --allow-principal User:alice \
  --operation Read --topic orders \
  --operation Read --group order-processors
```

**Critical broker config:** `allow.everyone.if.no.acl.found=false`. If there is no explicit ACL, Kafka denies access.

For Strimzi, use `KafkaUser` CRs with simple authorization:

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaUser
metadata:
  name: alice
  labels:
    strimzi.io/cluster: my-cluster
spec:
  authentication:
    type: scram-sha-512
  authorization:
    type: simple
    acls:
      - resource:
          type: topic
          name: orders
        operations: [Write, Describe]
```

### 7.4 Confluent RBAC

Confluent's commercial RBAC adds role-based access on top of ACLs. It works with LDAP and SSO, and adds the Metadata Service (MDS). It is useful at scale, but it is complex to operate.

### 7.5 Security pitfalls

- **Listener mismatch**: `advertised.listeners` does not match an address that clients can reach. This is the most common setup failure. In K8s, teams often confuse internal and external listeners.
- **`auto.create.topics.enable=true` + open ACLs**: any user with credentials can create topics and read them. Always disable it.
- **Certificate expiry**: when broker certificates expire, the cluster stops. Monitor the expiry dates. Use cert-manager + Strimzi's automatic rotation, or short-lived certificates.
- **`super.users`**: put the broker principals in `super.users`. If not, replication fails when ACLs are on.

---

## 8. Monitoring & Observability

Monitoring tells you when replication, consumers or the Java Virtual Machine (JVM) have problems. Alert on the cluster health metrics first.

### 8.1 Metrics exposure

Kafka exposes Java Management Extensions (JMX) metrics. There are two common ways to collect them:

1. **JMX Exporter** (Prometheus): a Java agent that shows JMX metrics as Prometheus metrics on an HTTP port. Strimzi configures it for you with `metricsConfig`.
2. **Confluent Metrics Reporter**: sends metrics to a Kafka topic. Control Center reads that topic.

### 8.2 The metrics that matter

**Cluster health (page the on-call engineer for these):**

| Metric | Threshold | Why |
|---|---|---|
| `kafka_server_replicamanager_underreplicatedpartitions` | > 0 sustained | Replication broken |
| `kafka_controller_kafkacontroller_offlinepartitionscount` | > 0 | Data unavailable |
| `kafka_controller_kafkacontroller_activecontrollercount` | != 1 cluster-wide | No controller or split brain |
| `kafka_server_replicamanager_underminisrpartitioncount` | > 0 | Writes fail with `acks=all` |
| `kafka_log_logmanager_offlinelogdirectorycount` | > 0 | Disk failure |

**Performance:**

| Metric | What it tells you |
|---|---|
| `BytesInPerSec`, `BytesOutPerSec` (per topic & broker) | Throughput |
| `MessagesInPerSec` | Message rate |
| `RequestQueueTimeMs`, `LocalTimeMs`, `RemoteTimeMs`, `ResponseQueueTimeMs`, `ResponseSendTimeMs` | Request latency breakdown |
| `TotalTimeMs` (Produce, FetchConsumer, FetchFollower) | End-to-end request time |
| `RequestHandlerAvgIdlePercent` | I/O thread saturation. Alert if < 30% |
| `NetworkProcessorAvgIdlePercent` | Network thread saturation. Alert if < 30% |

**Consumer health:**

| Metric | Threshold | Why |
|---|---|---|
| **Consumer lag** (`kafka_consumer_lag` from Burrow/kminion, or `records-lag-max` from the client) | Depends on the application | Processing is slower than the incoming data |
| `commit-latency-avg` | Trend | Slow commits show coordinator problems |
| Rebalance rate | Near zero | Frequent rebalances mean instability |

**JVM:**

- `jvm_memory_pool_bytes_used` for each pool (especially the old generation)
- GC pause duration. Long garbage collection (GC) pauses cause replica lag and rebalances.
- Thread count

### 8.3 Tools

| Tool | Strengths |
|---|---|
| **Prometheus + Grafana** | Standard. Strimzi gives example dashboards. |
| **Kafka Exporter** (danielqsj/kafka_exporter) | Adds consumer lag metrics that JMX does not show |
| **kminion** (CloudHut) | Better consumer lag exporter, topic-level metrics |
| **Burrow** (LinkedIn) | Lag monitoring with status evaluation |
| **AKHQ** (open-source UI) | Topic browsing, consumer group inspection |
| **Kafka UI** (Provectus) | Modern open-source UI |
| **Conduktor** | Commercial UI and governance |
| **Confluent Control Center** | Confluent's included UI |
| **Cruise Control** | Cluster rebalancing + anomaly detection |

### 8.4 Logging

- The default `log4j` config rotates logs by size. This is sufficient.
- Set `kafka.request.logger=TRACE` only for debugging. It writes a very large amount of log data.
- Collect the controller logs (`kafka.controller`). Most cluster problems show there first.
- Send logs to your log platform (Loki, ELK, Datadog). Add broker ID and partition tags.

---

## 9. Day-2 Operations & Maintenance

Day-2 operations are the regular tasks after the first install: restarts, scaling, topic changes and backups. Do them in a controlled way to keep the cluster available.

### 9.1 Rolling restart (zero downtime)

A rolling restart restarts one broker at a time. It is the basic Kafka operation. With RF=3 and `min.insync.replicas=2`, one broker can be down with no impact.

**Manual procedure:**
1. Make sure that `UnderReplicatedPartitions == 0` on the whole cluster.
2. Select a broker. If possible, do not select the controller.
3. Start a graceful shutdown. `controlled.shutdown.enable=true` is the default. Then run `kafka-server-stop.sh`.
4. The broker moves the leadership of its partitions to other ISR members.
5. Wait for the shutdown to complete. The logs show "shutdown completed".
6. Start the broker again.
7. Wait until `UnderReplicatedPartitions == 0` again.
8. Run a preferred leader election to balance leadership again: `kafka-leader-election.sh --election-type PREFERRED --all-topic-partitions`.
9. Go to the next broker.

**Strimzi:** the Cluster Operator does this automatically when you change the spec. It checks health between pod restarts. Edit the CR and run `kubectl apply`.

**Common mistakes:**
- You restart two brokers at the same time with `min.insync.replicas=2` and RF=3. Produce requests then fail.
- You do not wait for re-replication. This can cause a chain of failures and data loss.
- You restart a controller and do not first check the quorum health (KRaft).

### 9.2 Adding brokers

It is easy to add brokers. But **existing partitions do not move automatically**. New brokers stay empty until you rebalance.

```bash
# 1. Start new broker with a unique node.id, joins cluster

# 2. Generate reassignment plan
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --topics-to-move-json-file topics.json \
  --broker-list "1,2,3,4,5" \
  --generate

# 3. Execute (throttled!)
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file plan.json \
  --execute \
  --throttle 50000000        # 50 MB/s

# 4. Verify
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file plan.json \
  --verify
```

**Cruise Control / Confluent Self-Balancing** does this automatically. In Strimzi, use a `KafkaRebalance` CR:

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaRebalance
metadata:
  name: add-broker-rebalance
  labels:
    strimzi.io/cluster: my-cluster
spec:
  mode: add-brokers
  brokers: [4, 5]
```

### 9.3 Removing brokers

This is the opposite of adding brokers. Move all partitions off the broker before you shut it down. The Cruise Control `remove-brokers` mode does this correctly.

### 9.4 Topic management

```bash
# Create
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders \
  --partitions 12 --replication-factor 3 \
  --config min.insync.replicas=2

# Add partitions (irreversible; breaks key-based ordering)
kafka-topics.sh --bootstrap-server localhost:9092 \
  --alter --topic orders --partitions 24

# Modify config
kafka-configs.sh --bootstrap-server localhost:9092 \
  --entity-type topics --entity-name orders \
  --alter --add-config retention.ms=259200000

# Delete (requires delete.topic.enable=true, default in modern versions)
kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic orders
```

Strimzi uses `KafkaTopic` CRs. **Do not mix manual topic changes and CR-managed topic changes.** The Topic Operator can revert your changes.

### 9.5 Consumer group operations

```bash
# List groups
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

# Describe (shows lag per partition)
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group my-app

# Reset offsets
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-app --topic orders \
  --reset-offsets --to-earliest --execute     # or --to-latest, --to-datetime, --shift-by N
```

To reset offsets, the group must be **inactive** (no live members). Stop the consumers first.

### 9.6 Disk-level operations

- **JBOD failover**: `log.dirs` can have many paths (Just a Bunch Of Disks, JBOD). If one disk fails, the broker continues on the other disks. You see `OfflineLogDirectoryCount > 0`. Replace the disk. The broker then copies the partitions again from other brokers.
- **Disk full**: Kafka stops writes. Symptoms are producer timeouts and broker shutdown. To get time, reduce retention (`kafka-configs.sh --alter --add-config retention.ms=...`). The permanent fix is more disk or more brokers.
- **Log compaction tuning**: use `log.cleaner.threads` and `log.cleaner.dedupe.buffer.size`. If the compactor falls behind, `max-compaction-delay-secs` increases.

### 9.7 Backups

Kafka has no backup tool of its own. These are the options:

1. **MirrorMaker 2 to a second cluster**: the most common option. It gives you a warm standby.
2. **Snapshots of the disks**: block-level. You must stop the broker, or use a filesystem that supports snapshots.
3. **Kafka Connect S3 sink**: writes every message to object storage. You can recover the data, but you must write your own restore process.
4. **Tiered Storage** (Apache 3.6+ early access, production-ready in 3.9; Confluent earlier): Kafka moves cold segments to S3 automatically. In practice, this is a built-in backup.

---

## 10. Patching & Version Upgrades

Kafka supports upgrades with no downtime if you follow the correct order. The key is to change the binaries first and the protocol version after.

### 10.1 Apache Kafka rolling upgrade

Kafka keeps backward compatibility with the **inter-broker protocol version** (`inter.broker.protocol.version`, IBP). The **message format version** (`log.message.format.version`, LMFV) is deprecated since 3.0. It is important only for old upgrades.

**Procedure (for example, 3.7 → 3.8):**

1. **Phase 1: Upgrade the binaries, keep the protocol pinned**
   - On each broker, set this in `server.properties`:
     ```properties
     inter.broker.protocol.version=3.7
     ```
   - Do a rolling restart with the new 3.8 binaries.
   - Now all brokers run 3.8 code but use the 3.7 protocol. Clusters with mixed versions work.

2. **Phase 2: Increase the protocol version**
   - Change to `inter.broker.protocol.version=3.8`.
   - Do another rolling restart.
   - Now the cluster uses all 3.8 features.

Do not skip Phase 1. If you do not pin the IBP, an upgraded broker sends messages that older brokers cannot read. This breaks replication.

### 10.2 KRaft-specific notes

KRaft uses the **metadata version** (`metadata.version`) instead of, or together with, the IBP. Increase it after you upgrade all controllers and brokers:

```bash
kafka-features.sh --bootstrap-server localhost:9092 \
  upgrade --metadata 3.8 --release-version 3.8
```

### 10.3 Skipping versions

Apache supports upgrades from any version of the last 4 years to the current version. But in practice, upgrade step by step. For example, do not go directly from 2.6 to 3.8. Stop at each important minor version to check the cluster behavior.

### 10.4 Confluent Platform upgrades

The same IBP rules apply. Confluent uses its own version numbers (for example, CP 7.7 ≈ Kafka 3.7). Confluent publishes a table that maps CP versions to Kafka versions.

Extra steps for Confluent components:
- Schema Registry: stop, replace, start. Usually there are no other changes.
- Connect: do a rolling restart of the workers. The connector tasks rebalance.
- Control Center: major versions need their own data migration steps.
- ksqlDB: check the command topic compatibility in the release notes.

### 10.5 Strimzi upgrades

With Strimzi, you upgrade two things: the **operator** and the **Kafka version**.

**Operator upgrade:**
1. Read the Strimzi release notes. Look for CRD changes that break compatibility.
2. Update the operator deployment to the new image (or update the Helm release).
3. The operator reconciles. It can start rolling restarts if CRD defaults changed.

**Kafka version upgrade (the operator does it):**
1. Update `spec.kafka.version` to the new version in your `Kafka` CR.
2. The operator does the two-phase IBP procedure automatically:
   - Phase 1: a rolling restart with the new image and the old `inter.broker.protocol.version`.
   - Then you update `spec.kafka.config.inter.broker.protocol.version`.
   - Phase 2: another rolling restart.

Strimzi publishes a compatibility matrix: operator version ↔ supported Kafka versions. Do not use a Kafka version that the matrix does not support.

### 10.6 ZooKeeper-to-KRaft migration

This is available from Kafka 3.5+. Kafka 4.0 has no ZK, so migrate on a 3.x version first. High-level steps:
1. Upgrade the cluster to a version that supports KRaft migration.
2. Set up a KRaft controller quorum next to ZK.
3. Turn on migration mode (`zookeeper.metadata.migration.enable=true`).
4. The KRaft controllers copy the metadata from ZK.
5. Move the brokers to KRaft mode (rolling).
6. Remove ZK.

**The migration is one-way.** Test it in non-production first. Keep a backup of the ZK metadata.

### 10.7 Patching cadence

- Critical security patches (Common Vulnerabilities and Exposures, CVEs): within days. Apache, Confluent and Strimzi all publish them quickly.
- Patch versions (3.8.0 → 3.8.1): monthly is reasonable.
- Minor versions (3.7 → 3.8): quarterly.
- Major versions (3.x → 4.0): when stable patches are available (about 6 months after the .0 release).

---

## 11. Performance Tuning

Kafka performance depends on the OS, the JVM, the broker threads and the client settings. Tune them in that order, and measure after each change.

### 11.1 OS-level tuning

**Linux kernel settings (`/etc/sysctl.conf`):**

```bash
# File handles — Kafka opens many
fs.file-max=1000000

# Network buffers
net.core.wmem_default=131072
net.core.rmem_default=131072
net.core.wmem_max=2097152
net.core.rmem_max=2097152
net.ipv4.tcp_wmem=4096 65536 2048000
net.ipv4.tcp_rmem=4096 65536 2048000

# Virtual memory — favor page cache for Kafka's mmap-heavy I/O
vm.swappiness=1
vm.dirty_background_ratio=5
vm.dirty_ratio=80
vm.max_map_count=262144         # Kafka uses many memory maps
```

**Per-process limits (`/etc/security/limits.conf` or systemd unit):**

```
kafka  soft  nofile  100000
kafka  hard  nofile  100000
```

**Filesystem:**
- **XFS** is preferred. It has better large-file performance and in-place updates.
- ext4 also works. It is a little slower.
- Mount with `noatime`. This stops access time updates.
- If you use disk-level encryption, do not also use filesystem-level encryption.

### 11.2 JVM tuning

Kafka uses the **OS page cache** much more than the heap. **Do not make the heap large.**

- A 4-6 GB heap is sufficient for most brokers.
- Leave the rest of the RAM for the page cache.
- Use **G1GC** (the default in modern JDKs).
- Set `-Xms` = `-Xmx`. This prevents pauses when the heap changes size.

```bash
KAFKA_HEAP_OPTS="-Xmx6G -Xms6G"
KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseG1GC -XX:MaxGCPauseMillis=20 \
  -XX:InitiatingHeapOccupancyPercent=35 -XX:G1HeapRegionSize=16M \
  -XX:MinMetaspaceFreeRatio=50 -XX:MaxMetaspaceFreeRatio=80 \
  -Djava.awt.headless=true"
```

JDK version: JDK 17 is the modern target. Kafka 4.0 brokers need JDK 17+. Kafka 4.0 clients and Kafka Streams need JDK 11+. Some workloads get shorter pauses with JDK 21 + ZGC. Test it first.

### 11.3 Broker thread pools

| Setting | Default | When to increase |
|---|---|---|
| `num.network.threads` | 3 | Increase to the number of CPU cores if `NetworkProcessorAvgIdlePercent < 30%` |
| `num.io.threads` | 8 | Increase to 2× cores if `RequestHandlerAvgIdlePercent < 30%` |
| `num.replica.fetchers` | 1 | Increase to 4-8 on busy clusters with much follower traffic |
| `num.recovery.threads.per.data.dir` | 1 | Increase to the number of cores for a faster startup |

### 11.4 Producer tuning for throughput

- `linger.ms=10-100`: collect records into batches.
- `batch.size=65536-1048576`: use bigger batches.
- `compression.type=lz4` or `zstd`: use more CPU to send less data. zstd compresses better. lz4 is faster.
- `buffer.memory`: at least 64 MB.
- `max.in.flight.requests.per.connection=5` (with idempotence) for parallel requests.

### 11.5 Producer tuning for latency

- `linger.ms=0`
- `acks=1` if you accept data loss in rare cases. Usually you cannot accept it.
- Turn off compression if the message rate is low.
- Do not run producers on the same hosts as busy brokers.

### 11.6 Consumer tuning

- `fetch.min.bytes=1` (default) for low latency. Use a higher value for throughput.
- `fetch.max.wait.ms=500`
- `max.partition.fetch.bytes=1048576` (1 MB default). Increase it for large records.
- `max.poll.records=500`. Balance it with the processing time.
- Use **incremental cooperative rebalancing** (`CooperativeStickyAssignor`).
- Use **static membership** (`group.instance.id`) for stable workloads.

### 11.7 Partition count strategy

- **Too few**: no parallelism. One consumer becomes the bottleneck.
- **Too many**: more files, more replication work, longer controller failover (less of a problem in KRaft), longer rebalances.

Rule of thumb: **partitions = target peak throughput / throughput per partition**. A partition usually handles 10-50 MB/s easily. For most topics, 6-24 partitions is a good range. Topics with very high traffic can need more.

Do not create thousands of topics with low traffic. The cost of each partition then becomes the main cost.

### 11.8 Tiered storage

Tiered storage is early access in Apache Kafka 3.6 and production-ready (GA) in 3.9. Kafka moves cold log segments to S3/GCS, which frees broker disk. Recent data stays on the local disk. It greatly reduces the cost of topics with long retention. Know it for interviews, because it is a new feature that interviewers ask about.

---

## 12. Troubleshooting Playbook

This section lists common failures, their causes and the first checks. Start with the symptom, then follow the checks in order.

### 12.1 Under-replicated partitions (URP)

**Symptoms:** `UnderReplicatedPartitions > 0`. Possibly consumer lag, and producer failures with `acks=all`.

**Causes:**
- A broker is down or slow.
- A network partition between brokers.
- A slow disk (saturated I/O, or a disk that fails).
- GC pauses on a follower that are longer than `replica.lag.time.max.ms`.
- A throttled reassignment is in progress.

**Investigation:**
```bash
# See which partitions and which brokers
kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions
```

Compare the brokers in the output with the broker-level metrics (network, disk, GC).

### 12.2 Consumer lag growing

**Causes & checks:**
- The consumer is too slow. Add consumers (up to the partition count) and make the processing faster.
- Frequent rebalances. Compare `max.poll.interval.ms` with the processing time.
- A group coordinator problem. Check the broker that hosts the `__consumer_offsets` partition for the group.
- Partition skew. The key hashing sends most traffic to a few partitions.

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-app
```

### 12.3 Producer errors

| Error | Meaning | Fix |
|---|---|---|
| `NotEnoughReplicasException` | ISR has fewer than `min.insync.replicas` replicas | Examine broker health |
| `RecordTooLargeException` | Message > `max.message.bytes` or `max.request.size` | Increase all three: broker `message.max.bytes`, topic `max.message.bytes`, producer `max.request.size` |
| `TimeoutException` on send | Broker does not respond within `delivery.timeout.ms` | Check broker load and network |
| `UnknownTopicOrPartitionException` | Topic missing or metadata old | Make sure the topic exists. Check `auto.create.topics.enable` |
| `LeaderNotAvailableException` | Partition has no leader (election in progress) | Usually temporary. If it continues, check the controller |

### 12.4 Broker does not start

Common problems:
- **Storage not formatted** (KRaft): run `kafka-storage.sh format`.
- **Old `meta.properties`** after a node ID change: delete `meta.properties` in each log.dir, then format again.
- **Cluster ID mismatch**: another broker has a different cluster ID. Bootstrap again from the correct cluster.
- **Port conflict** on 9092/9093.
- **Old ZK state** (ZK mode): the broker ID is already registered. Delete `/brokers/ids/{id}` in ZK.

Check the broker logs in `logs/server.log` first. The cause is usually in the first few hundred lines after startup.

### 12.5 "Sticky" controller / leader imbalance

After failures, leadership does not always go back to the preferred replicas. Run a preferred leader election:

```bash
kafka-leader-election.sh --bootstrap-server localhost:9092 \
  --election-type PREFERRED --all-topic-partitions
```

Or set `auto.leader.rebalance.enable=true` (default) and tune `leader.imbalance.check.interval.seconds`.

### 12.6 ZooKeeper / KRaft quorum issues

**ZK:**
- `echo stat | nc zk-host 2181`: check the follower count and the mode.
- Use `zookeeper-shell.sh` to look at the state.
- Most problems: GC pauses and a slow disk on the ZK leader.

**KRaft:**
- `kafka-metadata-quorum.sh describe --status --bootstrap-server localhost:9092`
- Check the health of the `__cluster_metadata` partition.
- Keep controller-only nodes away from heavy I/O and CPU load.

### 12.7 Rebalance storms

In a rebalance storm, consumers join the group again and again. Look for these causes:
- `max.poll.interval.ms` exceeded (the consumer is too slow).
- `session.timeout.ms` exceeded (the heartbeat thread is blocked, often by GC).
- Members join and leave often (many deployments, OOMKills in K8s).
- Network problems between the consumer and the coordinator.

Fix: tune the timeouts, use cooperative rebalancing, and use static membership.

---

## 13. Disaster Recovery & Multi-Region

Disaster recovery (DR) keeps data safe when a zone or a region fails. Inside a region, replication handles it. Across regions, you need a separate replication tool.

### 13.1 High availability (HA) within a region

- Spread brokers across **availability zones**. Use rack awareness (`broker.rack`) so that replicas go to different AZs.
- RF=3 with brokers in 3 AZs survives the loss of one AZ.
- `min.insync.replicas=2` keeps the partition writable when one AZ is down.
- Configure the producer to survive AZ failures (timeouts, retries).

### 13.2 Cross-region replication

**MirrorMaker 2** (built on Kafka Connect):

- Runs as a Connect cluster.
- Copies topics, ACLs and consumer offsets between clusters.
- Supports active-passive and active-active topologies.
- By default, it adds a prefix to topic names (`source.topic-name`). To stop this, use `IdentityReplicationPolicy`.

Strimzi has the `KafkaMirrorMaker2` CRD. Confluent has the commercial **Replicator**. Replicator is more flexible and supports schema translation.

**Confluent Cluster Linking** (commercial): brokers fetch directly from remote leaders. No Connect cluster is necessary. It has lower latency and is easier to operate than MM2.

### 13.3 Failover patterns

**Active-passive:**
- The primary cluster serves all traffic.
- MM2 copies the data to the standby cluster.
- During failover, send the clients to the standby cluster.
- Pitfall: by default, **offsets do not translate** across clusters. MM2 has `MirrorCheckpointConnector` to translate consumer offsets.

**Active-active:**
- Two clusters. Both serve traffic.
- MM2 runs in both directions.
- Use loop prevention (`replication.policy.class`).
- The application must accept duplicates and records out of order.

### 13.4 What you cannot easily replicate

- **Exactly-once semantics** do not work across clusters.
- **Transactional state** is per cluster.
- **Idempotent producer state** is per cluster. Failover can create duplicates.

### 13.5 RPO/RTO planning

The Recovery Point Objective (RPO) is how much data you can lose. The Recovery Time Objective (RTO) is how long recovery can take.

- Kafka does not support synchronous cross-region replication. The latency makes throughput too low.
- Practical RPO with MM2: seconds to minutes.
- RTO depends on detection and the DNS or load balancer (LB) change, not on Kafka.
- Zero RPO needs dual writes at the application level. This is very hard to do correctly.

---

## 14. Distribution-Specific Pitfalls

Each distribution has its own known problems. Read the list for your distribution before you go to production.

### 14.1 Apache Kafka pitfalls

- **You own everything**: no managed Schema Registry and no UI. You add them yourself.
- **Defaults are not safe**: in older versions, `unclean.leader.election.enable=false` and `auto.create.topics.enable=false` are not always the default. Set them explicitly.
- **No automatic rebalancing** without an external tool (Cruise Control).
- **JMX-only metrics** by default. You need the JMX exporter for Prometheus.
- **No built-in tiered storage** in versions before 3.6. It is production-ready only from 3.9.

### 14.2 Confluent Platform pitfalls

- **License confusion**: the Confluent Community License (CCL) is not open source in the strict sense. ksqlDB, Schema Registry and others have limits on offering them as a managed service.
- **Control Center is heavy**: it runs its own KSQL streams to process metrics. It can use many resources. It can also be a single point of failure (SPOF) for monitoring.
- **Version coupling**: each CP version includes specific component versions. You cannot easily mix versions.
- **Cost on Confluent Cloud**: partitions, retention, networking and connectors all have separate charges. Unexpected high bills are common. Set up budget alerts.
- **CP-Helm-Charts vs. Confluent for Kubernetes (CFK)**: the old Helm charts are deprecated. Use the operator (CFK) for new deployments.
- **Cluster Linking is commercial only**: the open alternative is MM2.

### 14.3 Strimzi pitfalls

- **Operator version lag**: Strimzi usually supports the latest Kafka 1-2 months after its release, not on day one. Plan upgrades with the operator's compatibility matrix.
- **CRD breaking changes**: major operator versions sometimes deprecate fields. Read the release notes before you upgrade.
- **StatefulSet → StrimziPodSet migration**: older clusters used StatefulSets. Current versions use StrimziPodSet. The migration is automatic, but know that it occurs.
- **PVC resize**: if you increase storage in the CR, the PersistentVolumeClaims (PVCs) do not always resize automatically. It depends on the storage class. Sometimes you must resize them manually.
- **Topic Operator vs manual changes**: if you create a topic with `kafka-topics.sh`, the Topic Operator does not manage it. If you create a `KafkaTopic` CR, do not change the topic outside the CR. Use one model for each topic.
- **NodePorts and LoadBalancers**: external listeners need a unique port or LB for each broker. This can be expensive on cloud providers. The `route` type works only on OpenShift.
- **Certificate rotation**: Strimzi rotates the internal CAs on a schedule, and the pods restart. Expect rolling restarts that seem to have no cause.
- **Cruise Control behavior**: after broker changes, it sometimes needs a new metric collection window (~30 min). Only then do `KafkaRebalance` proposals work.
- **KRaft and ZK in the same CR**: during migration, your `Kafka` CR has both a `zookeeper` and a `kafka` section. Follow the migration steps carefully and in order.
- **etcd pressure** from too many `KafkaTopic` CRs in large clusters. At 10k+ topics, use the unidirectional Topic Operator mode or external topic management.

### 14.4 Kubernetes-specific Kafka pitfalls (Strimzi or otherwise)

- **Node failures** are more frequent in some K8s setups than VM host failures. Pod anti-affinity is necessary.
- **PVC unbinding on pod move**: a Kafka broker must use the same PersistentVolume (PV) again. Use ReadWriteOnce and correct StatefulSet behavior.
- **Local SSDs vs network storage**: local SSDs are faster, but they are tied to one node. If the node fails, the broker cannot move. Network storage (gp3, pd-ssd) is slower, but it can move.
- **Resource limits cause OOMKills**: set memory `requests == limits`. Make the heap smaller than the limit. On older JDKs, the JVM does not always respect cgroup limits correctly.
- **CPU throttling**: CPU limits cause throttling, and throttling makes Kafka latency much worse. Set no CPU limit, or a high one (4-8x the request).
- **Cluster autoscaler**: do not let it evict Kafka brokers. Use the `cluster-autoscaler.kubernetes.io/safe-to-evict=false` annotation.

---

## 15. Interview Preparation

This section lists the topics and scenarios that interviewers often ask about. Each scenario has a short model answer.

### 15.1 Concepts interviewers ask about

- ISR, and what `min.insync.replicas` does
- The producer `acks` setting and its tradeoffs
- Why KRaft replaced ZooKeeper. Give specific reasons: controller failover, scalability, simpler operations.
- The consumer group rebalance protocol: eager vs cooperative
- Exactly-once semantics: what they cover (inside one cluster) and what they do not cover
- Log compaction vs deletion
- Partition leader election and unclean leader election

### 15.2 Operational scenarios to prepare for

**"You get a page for under-replicated partitions. Explain how you troubleshoot."**

Answer in this order:
1. Find the scope. Is it one broker or many? Specific partitions or random ones?
2. Check broker health: disk, network, GC pauses, CPU.
3. Run `kafka-topics.sh --describe --under-replicated-partitions`.
4. Compare the results. Are the followers slow, or did a broker leave the ISR?
5. Check `replica.lag.time.max.ms` and the replication metrics.
6. If a broker is down: find the cause. Restart it if it is safe.
7. If a broker is slow: find the bottleneck. Disk I/O is the most common one.

**"How do you upgrade Kafka with zero downtime?"**

Use a two-phase rolling upgrade with `inter.broker.protocol.version`. Explain each step. Mention the KRaft metadata version. Extra: explain how Strimzi does it automatically.

**"Producers report timeouts. How do you find the cause?"**

- Producer side: check `delivery.timeout.ms`, `request.timeout.ms`, `acks`, `linger.ms`, and the network from the producer.
- Cluster side: check broker request latency (`RequestHandlerAvgIdlePercent`, `TotalTimeMs`) and where the partition leader is.
- Topic side: compare `min.insync.replicas` with the current ISR count.
- Did someone remove a broker? Is a reassignment in progress?

**"Design a Kafka cluster for workload X."**

Explain each item:
- Throughput requirement → broker count + disk + network
- Latency requirement → one region only, AZ spread
- Durability → RF=3, `min.insync.replicas=2`, `acks=all`
- Retention → sets the disk size
- Topic count and partition strategy
- Security model
- Monitoring stack
- DR strategy (MM2? Tiered Storage?)

**"How do you handle a hot partition?"**

- Find it with per-partition metrics.
- If key skew causes it: change the keys. This often needs a new topic and reprocessing.
- If concentrated traffic causes it: add partitions, if ordering is not critical.
- At the application level: add a random "salt" to keys to spread them. Do this only if downstream systems accept records out of order.

### 15.3 Strimzi-specific questions to expect

Interviewers often ask deep questions about Strimzi if you have a Kubernetes/ArgoCD background:

- How does the Cluster Operator do a rolling restart? (It reads and writes the `StrimziPodSet` resource, watches readiness, and restarts pods in sequence.)
- How do you manage Kafka clusters with GitOps and ArgoCD? (Keep `Kafka`, `KafkaTopic`, `KafkaUser` CRs in Git. ArgoCD applies them. The operator reconciles.)
- How does Strimzi handle certificate rotation? (It has an internal CA that it rotates on a schedule. The rotation starts a rolling restart.)
- How do you upgrade the Strimzi operator? (Upgrade with Helm or the Operator Lifecycle Manager (OLM). Check CRD compatibility. The operator restarts brokers if necessary.)
- How do you expose Kafka outside K8s? (Listener types: `internal`, `nodeport`, `loadbalancer`, `route`, `ingress` with SNI passthrough.)

### 15.4 Things to emphasize as DevOps/SRE

- Automation: declarative configs in Git, CI/CD for topic creation, automated runbooks.
- Observability: explicit service level objectives (SLOs). For example, produce latency p99 < 50ms and consumer lag < 30s.
- Capacity planning: explicit growth assumptions and headroom targets. For example, never above 60% on any single metric.
- Cost: cost per message, Tiered Storage for archives.
- Security: zero-trust model, mTLS by default, ACL audits in CI.

### 15.5 Things not to claim

If you have no hands-on Kafka production experience, do not pretend. Present your strength like this: "I have operated similar stateful distributed systems at scale, such as etcd, Postgres clusters and Cassandra. I understand the operational patterns. This is how I apply them to Kafka." Then show that you know the procedures. Interviewers value real experience that transfers more than pretended experience.

---

## 16. Quick Reference & Cheatsheets

This section collects the commands, ports and settings that you use most often.

### 16.1 CLI commands cheatsheet

```bash
# --- Topics ---
kafka-topics.sh --bootstrap-server localhost:9092 --list
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic NAME
kafka-topics.sh --bootstrap-server localhost:9092 --create --topic NAME --partitions N --replication-factor R
kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic NAME --partitions N      # add only
kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic NAME
kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions
kafka-topics.sh --bootstrap-server localhost:9092 --describe --unavailable-partitions

# --- Configs ---
kafka-configs.sh --bootstrap-server localhost:9092 --entity-type topics --entity-name NAME --describe
kafka-configs.sh --bootstrap-server localhost:9092 --entity-type topics --entity-name NAME --alter --add-config retention.ms=86400000
kafka-configs.sh --bootstrap-server localhost:9092 --entity-type brokers --entity-name 1 --describe

# --- Consumer groups ---
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group GROUP
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group GROUP --topic TOPIC --reset-offsets --to-earliest --execute

# --- Reassignment ---
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 --generate --topics-to-move-json-file topics.json --broker-list "1,2,3"
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 --execute --reassignment-json-file plan.json --throttle 50000000
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 --verify --reassignment-json-file plan.json

# --- Leader election ---
kafka-leader-election.sh --bootstrap-server localhost:9092 --election-type PREFERRED --all-topic-partitions

# --- ACLs ---
kafka-acls.sh --bootstrap-server localhost:9092 --list
kafka-acls.sh --bootstrap-server localhost:9092 --add --allow-principal User:NAME --operation Read --topic TOPIC --group GROUP

# --- KRaft ---
kafka-storage.sh random-uuid
kafka-storage.sh format -t CLUSTER_ID -c server.properties
kafka-metadata-quorum.sh --bootstrap-server localhost:9092 describe --status
kafka-features.sh --bootstrap-server localhost:9092 describe

# --- Console produce/consume (debugging only) ---
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic TOPIC
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic TOPIC --from-beginning --max-messages 10
```

### 16.2 Default ports

| Port | Service |
|---|---|
| 9092 | Kafka broker (PLAINTEXT) |
| 9093 | Kafka broker (TLS) or KRaft controller |
| 9094 | Often external listener in Strimzi |
| 2181 | ZooKeeper client |
| 2888, 3888 | ZooKeeper peer / leader election |
| 8081 | Schema Registry |
| 8082 | REST Proxy |
| 8083 | Kafka Connect REST API |
| 8088 | ksqlDB |
| 9021 | Confluent Control Center |
| 9404 | JMX exporter (common convention) |

### 16.3 Safe production defaults checklist

```properties
# Safety
unclean.leader.election.enable=false
auto.create.topics.enable=false
default.replication.factor=3
min.insync.replicas=2
offsets.topic.replication.factor=3
transaction.state.log.replication.factor=3
transaction.state.log.min.isr=2

# Lifecycle
controlled.shutdown.enable=true
auto.leader.rebalance.enable=true
delete.topic.enable=true

# Producer-side
# acks=all, enable.idempotence=true
```

### 16.4 Useful environment variables

```bash
KAFKA_HEAP_OPTS="-Xmx6G -Xms6G"
KAFKA_JVM_PERFORMANCE_OPTS="-XX:+UseG1GC -XX:MaxGCPauseMillis=20 ..."
KAFKA_GC_LOG_OPTS="-Xlog:gc*:file=/var/log/kafka/gc.log:time,tags:filecount=10,filesize=100M"
KAFKA_LOG4J_OPTS="-Dlog4j.configuration=file:/etc/kafka/log4j.properties"
KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote ..."
JMX_PORT=9999
```

### 16.5 Recommended reading after this

- *Kafka: The Definitive Guide, 2nd ed.*: Narkhede, Shapira, Palino (the standard book)
- Apache Kafka documentation: kafka.apache.org/documentation
- Strimzi documentation: strimzi.io/documentation
- Confluent blog: many of the most detailed articles about Kafka internals
- KIP (Kafka Improvement Proposal) archive: recent KIPs show the future direction of Kafka
- LinkedIn engineering blog: older articles about operating Kafka at scale

---

## 17. Glossary

- **Append-only log**: a file where new data goes only at the end. Old records do not change.
- **AZ (Availability Zone)**: an isolated data center area inside one cloud region.
- **Compaction**: Kafka keeps only the latest record for each key and deletes older ones.
- **Consumer lag**: the number of records that are written but not yet read by a consumer group.
- **Controller quorum**: the KRaft controllers that must agree (a majority) before a metadata change is accepted.
- **CRD / CR**: a Custom Resource Definition adds a new object type to Kubernetes. A Custom Resource is one object of that type.
- **High watermark (HW)**: the highest offset that all ISR members have. Consumers read only up to it.
- **IBP (inter-broker protocol)**: the protocol version that brokers use to talk to each other.
- **Idempotent producer**: a producer whose retries do not create duplicate records in a partition.
- **ISR (In-Sync Replicas)**: the replicas that are up to date with the leader.
- **JBOD (Just a Bunch Of Disks)**: many separate disks with no RAID. Kafka spreads partitions across them.
- **mTLS (mutual TLS)**: both the client and the server prove their identity with certificates.
- **Page cache**: OS memory that holds recently used file data. Kafka depends on it for fast reads.
- **Preferred leader election**: moves partition leadership back to the first replica in the replica list.
- **Rack awareness**: Kafka puts the replicas of a partition in different racks or AZs.
- **Raft**: a consensus algorithm. KRaft uses it to replicate the metadata log.
- **Rebalance**: the consumer group assigns partitions to its members again.
- **Replication factor (RF)**: the number of copies of each partition.
- **Segment**: one file of a partition log. Kafka deletes or compacts whole segments.
- **Static membership**: a consumer keeps a fixed ID, so a short restart does not start a rebalance.
- **Unclean leader election**: an out-of-sync replica becomes leader. This can lose data.
- **URP (Under-Replicated Partitions)**: partitions that have fewer in-sync replicas than the replication factor.
