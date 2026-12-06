# Kafka Interview Cheatsheet (Staff DevOps/SRE)

This sheet explains how Apache Kafka works inside, how to operate it, and how it fails. It is for interview preparation. It also covers the configuration choices that interviewers often ask about. Terms are explained in the glossary at the end.

---

## 1. Core Concepts

Kafka is a distributed log. Producers write records to it, and consumers read the records. These terms are used in all other sections.

| Term | Meaning |
|---|---|
| **Broker** | A Kafka server. A cluster has many brokers. |
| **Topic** | A named stream of records. A topic is logical. On disk, it is split into partitions. |
| **Partition** | An ordered, append-only log. **It is the unit of parallelism, ordering, and replication.** |
| **Offset** | The position of a record in a partition. It is a 64-bit number that only increases. |
| **Replica** | A copy of a partition on another broker. |
| **Leader** | The replica that handles all reads and writes for a partition. |
| **Follower** | A replica that fetches data from the leader. |
| **ISR** | **In-Sync Replicas**: the replicas that are up to date with the leader (within `replica.lag.time.max.ms`). |
| **Controller** | The component that manages cluster metadata (partition assignments, leader election). Only one is active. |
| **Consumer Group** | A set of consumers with the same group ID. Exactly one member of the group reads each partition. |
| **HW** (High Watermark) | The highest offset that all ISR members have. Consumers can safely read up to this offset. |
| **LEO** (Log End Offset) | The next offset that a partition replica will write. |

### Ordering guarantees
- Kafka keeps order **per partition only**. There is no total order across a topic.
- To keep order for a key, send all records with that key to one partition: same key → same partition → sequential offsets.

---

## 2. Architecture — End-to-End

This section shows the path of a record from the producer to the consumer. It also explains why Kafka is fast.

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

---

## 3. KRaft vs ZooKeeper

Kafka must store cluster metadata and select a controller. Older versions used ZooKeeper (ZK) for this. New versions use KRaft, which is built into Kafka.

### The transition
- Kafka used ZooKeeper for cluster metadata, controller election, Access Control Lists (ACLs), and configs.
- **KRaft** (Kafka Raft) replaced ZooKeeper (KIP-500). Kafka now manages its own metadata with a Raft quorum of controllers. A KIP is a Kafka Improvement Proposal.
- **KRaft became GA (generally available) in 3.3** (Oct 2022). **Kafka 4.0 removed ZooKeeper completely** (2025).

### KRaft model
- Some nodes run as **controllers**. Use an odd number, usually 3 or 5, so that a quorum is possible.
- Metadata is stored in an internal topic, **`__cluster_metadata`**. Raft replicates this topic.
- Controllers can be **dedicated** (no broker role) or **combined** (broker and controller in one process; use this for development only).
- Benefits: fewer components, faster failover (seconds, not minutes), and support for millions of partitions.

### Migration
- An in-place migration path exists (`zookeeper.metadata.migration.enable=true`). It is one-way.
- Most organizations create a new KRaft cluster and copy the data with MirrorMaker 2 (MM2).

---

## 4. Producers

A producer sends records to topics. Its configuration controls durability, ordering, and throughput.

### Key configs

| Config | Default | Notes |
|---|---|---|
| `acks` | `all` (since 3.0) | `0` = fire-and-forget, `1` = leader ack, `all` (or `-1`) = all ISR ack |
| `enable.idempotence` | `true` (since 3.0) | Removes duplicates on retries; requires `acks=all`, `max.in.flight<=5`, `retries>0` |
| `max.in.flight.requests.per.connection` | `5` | Higher = more throughput. A value >1 without idempotence breaks ordering on retry |
| `retries` | `Integer.MAX_VALUE` | Limited by `delivery.timeout.ms` (default 2 min) |
| `linger.ms` | `0` (`5` since 4.0) | Time to wait to fill a batch. Increase it for throughput |
| `batch.size` | `16 KB` | Batch buffer per partition |
| `compression.type` | `none` | `zstd` has the best ratio and speed; `lz4`/`snappy` use less CPU |
| `buffer.memory` | `32 MB` | Total memory for unsent records. `send()` blocks when it is full |
| `max.block.ms` | `60000` | How long `send()` blocks when the buffer is full |
| `partitioner.class` | Sticky (≥2.4) | Key hash if the key is set; sticky batching if the key is null |

