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

- [SYSTEM_DESIGN.md](../architecture/SYSTEM_DESIGN.md) — fundamentals (CAP, caching, queues, idempotency)
- [ARCHITECTURE.md](../architecture/ARCHITECTURE.md) — layers, MVC, and microservices

---

**Source:** adapted from the post "12 System Design Algorithms in Production" by Arslan Ahmad (DesignGurus.io).

---
