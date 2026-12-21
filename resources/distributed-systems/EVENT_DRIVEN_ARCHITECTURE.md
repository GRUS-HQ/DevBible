---
title: Event-Driven Architecture
description: The four pillars of event-driven architecture: messaging models, delivery guarantees, architectural patterns and operational controls.
category: architecture
tags:
  - event-driven
  - messaging
  - distributed-systems
  - kafka
  - cqrs
  - saga
level: intermediate
prerequisites:
  - Distributed systems fundamentals
  - Basic familiarity with message queues
applies_to: repository
last_reviewed: 2026-12-21
sources:
  - Apache Kafka documentation
  - RabbitMQ documentation
  - Debezium documentation
  - Microsoft Azure Architecture Center, Cloud design patterns
---

# Event-Driven Architecture

Event-driven architecture (EDA) is a style where services communicate by producing and consuming events instead of calling each other directly. The goal is asynchronous communication, independent scaling, and reaction to change in real time.

EDA is not a synonym for Kafka, RabbitMQ, or any other broker. A broker is an implementation detail; the architecture is defined by the choices described below. This document covers the four pillars: messaging models, delivery guarantees, architectural patterns, and operational controls. It does not cover broker internals, and it links to the detailed pattern pages instead of repeating them.

## 1. Messaging models

The messaging model defines how a message is routed and what happens to it after delivery. The three common models solve different problems.

| Model | Behavior | Retention | Typical use | Main trade-off |
|---|---|---|---|---|
| Queue (point-to-point) | Each message is delivered to one consumer | Removed or acknowledged after processing | Distributing tasks and background jobs | Duplicates and failures must be handled by the consumer |
| Publish/Subscribe | Each event is delivered to every subscriber | Depends on the subscriber queue | Broadcasting a change to several services | The event contract becomes a public API and consumers are hard to track |
| Stream (append-only log) | Consumers read an ordered log at their own offset | Retained for a configured time, replayable | Event sourcing, analytics, replay and audit | Storage cost, ordering only per partition, and consumer lag to manage |

The boundaries are not strict. A stream broker can behave like a queue when consumers share a group and each message is processed once. A pub/sub broker can fan out into individual queues. Choose the model from the delivery semantics you need, not from the name of the broker.