### Partitioning
- **Key is set**: the partition is hash(key) % numPartitions. This is deterministic, and it is necessary for per-key ordering.
- **Key is null, sticky partitioner** (default): the producer fills a batch for one partition, then changes to another. This batches better than round-robin.
- **Custom partitioner**: you seldom need one. A common case is consistent hashing by tenant.
- **Risk when you add partitions**: the key-to-partition mapping changes for existing keys. This causes gaps in ordering. Select the partition count carefully at the start.

### Idempotent Producer
- The broker tracks each `(producer-id, sequence)` per partition. It drops duplicates.
- **Scope**: one producer session and one partition. After a crash or restart, the producer gets a new producer ID, unless it is transactional.

### Transactional Producer (for EOS)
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

---

## 5. Consumers & Consumer Groups

A consumer reads records from partitions. A consumer group shares the partitions among its members, so the group can process data in parallel.

### Group semantics
- **At any time, exactly one consumer in a group owns each partition.**
- If there are more consumers than partitions, the extra consumers are idle.
- The partition count is the maximum parallelism.

### Key configs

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
| `isolation.level` | `read_uncommitted` | Set `read_committed` to respect transactional writes |
| `group.instance.id` | unset | **Static membership**: a short restart does not cause a rebalance |

### Rebalance protocols
A rebalance moves partitions between the consumers of a group. It occurs when a member joins, leaves, or fails.
- **Eager (legacy)**: all consumers stop, give back all partitions, and then get new ones. The pauses are long.
- **Cooperative / Incremental** (`CooperativeStickyAssignor`): only the affected partitions move. **It is the default for Kafka Streams and the recommended choice for the Consumer API.** The pauses are much shorter.
- **Static membership**: a consumer keeps the same assignment after a restart within `session.timeout.ms`. Set `group.instance.id`.

### Assignment strategies
| Strategy | Behavior |
|---|---|
| `RangeAssignor` (default; used first in the default list) | Range per topic; uneven spread when there are many topics |
| `RoundRobinAssignor` | Across all topics; even spread |
| `StickyAssignor` | Moves as few partitions as possible on rebalance |
| `CooperativeStickyAssignor` | Sticky + cooperative protocol (recommended) |

### The `max.poll.interval.ms` trap
- If one batch takes longer than this value to process, the broker thinks the consumer is dead. This causes a rebalance, and then duplicate processing.
- **Fix**: decrease `max.poll.records`, move slow work off the poll thread, or increase the timeout (carefully).

### Offset commits
- Kafka stores offsets in the internal topic `__consumer_offsets` (50 partitions by default).
- **Commit AFTER processing** to get at-least-once delivery. If you commit before processing, you get at-most-once delivery, and you can lose data.
- Sync (`commitSync`) vs async (`commitAsync`): a common pattern is async in the loop and sync at shutdown.

---

## 6. Replication & Durability

Replication keeps copies of each partition on different brokers. These settings decide how many broker failures you can survive without data loss.

### The durability triangle
```
acks=all  +  min.insync.replicas=2  +  replication.factor=3
         +  unclean.leader.election.enable=false
```
- With a replication factor (RF) of 3 and `min.insync.replicas` (MinISR) of 2, one broker can be down without lost writes. If two are down, **producers get `NotEnoughReplicasException`**. Reads from the leader still work.
- `unclean.leader.election=false`: Kafka never elects a replica that is not in sync. This prevents data loss, but the partition can become unavailable.

