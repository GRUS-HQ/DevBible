---
title: CQRS
description: Separating read and write models, and when separate databases are actually justified.
category: architecture
tags:
  - cqrs
  - architecture
  - patterns
level: intermediate
prerequisites:
  - Software architecture basics
applies_to: language agnostic
last_reviewed: 2027-01-02
sources:
  - Microsoft Azure Architecture Center, CQRS pattern
---

# CQRS

CQRS (Command Query Responsibility Segregation) separates who writes data from who reads it:

- **Command**: changes the data.
- **Query**: reads the data.

The separation lives in the code: different models, handlers and often different validation rules for each side. It does not require two databases, and in most cases a single database already captures the benefit.

## When two databases are justified

A separate read database (read replica, denormalized store, search index) pays off only when reads dominate writes by a wide margin and a single, already-optimized database cannot keep up. Before reaching for it, profile: many "CQRS needs two databases" cases are really missing indexes, caching or projection problems.

A second store brings real costs:

- **Synchronization to maintain**: every write must propagate to the read side, usually through events or a pipeline.
- **Stale reads**: the UI can show data that is seconds or minutes old; users notice.
- **More infrastructure**: another system to deploy, monitor, back up and pay for.

## Common mistakes and anti-patterns

- **Two databases without demand.** The classic over-engineering move: split storage before measuring that reads are the bottleneck. Separate the code first; add the second store only if the numbers say so.
- **CQRS as a synonym for microservices.** The pattern is about model separation, not deployment topology. It works fine inside a modular monolith.
- **Forcing eventual consistency everywhere.** If the business needs read-your-writes consistency, asynchronous propagation to a read store will produce confusing UX unless handled explicitly.

## Best practices

- Start with a single database and separate commands from queries in code. This alone removes most of the friction CQRS is meant to solve.
- When you do split, treat the read model as a projection that can be rebuilt: never as the source of truth.
- Decide the consistency story up front: synchronous dual-write, outbox + consumers, or scheduled rebuilds. Each has different staleness and failure modes.

## See also

- [ARCHITECTURE_PATTERNS.md](./ARCHITECTURE_PATTERNS.md): where CQRS sits among other patterns and when not to use it
- [EVENT_DRIVEN_ARCHITECTURE.md](../distributed-systems/EVENT_DRIVEN_ARCHITECTURE.md): event-driven propagation between write and read models
- [PATTERNS.md](../distributed-systems/PATTERNS.md): distributed systems patterns
