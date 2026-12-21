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

- [EVENT_DRIVEN_ARCHITECTURE.md](./EVENT_DRIVEN_ARCHITECTURE.md) — messaging models, delivery guarantees, and operational controls
- [SYSTEM_DESIGN.md](../architecture/SYSTEM_DESIGN.md) — fundamentals (CAP, caching, queues, idempotency)
- [ARCHITECTURE.md](../architecture/ARCHITECTURE.md) — layers, MVC, and microservices
- [PROJECTS.md](../career/PROJECTS.md) — projects where to apply these patterns


---