### What breaks ISR
- A follower is behind for more than `replica.lag.time.max.ms` (default 30s).
- Causes: network problems, GC (garbage collection) pauses, slow disks, back-pressure.
- When the ISR gets smaller, the broker logs "Shrinking ISR". Check this first when you get an Under-Replicated Partitions (URP) alert.

### Controller role (leader election)
- When a broker fails, the controller selects new leaders for its partitions from the remaining ISR.
- With KRaft, failover takes seconds.

### Rack awareness
- Set `broker.rack=<zone>`. Kafka then puts the replicas of a partition in different racks or Availability Zones (AZs).
- This is very important in the cloud. The loss of one AZ does not take a partition offline.
- **Client rack awareness** (consumer `client.rack`) lets a consumer fetch from a replica in the same rack (KIP-392). This decreases the cost of cross-AZ network traffic.

---

## 7. Delivery Semantics

Delivery semantics tell you if a record can be lost or processed twice. The producer and consumer settings together decide the result.

| Semantic | Producer | Consumer |
|---|---|---|
| **At-most-once** | `acks=0` or no retries | Commit offset **before** processing |
| **At-least-once** (most common) | `acks=all`, retries on | Commit offset **after** processing; handle duplicates downstream |
| **Exactly-once (EOS)** | Idempotent + Transactional producer | `isolation.level=read_committed`; offsets committed in the same transaction |

### EOS pattern (consume-process-produce)
```
read from A → transform → write to B + commit offsets on A
                          ↑ all in one transaction (atomic)
```
- Kafka Streams does this automatically with `processing.guarantee=exactly_once_v2`.
- External side effects (HTTP calls, database writes) **break EOS**, unless the sink is idempotent or transactional.

---

## 8. Storage: Segments, Retention, Compaction

Kafka stores each partition as files on disk. Retention and compaction decide when Kafka deletes old data.

### Log structure
- Each partition is an append-only log. It is split into **segments** (`.log` + `.index` + `.timeindex`).
- The active segment receives the current writes. Kafka starts a new segment at `segment.bytes` (default 1 GB) or `segment.ms` (default 7d).
- Kafka can delete or compact old segments.

### Retention
- `cleanup.policy=delete` (default): delete data by `retention.ms` (default 7d) or `retention.bytes`.
- `cleanup.policy=compact`: keep the **latest value for each key** forever (for changelogs and state).
- `cleanup.policy=compact,delete`: both together (for example, Streams state with a time-to-live (TTL)).

### Compaction internals
- The log cleaner thread builds a map of keys and offsets. Then it compacts segments and removes older values for the same key.
- A **tombstone** is a record with a null value. It marks a key for deletion. Kafka removes it after `delete.retention.ms` (default 24h).
- Kafka does not compact the active segment.
- Every record must have a key.

### Tiered Storage (KIP-405, since 3.6)
- Kafka moves old segments to object storage (S3, GCS, Azure).
- Long retention becomes much cheaper. The local disk holds only recent ("hot") data.
- 3.6 had early access only (not for production). Tiered storage became production-ready in 3.9.
- Enable it per topic: `remote.storage.enable=true`.
- Reads from tiered storage have higher latency. Design consumers for this.

---

## 9. Performance & Tuning

These settings increase throughput or decrease latency. Most of them are a trade-off between the two.

### Throughput settings
- **Producer**: increase `linger.ms` (5–20 ms) and `batch.size` (100s of KB). Enable compression (`zstd`).
- **Consumer**: increase `fetch.min.bytes` and `max.partition.fetch.bytes`.
- **Broker**: tune `num.network.threads` and `num.io.threads`. Use SSDs. Add partitions for parallelism, up to a limit.
- **More partitions** give more parallelism. They also give more file handles, more controller load, longer recovery, and larger metadata.

