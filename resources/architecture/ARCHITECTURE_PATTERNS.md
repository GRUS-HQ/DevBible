# Architecture Patterns

Architecture patterns organized by experience level. Complements [ARCHITECTURE.md](./ARCHITECTURE.md), [PATTERNS.md](../distributed-systems/PATTERNS.md), and [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md).

## Index

- [Junior: structure and flow](#junior-structure-and-flow)
- [Mid-level: connecting parts and keeping it running](#mid-level-connecting-parts-and-keeping-it-running)
- [Senior: trade-offs and consequences](#senior-trade-offs-and-consequences)
- [Typical evolution](#typical-evolution)

## Junior: structure and flow

Patterns that teach structure and data flow.

1. **Monolith**: one deployable, easy to build and debug
2. **Client-Server**: the API is the contract between the two
3. **Layered Architecture**: UI, Application, Domain, Infrastructure
4. **Vertical Slice**: all code for a feature lives together
5. **CRUD**: the basis of most business systems
6. **Request-Response**: simple HTTP calls, easy to trace

## Mid-level: connecting parts and keeping it running

Patterns that connect parts of a system and keep it running.

1. **Modular Monolith**: clear boundaries between modules, one deployable
2. **API Gateway**: single entry point for routing, auth, rate limiting
3. **Event-Driven Architecture**: services communicate through asynchronous events
4. **Publish/Subscribe**: one event, many consumers
5. **Point-to-Point Queues**: one message, one consumer, reliable delivery
6. **Outbox Pattern**: store data and event in the same transaction
7. **CQRS**: separate read and write models when load differs
8. **Read Replicas**: scale reads and improve availability
9. **Circuit Breaker**: stop calling a service that keeps failing
10. **Retry with Backoff**: recover from short network failures
11. **Cache-Aside**: read from cache, with fallback to the database
12. **Idempotency**: the same request twice produces one result

## Senior: trade-offs and consequences

Patterns where cost and benefit must be weighed.

1. **Strangler Fig**: replace a legacy system piece by piece
2. **Saga**: distributed transactions with compensation steps
3. **Event Sourcing**: store every change as an event
4. **Anti-Corruption Layer**: keep external models out of the domain
5. **Backend for Frontend**: an API shaped for each client
6. **Sidecar**: logging, security, and networking outside app code
7. **Service Discovery**: services find each other at scale
8. **Sharding**: split data to scale writes
9. **Replication vs Sharding**: consistency vs availability, latency vs correctness
10. **When NOT to use a pattern**: microservices too early, CQRS without need
11. **Evolution paths**: Monolith -> Modular Monolith -> Microservices

## Typical evolution

Monolith -> Modular Monolith -> Microservices

Most systems do not need microservices. Start simple, extract modules with clear boundaries, and only split into services when there is a concrete reason (scale, teams, independent deploys).

## See also

- [ARCHITECTURE.md](./ARCHITECTURE.md): layers, MVC, microservices
- [PATTERNS.md](../distributed-systems/PATTERNS.md): 12 distributed systems patterns
- [EVENT_DRIVEN_ARCHITECTURE.md](../distributed-systems/EVENT_DRIVEN_ARCHITECTURE.md): the four pillars of event-driven architecture
- [CQRS.md](./CQRS.md): separating read and write models in detail
- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md): scalability fundamentals
