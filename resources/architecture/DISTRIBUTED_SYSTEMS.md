# Distributed Systems Patterns

12 patterns that appear frequently in architecture interviews and real systems. For each one: what it is, when to use it, and the cost (trade-off).

> Golden rule: no pattern is free. Knowing how to say **when not to use** one is worth as much as knowing when to use it.

---

## Index

- [1. API Gateway](#1-api-gateway)
- [2. Service Discovery](#2-service-discovery)
- [3. Point-to-Point Async](#3-point-to-point-async)
- [4. Publish/Subscribe](#4-publishsubscribe)
- [5. Outbox Pattern](#5-outbox-pattern)
- [6. Saga Pattern](#6-saga-pattern)
- [7. CQRS](#7-cqrs)
- [8. Sharding](#8-sharding)
- [9. Replication](#9-replication)
- [10. Sidecar Pattern](#10-sidecar-pattern)
- [11. Strangler Fig Pattern](#11-strangler-fig-pattern)
- [12. Anti-Corruption Layer](#12-anti-corruption-layer)

---

## 1. API Gateway

Single entry point between clients and internal services. Handles routing, authentication, rate limiting, and logging.

**Use when:** multiple services need to be exposed through a single URL.
**Trade-off:** it is a single point of failure and can become a bottleneck; it requires redundancy.

---

## 2. Service Discovery

Services register in a registry and find each other by name, instead of having fixed IPs in code.

**Use when:** the number of instances changes (autoscaling) and IPs are dynamic.
**Trade-off:** another infrastructure piece to maintain; the registry must be highly available.

---

## 3. Point-to-Point Async

A service sends a message to a queue and a single consumer processes it at its own pace.

**Use when:** there are background tasks or traffic spikes that should not block the original request.
**Trade-off:** eventual processing; you must handle duplicates (idempotency) and dead messages.

---

## 4. Publish/Subscribe

A publisher publishes an event to a broker and multiple subscribers react independently.

**Use when:** an event should trigger work in multiple services (e.g., `OrderPlaced` → email, stock, billing).
**Trade-off:** it is hard to know who consumes what; the event contract becomes a public API.

---

## 5. Outbox Pattern

The event is written to an *outbox* table in the **same transaction** that changes the data. A worker publishes it later.

**Use when:** losing an event is not an option (e.g., payments).
**Trade-off:** extra latency and table cleanup complexity; the consumer must be idempotent.

---

## 6. Saga Pattern

Divides a distributed transaction into local transactions. If a step fails, compensation actions are executed to undo the previous ones.

**Use when:** the process spans multiple services (e.g., order → payment → shipping).
**Trade-off:** there is no ACID isolation; intermediate state is visible and compensations must be designed.

---

## 7. CQRS

Separates the write models (commands) from the read models (queries).

**Use when:** reads and writes have very different loads or shapes.
**Trade-off:** two models to maintain and eventual consistency between them.

---

## 8. Sharding

Divides data horizontally by a *shard key* across multiple databases.

**Use when:** a single database can no longer handle the volume or write load.
**Trade-off:** cross-shard queries become expensive and re-sharding is painful; choosing the key well is critical.

---

## 9. Replication

Copies of data on multiple nodes. The primary receives writes, the replicas serve reads.

**Use when:** you need high availability or more read capacity.
**Trade-off:** replication is asynchronous by default (stale data on replicas) and there are conflicts to resolve.

---

## 10. Sidecar Pattern

An auxiliary container next to the application (logging, monitoring, network proxy, service mesh).

**Use when:** services in different languages need the same infrastructure features.
**Trade-off:** more resources consumed and more pieces to operate.

---

## 11. Strangler Fig Pattern

Replaces a legacy system piece by piece: the new system sits in front of the old one until the old one can be turned off.

**Use when:** a full rewrite (big bang) is too risky.
**Trade-off:** during migration two systems coexist; you need routing and data synchronization.

---

## 12. Anti-Corruption Layer

Translation layer between your domain and an external or legacy system.

**Use when:** a third-party or legacy model threatens to leak into your domain.
**Trade-off:** extra mapping code and a maintenance point whenever the external system changes.

---

## See also

- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) — fundamentals (CAP, caching, queues, idempotency)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — layers, MVC, and microservices
- [PROJECTS.md](../career/PROJECTS.md) — projects where to apply these patterns


---

# Distributed Systems Algorithms and Data Structures

12 algorithms and data structures that appear behind real systems, grouped by the function they perform. For each one: the problem it solves, how it works, the trade-off, and where it appears in production.

> Golden rule: knowing the name is worth little. What matters is knowing the problem, the mechanism, and the cost.

---

## Index

### Distribute

- [1. Consistent Hashing](#1-consistent-hashing)
- [2. Gossip Protocol](#2-gossip-protocol)
- [3. Snowflake ID](#3-snowflake-id)

### Store

- [4. LSM Tree](#4-lsm-tree)
- [5. Write-Ahead Log](#5-write-ahead-log)
- [6. Inverted Index](#6-inverted-index)

### Verify

- [7. Bloom Filter](#7-bloom-filter)
- [8. Count-Min Sketch](#8-count-min-sketch)
- [9. Merkle Tree](#9-merkle-tree)

### Agree

- [10. Raft](#10-raft)
- [11. Vector Clocks](#11-vector-clocks)
- [12. Two-Phase Commit](#12-two-phase-commit)

---

## 1. Consistent Hashing

**Problem:** distribute keys across N nodes without remapping everything when N changes.
**How it works:** nodes and keys are placed on a hash ring; each key belongs to the next node clockwise. Adding a node moves only ~1/N of the keys.
**Trade-off:** distribution can become uneven; solved with *virtual nodes*. Rebalancing is not instant.
**In production:** DynamoDB, Cassandra.

---

## 2. Gossip Protocol

**Problem:** a large cluster needs to know who is alive without depending on a central node.
**How it works:** each node exchanges state with random peers periodically; information propagates exponentially until the whole mesh converges.
**Trade-off:** eventual convergence (not instant), extra network traffic, and temporarily divergent state.
**In production:** Cassandra, Consul.

---

## 3. Snowflake ID

**Problem:** generate unique, time-sortable IDs without central coordination.
**How it works:** a 64-bit integer combines timestamp, machine ID, and sequence number.
**Trade-off:** depends on minimally synchronized clocks; *clock skew* can break ordering or generate duplicates.
**In production:** X (Twitter), Discord.

---

## 4. LSM Tree

**Problem:** heavy write loads, where a B-tree pays *random I/O* on every insert.
**How it works:** writes go to an in-memory *memtable* and are flushed to sorted SSTables; reads check the memtable and the SSTables; *compaction* consolidates files.
**Trade-off:** more expensive reads (multiple files to check) and *write amplification* during compaction.
**In production:** RocksDB, Cassandra.

---

## 5. Write-Ahead Log

**Problem:** a crash in the middle of a write can corrupt data or lose changes.
**How it works:** the intent is written first to the log (with `fsync`); only then is it applied. On restart, the log is replayed.
**Trade-off:** extra I/O per write and log growth until checkpoint.
**In production:** PostgreSQL, MySQL (InnoDB).

---

## 6. Inverted Index

**Problem:** search by terms across millions of documents without scanning all of them.
**How it works:** maps each term to the list of documents (and positions) that contain it.
**Trade-off:** large index that is expensive to update; tokenization and *analyzers* add complexity.
**In production:** Elasticsearch, Lucene.

---

## 7. Bloom Filter

**Problem:** avoid disk reads for keys that definitely do not exist.
**How it works:** a *bit array* with k hash functions. "Not present" is certain; "present" can be a false positive.
**Trade-off:** false positives and inability to remove elements (without *counting* variants).
**In production:** Cassandra, HBase.

---

## 8. Count-Min Sketch

**Problem:** count frequencies in huge streams with limited memory.
**How it works:** a matrix of counters indexed by several hash functions; returns an overestimate of the count.
**Trade-off:** error only by excess and no exact list of items; does not replace exact counts.
**In production:** *heavy hitters* detection and trending topics.

---

## 9. Merkle Tree

**Problem:** compare large replicas without transferring all the data.
**How it works:** the leaves are hashes of the data and parent nodes combine the hashes; compare the roots and descend only through the divergent branches.
**Trade-off:** cost of maintaining the tree; shines with immutable or *append-only* data.
**In production:** Dynamo, Git.

---

## 10. Raft

**Problem:** replicate a log and keep nodes in agreement while tolerating failures.
**How it works:** a leader is elected by majority; it receives writes, replicates them, and commits when the majority confirms. Terms and *heartbeats* manage elections.
**Trade-off:** requires a majority to make progress and the leader is the write bottleneck.
**In production:** etcd, Consul.

---

## 11. Vector Clocks

**Problem:** determine causality between concurrent writes without a global clock.
**How it works:** each node keeps a vector of counters; partial comparison indicates "before", "after", or "concurrent".
**Trade-off:** metadata grows with the number of nodes and conflicts must be resolved by the application.
**In production:** Riak, original Dynamo.

---

## 12. Two-Phase Commit

**Problem:** ensure multiple nodes commit or abort together.
**How it works:** the coordinator asks all nodes to *prepare* (phase 1); if all answer OK, it sends *commit* (phase 2).
**Trade-off:** blocks if the coordinator fails, adds latency, and does not handle partitions well.
**In production:** Spanner, XA transactions.

---

## See also

- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) — fundamentals (CAP, caching, queues, idempotency)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — layers, MVC, and microservices

---

**Source:** adapted from the post "12 System Design Algorithms in Production" by Arslan Ahmad (DesignGurus.io).

---

## Apache Kafka (Real Problems)

The 10 most common challenges in event-driven systems with Kafka and how to solve them.

### 1. Duplicate Message Processing
**Problem:** The consumer receives the same event twice.
**Solution:** Make processing **idempotent**. Use a unique ID in the event and check in a database (or Redis) whether that ID has already been processed before executing the action.

### 2. Message Ordering
**Problem:** Order events arrive out of order.
**Solution:** Kafka only guarantees order **within the same partition**. Set a *Partition Key* (e.g., the OrderId) to ensure all messages for that order go to the same partition.

### 3. Consumer Lag
**Problem:** Producers publish faster than consumers can process.
**Solution:** Increase the number of partitions on the topic and scale consumers horizontally. Optimize processing (avoid slow network calls in the loop).

### 4. Consumer Crash
**Problem:** The consumer fails after processing the message but before committing the *offset*.
**Solution:** Kafka will resend the message to another consumer in the group. That is why processing must be idempotent (see point 1).

### 5. Poison Messages
**Problem:** A message is corrupted or has an invalid format and always fails, blocking the rest of the queue.
**Solution:** Use a **Dead Letter Queue (DLQ)**. After X failed attempts, move the message to a separate topic (DLQ) and continue with the main queue.

### 6. Retry Strategy
**Problem:** The external API is temporarily down.
**Solution:** Retry with **Exponential Backoff** (wait 1s, 2s, 4s...). If it fails persistently, send it to the DLQ.

### 7. Partition Rebalancing
**Problem:** A new consumer joins the group and partitions are redistributed, causing pauses.
**Solution:** Use the CooperativeStickyAssignor (avoids "stop-the-world"). Ensure your consumer has a *Graceful Shutdown* to commit offsets before leaving.

### 8. Delivery Guarantees
**Problem:** What is the difference between delivery modes?
**Solution:**
- **At-most-once:** May lose messages (fast, no retries).
- **At-least-once:** May duplicate messages (the default in most cases).
- **Exactly-once:** Guaranteed via transactions in Kafka, but it **does not** apply to external systems (e.g., calling a payment API).

### 9. Kafka vs RabbitMQ
**Problem:** Which one should you choose?
**Solution:**
- **Kafka:** Very high throughput, message retention (you can read from the past), ideal for *Event Sourcing* and logs.
- **RabbitMQ:** Complex routing, low latency, deletes the message after consumption. Ideal for *Task Queues*.

### 10. Schema Evolution
**Problem:** The producer changes the event structure, but old consumers are still running.
**Solution:** Use a **Schema Registry** (with Avro or Protobuf). Define compatibility rules (Backward/Forward) to ensure the change does not break old consumers.