### OS / disk
- **Filesystem**: at scale, use XFS, not ext4.
- **Mount options**: `noatime`.
- **Swap**: `vm.swappiness=1`.
- **Dirty page ratio**: `vm.dirty_background_ratio=5`, `vm.dirty_ratio=80`.
- **File descriptors**: 100k+ per broker. Increase `ulimit -n`.
- **JVM heap**: usually 6 GB. The rest of the RAM is page cache, which is the real cache for Kafka.
- **GC**: G1 is the default. Keep the heap below 31 GB, so that the JVM can use compressed object pointers (oops).

### Partition count sizing
- Start with: `partitions ≈ max(target_throughput / per_partition_throughput, consumer_parallelism_needed)`.
- Approximate value per partition: **10 MB/s** of sustained writes on good hardware.
- **You can add partitions, but you cannot remove them.** Also, when you add partitions, key-based ordering breaks for existing keys.

### Network
- **Cross-AZ traffic is expensive** in the cloud. Use rack-aware clients, careful broker placement, and tiered storage.

---

## 10. Ecosystem

Kafka has tools around the core broker. They move data in and out, process streams, and manage schemas.

### Kafka Connect
- A framework for source and sink integrations. It runs as **standalone** (one process, for development) or **distributed** (a cluster, with high availability).
- **SMT (Single Message Transforms)**: rename, mask, filter, or route fields without code.
- **Dead Letter Queue (DLQ)**: set `errors.tolerance=all` and `errors.deadletterqueue.topic.name=<dlq>` to send bad records to a separate topic.
- Common connectors: Debezium (Change Data Capture (CDC) from MySQL/Postgres/Mongo), S3, JDBC, Elasticsearch, Snowflake.
- You manage connectors through a REST API. Scale them with `tasks.max`.

### Kafka Streams
- A Java/Scala **library**, not a cluster. Stream processing runs inside your application.
- **KStream** (a record stream), **KTable** (a changelog with the current value per key), **GlobalKTable** (copied to all instances).
- State stores use **RocksDB**. A compacted changelog topic backs them up.
- Operations: `map`, `filter`, `join` (KStream-KStream, KStream-KTable, KTable-KTable), windowed aggregations (tumbling, hopping, sliding, session).
- **EOS**: `processing.guarantee=exactly_once_v2`.
- Scaling: run more application instances. Kafka gives the partitions to the new instances.

### Schema Registry (Confluent)
- A central registry of Avro, Protobuf, and JSON schemas. Each record has a 5-byte header (magic byte + schema ID). The payload is pure binary.
- **Compatibility modes**:
  - `BACKWARD` (default): the new schema can read old data. Upgrade consumers first.
  - `FORWARD`: the old schema can read new data. Upgrade producers first.
  - `FULL`: both directions.
  - `NONE`: no compatibility check. This is risky.
- **Subject naming strategy**: `TopicNameStrategy` (default), `RecordNameStrategy`, `TopicRecordNameStrategy` (for topics with many schemas).

### MirrorMaker 2
- Replication between clusters. It is built on Kafka Connect.
- A topic gets the name `<source>.<topic>` on the target. This prefix prevents loops.
- It copies offsets through an offset-syncs topic. Consumers can then fail over.
- Use cases: disaster recovery (DR), geo-replication, cluster migration, a move to a different cloud provider.
- Alternatives: Confluent Replicator, AWS MSK Replicator.

### ksqlDB
- SQL on top of Kafka Streams. You create streams and tables and run continuous queries.
- It is good for operations dashboards and data enrichment. It is not a general SQL data warehouse.

---

## 11. Operations

This section gives the daily commands and the safe procedures for upgrades and restarts.

### CLI essentials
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

### Quotas
- **Client / user quotas**: `producer_byte_rate`, `consumer_byte_rate`, `request_percentage` (CPU).
- You apply them per principal or per client-id. They protect brokers from clients that use too many resources ("noisy neighbors").

### Upgrades (zero-downtime procedure)
1. Check the compatibility matrix. Plan one minor version at a time.
2. **Restart the brokers one at a time** (rolling restart):
   - Move leadership away from the broker (`kafka-leader-election.sh`, or let it move naturally).
   - Stop the broker, upgrade the binaries, and start it. Wait until the ISR is fully recovered. Then go to the next broker.
