# Kafka Cheatsheet (DevOps/SRE Operations and Interview Preparation)
This sheet explains how Apache Kafka works inside, how to install and operate it, and how it fails. It covers Apache Kafka, Confluent Platform and Strimzi. It is for an experienced DevOps or Site Reliability Engineering (SRE) engineer who runs Kafka in production or prepares for an interview. Each section starts with a short explanation, then gives the details. Hard terms are in the glossary at the end.

## Table of Contents
1. [Core Concepts](#1-core-concepts)
2. [Architecture & Storage](#2-architecture--storage)
3. [ZooKeeper vs KRaft](#3-zookeeper-vs-kraft)
4. [Distributions: Apache vs Confluent vs Strimzi](#4-distributions-apache-vs-confluent-vs-strimzi)
5. [Installation & Sizing](#5-installation--sizing)
6. [Producers](#6-producers)
7. [Consumers & Consumer Groups](#7-consumers--consumer-groups)
8. [Replication & Durability](#8-replication--durability)
9. [Delivery Semantics](#9-delivery-semantics)
10. [Retention, Compaction & Tiered Storage](#10-retention-compaction--tiered-storage)
11. [Configuration Essentials](#11-configuration-essentials)
12. [Security](#12-security)
13. [Performance Tuning](#13-performance-tuning)
14. [Ecosystem: Connect, Streams, Schema Registry, MirrorMaker 2](#14-ecosystem-connect-streams-schema-registry-mirrormaker-2)
15. [Operations & CLI](#15-operations--cli)
16. [Upgrades & Patching](#16-upgrades--patching)
17. [Monitoring & Observability](#17-monitoring--observability)
18. [Kafka on Kubernetes](#18-kafka-on-kubernetes)
19. [Troubleshooting](#19-troubleshooting)
20. [Disaster Recovery & Multi-Region](#20-disaster-recovery--multi-region)
21. [Quick Reference](#21-quick-reference)
22. [Interview Questions](#22-interview-questions)
23. [Glossary](#23-glossary)

## 1. Core Concepts
This section gives the basic terms and guarantees of Kafka. Almost every operations decision depends on them, and all other sections use them.

### 1.1 What Kafka is
Kafka is a **distributed, append-only commit log** with a publish/subscribe (pub/sub) API on top. Producers write records to it, and consumers read the records. Three properties drive almost every design decision:
- **Durable**: Kafka writes data to disk. It copies the data to other brokers before it sends the acknowledgement.
- **Ordered**: order is strict inside one partition. There is no order across partitions.
- **Replayable**: consumers control their own position. Kafka does not delete data when a consumer reads it.

Do not think of Kafka as a queue. Kafka is a log. Consumers read at their own speed and can go back to older records.

### 1.2 Building blocks
| Term | Meaning | Operational note |
|---|---|---|
| **Broker** | One Kafka server process. A cluster has many brokers | Stateful: it has assigned partitions and disk |
| **Topic** | A named stream of records | Logical only. Kafka splits it into partitions on disk |
| **Partition** | An ordered, append-only log that does not change. **It is the unit of parallelism, ordering, and replication** | Fixed to brokers. You cannot change its keys cheaply |
| **Offset** | The position (sequence ID) of a record in a partition. It is a 64-bit number that only increases | The consumer's bookmark. Kafka stores it in `__consumer_offsets` |
| **Replica** | A copy of a partition on another broker | One replica is the leader. The others are followers |
| **Leader** | The replica that handles all reads and writes for a partition | Kafka elects a new leader when a broker fails |
| **Follower** | A replica that fetches data from the leader | It can become leader only if it is in sync |
| **ISR** | **In-Sync Replicas**: the replicas that are up to date with the leader (within `replica.lag.time.max.ms`) | Only ISR members can become leader |
| **Producer** | Writes records to topics | Selects the partition by key hash, or spreads keyless records (see [6.2](#62-partitioning)) |
| **Consumer** | Reads records from topics | In a group, each partition goes to only one consumer. One consumer can read many partitions |
| **Consumer Group** | A set of consumers with the same group ID that share the load of a topic | Exactly one member of the group reads each partition |
| **Controller** | The component that manages cluster metadata (partition assignments, leader election) | Only one is active. One elected broker in old ZooKeeper (ZK) mode. A quorum in KRaft |
| **HW** (High Watermark) | The highest offset that all ISR members have | Consumers can safely read up to this offset |
| **LEO** (Log End Offset) | The next offset that a partition replica will write | Each replica has its own LEO |

### 1.3 The main mental model
Partitions are **the unit of parallelism, ordering and assignment**, all at the same time. Most Kafka operations questions come down to this: "How are the partitions placed, and which broker leads each one?"
- More partitions give more parallelism. They also give more files, more replication work, slower controller failover and longer rebalances.
- In practice, you **cannot change the partition count**. You can add partitions, but you cannot remove them. Adding partitions breaks key-based ordering.
- A consumer group has at most `N` active consumers, where `N = partition count`.
- Kafka keeps order **per partition only**. To keep order for a key, send all records with that key to one partition: same key → same partition → sequential offsets.

## 2. Architecture & Storage
This section shows the path of a record from the producer to the consumer, and how Kafka stores, copies and serves data. You need it to read metrics, fix problems, and explain why Kafka is fast.

### 2.1 End-to-end path
```
Producer → (partitioner) → Broker (leader for partition) → Log segments on disk
                                      ↓ replicated to
                                   Followers (ISR)
                                      ↓
Consumer ← (fetch from leader; reads up to HW)
```
- Producers and consumers connect first to **any broker** (the bootstrap server). That broker returns metadata that names the current leaders.
- **Zero-copy**: brokers use `sendfile(2)` to move data from the page cache to the network socket. The data is not copied into user space.
- **Sequential disk I/O**: writes are sequential appends, and reads come from the page cache. Kafka mostly works from the page cache and uses the disk as overflow.

### 2.2 Storage layout
Each partition is a directory on disk. It is an append-only log, split into **segments** (`.log` + `.index` + `.timeindex`):
```
my-topic-0/
├── 00000000000000000000.log     # Records
├── 00000000000000000000.index   # Offset → byte position
├── 00000000000000000000.timeindex # Timestamp → offset
└── leader-epoch-checkpoint
```
- The active segment receives the current writes.
- Kafka starts a new segment at `segment.bytes` (default 1 GB) or `segment.ms` (default 7d), whichever comes first.
- Kafka deletes or compacts old segments according to the retention policy (see [section 10](#10-retention-compaction--tiered-storage)).

### 2.3 Replication protocol
1. The producer sends to the **partition leader**.
2. The leader appends the record to its local log.
3. The followers fetch from the leader. This is a pull model, not a push model.
4. When all ISR members have the record, Kafka marks it as **committed** and moves the HW.
5. Consumers can see only committed records, up to the HW.

### 2.4 The controller
The controller manages the state of the whole cluster. This includes partition leadership, ISR changes, brokers that join or leave, and topic create and delete.
- In **ZooKeeper mode**, one broker is the elected controller. The state is in ZK.
- In **KRaft mode**, a quorum of controller nodes manages the state. They use a metadata log (`__cluster_metadata`) that Raft replicates.
- Leader election after a broker failure is in [8.3](#83-controller-role-leader-election).

## 3. ZooKeeper vs KRaft
Kafka must store cluster metadata and select a controller. Older versions used ZooKeeper for this. New versions use KRaft (Kafka Raft), which is built into Kafka. It is the largest architecture change in Kafka of the last few years, so know it very well for interviews.

### 3.1 Why Kafka removed ZooKeeper
Kafka used ZooKeeper for cluster metadata, controller election, Access Control Lists (ACLs), and configs. KRaft replaced it (KIP-500). A KIP is a Kafka Improvement Proposal. The reasons:
- You had to operate two distributed systems (Kafka + ZK). Each system had its own problems.
- Metadata operations were slow, because they waited for ZK znode writes.
- Controller failover had to read all metadata from ZK. With many partitions, this took minutes on large clusters.
- The controller's in-memory state and ZK were sometimes different.
- Clusters with 200k+ partitions were very hard to operate.

### 3.2 KRaft model
Kafka stores its own metadata in the internal topic **`__cluster_metadata`**. Raft replicates this topic among the **controller nodes**.
- **Controller-only nodes** (dedicated): run the Raft quorum. They hold no data partitions.
- **Broker-only nodes**: hold data. They do no controller work.
- **Combined nodes**: broker and controller in one process. Use them only for development or small non-production clusters.
- Use an odd number of controllers, usually 3 or 5, so that a quorum is possible.
- Benefits: fewer components, faster failover, and support for millions of partitions.

### 3.3 Practical differences
| Aspect | ZooKeeper | KRaft |
|---|---|---|
| External dependency | Yes (3+ ZK nodes) | No |
| Controller failover | Seconds to minutes | Usually sub-second; seconds in the worst case |
| Max partitions (practical) | ~200k | Millions |
| Metadata access | RPC to ZK | Local snapshot on every broker |
| Operational complexity | High | Lower (one system) |
| Migration | N/A | One-way from ZK to KRaft |

### 3.4 Version timeline
- Kafka 2.8 (2021): KRaft preview.
- **Kafka 3.3 (Oct 2022): KRaft is GA (generally available) and production-ready.**
- Kafka 3.5: tools for ZK-to-KRaft migration.
- Kafka 3.9 (2024): the last release that supports ZK. It is the "bridge" release for migration.
- **Kafka 4.0 (2025): ZooKeeper is removed completely.**

A new cluster in 2026 uses KRaft. If you get an existing ZK cluster, plan its migration to KRaft.

### 3.5 KRaft pitfalls to know
- **Do not use combined mode in production.** Controller work can slow down the data path. Do not run combined controllers with busy brokers.
- **Controller quorum size**: 3 controllers survive 1 failure. 5 controllers survive 2 failures. Do not use 2 or 4: they give no extra majority benefit and add work.
- **Migration is one-way.** After you commit it, you cannot roll back.
- Early KRaft releases had bugs in metadata log compaction. Use a recent patch release (3.6+, better 3.7+ or 4.x).

### 3.6 ZooKeeper-to-KRaft migration
There are two paths. Kafka 4.0 has no ZK, so you cannot do an in-place migration on 4.0. Migrate on a 3.x version first (3.5+, ideally 3.9).

**Path A: in-place migration** (available from Kafka 3.5+). High-level steps:
1. Upgrade the cluster to a version that supports KRaft migration.
2. Set up a KRaft controller quorum next to ZK.
3. Turn on migration mode (`zookeeper.metadata.migration.enable=true`).
4. The KRaft controllers copy the metadata from ZK.
5. Move the brokers to KRaft mode (rolling).
6. Remove ZK.

The in-place migration is one-way. Test it in non-production first. Keep a backup of the ZK metadata.

**Path B: new KRaft cluster + MirrorMaker 2 (MM2)**. Many organizations do this. Create a new KRaft cluster, copy topics and consumer offsets with MM2, then move the clients.

| Choose | When |
|---|---|
| Path A (in-place) | You must keep the same brokers, data, client addresses and offsets. The cluster already runs a 3.x version with migration support |
| Path B (new cluster + MM2) | You also change the platform (for example, VMs to Kubernetes), the cluster is very old, or you need a rollback path (the old cluster stays) |

Path B needs a client cutover and offset translation. It also needs `IdentityReplicationPolicy` if you want the same topic names (see [14.4](#144-mirrormaker-2)).

## 4. Distributions: Apache vs Confluent vs Strimzi
You can run Kafka from three main distributions. They differ in cost, support, and how much work you must do yourself.

### 4.1 Apache Kafka (upstream)
**What it is:** the reference open-source distribution from the Apache Software Foundation. It is only a tarball. You add everything else yourself.

**Pitfalls:**
- **You own everything**: no managed Schema Registry and no UI. You add them yourself.
- **Defaults are not safe**: in older versions, `unclean.leader.election.enable=false` and `auto.create.topics.enable=false` are not always the default. Set them explicitly.
- **No automatic rebalancing** without an external tool (Cruise Control).
- **JMX-only metrics** by default (Java Management Extensions). You need the JMX exporter for Prometheus.
- **No built-in tiered storage** in versions before 3.6 (see [10.3](#103-tiered-storage)).

### 4.2 Confluent Platform / Confluent Cloud
**What it is:** the commercial distribution from the company that Kafka's original creators started. There are two types: self-managed Confluent Platform, and fully managed Confluent Cloud (Software as a Service, SaaS).

**What it adds to Apache Kafka:**
- **Schema Registry** (open source, but Confluent maintains it)
- **ksqlDB**
- **Confluent Control Center** (commercial UI)
- **Tiered Storage** (moves cold data to S3/GCS). Confluent had it first.
- **Self-Balancing Clusters** (the Confluent equivalent of Cruise Control)
- **Replicator** (a commercial MM2 alternative with a better user experience)
- **REST Proxy**
- **Role-Based Access Control (RBAC)** with LDAP and single sign-on (SSO) integration
- **Audit Logs**

**License warning:** the Confluent Community License (CCL) is not Apache 2.0. You **cannot offer a competing managed Kafka service** with their components, for example ksqlDB or Schema Registry. For most users this is not a problem. It is important for cloud vendors.

**Pitfalls:**
- **License confusion**: the CCL is not open source in the strict sense. ksqlDB, Schema Registry and others have limits on offering them as a managed service.
- **Control Center is heavy**: it runs its own KSQL streams to process metrics. It can use many resources. It can also be a single point of failure (SPOF) for monitoring.
- **Version coupling**: each CP version includes specific component versions. You cannot easily mix versions.
- **Cost on Confluent Cloud**: partitions, retention, networking and connectors all have separate charges. Unexpected high bills are common. Set up budget alerts.
- **CP-Helm-Charts vs. Confluent for Kubernetes (CFK)**: the old Helm charts are deprecated. Use the operator (CFK) for new deployments.
- **Cluster Linking is commercial only**: the open alternative is MM2.

### 4.3 Strimzi (Kubernetes-native)
**What it is:** a Cloud Native Computing Foundation (CNCF) incubating operator that runs Apache Kafka on Kubernetes. It is the most widely used Kafka operator for Kubernetes (K8s).

**What it gives:**
- Custom Resource Definitions (CRDs): `Kafka`, `KafkaTopic`, `KafkaUser`, `KafkaConnect`, `KafkaBridge`, `KafkaMirrorMaker2`, `KafkaRebalance`.
- The Cluster Operator manages broker pods, persistent volumes and certificates.
- The Topic Operator keeps `KafkaTopic` custom resources (CRs) and the real Kafka topics the same.
- The User Operator keeps `KafkaUser` CRs and the ACLs and credentials the same.
- Cruise Control integration for automatic rebalancing with the `KafkaRebalance` CR.
- A built-in Transport Layer Security (TLS) public key infrastructure (PKI). You can also use an external certificate authority (CA).

### 4.4 Pros, cons and when to select
| Distribution | Pros | Cons | When teams select it |
|---|---|---|---|
| **Apache** | Free. There is no license complexity. Maximum flexibility. New features come here first | You operate everything: ZK or KRaft, the Connect cluster, a Schema Registry alternative, and monitoring. No commercial support. No native K8s support: you build it yourself or use Strimzi | Cost-sensitive teams with strong platform engineering. It is also the base for everything else |
| **Confluent** | Enterprise support with a Service Level Agreement (SLA). Confluent tests all ecosystem parts together. Confluent Cloud removes all operations work | Expensive, especially at scale: Confluent Cloud charges per partition-hour or per throughput. Risk of vendor lock-in with CCL-licensed components. Control Center is heavy: it adds one more stateful service to operate | Enterprises that want one vendor to call when there is a failure. Also teams without deep Kafka operations skills |
| **Strimzi** | It runs pure Apache Kafka, with no vendor lock-in. Declarative and GitOps-friendly; it works well with ArgoCD. Free and open source (Apache 2.0). Active community and regular releases. Very good for short-lived and dynamic environments | You operate Kafka **on Kubernetes**, which adds one more failure domain. StatefulSet behavior and persistent volume management have their own problems. No commercial support from Strimzi: Red Hat sells it with support as "AMQ Streams". The Topic Operator can conflict with manual `kafka-topics.sh` changes, so select one method | Kubernetes-native teams, multi-tenant platforms, and organizations that standardize on operators. Strimzi pitfalls are in [18.4](#184-strimzi-pitfalls) |

### 4.5 Decision matrix
| Criterion | Apache | Confluent Platform | Confluent Cloud | Strimzi |
|---|---|---|---|---|
| Cost | $ | $$$ | $$$$ | $ |
| Ops burden | High | Medium | None | Medium |
| K8s-native | No | Partial (cp-helm-charts) | N/A | Yes |
| Vendor lock-in | None | Moderate (CCL) | High | None |
| Newest features | First | Slightly behind | Slightly behind | Follows Apache |
| Enterprise support | Third-party | First-party | First-party | Red Hat (AMQ Streams) |
| Best for | Platform teams | Enterprises | Lean teams | K8s shops |

## 5. Installation & Sizing
This section shows how to install Kafka with each distribution, and how to select a first cluster size. Each method gives a cluster with the same Kafka core.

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

**Note:** Strimzi 0.46 and later supports only KRaft. The `zookeeper` section in this example works only on older Strimzi versions.

For KRaft on Strimzi, use the `KafkaNodePool` CRD (GA in Strimzi 0.40+). It defines separate broker and controller pools.

**Strimzi production checklist:**
- Use `StrimziPodSet` instead of StatefulSets. It is the default in modern versions and gives better control of rolling restarts.
- Use `jbod` storage with many volumes for parallel I/O, if your disks allow it.
- Set anti-affinity to spread brokers across nodes and Availability Zones (AZs).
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

Size in this order: **network throughput → disk throughput → disk capacity → CPU → RAM**. The sizing formulas are in the interview question [How do you size a Kafka cluster?](#how-do-you-size-a-kafka-cluster).
## 6. Producers
A producer sends records to topics. Its configuration controls durability, ordering, and throughput.

### 6.1 Key configs
| Config | Default | Notes |
|---|---|---|
| `acks` | `all` (since 3.0) | `0` = fire-and-forget, `1` = leader ack, `all` (or `-1`) = all ISR ack |
| `enable.idempotence` | `true` (since 3.0) | Removes duplicates on retries; requires `acks=all`, `max.in.flight<=5`, `retries>0` |
| `max.in.flight.requests.per.connection` | `5` | Higher = more throughput. A value >1 without idempotence breaks ordering on retry |
| `retries` | `Integer.MAX_VALUE` | Limited by `delivery.timeout.ms` (default 2 min) |
| `linger.ms` | `0` (`5` since 4.0) | Time to wait to fill a batch. Increase it for throughput (see [13.5](#135-producer-tuning)) |
| `batch.size` | `16 KB` | Batch buffer per partition |
| `compression.type` | `none` | `zstd` has the best ratio; `lz4`/`snappy` are faster and use less CPU |
| `buffer.memory` | `32 MB` | Total memory for unsent records. `send()` blocks when it is full |
| `max.block.ms` | `60000` | How long `send()` blocks when the buffer is full |
| `partitioner.class` | Sticky (≥2.4) | Key hash if the key is set; sticky batching if the key is null |

### 6.2 Partitioning
- **Key is set**: the partition is hash(key) % numPartitions. This is deterministic, and it is necessary for per-key ordering.
- **Key is null, sticky partitioner** (default since 2.4): the producer fills a batch for one partition, then changes to another. This batches better than round-robin, which older clients used.
- **Custom partitioner**: you seldom need one. A common case is consistent hashing by tenant.
- **Risk when you add partitions**: the key-to-partition mapping changes for existing keys. This causes gaps in ordering. Select the partition count carefully at the start.

### 6.3 Acknowledgements (`acks`)
The producer setting `acks` controls how many replicas must confirm a write. It is the main durability setting on the producer side.
- `acks=0`: the producer does not wait for a confirmation. Do not use it in production.
- `acks=1`: the leader confirms. You lose data if the leader fails before replication.
- `acks=all` (or `-1`): all ISR members confirm. This is the only safe choice for durability.

### 6.4 Idempotent producer
- The broker tracks each `(producer-id, sequence)` per partition. It drops duplicates.
- **Scope**: one producer session and one partition. After a crash or restart, the producer gets a new producer ID, unless it is transactional.

### 6.5 Transactional producer (for EOS)
```java
producer.initTransactions();           // registers transactional.id
producer.beginTransaction();
producer.send(...);                     // to any topic/partition
producer.sendOffsetsToTransaction(...); // consumer offsets in the same txn
producer.commitTransaction();           // or abort
```
- It gives **exactly-once semantics (EOS)** for the consume-process-produce pattern.
- It needs a stable `transactional.id`. The ID stays the same after restarts, so the broker can fence old "zombie" producers.
- Consumers set `isolation.level=read_committed` to skip records from aborted transactions.

## 7. Consumers & Consumer Groups
A consumer reads records from partitions. A consumer group shares the partitions among its members, so the group can process data in parallel.

### 7.1 Group semantics
- **At any time, exactly one consumer in a group owns each partition.**
- If there are more consumers than partitions, the extra consumers are idle.
- The partition count is the maximum parallelism.

### 7.2 Group coordinator
Each group has a **group coordinator**. This is the broker that hosts the group's partition of `__consumer_offsets`. The coordinator does these tasks:
- It handles group members that join or leave.
- It starts a **rebalance** when the membership changes.
- It stores the committed offsets.

### 7.3 Key configs
| Config | Default | Notes |
|---|---|---|
| `group.id` | — | Required for group consumption |
| `enable.auto.commit` | `true` | **Disable** it and commit manually for correct at-least-once delivery |
| `auto.commit.interval.ms` | `5000` | Records in this window can be read again if a commit occurs during processing |
| `auto.offset.reset` | `latest` | `earliest`, `latest`, `none` (throw an error if there is no offset) |
| `session.timeout.ms` | `45000` | After this time without a heartbeat, the broker thinks the consumer is dead |
| `heartbeat.interval.ms` | `3000` | Set it to ≤ 1/3 of the session timeout |
| `max.poll.interval.ms` | `300000` (5 min) | **Maximum time between `poll()` calls**. If exceeded, the consumer is removed from the group |
| `max.poll.records` | `500` | Records per `poll()`. Decrease it if processing is slow |
| `fetch.min.bytes` | `1` | Increase it to get more data per fetch |
| `fetch.max.wait.ms` | `500` | Maximum wait to collect `fetch.min.bytes` |
| `max.partition.fetch.bytes` | `1048576` (1 MB) | Increase it for large records |
| `isolation.level` | `read_uncommitted` | Set `read_committed` to respect transactional writes |
| `group.instance.id` | unset | **Static membership**: a short restart does not cause a rebalance |

### 7.4 Rebalance protocols
A rebalance moves partitions between the consumers of a group. It occurs when a member joins, leaves, or fails. Rebalances cause disruption, because consumers pause.
- **Eager (legacy)**: all consumers stop, give back all partitions, and then get new ones. The pauses are long.
- **Cooperative / Incremental** (`CooperativeStickyAssignor`, short name `cooperative-sticky`): only the moved partitions pause. **It is the default for Kafka Streams and the recommended choice for the Consumer API.**
- **Static membership**: a consumer keeps the same assignment after a restart within `session.timeout.ms`. Set `group.instance.id`.

### 7.5 Assignment strategies
| Strategy | Behavior |
|---|---|
| `RangeAssignor` (default; used first in the default list) | Range per topic; uneven spread when there are many topics |
| `RoundRobinAssignor` | Across all topics; even spread |
| `StickyAssignor` | Moves as few partitions as possible on rebalance |
| `CooperativeStickyAssignor` | Sticky + cooperative protocol (recommended) |

### 7.6 The `max.poll.interval.ms` trap
- If one batch takes longer than this value to process, the broker thinks the consumer is dead. This causes a rebalance, and then duplicate processing.
- **Fix**: decrease `max.poll.records`, move slow work off the poll thread, or increase the timeout (carefully).

### 7.7 Offset commits
- Kafka stores offsets in the internal topic `__consumer_offsets` (50 partitions by default).
- **Commit AFTER processing** to get at-least-once delivery. If you commit before processing, you get at-most-once delivery, and you can lose data.
- Sync (`commitSync`) vs async (`commitAsync`): a common pattern is async in the loop and sync at shutdown.

## 8. Replication & Durability
Replication keeps copies of each partition on different brokers. These settings decide how many broker failures you can survive without data loss.

### 8.1 The durability triangle
```
acks=all  +  min.insync.replicas=2  +  replication.factor=3
         +  unclean.leader.election.enable=false
```
- The durability baseline is `acks=all` + `min.insync.replicas=2` with a replication factor (RF) of 3.
- With RF=3 and `min.insync.replicas` (MinISR) of 2, one broker can be down without lost writes or data loss.
- If two brokers are down, **producers get `NotEnoughReplicasException`**. The partition stops accepting writes, but it does not risk corruption. Reads from the leader still work.
- `unclean.leader.election=false`: Kafka never elects a replica that is not in sync. This prevents data loss, but the partition can become unavailable.

### 8.2 What breaks ISR
- A follower is behind for more than `replica.lag.time.max.ms` (default 30s).
- Causes: network problems, garbage collection (GC) pauses, slow disks, back-pressure.
- When the ISR gets smaller, the broker logs "Shrinking ISR". Check this first when you get an Under-Replicated Partitions (URP) alert.

### 8.3 Controller role (leader election)
- When a broker fails, the controller selects new leaders for its partitions from the remaining ISR.
- With KRaft, failover is usually sub-second; seconds in the worst case.

### 8.4 Rack awareness
- Set `broker.rack=<zone>`. Kafka then puts the replicas of a partition in different racks or AZs.
- This is very important in the cloud. The loss of one AZ does not take a partition offline.
- **Client rack awareness** (consumer `client.rack`) lets a consumer fetch from a replica in the same rack (KIP-392). This decreases the cost of cross-AZ network traffic.

## 9. Delivery Semantics
Delivery semantics tell you if a record can be lost or processed twice. The producer and consumer settings together decide the result. Select them based on how much loss or duplication the application accepts.

| Semantic | Producer | Consumer | Cost |
|---|---|---|---|
| **At-most-once** | `acks=0` or no retries | Commit offset **before** processing (for example, auto-commit) | Data loss is possible |
| **At-least-once** (most common, the default) | `acks=all`, retries on | Commit offset **after** processing; handle duplicates downstream | Duplicates are possible |
| **Exactly-once (EOS)** | Idempotent + Transactional producer | `isolation.level=read_committed`; offsets committed in the same transaction | About 20% less throughput, more complex |

### 9.1 EOS pattern (consume-process-produce)
```
read from A → transform → write to B + commit offsets on A
                          ↑ all in one transaction (atomic)
```
- Kafka Streams does this automatically with `processing.guarantee=exactly_once_v2`.
- EOS works **inside one Kafka cluster only**. After data leaves Kafka, the application must handle duplicates.
- External side effects (HTTP calls, database writes) **break EOS**, unless the sink is idempotent or transactional.

## 10. Retention, Compaction & Tiered Storage
Retention and compaction decide when Kafka deletes old data. Tiered storage moves old data to cheap object storage, so long retention costs less.

### 10.1 Retention policies
- `cleanup.policy=delete` (default): Kafka drops segments that are older than `retention.ms` (default 7d) or bigger than `retention.bytes`.
- `cleanup.policy=compact`: Kafka keeps the **latest value for each key** forever (for changelogs and state, for example `__consumer_offsets`).
- `cleanup.policy=compact,delete`: both together. Changelog topics use it (for example, Streams state with a time-to-live (TTL)).

### 10.2 Compaction internals
- The log cleaner thread builds a map of keys and offsets. Then it compacts segments and removes older values for the same key.
- A **tombstone** is a record with a null value. It marks a key for deletion. Kafka removes it after `delete.retention.ms` (default 24h).
- Kafka does not compact the active segment.
- Every record must have a key.
- Tuning: use `log.cleaner.threads` and `log.cleaner.dedupe.buffer.size`.
- If the compactor falls behind, `max-compaction-delay-secs` increases.

### 10.3 Tiered storage
Tiered storage (KIP-405) moves cold log segments to object storage (S3, GCS, Azure). It is **early access in Apache Kafka 3.6** (not for production) and **production-ready (GA) in 3.9**. Confluent had it earlier. Interviewers often ask about it, because it is a new feature.
- Long retention becomes much cheaper. The local disk holds only recent ("hot") data, which frees broker disk.
- Enable it per topic: `remote.storage.enable=true`.
- Reads from tiered storage have higher latency. Design consumers for this.
- In practice, it is also a built-in backup (see [15.8](#158-backups)).

## 11. Configuration Essentials
This section lists the settings with the largest effect on safety and performance. Topic-level configs override broker defaults. Set them when you create the topic, or later with `kafka-configs.sh --alter`.

### 11.1 Broker configs that matter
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

### 11.2 Topic configs
```properties
retention.ms=604800000                   # 7 days
retention.bytes=-1
cleanup.policy=delete                    # or 'compact' or 'compact,delete'
min.insync.replicas=2
segment.bytes=1073741824
compression.type=producer
max.message.bytes=1048588                # ~1 MB; increase carefully
```

### 11.3 Producer configs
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

### 11.4 Consumer configs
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

## 12. Security
Kafka security has three layers: encryption, authentication (who you are) and authorization (what you can do). Configure and check each layer separately.

### 12.1 Encryption in transit (TLS)
Use Transport Layer Security (TLS) on all listeners to encrypt data in transit. Every production deployment must do this.
- Use TLS on inter-broker and client listeners (`security.protocol=SSL` or `SASL_SSL`).
- Use separate listeners for different purposes (internal, external, controller).

```properties
listeners=SSL://:9093
ssl.keystore.location=/etc/kafka/ssl/broker.keystore.jks
ssl.keystore.password=...
ssl.truststore.location=/etc/kafka/ssl/broker.truststore.jks
ssl.truststore.password=...
ssl.client.auth=required                 # for mTLS
ssl.endpoint.identification.algorithm=https
```

### 12.2 Encryption at rest
Kafka does **not** encrypt data on disk itself. Use one of these:
- Disk or filesystem encryption (dm-crypt, LUKS, AWS EBS encryption, GCP PD encryption)
- Disks that use a cloud provider Key Management Service (KMS)
- Tiered storage supports server-side encryption (S3 SSE).

### 12.3 Authentication
Authentication proves who the client is. Kafka supports TLS certificates and several Simple Authentication and Security Layer (SASL) mechanisms.

| Mechanism | When to use |
|---|---|
| **PLAINTEXT** | Dev only. Never in production |
| **SSL (mTLS)** | Mutual TLS: client certificates. Strong, with no shared secrets. Preferred for service-to-service traffic. Map certificates to principals with `ssl.principal.mapping.rules` |
| **SASL/PLAIN** | Username and password. Use it only over TLS: without TLS, the credentials travel in plaintext. Simple, but the credentials are in JAAS files |
| **SASL/SCRAM** (SCRAM-SHA-256/512) | Salted, hashed credentials. KRaft stores them in the metadata log (`__cluster_metadata`), not in a `__credentials` topic. ZK mode stores them in ZK. You can rotate them, and the broker has no plaintext passwords |
| **SASL/OAUTHBEARER** | Token-based: OpenID Connect (OIDC) tokens (KIP-255/768). Works with Keycloak, Okta, Azure AD |
| **SASL/GSSAPI** (Kerberos) | Enterprises that already have AD/Kerberos |

### 12.4 Authorization (ACLs)
Authorization controls what an authenticated user can do. Kafka has a built-in ACL authorizer: StandardAuthorizer in KRaft, AclAuthorizer in ZK mode.
- **ACLs** per resource (topic, group, cluster, transactional-id, delegation-token).
- Operations: `Read`, `Write`, `Create`, `Delete`, `Alter`, `Describe`, `ClusterAction`, `All`.
- Manage ACLs with `kafka-acls.sh`.
- You can use **OPA (Open Policy Agent) or other external** authorizers through `authorizer.class.name`.
- **Critical broker config:** `allow.everyone.if.no.acl.found=false`. If there is no explicit ACL, Kafka denies access.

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

**Confluent RBAC:** Confluent's commercial RBAC adds role-based access on top of ACLs. It works with LDAP and SSO, and adds the Metadata Service (MDS). It is useful at scale, but it is complex to operate.

### 12.5 Security pitfalls
- **Listener mismatch**: `advertised.listeners` does not match an address that clients can reach. This is the most common setup failure. In K8s, teams often confuse internal and external listeners.
- **`auto.create.topics.enable=true` + open ACLs**: any user with credentials can create topics and read them. Always disable it.
- **Certificate expiry**: when broker certificates expire, the cluster stops. Monitor the expiry dates. Use cert-manager + Strimzi's automatic rotation, or short-lived certificates.
- **`super.users`**: put the broker principals in `super.users`. If not, replication fails when ACLs are on.
## 13. Performance Tuning
Kafka performance depends on the OS, the Java Virtual Machine (JVM), the broker threads and the client settings. Tune them in that order, and measure after each change. Most settings are a trade-off between throughput and latency.

### 13.1 Throughput overview
- **Producer**: increase `linger.ms` and `batch.size` (100s of KB). Enable compression (`zstd`).
- **Consumer**: increase `fetch.min.bytes` and `max.partition.fetch.bytes`.
- **Broker**: tune `num.network.threads` and `num.io.threads`. Use SSDs. Add partitions for parallelism, up to a limit.
- **Network**: **cross-AZ traffic is expensive** in the cloud. Use rack-aware clients, careful broker placement, and tiered storage.
- **More partitions** give more parallelism. They also give more file handles, more controller load, longer recovery, and larger metadata.

### 13.2 OS-level tuning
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
- **File descriptors**: 100k+ per broker. Increase `ulimit -n`.
- **Swap**: `vm.swappiness=1`. **Dirty page ratio**: `vm.dirty_background_ratio=5`, `vm.dirty_ratio=80`.

**Filesystem:**
- **XFS** is preferred, especially at scale. It has better large-file performance and in-place updates.
- ext4 also works. It is a little slower.
- Mount with `noatime`. This stops access time updates.
- If you use disk-level encryption, do not also use filesystem-level encryption.

### 13.3 JVM tuning
Kafka uses the **OS page cache** much more than the heap. **Do not make the heap large.** The page cache is the real cache for Kafka.
- A 4-6 GB heap is sufficient for most brokers. 6 GB is the usual value.
- Leave the rest of the RAM for the page cache.
- Use **G1GC** (the default in modern JDKs).
- Keep the heap below 31 GB, so that the JVM can use compressed object pointers (oops).
- Set `-Xms` = `-Xmx`. This prevents pauses when the heap changes size.

```bash
KAFKA_HEAP_OPTS="-Xmx6G -Xms6G"
KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseG1GC -XX:MaxGCPauseMillis=20 \
  -XX:InitiatingHeapOccupancyPercent=35 -XX:G1HeapRegionSize=16M \
  -XX:MinMetaspaceFreeRatio=50 -XX:MaxMetaspaceFreeRatio=80 \
  -Djava.awt.headless=true"
```

JDK version: JDK 17 is the modern target. Kafka 4.0 brokers need JDK 17+. Kafka 4.0 clients and Kafka Streams need JDK 11+. Some workloads get shorter pauses with JDK 21 + ZGC. Test it first.

### 13.4 Broker thread pools
| Setting | Default | When to increase |
|---|---|---|
| `num.network.threads` | 3 | Increase to the number of CPU cores if `NetworkProcessorAvgIdlePercent < 30%` |
| `num.io.threads` | 8 | Increase to 2× cores if `RequestHandlerAvgIdlePercent < 30%` |
| `num.replica.fetchers` | 1 | Increase to 4-8 on busy clusters with much follower traffic |
| `num.recovery.threads.per.data.dir` | 1 | Increase to the number of cores for a faster startup |

### 13.5 Producer tuning
**For throughput:**
- `linger.ms=10-100`: collect records into batches.
- `batch.size=65536-1048576`: use bigger batches.
- `compression.type=lz4` or `zstd`: use more CPU to send less data. zstd compresses better. lz4 is faster.
- `buffer.memory`: at least 64 MB.
- `max.in.flight.requests.per.connection=5` (with idempotence) for parallel requests.

**`linger.ms` rules of thumb:** the default is 5 ms since 4.0 (0 before). For throughput, use a value in the range 5–100 ms. Start with 5–20 ms, and go up to 100 ms only if extra latency is acceptable. Use compression unless CPU is the bottleneck.

**For latency:**
- `linger.ms=0`
- `acks=1` if you accept data loss in rare cases. Usually you cannot accept it.
- Turn off compression if the message rate is low.
- Do not run producers on the same hosts as busy brokers.

### 13.6 Consumer tuning
- Keep `fetch.min.bytes=1` (default) for low latency. Use a higher value for throughput, with `fetch.max.wait.ms=500`.
- Increase `max.partition.fetch.bytes=1048576` (1 MB default) for large records. Balance `max.poll.records=500` with the processing time.
- Use **incremental cooperative rebalancing** (`CooperativeStickyAssignor`) and **static membership** (`group.instance.id`) for stable workloads.

### 13.7 Partition count strategy
- **Too few**: no parallelism. One consumer becomes the bottleneck.
- **Too many**: more files, more replication work, longer controller failover (less of a problem in KRaft), longer rebalances.
- Start with: `partitions ≈ max(target_throughput / per_partition_throughput, consumer_parallelism_needed)`.
- Throughput per partition: use about 10 MB/s of sustained writes as a safe planning number. A partition can handle up to 50 MB/s on good hardware.
- For most topics, 6-24 partitions is a good range. Topics with very high traffic can need more.
- **You can add partitions, but you cannot remove them.** Also, when you add partitions, key-based ordering breaks for existing keys.
- Do not create thousands of topics with low traffic. The cost of each partition then becomes the main cost.

## 14. Ecosystem: Connect, Streams, Schema Registry, MirrorMaker 2
Kafka has tools around the core broker. They move data in and out, process streams, and manage schemas. Know what each one does, because you often operate them too.

### 14.1 Overview
| Component | Purpose | Notes |
|---|---|---|
| **Kafka Connect** | Plug-in connectors to and from external systems | Runs as a distributed worker cluster. Its configs are also stored in topics |
| **Kafka Streams** | JVM library for stream processing | Runs inside your app. Uses Kafka for state (changelog topics) |
| **ksqlDB** | SQL on top of Kafka Streams | Confluent product. It has its own server |
| **Schema Registry** | Stores Avro, Protobuf and JSON schemas | First from Confluent. Open alternatives exist (Apicurio) |
| **MirrorMaker 2** | Replication between clusters | Built on Connect. Replaces MirrorMaker 1 (MM1) |
| **Cruise Control** | Automatic partition rebalancing, anomaly detection, self-healing | LinkedIn project. Strimzi includes it |

### 14.2 Kafka Connect
- A framework for source and sink integrations. It runs as **standalone** (one process, for development) or **distributed** (a cluster, with high availability).
- **SMT (Single Message Transforms)**: rename, mask, filter, or route fields without code.
- **Dead Letter Queue (DLQ)**: set `errors.tolerance=all` and `errors.deadletterqueue.topic.name=<dlq>` to send bad records to a separate topic.
- Common connectors: Debezium (Change Data Capture (CDC) from MySQL/Postgres/Mongo), S3, JDBC, Elasticsearch, Snowflake.
- You manage connectors through a REST API. Scale them with `tasks.max`.

### 14.3 Kafka Streams
- A Java/Scala **library**, not a cluster. Stream processing runs inside your application.
- **KStream** (a record stream), **KTable** (a changelog with the current value per key), **GlobalKTable** (copied to all instances).
- State stores use **RocksDB**. A compacted changelog topic backs them up.
- Operations: `map`, `filter`, `join` (KStream-KStream, KStream-KTable, KTable-KTable), windowed aggregations (tumbling, hopping, sliding, session).
- **EOS**: `processing.guarantee=exactly_once_v2`.
- Scaling: run more application instances. Kafka gives the partitions to the new instances.
- **ksqlDB**: SQL on top of Kafka Streams. You create streams and tables and run continuous queries. It is good for operations dashboards and data enrichment. It is not a general SQL data warehouse.

### 14.4 MirrorMaker 2
- Replication between clusters. It is built on Kafka Connect and runs as a Connect cluster.
- It copies topics, ACLs and consumer offsets between clusters. It supports active-passive and active-active topologies.
- By default, a topic gets the name `<source>.<topic>` on the target (for example `source.topic-name`). This prefix prevents loops. To stop the prefix, use `IdentityReplicationPolicy`.
- It copies offsets through an offset-syncs topic. `MirrorCheckpointConnector` translates consumer offsets, so consumers can fail over.
- Use cases: disaster recovery (DR), geo-replication, cluster migration, a move to a different cloud provider.
- Strimzi has the `KafkaMirrorMaker2` CRD.
- Alternatives: Confluent Replicator (commercial, more flexible, supports schema translation), AWS MSK Replicator, Confluent Cluster Linking (see [20.2](#202-cross-region-replication)).

### 14.5 Schema Registry (Confluent)
- A central registry of Avro, Protobuf, and JSON schemas. Each record has a 5-byte header (magic byte + schema ID). The payload is pure binary.
- **Compatibility modes**:
  - `BACKWARD` (default): the new schema can read old data. Upgrade consumers first.
  - `FORWARD`: the old schema can read new data. Upgrade producers first.
  - `FULL`: both directions.
  - `NONE`: no compatibility check. This is risky.
- **Subject naming strategy**: `TopicNameStrategy` (default), `RecordNameStrategy`, `TopicRecordNameStrategy` (for topics with many schemas).

## 15. Operations & CLI
Day-2 operations are the regular tasks after the first install: restarts, scaling, topic changes and backups. Do them in a controlled way to keep the cluster available. Most of them use the command-line interface (CLI) tools. The full command list is in [21.1](#211-cli-commands-cheatsheet).

### 15.1 CLI essentials
```bash
# Topics
kafka-topics.sh --bootstrap-server b:9092 --list
kafka-topics.sh --bootstrap-server b:9092 --describe --topic t
kafka-topics.sh --bootstrap-server b:9092 --create --topic t --partitions 12 --replication-factor 3 \
  --config min.insync.replicas=2

# Consumer groups
kafka-consumer-groups.sh --bootstrap-server b:9092 --list
kafka-consumer-groups.sh --bootstrap-server b:9092 --describe --group g     # shows LAG
kafka-consumer-groups.sh --bootstrap-server b:9092 --group g --reset-offsets --to-earliest --topic t --execute

# Configs
kafka-configs.sh --bootstrap-server b:9092 --entity-type topics --entity-name t --describe
kafka-configs.sh --bootstrap-server b:9092 --entity-type topics --entity-name t \
  --alter --add-config retention.ms=259200000

# Partition reassignment (rebalance data across brokers)
kafka-reassign-partitions.sh --bootstrap-server b:9092 \
  --topics-to-move-json-file t.json --broker-list "1,2,3" --generate
kafka-reassign-partitions.sh ... --reassignment-json-file plan.json --execute --throttle 50000000

# Produce / consume debug
kafka-console-producer.sh --bootstrap-server b:9092 --topic t
kafka-console-consumer.sh --bootstrap-server b:9092 --topic t --from-beginning \
  --property print.key=true --property key.separator=:

# Dump a log segment (low-level)
kafka-dump-log.sh --files /data/kafka/t-0/00000000000000000000.log --print-data-log
```

### 15.2 Quotas
- **Client / user quotas**: `producer_byte_rate`, `consumer_byte_rate`, `request_percentage` (CPU).
- You apply them per principal or per client-id. They protect brokers from clients that use too many resources ("noisy neighbors").

### 15.3 Rolling restart (zero downtime)
A rolling restart restarts one broker at a time. It is the basic Kafka operation. With RF=3 and `min.insync.replicas=2`, one broker can be down with no impact.

**Manual procedure:**
1. Make sure that `UnderReplicatedPartitions == 0` on the whole cluster.
2. Select a broker. If possible, do not select the controller.
3. Start a graceful shutdown. `controlled.shutdown.enable=true` is the default. Then run `kafka-server-stop.sh`.
4. The broker moves the leadership of its partitions to other ISR members.
5. Wait for the shutdown to complete. The logs show "shutdown completed".
6. Start the broker again.
7. Wait until `UnderReplicatedPartitions == 0` again (URP = 0).
8. Run a preferred leader election (`kafka-leader-election.sh --election-type preferred`) to balance leadership again. For all partitions: `kafka-leader-election.sh --election-type PREFERRED --all-topic-partitions`.
9. Go to the next broker.

**Strimzi:** the Cluster Operator does this automatically when you change the spec. It checks health between pod restarts. Edit the CR and run `kubectl apply`.

**Common mistakes:**
- You restart two brokers at the same time with `min.insync.replicas=2` and RF=3. Produce requests then fail. Only one broker can be out at a time.
- You do not wait for re-replication. This can cause a chain of failures and data loss.
- You restart a controller and do not first check the quorum health (KRaft).

### 15.4 Adding and removing brokers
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

**Removing brokers** is the opposite of adding brokers. Move all partitions off the broker before you shut it down. The Cruise Control `remove-brokers` mode does this correctly.

### 15.5 Topic management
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

### 15.6 Consumer group operations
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

### 15.7 Disk-level operations
- **JBOD failover**: `log.dirs` can have many paths (Just a Bunch Of Disks, JBOD). If one disk fails, the broker continues on the other disks. You see `OfflineLogDirectoryCount > 0`. Replace the disk. The broker then copies the partitions again from other brokers.
- **Disk full**: Kafka stops writes. Symptoms are producer timeouts and broker shutdown. To get time, reduce retention (`kafka-configs.sh --alter --add-config retention.ms=...`). The permanent fix is more disk or more brokers.
- **Disk headroom**: keep ≥ 30% free for compaction and rebalance.

### 15.8 Backups
Kafka has no backup tool of its own. These are the options:
1. **MirrorMaker 2 to a second cluster**: the most common option. It gives you a warm standby.
2. **Snapshots of the disks**: block-level. You must stop the broker, or use a filesystem that supports snapshots.
3. **Kafka Connect S3 sink**: writes every message to object storage. You can recover the data, but you must write your own restore process.
4. **Tiered Storage** (see [10.3](#103-tiered-storage)): Kafka moves cold segments to S3 automatically. In practice, this is a built-in backup.

## 16. Upgrades & Patching
Kafka supports upgrades with no downtime if you follow the correct order. The key is to change the binaries first and the protocol version after.

### 16.1 Version settings
- **Inter-broker protocol version** (`inter.broker.protocol.version`, IBP): Kafka keeps backward compatibility with it.
- **Message format version** (`log.message.format.version`, LMFV): deprecated since 3.0 and removed in 4.0. It is important only for old upgrades.
- **Metadata version** (`metadata.version`): KRaft uses it instead of, or together with, the IBP. Set it with `kafka-features.sh`.
- ZooKeeper-to-KRaft migration: see [3.6](#36-zookeeper-to-kraft-migration) for the two paths and when to choose each.

### 16.2 Zero-downtime upgrade procedure
1. Check the compatibility matrix. Plan one minor version at a time.
2. **Restart the brokers one at a time** (rolling restart, see [15.3](#153-rolling-restart-zero-downtime)):
   - Move leadership away from the broker (`kafka-leader-election.sh`, or let it move naturally).
   - Stop the broker, upgrade the binaries, and start it. Wait until the ISR is fully recovered. Then go to the next broker.
3. Increase the IBP **after** you upgrade all brokers.
4. On 3.x clusters only: increase the LMFV last, after the clients are compatible. Or keep the older format and let the brokers down-convert.
5. KRaft: upgrade the controllers first (if they are dedicated), then the brokers. Then increase `metadata.version`.

### 16.3 Apache Kafka two-phase rolling upgrade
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

### 16.4 KRaft-specific notes
Increase the metadata version after you upgrade all controllers and brokers:
```bash
kafka-features.sh --bootstrap-server localhost:9092 \
  upgrade --metadata 3.8 --release-version 3.8
```

### 16.5 Skipping versions
Apache supports upgrades from any version of the last 4 years to the current version. But in practice, upgrade step by step. For example, do not go directly from 2.6 to 3.8. Stop at each important minor version to check the cluster behavior.

### 16.6 Confluent Platform upgrades
The same IBP rules apply. Confluent uses its own version numbers (for example, CP 7.7 ≈ Kafka 3.7). Confluent publishes a table that maps CP versions to Kafka versions.

Extra steps for Confluent components:
- Schema Registry: stop, replace, start. Usually there are no other changes.
- Connect: do a rolling restart of the workers. The connector tasks rebalance.
- Control Center: major versions need their own data migration steps.
- ksqlDB: check the command topic compatibility in the release notes.

### 16.7 Strimzi upgrades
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

### 16.8 Patching cadence
- Critical security patches (Common Vulnerabilities and Exposures, CVEs): within days. Apache, Confluent and Strimzi all publish them quickly.
- Patch versions (3.8.0 → 3.8.1): monthly is reasonable.
- Minor versions (3.7 → 3.8): quarterly.
- Major versions (3.x → 4.0): when stable patches are available (about 6 months after the .0 release).
## 17. Monitoring & Observability
Monitoring tells you when data is at risk, and when replication, consumers or the JVM have problems. It also shows if the brokers have enough capacity. Alert on the cluster health metrics first.

### 17.1 Metrics exposure
Kafka exposes Java Management Extensions (JMX) metrics. There are two common ways to collect them:
1. **JMX Exporter** (Prometheus): a Java agent that shows JMX metrics as Prometheus metrics on an HTTP port. Strimzi configures it for you with `metricsConfig`.
2. **Confluent Metrics Reporter**: sends metrics to a Kafka topic. Control Center reads that topic.

### 17.2 Must-alert metrics (cluster health)
Page the on-call engineer for these.

| Metric | Threshold | Why |
|---|---|---|
| `UnderReplicatedPartitions` (`kafka_server_replicamanager_underreplicatedpartitions`) | > 0 sustained | Replication is broken. Data is at risk. Alert fast |
| `OfflinePartitionsCount` (`kafka_controller_kafkacontroller_offlinepartitionscount`) | > 0 | Partitions have no leader, so data is unavailable. This is an outage |
| `ActiveControllerCount` (`kafka_controller_kafkacontroller_activecontrollercount`) | != 1 cluster-wide | Must be exactly 1. Other values mean no controller or split brain |
| `kafka_server_replicamanager_underminisrpartitioncount` | > 0 | Writes fail with `acks=all` |
| `kafka_log_logmanager_offlinelogdirectorycount` | > 0 | Disk failure |
| `RequestHandlerAvgIdlePercent` | Warn < 30%, critical < 20% | I/O threads (broker CPU) are saturated |
| `NetworkProcessorAvgIdlePercent` | Warn < 30%, critical < 20% | Network threads are saturated |
| `ISRShrinksPerSec` / `ISRExpandsPerSec` | Frequent changes | The cluster is unhealthy |
| `LogFlushRateAndTimeMs` (p99) | Trend | Disk latency health |

### 17.3 Performance metrics
| Metric | What it tells you |
|---|---|
| `BytesInPerSec`, `BytesOutPerSec` (per topic & broker) | Throughput and capacity trend |
| `MessagesInPerSec` | Message rate |
| `RequestQueueTimeMs`, `LocalTimeMs`, `RemoteTimeMs`, `ResponseQueueTimeMs`, `ResponseSendTimeMs` | Request latency breakdown |
| `TotalTimeMs` (Produce, FetchConsumer, FetchFollower; p99) | End-to-end broker request time |

### 17.4 Consumer and JVM health
| Metric | Threshold | Why |
|---|---|---|
| **Consumer lag** (`kafka_consumer_lag` from Burrow/kminion, or `records-lag-max` from the client), per group, topic and partition | Depends on the application | Processing is slower than the incoming data |
| `commit-latency-avg` | Trend | Slow commits show coordinator problems |
| Rebalance rate | Near zero | Frequent rebalances mean instability |

**JVM:** watch `jvm_memory_pool_bytes_used` for each pool (especially the old generation), GC pause duration and thread count. Long GC pauses cause replica lag and rebalances.

### 17.5 Tools
| Tool | Strengths |
|---|---|
| **Prometheus + Grafana** | Standard. Strimzi gives example dashboards. |
| **Kafka Exporter** (danielqsj/kafka_exporter, kafka-exporter) | Adds consumer lag metrics that JMX does not show |
| **kminion** (CloudHut) | Better consumer lag exporter, topic-level metrics |
| **Burrow** (LinkedIn) | Lag monitoring with status evaluation |
| **Cruise Control** (LinkedIn) | Automatic rebalancing, anomaly detection, and self-healing |
| **AKHQ** (open-source UI) | Topic browsing, consumer group inspection |
| **Kafka UI** (Provectus) | Modern open-source UI |
| **Kafka Manager (CMAK)**, **Kowl/Redpanda Console** | Other UI tools |
| **Conduktor** | Commercial UI and governance |
| **Confluent Control Center** | Confluent's included UI |

### 17.6 Logging
- The default `log4j` config rotates logs by size. This is sufficient.
- The broker server log shows GC, ISR and controller events.
- Set `kafka.request.logger=TRACE` only for debugging. It writes a very large amount of log data.
- Collect the controller logs (`kafka.controller`). Most cluster problems show there first.
- Send logs to your log platform (Loki, ELK, Datadog). Add broker ID and partition tags.

## 18. Kafka on Kubernetes
You can run Kafka on Kubernetes with an operator. Kafka is stateful, so storage, networking and disruptions need extra care.

### 18.1 Operators
- **Strimzi** (CNCF, open source): the most common choice. Its CRDs are in [4.3](#43-strimzi-kubernetes-native).
- **Confluent for Kubernetes** (CFK): commercial, with the full Confluent platform.

### 18.2 Storage, scheduling and networking
- **StatefulSet + PersistentVolumeClaim (PVC)**: never use the `Delete` reclaim policy. Use `Retain`, a storage class per AZ, and rack awareness.
- **PVC unbinding on pod move**: a Kafka broker must use the same PersistentVolume (PV) again. Use ReadWriteOnce and correct StatefulSet behavior.
- **Local SSDs vs network storage**: local SSDs are faster, but they are tied to one node. If the node fails, the broker cannot move. Network storage (gp3, pd-ssd) is slower, but it can move.
- **Node failures** are more frequent in some K8s setups than VM host failures. Use **pod anti-affinity** across nodes and zones. One node failure must not remove more than one of the three replicas.
- Use a **PodDisruptionBudget** with `maxUnavailable: 1`.
- **Cluster autoscaler**: do not let it evict Kafka brokers. Use the `cluster-autoscaler.kubernetes.io/safe-to-evict=false` annotation.
- **Graceful shutdown**: set `terminationGracePeriodSeconds` high enough for a controlled shutdown (the broker moves leadership away first).
- Outside development, do not run KRaft controllers in combined mode with busy brokers.
- **Advertised listeners** must route correctly from outside the cluster. Use `NodePort`, one `LoadBalancer` per broker, or **one ingress route per broker** (Strimzi does this).

### 18.3 Resources: memory and the CPU-limit trade-off
- **Memory**: set memory `requests == limits`. The page cache is shared with the OS, but the heap must be reserved. Make the heap smaller than the limit.
- **Resource limits cause OOMKills** if the heap is too close to the limit. On older JDKs, the JVM does not always respect cgroup limits correctly.

There are two views about CPU limits. Know both:

| Option | Benefit | Cost |
|---|---|---|
| `requests==limits` for CPU and memory (Guaranteed Quality of Service (QoS) class) | The pod gets the strongest eviction protection and a predictable CPU share | CPU limits cause throttling, and throttling makes Kafka latency much worse |
| Memory requests == limits, but no CPU limit or a high one (4-8x the request) | No throttling, so latency stays low during bursts | The pod is Burstable QoS, so a busy node can slow it |

Use Guaranteed QoS on shared nodes. Use no or a high CPU limit on dedicated Kafka nodes, and watch the CPU throttling metrics.

### 18.4 Strimzi pitfalls
- **Operator version lag**: Strimzi usually supports the latest Kafka 1-2 months after its release, not on day one. Plan upgrades with the operator's compatibility matrix.
- **CRD breaking changes**: major operator versions sometimes deprecate fields. Read the release notes before you upgrade.
- **StatefulSet → StrimziPodSet migration**: older clusters used StatefulSets. Current versions use StrimziPodSet. The migration is automatic, but know that it occurs.
- **PVC resize**: if you increase storage in the CR, the PVCs do not always resize automatically. It depends on the storage class. Sometimes you must resize them manually.
- **Topic Operator vs manual changes**: if you create a topic with `kafka-topics.sh`, the Topic Operator does not manage it. If you create a `KafkaTopic` CR, do not change the topic outside the CR. Use one model for each topic.
- **NodePorts and LoadBalancers**: external listeners need a unique port or load balancer (LB) for each broker. This can be expensive on cloud providers. The `route` type works only on OpenShift.
- **Certificate rotation**: Strimzi rotates the internal CAs on a schedule, and the pods restart. Expect rolling restarts that seem to have no cause.
- **Cruise Control behavior**: after broker changes, it sometimes needs a new metric collection window (~30 min). Only then do `KafkaRebalance` proposals work.
- **KRaft and ZK in the same CR**: during migration, your `Kafka` CR has both a `zookeeper` and a `kafka` section. Follow the migration steps carefully and in order.
- **etcd pressure** from too many `KafkaTopic` CRs in large clusters. At 10k+ topics, use the unidirectional Topic Operator mode or external topic management.

## 19. Troubleshooting
This section lists common failures, their causes and the first checks. Start with the symptom, then follow the checks in order.

### 19.1 Symptom → cause → fix
| Symptom | Likely cause | Fix |
|---|---|---|
| Producer `NotEnoughReplicasException` | ISR < `min.insync.replicas` | Restore brokers; check network and disk; tune MinISR vs RF |
| Producer `RecordTooLargeException` | Record > `message.max.bytes`, `max.message.bytes` or `max.request.size` | Increase all three: broker `message.max.bytes`, topic `max.message.bytes`, producer `max.request.size` |
| Producer `TimeoutException` on send | Broker does not respond within `delivery.timeout.ms` | Check broker load and network |
| `UnknownTopicOrPartitionException` | Topic missing or metadata old | Make sure the topic exists. Check `auto.create.topics.enable` |
| `LeaderNotAvailableException` | Partition has no leader (election in progress) | Usually temporary. If it continues, check the controller |
| Consumer lag keeps growing | Processing is slower than ingest | Scale consumers to ≤ partitions; batch processing; add partitions (carefully) |
| Rebalances never stop | `max.poll.interval.ms` exceeded | Decrease `max.poll.records`, make processing faster, use static membership |
| URP > 0 on one broker | Slow disk, network, or GC | Check disk I/O operations per second (IOPS), heap GC, network; run preferred leader election |
| All partitions go offline | Controller failure + unclean election off | Check controller logs; check KRaft quorum health |
| "Magic v1 does not support record headers" | Old client and broker format do not match | On 3.x, align `log.message.format.version`; or upgrade clients |
| Disk becomes full | Wrong retention; compaction stopped | Decrease retention; check that the log cleaner thread is alive; delete files manually only as the last option |
| Duplicate records downstream | At-least-once + a sink that is not idempotent | Enable the idempotent producer; use transactions; make consumer logic idempotent |
| Consumer stuck, no assignment | Group coordinator down, authentication, or ACL problem | Check the coordinator and the ACLs for the group and topic |

### 19.2 Under-replicated partitions (URP)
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

### 19.3 Consumer lag growing
**Causes & checks:**
- The consumer is too slow. Add consumers (up to the partition count) and make the processing faster.
- Frequent rebalances. Compare `max.poll.interval.ms` with the processing time.
- A group coordinator problem. Check the broker that hosts the `__consumer_offsets` partition for the group.
- Partition skew. The key hashing sends most traffic to a few partitions.

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-app
```

### 19.4 Broker does not start
Common problems:
- **Storage not formatted** (KRaft): run `kafka-storage.sh format`.
- **Old `meta.properties`** after a node ID change: delete `meta.properties` in each log.dir, then format again.
- **Cluster ID mismatch**: another broker has a different cluster ID. Bootstrap again from the correct cluster.
- **Port conflict** on 9092/9093.
- **Old ZK state** (ZK mode): the broker ID is already registered. Delete `/brokers/ids/{id}` in ZK.

Check the broker logs in `logs/server.log` first. The cause is usually in the first few hundred lines after startup.

### 19.5 "Sticky" controller / leader imbalance
After failures, leadership does not always go back to the preferred replicas. Run a preferred leader election:
```bash
kafka-leader-election.sh --bootstrap-server localhost:9092 \
  --election-type PREFERRED --all-topic-partitions
```

Or set `auto.leader.rebalance.enable=true` (default) and tune `leader.imbalance.check.interval.seconds`.

### 19.6 ZooKeeper / KRaft quorum issues
**ZK:**
- `echo stat | nc zk-host 2181`: check the follower count and the mode.
- Use `zookeeper-shell.sh` to look at the state.
- Most problems: GC pauses and a slow disk on the ZK leader.

**KRaft:**
- `kafka-metadata-quorum.sh describe --status --bootstrap-server localhost:9092`
- Check the health of the `__cluster_metadata` partition.
- Keep controller-only nodes away from heavy I/O and CPU load.

### 19.7 Rebalance storms
In a rebalance storm, consumers join the group again and again. Look for these causes:
- `max.poll.interval.ms` exceeded (the consumer is too slow).
- `session.timeout.ms` exceeded (the heartbeat thread is blocked, often by GC).
- Members join and leave often (many deployments, OOMKills in K8s).
- Network problems between the consumer and the coordinator.

Fix: tune the timeouts, use cooperative rebalancing, and use static membership.

## 20. Disaster Recovery & Multi-Region
Disaster recovery (DR) keeps data safe when a zone or a region fails. Inside a region, replication handles it. Across regions, you need a separate replication tool.

### 20.1 High availability (HA) within a region
- Spread brokers across **availability zones**. Use rack awareness (`broker.rack`) so that replicas go to different AZs.
- RF=3 with brokers in 3 AZs survives the loss of one AZ.
- `min.insync.replicas=2` keeps the partition writable when one AZ is down.
- Configure the producer to survive AZ failures (timeouts, retries).

### 20.2 Cross-region replication
- **MirrorMaker 2**: the open-source tool. Details are in [14.4](#144-mirrormaker-2).
- **Confluent Replicator** (commercial): more flexible than MM2, and it supports schema translation.
- **Confluent Cluster Linking** (commercial): brokers fetch directly from remote leaders. No Connect cluster is necessary. It has lower latency and is easier to operate than MM2.

### 20.3 Failover patterns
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

### 20.4 What you cannot easily replicate
- **Exactly-once semantics** do not work across clusters.
- **Transactional state** is per cluster.
- **Idempotent producer state** is per cluster. Failover can create duplicates.

### 20.5 RPO/RTO planning
The Recovery Point Objective (RPO) is how much data you can lose. The Recovery Time Objective (RTO) is how long recovery can take.
- Kafka does not support synchronous cross-region replication. The latency makes throughput too low.
- Practical RPO with MM2: seconds to minutes.
- RTO depends on detection and the DNS or LB change, not on Kafka.
- Zero RPO needs dual writes at the application level. This is very hard to do correctly.

## 21. Quick Reference
This section collects the commands, ports and settings that you use most often, and a durability checklist.

### 21.1 CLI commands cheatsheet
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

### 21.2 Default ports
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

### 21.3 Safe production defaults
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

### 21.4 "Will this be durable?" checklist
Use this checklist when you create a topic or review a client configuration.

| Area | Check |
|---|---|
| Topic creation | `replication.factor=3` (minimum); `min.insync.replicas=2`; `unclean.leader.election.enable=false`; partitions sized for growth (you cannot decrease them) |
| Producer | `acks=all`; `enable.idempotence=true`; `retries` high (limited by `delivery.timeout.ms`); `max.in.flight.requests.per.connection ≤ 5`; compression enabled (`zstd`, unless CPU is the bottleneck) |
| Consumer | `enable.auto.commit=false`, commit after processing; `isolation.level=read_committed` if producers are transactional; `max.poll.interval.ms` > worst-case batch processing time; `CooperativeStickyAssignor`; static membership (`group.instance.id`) if restarts are frequent |
| Broker | Rack awareness configured (`broker.rack`); JMX + Prometheus exporter running; alerts for URP, OfflinePartitions, and ActiveController; disk headroom ≥ 30% (for compaction and rebalance); OS tuned (swappiness, dirty ratios, file descriptors) |

### 21.5 Useful environment variables
```bash
KAFKA_HEAP_OPTS="-Xmx6G -Xms6G"
KAFKA_JVM_PERFORMANCE_OPTS="-XX:+UseG1GC -XX:MaxGCPauseMillis=20 ..."
KAFKA_GC_LOG_OPTS="-Xlog:gc*:file=/var/log/kafka/gc.log:time,tags:filecount=10,filesize=100M"
KAFKA_LOG4J_OPTS="-Dlog4j.configuration=file:/etc/kafka/log4j.properties"
KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote ..."
JMX_PORT=9999
```

### 21.6 Recommended reading
- *Kafka: The Definitive Guide, 2nd ed.*: Narkhede, Shapira, Palino (the standard book)
- Apache Kafka documentation: kafka.apache.org/documentation
- Strimzi documentation: strimzi.io/documentation
- Confluent blog: many of the most detailed articles about Kafka internals
- KIP archive: recent KIPs show the future direction of Kafka
- LinkedIn engineering blog: older articles about operating Kafka at scale
## 22. Interview Questions
This section lists the topics and scenarios that interviewers often ask about, from operations scenarios to staff-level deep questions. Each question has a short model answer.

### 22.1 Concepts interviewers ask about
- ISR, and what `min.insync.replicas` does
- The producer `acks` setting and its tradeoffs
- Why KRaft replaced ZooKeeper. Give specific reasons: controller failover, scalability, simpler operations.
- The consumer group rebalance protocol: eager vs cooperative
- Exactly-once semantics: what they cover (inside one cluster) and what they do not cover
- Log compaction vs deletion
- Partition leader election and unclean leader election

### 22.2 Operational scenarios
#### "You get a page for under-replicated partitions. Explain how you troubleshoot."
Answer in this order:
1. Find the scope. Is it one broker or many? Specific partitions or random ones?
2. Check broker health: disk, network, GC pauses, CPU.
3. Run `kafka-topics.sh --describe --under-replicated-partitions`.
4. Compare the results. Are the followers slow, or did a broker leave the ISR?
5. Check `replica.lag.time.max.ms` and the replication metrics.
6. If a broker is down: find the cause. Restart it if it is safe.
7. If a broker is slow: find the bottleneck. Disk I/O is the most common one.

#### "A broker goes down. What happens?"
1. The broker stops sending heartbeats, and the controller sees this.
2. The **controller removes the broker from the ISR** of all affected partitions.
3. For each partition where the dead broker was the **leader**, the controller elects a new leader **from the remaining ISR**. It selects the preferred replica if that replica is in the ISR.
4. The new metadata goes to all brokers. Clients get a `NOT_LEADER_FOR_PARTITION` error (`NOT_LEADER_OR_FOLLOWER` in newer versions), refresh metadata, and reconnect.
5. Producers with `acks=all` + `min.insync.replicas=2` continue to work (RF=3, so 2 replicas remain).
6. When the broker comes back, it catches up and joins the ISR again. A preferred leader election can then move leadership back.

#### "How do you upgrade a Kafka cluster with zero downtime?"
- Use a two-phase rolling upgrade with `inter.broker.protocol.version`. Explain each step (see [16.3](#163-apache-kafka-two-phase-rolling-upgrade)).
- Restart the brokers one at a time. Check that URP=0 between each restart.
- Increase `inter.broker.protocol.version` **after** all brokers run the new version.
- On 3.x: increase `log.message.format.version` **after** you upgrade the clients. Or keep it and accept the down-conversion cost. Kafka 4.0 removed it.
- With KRaft: upgrade the controllers first (if they are dedicated), then the brokers. Then increase `metadata.version`.
- Upgrade the producer and consumer clients separately. The Kafka wire protocol is backward-compatible.
- Extra: explain how Strimzi does it automatically.

#### "Producers report timeouts. How do you find the cause?"
- Producer side: check `delivery.timeout.ms`, `request.timeout.ms`, `acks`, `linger.ms`, and the network from the producer.
- Cluster side: check broker request latency (`RequestHandlerAvgIdlePercent`, `TotalTimeMs`) and where the partition leader is.
- Topic side: compare `min.insync.replicas` with the current ISR count.
- Did someone remove a broker? Is a reassignment in progress?

#### "Consumer group is lagging. Debug path?"
1. Run `kafka-consumer-groups.sh --describe --group <g>` to see the lag per partition.
2. Is the lag on **all partitions** (not enough consumer capacity) or on **one** (uneven key distribution)?
3. Check the rebalance rate (logs or metrics). Frequent rebalances mean that `max.poll.interval.ms` is exceeded.
4. Check consumer metrics: `records-consumed-rate`, processing latency, GC pauses.
5. Add consumers (up to the partition count). Then think about **adding partitions** (rare, because it breaks key ordering for existing data).
6. If one partition is "hot", review the partitioning strategy and the key design.
7. If processing is slow, move I/O off the poll thread. Or process records in parallel and track offsets manually.

#### "How do you handle a hot partition?"
- Find it with per-partition metrics.
- If key skew causes it: change the keys. This often needs a new topic and reprocessing.
- If concentrated traffic causes it: add partitions, if ordering is not critical.
- At the application level: add a random "salt" to keys to spread them. Do this only if downstream systems accept records out of order.

#### "What breaks when I add partitions to a topic?"
- The **key-to-partition mapping changes** for existing keys (hash % N). Records for a key that went to partition A can now go to partition B. This causes **ordering gaps**.
- Consumers with stateful per-key logic can see updates out of order during the change.
- State stores with the same key can have their state split across partitions.
- You **cannot decrease** the partition count. You can only create the topic again.
- Mitigation: plan the partition count at the start, with spare capacity. If you must add partitions, do it in a maintenance window. For stateful consumers, think about a new topic and a dual-read migration.

### 22.3 Design and sizing
#### "How do you size a Kafka cluster?"
- Inputs: peak write throughput (MB/s and messages/s), read fan-out, retention period, durability requirements.
- **Storage** = write throughput × retention × RF × 1.3 (overhead).
- **Partitions** = max(target throughput / ~10 MB/s, consumer parallelism). Do not use too many: about 4k partitions per broker is an approximate upper limit.
- **Brokers**: enough for RF=3 across racks, plus spare capacity to lose one broker at peak load.
- **Instance type**: local NVMe (i-series) for low latency, or EBS gp3 with enough IOPS for flexibility. Use a lot of RAM for the page cache.

#### "Design a Kafka cluster for workload X."
Explain each item:
- Throughput requirement → broker count + disk + network
- Latency requirement → one region only, AZ spread
- Durability → RF=3, `min.insync.replicas=2`, `acks=all`
- Retention → sets the disk size
- Topic count and partition strategy
- Security model
- Monitoring stack
- DR strategy (MM2? Tiered Storage?)

#### "How do you run Kafka multi-region?"
- **Active-passive DR**: MirrorMaker 2 copies from the primary to the secondary. For failover, send clients to the secondary and continue from the mirrored offsets. The RPO is > 0, because replication is asynchronous.
- **Active-active**: MM2 in both directions, with topic prefixes to prevent loops. Applications must remove duplicates or partition by region.
- **Stretched cluster** across AZs in one region: use rack awareness, MinISR=2, and `replica.selector.class` for local reads. Do **not** stretch a cluster across regions, because the latency breaks Raft and the ISR.
- **Confluent Cluster Linking** and AWS MSK replication are managed alternatives.

### 22.4 Staff-level deep questions
#### "Walk me through exactly-once semantics in Kafka."
- **Idempotent producer**: the broker tracks `(PID, epoch, sequence)` per partition and removes duplicate retries. PID is the producer ID. This works for one session only.
- **Transactional producer**: `transactional.id` gives a stable PID across restarts. A new epoch fences old "zombie" producers. The calls are `initTransactions` + `beginTransaction` + `send` + `sendOffsetsToTransaction` + `commitTransaction`.
- The **broker** writes a **transaction marker** (commit or abort) to each partition in the transaction.
- A **consumer** with `isolation.level=read_committed` skips records from aborted transactions. It waits for markers (Last Stable Offset (LSO) ≤ HW).
- **Limit**: EOS covers only Kafka-to-Kafka flows. External sinks must be idempotent or transactional.

#### "What does `acks=all` actually guarantee?"
- The producer waits until **all ISR members** have written the record.
- "All" means the ISR at the time of the write, **not** all replicas. If the ISR shrinks to 1 before the write, Kafka acknowledges after 1 write.
- **This is why you need `min.insync.replicas`.** With MinISR=2 and RF=3, the producer fails if the ISR shrinks to 1. This prevents a silent loss of durability.
- It still does not guarantee that the follower called fsync to disk. Kafka relies on the OS page cache and on replication across brokers. If one broker loses its disk, the other brokers still have the data.

#### "Kafka vs a traditional message queue — what's the real difference?"
- Kafka is a **durable log that you can replay**. Consumers track their own offsets. Messages stay after delivery.
- A traditional message queue (MQ) (RabbitMQ, SQS) **manages delivery in the broker**. After a consumer acknowledges a message, the message is usually gone.
- Kafka is good for: event sourcing, stream processing, replay, many independent consumers, audit logs.
- An MQ is good for: work queues with per-message acknowledgment, RPC-style calls, priority queues, short-lived messages, per-message TTL.

#### "Kafka Streams vs Flink — when would you pick which?"
- **Streams**: a library that you deploy with the application. It uses RocksDB for state and scales when you add application instances. It works only with Kafka, and it is simpler to operate. It is a good choice when Kafka is the only input and output and the scale is moderate.
- **Flink**: a dedicated cluster with more features: event time, complex event processing (CEP), large joins, advanced windows. It reads from many sources (Kafka, Pulsar, JDBC, files) and has savepoints. It is better at large scale or with mixed sources.
- General rule: Kafka in, Kafka out, and a JVM team: use Streams. Heavy analytics, many source systems, or Python/SQL needs: use Flink.

### 22.5 Strimzi-specific questions
Interviewers often ask deep questions about Strimzi if you have a Kubernetes/ArgoCD background:
- How does the Cluster Operator do a rolling restart? (It reads and writes the `StrimziPodSet` resource, watches readiness, and restarts pods in sequence.)
- How do you manage Kafka clusters with GitOps and ArgoCD? (Keep `Kafka`, `KafkaTopic`, `KafkaUser` CRs in Git. ArgoCD applies them. The operator reconciles.)
- How does Strimzi handle certificate rotation? (It has an internal CA that it rotates on a schedule. The rotation starts a rolling restart.)
- How do you upgrade the Strimzi operator? (Upgrade with Helm or the Operator Lifecycle Manager (OLM). Check CRD compatibility. The operator restarts brokers if necessary.)
- How do you expose Kafka outside K8s? (Listener types: `internal`, `nodeport`, `loadbalancer`, `route`, `ingress` with SNI passthrough.)

### 22.6 Things to emphasize as DevOps/SRE
- Automation: declarative configs in Git, CI/CD for topic creation, automated runbooks.
- Observability: explicit service level objectives (SLOs). For example, produce latency p99 < 50ms and consumer lag < 30s.
- Capacity planning: explicit growth assumptions and headroom targets. For example, never above 60% on any single metric.
- Cost: cost per message, Tiered Storage for archives.
- Security: zero-trust model, mTLS by default, ACL audits in CI.

### 22.7 Things not to claim
If you have no hands-on Kafka production experience, do not pretend. Present your strength like this: "I have operated similar stateful distributed systems at scale, such as etcd, Postgres clusters and Cassandra. I understand the operational patterns. This is how I apply them to Kafka." Then show that you know the procedures. Interviewers value real experience that transfers more than pretended experience.

## 23. Glossary
- **Append-only log**: a file where new data goes only at the end. Old records do not change.
- **AZ (Availability Zone)**: an isolated data center area inside one cloud region.
- **Back-pressure**: a slow consumer of data makes the sender slow down or wait.
- **Bootstrap server**: the first broker a client connects to, to get cluster metadata.
- **Compaction**: Kafka keeps only the latest record for each key and deletes older ones.
- **Consumer lag**: the number of records that are written but not yet read by a consumer group.
- **Controller quorum (quorum)**: the KRaft controllers that must agree (a majority) before a metadata change is accepted.
- **CRD / CR**: a Custom Resource Definition adds a new object type to Kubernetes. A Custom Resource is one object of that type.
- **Down-conversion**: the broker converts records to an older format for old clients. This uses CPU and stops zero-copy.
- **Fencing**: the broker rejects writes from an old producer instance after a new instance with the same `transactional.id` starts.
- **High watermark (HW)**: the highest offset that all ISR members have. Consumers read only up to it.
- **IBP (inter-broker protocol)**: the protocol version that brokers use to talk to each other.
- **Idempotent**: doing the same operation twice gives the same result as doing it once.
- **Idempotent producer**: a producer whose retries do not create duplicate records in a partition.
- **ISR (In-Sync Replicas)**: the replicas that are up to date with the leader.
- **JBOD (Just a Bunch Of Disks)**: many separate disks with no RAID. Kafka spreads partitions across them.
- **KIP**: Kafka Improvement Proposal. A numbered design document for a change to Kafka.
- **mTLS (mutual TLS)**: both the client and the server prove their identity with certificates.
- **Page cache**: memory that the OS uses to keep recently used file data. Kafka depends on it for fast reads.
- **Preferred leader election**: moves partition leadership back to the preferred replica.
- **Preferred replica**: the first replica in the assignment list. Kafka tries to make it the leader to spread load evenly.
- **Rack awareness**: Kafka puts the replicas of a partition in different racks or AZs.
- **Raft**: a consensus algorithm. KRaft uses it to replicate the metadata log.
- **Rebalance**: the process that moves (assigns again) partitions between the consumers of a group.
- **Replication factor (RF)**: the number of copies of each partition.
- **Segment**: one file of a partition log. Kafka deletes or compacts whole segments.
- **Static membership**: a consumer keeps a fixed ID, so a short restart does not start a rebalance.
- **Tombstone**: a record with a null value. In a compacted topic, it marks a key for deletion.
- **Unclean leader election**: an out-of-sync replica becomes leader. This can lose data.
- **URP (Under-Replicated Partitions)**: partitions that have fewer in-sync replicas than the replication factor.
- **Zombie producer**: an old producer instance that still runs after a new instance replaced it.