Related: [Point-to-Point Async](./PATTERNS.md#3-point-to-point-async) and [Publish/Subscribe](./PATTERNS.md#4-publishsubscribe).

## 2. Delivery guarantees

Delivery guarantees describe how many times a message can be delivered. They are a property of the pipeline, not only of the broker.

- **At-most-once:** the message is sent once and never retried. It can be lost, but it is never duplicated. Acceptable for metrics or telemetry where a lost sample does not matter.
- **At-least-once:** the message is retried until acknowledged. It is not lost, but it can be delivered more than once. This is the default in most systems, so **consumers must be idempotent**.
- **Exactly-once:** the broker processes a message once, usually through transactions. It is limited to the broker boundary; a call to an external system (payment API, email) is still at-least-once and needs an idempotency key.

Two related concerns:

- **Ordering:** most brokers guarantee order only within a partition or a key. Use a partition key (for example the order ID) when events for the same entity must stay ordered.
- **Duplicates:** deduplicate with a unique event ID stored in a database or cache, or make the operation naturally idempotent.

Related: [Message ordering](./MESSAGING_KAFKA.md#2-message-ordering), [Delivery guarantees](./MESSAGING_KAFKA.md#8-delivery-guarantees), and [Idempotency](../architecture/SYSTEM_DESIGN.md#16-idempotency).

## 3. Architectural patterns

These patterns describe how events shape the system. Each one adds a cost and is not a default.

- **Event Sourcing:** store every state change as an event and rebuild the current state by replaying them. It gives a full audit trail and time travel, at the cost of event versioning, projections, and growing storage. Use it when history itself is a requirement.
- **CQRS:** separate the write model from the read model so each can be optimized and scaled independently. The cost is two models and eventual consistency between them. Use it when reads and writes have very different load or shape.
- **Saga:** replace a distributed transaction with a sequence of local transactions and compensating actions. There is no isolation: intermediate states are visible and every step needs a compensation. Use it when the process spans services.
- **Transactional Outbox:** write the event to an outbox table in the same database transaction that changes the data, then publish it with a relay. It avoids the dual-write problem where the database commits but the event is lost. The cost is an extra table, a relay, and idempotent consumers.
- **Change Data Capture (CDC):** read the database transaction log and turn committed changes into events. It removes application-level dual writes and keeps the event stream close to the data, but adds infrastructure, replication lag, and its own schema evolution concerns. CDC is an alternative to polling an outbox; it does not remove the need for idempotent consumers.

Related: [Outbox Pattern](./PATTERNS.md#5-outbox-pattern), [Saga Pattern](./PATTERNS.md#6-saga-pattern), [CQRS](./PATTERNS.md#7-cqrs), and [Architecture Patterns](../architecture/ARCHITECTURE_PATTERNS.md).

## 4. Operational controls

An event-driven system is only as reliable as the controls around it. These are the ones that matter in production.

- **Dead-letter queue (DLQ):** after a configured number of failures, move the message to a separate queue instead of blocking the main one. Review and replay the DLQ deliberately.
- **Retries and backoff:** retry transient failures with exponential backoff and jitter. Retry only operations that are safe to repeat, and cap the attempts.
- **Idempotent consumers:** assume at-least-once delivery. Record processed event IDs or make the write naturally idempotent.
- **Schema registry and compatibility:** evolve event schemas with explicit backward or forward compatibility rules so old consumers keep working.
- **Consumer lag:** monitor how far consumers are behind. Scale consumers or partitions, and remove slow calls from the processing loop.
- **Backpressure:** a consumer that is slower than the producer needs a way to slow down or reject work. Use bounded buffers, prefetch limits, pause/resume, or flow control, and monitor lag. Ignoring it turns lag into an outage.
- **Partition keys:** choose keys for correctness and even distribution. A bad key creates hot partitions; a changing key breaks ordering.
- **Event tracing:** propagate correlation and causation IDs, and use distributed tracing to follow a request across services.
- **Security and access controls:** use TLS in transit, authenticate producers and consumers, apply per-topic and per-consumer-group ACLs with least privilege, encrypt data at rest, and avoid putting sensitive data in event payloads. Audit who can publish and subscribe.

Related: [Apache Kafka (Real Problems)](./MESSAGING_KAFKA.md), [Message Queues](../architecture/SYSTEM_DESIGN.md#15-message-queues), and [Distributed Tracing](../architecture/SYSTEM_DESIGN.md#20-distributed-tracing).

## Common mistakes

- Claiming exactly-once end to end when external side effects are involved.
- Writing to the database and publishing the event separately without an outbox or CDC, so one of them is lost.
- Assuming global ordering when the broker only orders per partition.
- Retrying forever without a DLQ or a cap.
- Treating events as remote procedure calls: a command disguised as an event couples producer and consumer.
- Publishing events without a schema or compatibility policy.

## See also

- [PATTERNS.md](./PATTERNS.md) — 12 distributed systems patterns, including Outbox, Saga and CQRS
- [MESSAGING_KAFKA.md](./MESSAGING_KAFKA.md) — practical Kafka problems and their solutions
- [ARCHITECTURE_PATTERNS.md](../architecture/ARCHITECTURE_PATTERNS.md) — patterns by experience level
- [SYSTEM_DESIGN.md](../architecture/SYSTEM_DESIGN.md) — scalability, queues, idempotency and tracing
- [ALGORITHMS.md](./ALGORITHMS.md) — algorithms behind distributed systems

## Further reading

- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ documentation](https://www.rabbitmq.com/docs)
- [Debezium documentation](https://debezium.io/documentation/)
- [Azure Architecture Center, Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