3. Increase the **inter-broker protocol** (`inter.broker.protocol.version`) **after** you upgrade all brokers.
4. Increase the **log message format** (`log.message.format.version`) last, after the clients are compatible. Or keep the older format and let the brokers down-convert.
5. KRaft: upgrade the controllers first (if they are dedicated), then the brokers.

Note: steps 3 and 4 apply to older clusters. Kafka 4.0 removed `log.message.format.version`. KRaft clusters use `metadata.version` (set with `kafka-features.sh`) in place of `inter.broker.protocol.version`.

### Rolling restart safety
- Make sure that **URP = 0** before you go to the next broker.
- After a restart, run a preferred leader election: `kafka-leader-election.sh --election-type preferred`.
- Respect `min.insync.replicas`. With RF=3 and MinISR=2, only one broker can be out at a time.

---

## 12. Monitoring & Observability

These metrics show if data is at risk and if the brokers have enough capacity. Alert on the first group.

### Must-alert metrics
| Metric | Why |
|---|---|
| `UnderReplicatedPartitions` | Any value >0 means data is at risk. Alert fast. |
| `OfflinePartitionsCount` | >0 means partitions have no leader. This is an outage. Page someone. |
| `ActiveControllerCount` | Must be exactly 1 for the cluster. |
| `RequestHandlerAvgIdlePercent` | <20% means the broker CPU is saturated. |
| `NetworkProcessorAvgIdlePercent` | <20% means the network threads are saturated. |
| `LogFlushRateAndTimeMs` (p99) | Disk latency health. |
| Consumer **lag** | Per group, per topic, per partition. |
| `ISRShrinksPerSec` / `ISRExpandsPerSec` | Frequent changes mean the cluster is unhealthy. |
| `TotalTimeMs` (Produce/Fetch, p99) | End-to-end broker latency. |
| `BytesInPerSec` / `BytesOutPerSec` | Capacity trend. |

### Tooling
- **JMX** (Java Management Extensions): export with the Prometheus JMX Exporter, or with kafka-exporter (for consumer lag).
- **Cruise Control** (LinkedIn): automatic rebalancing, anomaly detection, and self-healing.
- UI tools: **Confluent Control Center**, **Kafka Manager (CMAK)**, **Kowl/Redpanda Console**.
- Logs: the broker server log (GC, ISR, controller events) and the controller log.

---

## 13. Kafka on Kubernetes

You can run Kafka on Kubernetes with an operator. Kafka is stateful, so storage, networking and disruptions need extra care.

### Operators
- **Strimzi** (Cloud Native Computing Foundation (CNCF), open source): the most common choice. Custom Resource Definitions (CRDs): `Kafka`, `KafkaTopic`, `KafkaUser`, `KafkaConnect`, `KafkaMirrorMaker2`.
- **Confluent for Kubernetes** (CFK): commercial, with the full Confluent platform.

### Common problems
- **StatefulSet + PersistentVolumeClaim (PVC)**: never use the `Delete` reclaim policy. Use `Retain`, a storage class per AZ, and rack awareness.
- **Advertised listeners** must route correctly from outside the cluster. Use `NodePort`, one `LoadBalancer` per broker, or **one ingress route per broker** (Strimzi does this).
- Use **pod anti-affinity** across nodes and zones. One node failure must not remove more than one of the three replicas.
- Use a **PodDisruptionBudget** with `maxUnavailable: 1`.
- **Resources**: set `requests==limits` (Guaranteed Quality of Service (QoS) class). The page cache is shared with the OS, but the heap must be reserved. Many teams set memory requests == limits but no CPU limit, because CPU throttling makes latency worse (see kafka-devops-manual.md). Know both views.
- **Graceful shutdown**: set `terminationGracePeriodSeconds` high enough for a controlled shutdown (the broker moves leadership away first).
- Outside development, do not run KRaft controllers in combined mode with busy brokers.

