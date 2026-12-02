# System Design

Essential concepts of distributed systems architecture and scalability that every backend engineer should know before considering themselves a complete backend developer.

---

## Index

- [Scalability](#1-scalability)
- [CAP Theorem](#2-cap-theorem)
- [Consistent Hashing](#3-consistent-hashing)
- [Back of the Envelope Estimation](#4-back-of-the-envelope-estimation)
- [Load Balancing Algorithms](#5-load-balancing-algorithms)
- [Caching Strategies](#6-caching-strategies)
- [Cache Invalidation](#7-cache-invalidation)
- [Content Delivery Network](#8-content-delivery-network)
- [SQL vs NoSQL](#9-sql-vs-nosql)
- [Indexing](#10-indexing)
- [Read Replicas](#11-read-replicas)
- [Sharding](#12-sharding)
- [Rate Limiting](#13-rate-limiting)
- [API Gateways](#14-api-gateways)
- [Message Queues](#15-message-queues)
- [Idempotency](#16-idempotency)
- [WebSockets](#17-websockets)
- [Circuit Breaker Pattern](#18-circuit-breaker-pattern)
- [SAGA Pattern](#19-saga-pattern)
- [Distributed Tracing](#20-distributed-tracing)

---

## 1. Scalability

The ability of a system to handle increased load (traffic, data, users) without performance loss.

[Reference](https://lnkd.in/g-rawbgj)

---

## 2. CAP Theorem

Theorem stating that a distributed system can guarantee only two of three properties: Consistency, Availability, Partition Tolerance.

[Reference](https://lnkd.in/g4nzXZzJ)

---

## 3. Consistent Hashing

Data distribution algorithm that minimizes reallocation when nodes are added to or removed from the cluster.

[Reference](https://lnkd.in/gpAa5cpZ)

---

## 4. Back of the Envelope Estimation

Quick estimation technique to calculate required resources (CPU, memory, storage, bandwidth) without detailed calculations.

[Reference](https://lnkd.in/gyFUGRpz)

---

## 5. Load Balancing Algorithms

Algorithms to distribute traffic across multiple servers: Round Robin, Least Connections, IP Hash, etc.

[Reference](https://lnkd.in/gVm9aEB4)

---

## 6. Caching Strategies

Strategies for storing data in cache: Cache-Aside, Read-Through, Write-Through, Write-Back, Write-Around.

[Reference](https://lnkd.in/gqmz4fAW)

---

## 7. Cache Invalidation

Methods to keep the cache consistent with the data source: TTL, Event-based, Write-through, etc.

[Reference](https://lnkd.in/gb2TeqSU)

---

## 8. Content Delivery Network

Geographically distributed network of servers used to deliver content with low latency and high availability.

[Reference](https://lnkd.in/gwc7Z8Pe)

---

## 9. SQL vs NoSQL

Comparison between relational databases (SQL) and non-relational databases (NoSQL) and when to use each one.

[Reference](https://lnkd.in/gWA5NJ6J)

---

## 10. Indexing

Data structures used to speed up database queries, with trade-offs between read and write.

[Reference](https://lnkd.in/gymkMuJe)

---

## 11. Read Replicas

Read copies of the main database used to distribute read load and improve availability.

[Reference](https://lnkd.in/gGKedjBg)

---

## 12. Sharding

Horizontal data partitioning technique across multiple databases to scale writes and storage.

[Reference](https://lnkd.in/gAr9ZHj4)

---

## 13. Rate Limiting

Mechanism to control the rate of requests a client can make, protecting the system from abuse and overload.

[Reference](https://lnkd.in/gpFX4W2W)

---

## 14. API Gateways

Single entry point for multiple microservices, centralizing routing, authentication, rate limiting, and logging.

[Reference](https://lnkd.in/g4b_yfUx)

---

## 15. Message Queues

Asynchronous messaging systems used to decouple services and ensure reliable task processing.

[Reference](https://lnkd.in/gZzJQGHq)

---

## 16. Idempotency

Property of an operation that produces the same result when executed multiple times, crucial for retry logic.

[Reference](https://lnkd.in/g8UbCQtj)

---

## 17. WebSockets

Bidirectional real-time communication protocol between client and server, ideal for apps with live updates.

[Reference](https://lnkd.in/g-sZagjA)

---

## 18. Circuit Breaker Pattern

Pattern to prevent cascading failures in distributed systems: it stops calling services that are failing.

[Reference](https://lnkd.in/g6wBRm_w)

---

## 19. SAGA Pattern

Pattern for managing distributed transactions through a sequence of local transactions with compensation on failure.

[Reference](https://lnkd.in/gpNvSVEq)

---

## 20. Distributed Tracing

Technique to trace and monitor requests across multiple services in microservices architectures.

[Reference](https://lnkd.in/g_YT658a)

---

## See also

- [PATTERNS.md](../distributed-systems/PATTERNS.md) / [ALGORITHMS.md](../distributed-systems/ALGORITHMS.md) — distributed systems patterns and algorithms behind these concepts (Raft, LSM, Bloom filter, etc.)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — layers, MVC, and microservices

---

**Note:** These topics are fundamental to understanding how real systems stay operational under load and how to design scalable architectures. Reviewing them before system design interviews is highly recommended.
