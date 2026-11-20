# Software Architecture

There are several types of software architecture, each with its own strengths and contexts of use. The choice always depends on the specific needs of the project, team size, and scalability requirements.

---

## Index

- [Layered Architecture](#layered-architecture)
- [MVC Architecture (Model-View-Controller)](#mvc-architecture-model-view-controller)
- [Microservices Architecture](#microservices-architecture)

---

## Layered Architecture

This architecture is a common choice in large-scale software because it allows each layer to be developed and maintained independently.

In this organization, code is arranged in stacked layers. In its strictest form, each layer only communicates with the layer immediately below it. In practice, however, many projects adopt a relaxed version where the presentation layer can call the data layer directly for read operations, bypassing business logic. The most common layers are:

- **Presentation Layer**: where the user interface lives — web pages, desktop or mobile app screens. Its only responsibility is to display data and receive user input. It contains no business rules.
- **Business Logic Layer**: also known as the domain layer. All business rules live here, for example, *"a user can only take out a loan if they have no overdue books."* It is the heart of the application.
- **Data Access Layer**: responsible for communicating with the database or external APIs. It contains the `queries`, SQL commands, or calls to external services. Business logic does not need to know the details of how data is stored.
- **Infrastructure Layer (Cross-cutting)**: spans all of the above and provides cross-cutting functionality such as `logging`, authentication, authorization, and configuration management.

A practical example: when a user clicks *"Confirm Order"* in the interface (Presentation), that action reaches the `Controller`, which calls the business layer to validate stock and calculate the total. The business layer, in turn, asks the data access layer to save the order in the database.

The main advantages are: separation of concerns (each layer has a specific function), ease of changing technologies (for example, switching from SQL Server to PostgreSQL affects only the data layer), and simpler testing (we can test business logic without relying on a real interface or database).

---

## MVC Architecture (Model-View-Controller)

This architecture is widely used in web applications that need to separate business logic from the user interface.

The `Model` handles data and business logic (although in many current implementations the `Model` is anemic and business logic lives in separate services), the `View` presents information to the user, and the `Controller` receives `inputs` and coordinates responses between the `Model` and the `View`.

This architecture is suitable for projects with dynamic interfaces, such as websites with admin panels, e-commerce sites, or blogs.

The biggest advantage is that it lets you change the interface without touching business logic, and vice versa, which makes maintenance and testing easier. However, watch out for a common anti-pattern: the *"Fat Controller"*, which happens when too much business or validation logic is placed in the `Controller` instead of being delegated to the model layer or services.

---

## Microservices Architecture

This architecture is recommended for large, complex systems that need to scale independently.

Instead of a single application (monolith), each feature is a separate service, and these services communicate with each other through APIs.

This model fits well when a large team works on the same project, when certain parts of the system have very different resource needs, or when it is necessary to `deploy` specific features without affecting the system as a whole.

Each microservice can be written in a different language and can use the database that best suits its purpose.

**Disadvantages to consider:** this architecture introduces added complexity. You need to manage network latency, deal with eventual data consistency, orchestrate distributed transactions, and support higher infrastructure and `DevOps` costs. It is not a suitable solution for small projects or teams without experience in distributed systems.

---

# Architecture Patterns

Architecture patterns organized by experience level. Complements [ARCHITECTURE.md](./ARCHITECTURE.md), [DISTRIBUTED_SYSTEMS.md](./DISTRIBUTED_SYSTEMS.md), and [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md).

## Index

- [Junior — structure and flow](#junior--structure-and-flow)
- [Mid-level — connecting parts and keeping it running](#mid-level--connecting-parts-and-keeping-it-running)
- [Senior — trade-offs and consequences](#senior--trade-offs-and-consequences)
- [Typical evolution](#typical-evolution)

## Junior — structure and flow

Patterns that teach structure and data flow.

1. **Monolith** — one deployable, easy to build and debug
2. **Client-Server** — the API is the contract between the two
3. **Layered Architecture** — UI, Application, Domain, Infrastructure
4. **Vertical Slice** — all code for a feature lives together
5. **CRUD** — the basis of most business systems
6. **Request-Response** — simple HTTP calls, easy to trace

## Mid-level — connecting parts and keeping it running

Patterns that connect parts of a system and keep it running.

1. **Modular Monolith** — clear boundaries between modules, one deployable
2. **API Gateway** — single entry point for routing, auth, rate limiting
3. **Event-Driven Architecture** — services communicate through asynchronous events
4. **Publish/Subscribe** — one event, many consumers
5. **Point-to-Point Queues** — one message, one consumer, reliable delivery
6. **Outbox Pattern** — store data and event in the same transaction
7. **CQRS** — separate read and write models when load differs
8. **Read Replicas** — scale reads and improve availability
9. **Circuit Breaker** — stop calling a service that keeps failing
10. **Retry with Backoff** — recover from short network failures
11. **Cache-Aside** — read from cache, with fallback to the database
12. **Idempotency** — the same request twice produces one result

## Senior — trade-offs and consequences

Patterns where cost and benefit must be weighed.

1. **Strangler Fig** — replace a legacy system piece by piece
2. **Saga** — distributed transactions with compensation steps
3. **Event Sourcing** — store every change as an event
4. **Anti-Corruption Layer** — keep external models out of the domain
5. **Backend for Frontend** — an API shaped for each client
6. **Sidecar** — logging, security, and networking outside app code
7. **Service Discovery** — services find each other at scale
8. **Sharding** — split data to scale writes
9. **Replication vs Sharding** — consistency vs availability, latency vs correctness
10. **When NOT to use a pattern** — microservices too early, CQRS without need
11. **Evolution paths** — Monolith -> Modular Monolith -> Microservices

## Typical evolution

Monolith -> Modular Monolith -> Microservices

Most systems do not need microservices. Start simple, extract modules with clear boundaries, and only split into services when there is a concrete reason (scale, teams, independent deploys).

## See also

- [ARCHITECTURE.md](./ARCHITECTURE.md) — layers, MVC, microservices
- [DISTRIBUTED_SYSTEMS.md](./DISTRIBUTED_SYSTEMS.md) — 12 distributed systems patterns
- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) — scalability fundamentals