---

## 14. Common Failure Modes

Use this table to go from a symptom to a likely cause and a fix.

| Symptom | Likely cause | Fix |
|---|---|---|
| Producer `NotEnoughReplicasException` | ISR < `min.insync.replicas` | Restore brokers; check network and disk; tune MinISR vs RF |
| Producer `RecordTooLargeException` | Record > `message.max.bytes` | Increase the broker setting + `max.request.size` + the `max.message.bytes` topic config |
| Consumer lag keeps growing | Processing is slower than ingest | Scale consumers to ≤ partitions; batch processing; add partitions (carefully) |
| Rebalances never stop | `max.poll.interval.ms` exceeded | Decrease `max.poll.records`, make processing faster, use static membership |
| URP > 0 on one broker | Slow disk, network, or GC | Check disk I/O operations per second (IOPS), heap GC, network; run preferred leader election |
| All partitions go offline | Controller failure + unclean election off | Check controller logs; check KRaft quorum health |
| "Magic v1 does not support record headers" | Old client and broker format do not match | Align `log.message.format.version` or upgrade clients |
| Disk becomes full | Wrong retention; compaction stopped | Decrease retention; check that the log cleaner thread is alive; delete files manually only as the last option |
| Duplicate records downstream | At-least-once + a sink that is not idempotent | Enable the idempotent producer; use transactions; make consumer logic idempotent |
| Consumer stuck, no assignment | Group coordinator down, authentication, or ACL problem | Check the coordinator and the ACLs for the group and topic |

---

## 15. Security

Kafka security has three parts: encryption in transit, authentication (who you are), and authorization (what you can do).

### Transport
- Use **TLS** on inter-broker and client listeners (`security.protocol=SSL` or `SASL_SSL`).
- Use separate listeners for different purposes (internal, external, controller).

### Authentication
Kafka uses SASL (Simple Authentication and Security Layer) for most authentication methods.
- **SASL/PLAIN**: use it only over TLS. Without TLS, the credentials travel in plaintext.
- **SASL/SCRAM-SHA-256/512**: hashed credentials, stored in ZK or KRaft metadata.
- **SASL/OAUTHBEARER**: OpenID Connect (OIDC) tokens (KIP-255/768).
- **mTLS** (mutual TLS): client certificates. Map them to principals with `ssl.principal.mapping.rules`.

### Authorization
- **ACLs** per resource (topic, group, cluster, transactional-id, delegation-token).
- Operations: `Read`, `Write`, `Create`, `Delete`, `Alter`, `Describe`, `ClusterAction`, `All`.
- Manage ACLs with `kafka-acls.sh`.
- You can use **OPA (Open Policy Agent) or other external** authorizers through `authorizer.class.name`.

### Encryption at rest
- Kafka does not have it. Use disk-level encryption (dm-crypt, EBS encryption). Tiered storage supports server-side encryption (S3 SSE).

---

## 16. Staff-Level Probing Questions

These are deep questions that interviewers ask at staff level. Each answer is a short model answer.

### "Walk me through exactly-once semantics in Kafka."
- **Idempotent producer**: the broker tracks `(PID, epoch, sequence)` per partition and removes duplicate retries. PID is the producer ID. This works for one session only.
- **Transactional producer**: `transactional.id` gives a stable PID across restarts. A new epoch fences old "zombie" producers. The calls are `initTransactions` + `beginTransaction` + `send` + `sendOffsetsToTransaction` + `commitTransaction`.
- The **broker** writes a **transaction marker** (commit or abort) to each partition in the transaction.
- A **consumer** with `isolation.level=read_committed` skips records from aborted transactions. It waits for markers (Last Stable Offset (LSO) ≤ HW).
- **Limit**: EOS covers only Kafka-to-Kafka flows. External sinks must be idempotent or transactional.

### "A broker goes down. What happens?"
1. The broker stops sending heartbeats, and the controller sees this.
2. The **controller removes the broker from the ISR** of all affected partitions.
3. For each partition where the dead broker was the **leader**, the controller elects a new leader **from the remaining ISR**. It selects the preferred replica if that replica is in the ISR.
4. The new metadata goes to all brokers. Clients get a `NOT_LEADER_FOR_PARTITION` error (`NOT_LEADER_OR_FOLLOWER` in newer versions), refresh metadata, and reconnect.
5. Producers with `acks=all` + `min.insync.replicas=2` continue to work (RF=3, so 2 replicas remain).
6. When the broker comes back, it catches up and joins the ISR again. A preferred leader election can then move leadership back.

### "How do you upgrade a Kafka cluster with zero downtime?"
- Restart the brokers one at a time. Check that URP=0 between each restart.
- Increase `inter.broker.protocol.version` **after** all brokers run the new version.
- Increase `log.message.format.version` **after** you upgrade the clients. Or keep it and accept the down-conversion cost.
- With KRaft: upgrade the controllers first (if they are dedicated), then the brokers. Then increase `metadata.version`.
- Upgrade the producer and consumer clients separately. The Kafka wire protocol is backward-compatible.

### "How do you size a Kafka cluster?"
- Inputs: peak write throughput (MB/s and messages/s), read fan-out, retention period, durability requirements.
- **Storage** = write throughput × retention × RF × 1.3 (overhead).
- **Partitions** = max(target throughput / ~10 MB/s, consumer parallelism). Do not use too many: about 4k partitions per broker is an approximate upper limit.
- **Brokers**: enough for RF=3 across racks, plus spare capacity to lose one broker at peak load.
- **Instance type**: local NVMe (i-series) for low latency, or EBS gp3 with enough IOPS for flexibility. Use a lot of RAM for the page cache.

### "Consumer group is lagging. Debug path?"
1. Run `kafka-consumer-groups.sh --describe --group <g>` to see the lag per partition.
2. Is the lag on **all partitions** (not enough consumer capacity) or on **one** (uneven key distribution)?
3. Check the rebalance rate (logs or metrics). Frequent rebalances mean that `max.poll.interval.ms` is exceeded.
4. Check consumer metrics: `records-consumed-rate`, processing latency, GC pauses.
5. Add consumers (up to the partition count). Then think about **adding partitions** (rare, because it breaks key ordering for existing data).
6. If one partition is "hot", review the partitioning strategy and the key design.
7. If processing is slow, move I/O off the poll thread. Or process records in parallel and track offsets manually.

### "What breaks when I add partitions to a topic?"
- The **key-to-partition mapping changes** for existing keys (hash % N). Records for a key that went to partition A can now go to partition B. This causes **ordering gaps**.
- Consumers with stateful per-key logic can see updates out of order during the change.
- State stores with the same key can have their state split across partitions.
- You **cannot decrease** the partition count. You can only create the topic again.
- Mitigation: plan the partition count at the start, with spare capacity. If you must add partitions, do it in a maintenance window. For stateful consumers, think about a new topic and a dual-read migration.

### "Kafka vs a traditional message queue — what's the real difference?"
- Kafka is a **durable log that you can replay**. Consumers track their own offsets. Messages stay after delivery.
- A traditional message queue (MQ) (RabbitMQ, SQS) **manages delivery in the broker**. After a consumer acknowledges a message, the message is usually gone.
- Kafka is good for: event sourcing, stream processing, replay, many independent consumers, audit logs.
- An MQ is good for: work queues with per-message acknowledgment, RPC-style calls, priority queues, short-lived messages, per-message TTL.

### "How do you run Kafka multi-region?"
- **Active-passive DR**: MirrorMaker 2 copies from the primary to the secondary. For failover, send clients to the secondary and continue from the mirrored offsets. The Recovery Point Objective (RPO) is > 0, because replication is asynchronous.
- **Active-active**: MM2 in both directions, with topic prefixes to prevent loops. Applications must remove duplicates or partition by region.
- **Stretched cluster** across AZs in one region: use rack awareness, MinISR=2, and `replica.selector.class` for local reads. Do **not** stretch a cluster across regions, because the latency breaks Raft and the ISR.
- **Confluent Cluster Linking** and AWS MSK replication are managed alternatives.

### "What does `acks=all` actually guarantee?"
- The producer waits until **all ISR members** have written the record.
- "All" means the ISR at the time of the write, **not** all replicas. If the ISR shrinks to 1 before the write, Kafka acknowledges after 1 write.
- **This is why you need `min.insync.replicas`.** With MinISR=2 and RF=3, the producer fails if the ISR shrinks to 1. This prevents a silent loss of durability.
- It still does not guarantee that the follower called fsync to disk. Kafka relies on the OS page cache and on replication across brokers. If one broker loses its disk, the other brokers still have the data.

### "Kafka Streams vs Flink — when would you pick which?"
- **Streams**: a library that you deploy with the application. It uses RocksDB for state and scales when you add application instances. It works only with Kafka, and it is simpler to operate. It is a good choice when Kafka is the only input and output and the scale is moderate.
- **Flink**: a dedicated cluster with more features: event time, complex event processing (CEP), large joins, advanced windows. It reads from many sources (Kafka, Pulsar, JDBC, files) and has savepoints. It is better at large scale or with mixed sources.
- General rule: Kafka in, Kafka out, and a JVM team: use Streams. Heavy analytics, many source systems, or Python/SQL needs: use Flink.

---

## 17. Quick-Reference: "Will this be durable?" Checklist

Use this checklist when you create a topic or review a client configuration.

Topic creation:
- [ ] `replication.factor=3` (minimum)
- [ ] `min.insync.replicas=2`
- [ ] `unclean.leader.election.enable=false`
- [ ] Partitions sized for growth (you cannot decrease them)

Producer:
- [ ] `acks=all`
- [ ] `enable.idempotence=true`
- [ ] `retries` high (limited by `delivery.timeout.ms`)
- [ ] `max.in.flight.requests.per.connection ≤ 5`
- [ ] Compression enabled (`zstd`, unless CPU is the bottleneck)

Consumer:
- [ ] `enable.auto.commit=false`; commit after processing
- [ ] `isolation.level=read_committed` if producers are transactional
- [ ] `max.poll.interval.ms` > worst-case batch processing time
- [ ] `CooperativeStickyAssignor`
- [ ] Static membership (`group.instance.id`) if restarts are frequent

Broker:
- [ ] Rack awareness configured (`broker.rack`)
- [ ] JMX + Prometheus exporter running
- [ ] Alerts for URP, OfflinePartitions, and ActiveController
- [ ] Disk headroom ≥ 30% (for compaction and rebalance)
- [ ] OS tuned (swappiness, dirty ratios, file descriptors)

---

## 18. Glossary

- **Back-pressure**: a slow consumer of data makes the sender slow down or wait.
- **Bootstrap server**: the first broker a client connects to, to get cluster metadata.
- **Down-conversion**: the broker converts records to an older format for old clients. This uses CPU and stops zero-copy.
- **Fencing**: the broker rejects writes from an old producer instance after a new instance with the same `transactional.id` starts.
- **Idempotent**: doing the same operation twice gives the same result as doing it once.
- **KIP**: Kafka Improvement Proposal. A numbered design document for a change to Kafka.
- **Page cache**: memory that the OS uses to keep recently used file data.
- **Preferred replica**: the first replica in the assignment list. Kafka tries to make it the leader to spread load evenly.
- **Quorum**: the majority of controllers that must agree before a metadata change is accepted.
- **Rebalance**: the process that moves partitions between the consumers of a group.
- **Tombstone**: a record with a null value. In a compacted topic, it marks a key for deletion.
- **URP (Under-Replicated Partitions)**: partitions that have fewer in-sync replicas than the replication factor.
- **Zombie producer**: an old producer instance that still runs after a new instance replaced it.
