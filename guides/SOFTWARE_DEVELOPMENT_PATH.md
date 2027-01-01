---
title: Software Development Path
description: An ordered path through the topics a developer should learn, from fundamentals to delivery.
category: career
tags:
  - learning
  - roadmap
  - fundamentals
level: all
prerequisites:
  - guides/START_HERE.md
applies_to: repository
last_reviewed: 2026-12-02
sources: []
---

# Software Development Path

This is a reference sequence of software development topics, not a fixed calendar. Adjust it to your current knowledge, the roles you are targeting, and the time you have.

Reference material for each topic lives in the guides under `resources/`; this path explains what to learn and in which order.

## Index

- [Fundamentals of programming](#fundamentals-of-programming)
- [C# and .NET](#c-and-net)
- [Asynchronous programming and concurrency](#asynchronous-programming-and-concurrency)
- [Data structures and algorithms](#data-structures-and-algorithms)
- [Object-oriented programming and design principles](#object-oriented-programming-and-design-principles)
- [Software architecture](#software-architecture)
- [Databases and SQL](#databases-and-sql)
- [Entity Framework Core](#entity-framework-core)
- [Web, HTTP and APIs](#web-http-and-apis)
- [ASP.NET Core](#aspnet-core)
- [Security](#security)
- [Testing and quality](#testing-and-quality)
- [Git and GitHub](#git-and-github)
- [Debugging and diagnostics](#debugging-and-diagnostics)
- [Performance and memory](#performance-and-memory)
- [Docker, CI/CD and cloud](#docker-cicd-and-cloud)
- [Logging and observability](#logging-and-observability)
- [Artificial intelligence in development](#artificial-intelligence-in-development)
- [Professional work and collaboration](#professional-work-and-collaboration)
- [Preparing for the first job](#preparing-for-the-first-job)
- [Glossary](#glossary)
- [Suggested learning plan](#suggested-learning-plan)
- [Official sources and documentation](#official-sources-and-documentation)

---

## Fundamentals of programming

### Variables and types

A variable represents a value associated with a name. The type determines which values it can represent and which operations are valid.

Concepts to know:

- Primitive and composite types.
- Value types and reference types.
- Implicit and explicit conversions.
- Casting and parsing.
- Type inference.
- Constants and immutable values.
- Scope and lifetime.

In C#:

```csharp
int age = 25;
decimal price = 19.99m;
string name = "Alex";
bool isActive = true;

var total = 10 + 20;
const int MaxRetries = 3;
```

`var` does not mean the variable is dynamic. The compiler determines the type at compile time.

### Conditions and loops

You need to master:

- `if`, `else`, and `switch`.
- `for`, `foreach`, `while`, and `do while`.
- `break` and `continue`.
- Logical and relational operators.
- The ternary operator.
- Pattern matching.

Avoid unnecessarily complex loops and deeply nested conditions. Extracting methods with clear names can improve readability.

### Methods and functions

A method encapsulates an operation.

Know:

- Parameters and return values.
- Optional and named parameters.
- Overloading.
- Recursion.
- Static and instance methods.
- Lambda expressions.
- Pure functions and side effects.

A good method should have a clear responsibility and a name that explains its intent.

### Error handling

In C#, exceptions represent situations where an operation cannot proceed normally.

```csharp
try
{
    var content = File.ReadAllText("config.json");
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"Configuration file not found: {ex.Message}");
}
```

Best practices:

- Catch exceptions when there is a useful action to take.
- Do not use an empty `catch`.
- Do not use exceptions as a substitute for normal control conditions.
- Preserve the original exception when you rethrow (`throw;`).
- Do not expose internal details or sensitive data to the user.
- Log enough context to diagnose the problem.

### Immutability

An immutable object cannot have its state changed after it is created.

Immutability can reduce side effects and make the program easier to reason about.

In C# there are, among other options:

- `readonly` fields.
- `init` properties.
- `record` and `record struct`.
- Immutable collections, when appropriate.

Immutability does not mean every object should be immutable. It is a design tool.

---

## C# and .NET

### What is C#?

C# is a programming language. It is used to write code that can run in compatible environments, including .NET.

### What is .NET?

.NET is a development platform that includes:

- Runtime.
- Base libraries.
- SDK and command-line tools.
- Compilers.
- Publishing and diagnostic tools.

Do not confuse:

| Term | Meaning |
| --- | --- |
| C# | Programming language. |
| .NET | Development and execution platform. |
| .NET SDK | Tools to develop, compile, and publish. |
| .NET Runtime | Environment needed to run framework-dependent applications. |
| CLR | Common Language Runtime, the central execution component of .NET. |
| NuGet | .NET package ecosystem and manager. |
| MSBuild | Build system used by .NET projects. |

### C# concepts to master

#### Classes and objects

A class defines state and behavior. An object is an instance of a class.

```csharp
public class Driver
{
    public string Name { get; set; }
    public int Age { get; set; }

    public Driver(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

#### Interfaces

An interface defines a contract that types can implement.

```csharp
public interface INotificationService
{
    Task SendAsync(string message);
}
```

Interfaces let you separate contracts from implementations and make dependency substitution and testing easier.

#### Generics

They let you write reusable, type-safe code.

```csharp
public class Repository<T>
{
    private readonly List<T> _items = [];

    public void Add(T item) => _items.Add(item);
}
```

Know constraints, generic types, generic methods, and the benefits of type safety.

#### Delegates and events

- **Delegate:** represents a reference to a method with a specific signature.
- **Event:** a delegate-based mechanism to notify subscribers that something happened.
- **Lambda:** a concise way to write an anonymous function.

#### Properties and encapsulation

Properties let you expose controlled access to an object's state.

```csharp
public class Account
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount));

        Balance += amount;
    }
}
```

Internal state should be protected against invalid changes.

### Nullable Reference Types

Nullable Reference Types let the compiler identify potential uses of null values.

```csharp
string name = "Alex";
string? nickname = null;
```

Know:

- `string` versus `string?`.
- The `?.` operator.
- The `??` operator.
- The `??=` operator.
- The null-forgiving operator `!` and its risks.
- Null checks and method contracts.

Enable nullable reference types in new projects and resolve the warnings consciously. Do not remove warnings indiscriminately.

### Collections

Frequent collections:

| Type | Typical use |
| --- | --- |
| `List<T>` | Dynamic, ordered list. |
| `Dictionary<TKey,TValue>` | Lookup by key. |
| `HashSet<T>` | Unique elements and set operations. |
| `Queue<T>` | FIFO: first in, first out. |
| `Stack<T>` | LIFO: last in, first out. |
| `LinkedList<T>` | Doubly linked list, in specific scenarios. |
| Arrays | Fixed-size collection. |

Choose the collection based on the operations you need, not only by habit.

### LINQ

LINQ lets you query and transform data through syntax integrated into the language.

```csharp
var activeUsers = users
    .Where(user => user.IsActive)
    .OrderBy(user => user.Name)
    .Select(user => user.Name)
    .ToList();
```

Know:

- `Where`, `Select`, `SelectMany`.
- `OrderBy`, `ThenBy`.
- `First`, `FirstOrDefault`, `Single`, `SingleOrDefault`.
- `Any`, `All`, `Contains`.
- `GroupBy`, `Join`.
- `Distinct`, `Skip`, `Take`.
- Deferred execution.
- Immediate execution and materialization.

Note: LINQ over in-memory collections and LINQ translated by a provider such as EF Core do not necessarily have the same behavior or cost.

**See also:** [LINQ.md](../resources/languages/dotnet/LINQ.md).

### Modern C# features

Know progressively:

- Records.
- Pattern matching.
- Switch expressions.
- Tuples.
- `using` and `IDisposable`.
- `await using` and `IAsyncDisposable`.
- Collection expressions.
- Primary constructors, when appropriate.
- `Span<T>` and `Memory<T>` in scenarios that justify optimization.
- Union types, introduced in C# 15 and .NET 11.

Do not use recent features just because they are recent. Readability and compatibility also count.

**See also:** [DOTNET.md](../resources/languages/dotnet/DOTNET.md), [UNION_TYPES.md](../resources/languages/dotnet/UNION_TYPES.md).

---

## Asynchronous programming and concurrency

### Synchronous vs asynchronous

A synchronous operation keeps the flow waiting until it finishes. An asynchronous operation lets you wait for an operation without unnecessarily blocking the thread that started it.

It is particularly useful for I/O operations:

- HTTP requests.
- Database access.
- Reading and writing files.
- Communication with external services.

### Task and async/await

```csharp
public async Task<string> GetDataAsync(HttpClient client)
{
    return await client.GetStringAsync("https://example.com");
}
```

Know:

- `Task` and `Task<T>`.
- `async` and `await`.
- `CancellationToken`.
- Exception propagation in tasks.
- `Task.WhenAll` and `Task.WhenAny`.
- The difference between CPU-bound and I/O-bound operations.

### Common mistakes

- Using `.Result` or `.Wait()` without understanding the blocking.
- Creating tasks and not awaiting them (fire-and-forget) without error and lifecycle management.
- Using `Task.Run` for every asynchronous operation.
- Ignoring `CancellationToken`.
- Sharing mutable state between concurrent operations without synchronization.
- Creating parallel operations when there is a sequential dependency.

### Concurrency vs parallelism

- **Concurrency:** several operations make progress in overlapping periods.
- **Parallelism:** several operations effectively run at the same time, usually on different cores.

Know:

- `lock`.
- `SemaphoreSlim`.
- `Interlocked`.
- `ConcurrentDictionary`.
- Race conditions.
- Deadlocks.
- Thread safety.
- `Parallel.ForEachAsync`, when appropriate.

---

## Data structures and algorithms

You do not need to solve complex algorithm problems daily to be a good programmer, but it is important to understand the cost of operations.

### Big O

Big O describes how the cost of an algorithm grows as the input size increases.

| Complexity | Typical example |
| --- | --- |
| O(1) | Accessing an array element by index. |
| O(log n) | Binary search in a sorted collection. |
| O(n) | Traversing a list. |
| O(n log n) | Common efficient sorting algorithms. |
| O(n²) | Comparing every pair in a collection. |

Complexity alone does not describe real execution time. Constants, memory, cache, and data characteristics also matter.

### Fundamental structures

Study:

- Arrays.
- Linked lists.
- Stacks and queues.
- Hash tables.
- Trees.
- Binary search trees.
- Heaps.
- Graphs.

### Fundamental algorithms

- Linear and binary search.
- Sorting.
- Recursion.
- Tree and graph traversals.
- BFS and DFS.
- Hashing.
- Divide and conquer strategies.

Priority: understand when each structure or algorithm is appropriate and the cost of the operations.

**See also:** [LINKED_LISTS.md](../resources/fundamentals/LINKED_LISTS.md).

---

## Object-oriented programming and design principles

### The pillars of OOP

- **Encapsulation:** protect state and expose controlled operations.
- **Abstraction:** expose the essential and hide implementation details.
- **Inheritance:** reuse or specialize behavior through a hierarchical relationship.
- **Polymorphism:** treat different implementations through a common contract.

Inheritance should not be used only to avoid duplication. Composition is often a more flexible alternative.

### SOLID

| Principle | Idea |
| --- | --- |
| SRP | A class should have a well-defined responsibility and one main reason to change. |
| OCP | The system should allow extension without constantly changing existing code. |
| LSP | A derived implementation should respect the expectations of the base contract. |
| ISP | Prefer small, specific interfaces over overly broad contracts. |
| DIP | High-level modules should depend on abstractions, not on concrete implementations. |

SOLID are guiding principles, not mechanical rules. Applying them without need can introduce unnecessary abstractions and complexity.

### Other useful principles

- DRY: avoid duplicating knowledge.
- KISS: prefer simple solutions.
- YAGNI: do not implement features in advance without a concrete need.
- Separation of Concerns: separate responsibilities.
- Composition over Inheritance: favor composition when it makes the design more flexible.
- Fail Fast: detect invalid conditions as early as possible.

### Design Patterns

Know the intent and trade-offs of the most common patterns:

- Factory.
- Strategy.
- Observer.
- Decorator.
- Adapter.
- Facade.
- Repository.
- Unit of Work.
- Builder.
- Dependency Injection.

A pattern is not a goal. It should only be applied when it solves a real design problem.

**See also:** [ARCHITECTURE_PATTERNS.md](../resources/architecture/ARCHITECTURE_PATTERNS.md).

---

## Software architecture

### Separation of responsibilities

An application should separate responsibilities coherently. For example:

- Presentation: interaction with the user or exposure of endpoints.
- Application: coordination of use cases.
- Domain: central business rules and concepts.
- Infrastructure: access to databases, files, external services, and other technical details.

This division can be implemented in several ways. It is not mandatory to create four projects for every application.

### Layers and dependencies

A layered architecture tries to limit the knowledge each layer has of the others.

A frequent rule in domain-oriented architectures is to make the central rules not depend directly on infrastructure details.

You need to understand:

- The direction of dependencies.
- Contracts and interfaces.
- Dependency inversion.
- Boundaries between modules.
- The responsibility of each component.

### Dependency Injection

Dependency Injection (DI) lets you provide a component with the dependencies it needs, instead of constructing them directly.

In .NET, the DI container includes three common lifetimes:

| Lifetime | Behavior |
| --- | --- |
| Transient | A new instance every time it is requested. |
| Scoped | One instance per scope, usually per HTTP request in a web application. |
| Singleton | One instance for the life of the container. |

Watch out:

- A Singleton should not depend directly on a Scoped service.
- Singleton services should be safe for concurrent use, if they are shared between operations.
- Do not register everything as Singleton for convenience.
- Understand the lifecycle of objects and resources.

**See also:** [DOTNET_DEPENDENCY_INJECTION.md](../resources/languages/dotnet/DOTNET_DEPENDENCY_INJECTION.md).

### Monolith vs microservices

A monolith is an application organized and published as a unit. It can have well-separated internal modules.

Microservices are autonomous services, usually with independent publication and operation and communication through contracts.

Microservices add complexity:

- Network communication.
- Partial failures.
- Distributed consistency.
- Observability.
- Contract versioning.
- Deployment and operation.

Starting with a modular monolith is often a sensible choice. Do not split an application into microservices without a concrete need.

### CQRS

Command Query Responsibility Segregation separates operations that change state (commands) from operations that query state (queries).

It is not mandatory in every application. It can add complexity and should be used when the separation brings clear benefits.

**See also:** [ARCHITECTURE.md](../resources/architecture/ARCHITECTURE.md), [SYSTEM_DESIGN.md](../resources/architecture/SYSTEM_DESIGN.md).

---

## Databases and SQL

### Relational concepts

Know:

- Tables, rows, and columns.
- Primary keys.
- Foreign keys.
- Constraints.
- 1:1, 1:N, and N:N relationships.
- Normalization.
- Referential integrity.
- Data types.

### Fundamental SQL

It is important to be able to write SQL without depending exclusively on an ORM.

```sql
SELECT
    d.Name,
    t.Name AS TeamName
FROM Driver AS d
INNER JOIN Team AS t
    ON t.Id = d.TeamId
WHERE d.IsActive = 1
ORDER BY d.Name;
```

Study:

- `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
- `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`.
- `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`.
- Subqueries.
- CTEs.
- Aggregate functions.
- `NULL` and `IS NULL`.
- `UNION` and `UNION ALL`.

### Indexes

An index can speed up lookups and sorts, but it takes space and adds work to write operations.

Know:

- Simple and composite indexes.
- Selectivity.
- Unique indexes.
- Clustered and non-clustered indexes, depending on the engine.
- Execution plans.

Do not create indexes indiscriminately. Analyze the queries and the execution plan.

### Transactions

A transaction groups operations that must respect a unit of consistency.

ACID:

- Atomicity.
- Consistency.
- Isolation.
- Durability.

Know isolation levels, locks, deadlocks, and write concurrency.

### SQL injection

Never concatenate user-supplied values directly into a SQL statement.

Use parameters:

```csharp
using var command = connection.CreateCommand();
command.CommandText = "SELECT * FROM Users WHERE Id = $id";
command.Parameters.AddWithValue("$id", userId);
```

Parameters protect values. Table names, columns, and dynamic sort directions require whitelist validation, since they usually cannot be treated as value parameters.

**See also:** [SQLITE.md](../resources/databases/SQLITE.md).

---

## Entity Framework Core

### What is EF Core?

Entity Framework Core is an ORM (*Object-Relational Mapper*) that lets you work with relational databases through .NET objects.

It does not remove the need to know SQL.

### Main concepts

- `DbContext`.
- `DbSet<T>`.
- Entities.
- Model configuration.
- Fluent API.
- Data Annotations.
- Migrations.
- Tracking and No Tracking.
- Relationships.
- Eager, explicit, and lazy loading.
- Transactions.
- Concurrency tokens.

### Example

```csharp
public class AppDbContext : DbContext
{
    public DbSet<User> Users => Set<User>();

    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }
}
```

Query:

```csharp
var users = await dbContext.Users
    .AsNoTracking()
    .Where(user => user.IsActive)
    .OrderBy(user => user.Name)
    .ToListAsync(cancellationToken);
```

### Common problems

#### N+1 queries

Occurs when an initial query is followed by many additional queries, often when accessing entity relationships.

Inspect the generated SQL and choose an appropriate loading strategy.

#### Unnecessary tracking

For read-only queries, `AsNoTracking()` can reduce overhead.

#### Premature materialization

Calling `ToList()` too early can transfer more data than necessary and prevent later filters from running in the database.

#### Inefficient queries

Project only the columns you need, paginate results, and analyze the generated SQL.

### Migrations

Migrations let you evolve the database schema over time.

Best practices:

- Review the generated code.
- Test updates on a representative database.
- Be careful with destructive changes.
- Do not assume a migration is automatically safe for production.
- Define a backup and recovery strategy.

**See also:** [EF_CORE.md](../resources/languages/dotnet/EF_CORE.md).

---

## Web, HTTP and APIs

### How the web works

A client sends an HTTP request to a server. The server processes the request and returns a response.

Know:

- Client and server.
- DNS.
- TCP and TLS.
- URLs.
- Headers.
- Cookies.
- Query strings.
- Request body and response body.
- JSON.
- CORS.

### HTTP methods

| Method | Usual intent |
| --- | --- |
| GET | Retrieve a resource. |
| POST | Submit data or create/process a resource. |
| PUT | Replace a resource representation. |
| PATCH | Partially change a resource. |
| DELETE | Remove a resource. |

Also know the idempotency and safety of HTTP methods. The exact semantics should be respected in the API design.

### Status codes

| Code | Meaning |
| --- | --- |
| 200 | OK. |
| 201 | Created. |
| 202 | Accepted. |
| 204 | No Content. |
| 400 | Bad Request. |
| 401 | Unauthorized: missing valid authentication. |
| 403 | Forbidden: access is not allowed. |
| 404 | Not Found. |
| 409 | Conflict. |
| 422 | Unprocessable Content, when adopted by the API. |
| 429 | Too Many Requests. |
| 500 | Internal Server Error. |
| 502 | Bad Gateway. |
| 503 | Service Unavailable. |

Do not always return `200 OK`, even when an error occurred.

### REST

REST is an architectural style for distributed systems. A REST API should model resources and respect HTTP semantics.

Example:

```text
GET    /api/drivers
GET    /api/drivers/42
POST   /api/drivers
PUT    /api/drivers/42
PATCH  /api/drivers/42
DELETE /api/drivers/42
```

Best practices:

- Consistent URLs.
- Appropriate status codes.
- Input validation.
- Pagination for large collections.
- Versioning when necessary.
- Documented contracts.
- Consistent error responses.
- Appropriate authentication and authorization.

**See also:** [API_DESIGN.md](../resources/web/API_DESIGN.md).

---

## ASP.NET Core

### What is it?

ASP.NET Core is the .NET framework for building web applications, APIs, and HTTP services.

### Fundamental concepts

- `Program.cs`.
- Host and configuration.
- Dependency Injection.
- Middleware pipeline.
- Routing.
- Controllers.
- Minimal APIs.
- Model binding.
- Validation.
- Filters.
- Configuration.
- Logging.
- Authentication and Authorization.
- Health checks.
- OpenAPI.

### Middleware

Middleware are components executed in the HTTP pipeline.

They can:

- Inspect requests.
- Change responses.
- Run logic before and after the next middleware.
- Terminate the pipeline.

Order matters. For example, authentication and authorization should be positioned correctly relative to routing and the other components.

### Controllers vs Minimal APIs

Both let you build HTTP APIs.

- Controllers offer a familiar structure, conventions, and built-in features.
- Minimal APIs let you define endpoints with less explicit structure.

The choice depends on the size, organization, conventions, and needs of the application. There is no universal rule that one option is always better.

### Configuration and secrets

Use external configuration for values that vary per environment.

Know:

- `appsettings.json`.
- `appsettings.Development.json`.
- Environment variables.
- User Secrets in development.
- Secret stores in production.

Do not place passwords, API keys, or sensitive connection strings in the repository.

**See also:** [DOTNET.md](../resources/languages/dotnet/DOTNET.md), [DOTNET_DEPENDENCY_INJECTION.md](../resources/languages/dotnet/DOTNET_DEPENDENCY_INJECTION.md).

---

## Security

Security is not a feature to add at the end. It should be part of the design and implementation of the application.

### Authentication vs Authorization

- **Authentication:** determine who the user is.
- **Authorization:** determine what that user can do.

### Concepts to know

- Password hashing.
- Salts.
- Sessions.
- Secure cookies.
- JWT.
- OAuth 2.0.
- OpenID Connect.
- Role-based authorization.
- Claims-based authorization.
- HTTPS and TLS.
- CORS.
- CSRF.
- XSS.
- SQL injection.
- Rate limiting.
- Secret management.

JWT is not, by itself, a complete authentication system. It is a token format. Using it requires correct decisions about issuance, validation, expiration, storage, and revocation.

### Basic practices

- Validate all input data.
- Apply authorization on the server.
- Do not trust data sent by the client.
- Use HTTPS.
- Store passwords with algorithms designed for password hashing.
- Do not log tokens or passwords.
- Keep dependencies up to date.
- Apply the principle of least privilege.
- Do not expose stack traces in public responses.
- Review dependency vulnerabilities.

**See also:** [SECURITY.md](../resources/security/SECURITY.md).

---

## Testing and quality

### Types of tests

| Type | Goal |
| --- | --- |
| Unit test | Test a unit of behavior in isolation. |
| Integration test | Test the interaction between real or integrated components. |
| End-to-end test | Test a complete flow from the user's or external system's point of view. |
| Contract test | Verify contracts between services or components. |
| Performance test | Measure behavior under a given load. |

### AAA

A common pattern for organizing tests:

1. Arrange: prepare data and dependencies.
2. Act: execute the operation.
3. Assert: verify the result.

```csharp
[Fact]
public void Add_ShouldReturnCorrectTotal()
{
    // Arrange
    var calculator = new Calculator();

    // Act
    var result = calculator.Add(2, 3);

    // Assert
    Assert.Equal(5, result);
}
```

### What to test?

Test relevant behavior:

- Normal cases.
- Boundaries.
- Invalid data.
- Null values, when applicable.
- External failures.
- Business rules.
- Permissions.
- Concurrency, when relevant.

Avoid tests that only repeat the implementation. A test should protect the expected behavior.

### Test doubles

- Dummy.
- Stub.
- Fake.
- Mock.

Do not mock everything. In integration tests, use real dependencies or controlled environments when that produces more reliable results.

### .NET tools

Know at least one framework:

- xUnit.
- NUnit.
- MSTest.

Also know `dotnet test`, code coverage, and integration tests with `WebApplicationFactory`, when applicable.

**See also:** [TESTING.md](../resources/languages/dotnet/TESTING.md).

---

## Git and GitHub

### Concepts

- Repository.
- Working tree.
- Staging area.
- Commit.
- Branch.
- Merge.
- Rebase.
- Remote.
- Pull and push.
- Pull request.
- Merge conflict.
- `.gitignore`.

### Essential commands

```bash
git status
git add .
git commit -m "Add driver validation"
git log --oneline
git switch -c feature/driver-validation
git pull
git push
git diff
```

Understand the effect of each command before running it, especially for operations that rewrite history or discard changes.

### Commits

A good commit:

- Represents a coherent change.
- Has a clear message.
- Avoids mixing unrelated fixes.
- Does not include generated files or secrets.
- Lets others understand the intent of the change.

### Pull requests

A pull request should explain:

- What changed.
- Why it changed.
- How it was tested.
- Whether there are limitations or risks.
- Whether there are configuration or database changes.

Code should be reviewed by other people. A review is not just looking for syntax errors: it is evaluating behavior, readability, security, and maintenance.

**See also:** [GIT.md](../resources/practices/GIT.md), [CODE_REVIEW.md](../resources/practices/CODE_REVIEW.md).

---

## Debugging and diagnostics

Debugging is one of the most important skills in real work.

### Diagnostic process

1. Reproduce the problem.
2. Identify the expected behavior.
3. Identify the observed behavior.
4. Collect error messages, logs, and context.
5. Form a hypothesis.
6. Test the hypothesis with the smallest possible change.
7. Fix the cause, not just the symptom.
8. Create or update tests.
9. Confirm that no regressions were introduced.

### Tools

- Breakpoints.
- Step Into, Step Over, and Step Out.
- Watch and Locals.
- Call Stack.
- Exception settings.
- Debug and Release configurations.
- Logs.
- Profiler.
- `dotnet-counters`.
- `dotnet-trace`.
- `dotnet-dump`.

### Reading errors

When an exception appears:

- Identify the type.
- Read the full message.
- Find the first line of the application in the stack trace.
- Understand which arguments and state led to the error.
- Distinguish the origin of the exception from the places where it was propagated.

Do not assume that the last line of the stack trace is necessarily the cause of the problem.

---

## Performance and memory

### Fundamental principle

Do not optimize based on assumptions. Measure, identify the bottleneck, and only then change the code.

### Concepts

- CPU-bound vs I/O-bound.
- Latency and throughput.
- Memory allocations.
- Garbage Collection.
- LOH (Large Object Heap).
- Boxing and unboxing.
- Caching.
- Batching.
- Connection pooling.
- Algorithms and complexity.

### Garbage Collection

.NET manages a large part of memory automatically.

Know:

- Stack and heap, without oversimplifying.
- Managed objects.
- References and reachability.
- Generational GC.
- IDisposable and IAsyncDisposable.
- Unmanaged resources.
- `using` and `await using`.

The Garbage Collector does not remove the need to release resources such as files, sockets, and database connections.

### Database performance

Many applications are limited by the database or the network, not by C# code.

Investigate:

- Number of queries.
- Indexes.
- Amount of data transferred.
- Pagination.
- N+1 queries.
- Locks and contention.
- Execution plans.

---

## Docker, CI/CD and cloud

### Containers

A container packages an application and the dependencies needed to run it in a consistent environment.

Know:

- Images and containers.
- Dockerfile.
- Volumes.
- Networks.
- Environment variables.
- Ports.
- Docker Compose.
- Multi-stage builds.

Containers are not full virtual machines. They share the host operating system kernel, although the details vary by platform.

### CI/CD

- **Continuous Integration:** integrate changes frequently and validate them automatically through builds and tests.
- **Continuous Delivery:** keep the software in a state where it can be delivered.
- **Continuous Deployment:** automatically publish changes that pass the defined checks.

A basic pipeline can run:

1. Restore.
2. Build.
3. Tests.
4. Static analysis.
5. Artifact publishing.

### Cloud

Know the concepts regardless of the provider:

- Compute.
- Storage.
- Networking.
- Managed databases.
- Identity.
- Secrets.
- Monitoring.
- Scaling.
- Availability zones.
- Backups.

Common platforms: Azure, AWS, and Google Cloud.

For a .NET programmer, Azure is a natural platform to explore, but it is not mandatory to choose Azure to learn cloud concepts.

### Deployment

Know how to distinguish:

- Development.
- Test.
- Staging.
- Production.

A release should consider configuration, secrets, migrations, backups, logs, health checks, and a recovery plan.

**See also:** [DEVOPS.md](../resources/practices/DEVOPS.md).

---

## Logging and observability

### Logging

Logs help you understand what happened in an application.

In .NET, know `ILogger<T>` and the levels:

- Trace.
- Debug.
- Information.
- Warning.
- Error.
- Critical.

Prefer structured logging:

```csharp
logger.LogInformation(
    "Order {OrderId} was created for customer {CustomerId}",
    orderId,
    customerId);
```

Do not log passwords, tokens, unnecessary personal data, or confidential information.

### Observability

The three best-known pillars:

- **Logs:** events and context.
- **Metrics:** aggregated measurements over time.
- **Traces:** the path of a request through components and services.

OpenTelemetry is an open framework and ecosystem for instrumentation and telemetry collection.

It is especially relevant in distributed applications, but the diagnostic concepts are useful in any application.

---

## Artificial intelligence in development

AI can accelerate learning, research, and implementation. It does not replace the technical responsibility of whoever ships the code.

### Useful uses

- Explaining unknown code.
- Comparing approaches.
- Generating minimal examples.
- Helping to interpret errors.
- Suggesting tests.
- Reviewing code.
- Creating initial documentation.
- Exploring APIs and libraries.
- Identifying hypotheses to investigate.

### Risks

- Plausible but incorrect code.
- APIs that do not exist or are outdated.
- Vulnerabilities.
- Unnecessary complexity.
- Dependency without understanding.
- Tests that only confirm the wrong implementation.
- Exposure of code, credentials, or confidential data.

### Rules of use

1. Do not accept code you cannot explain.
2. Confirm APIs in the documentation for the version you use.
3. Compile and run the code.
4. Create or run tests.
5. Review security and error handling.
6. Do not send secrets or confidential data to unauthorized tools.
7. Ask the AI to state its assumptions and uncertainties.
8. Treat suggestions as hypotheses, not as facts.

### MCP and tools

Model Context Protocol (MCP) is a protocol that lets AI applications interact with tools and context sources.

It is useful to know its purpose, but it is not a prerequisite for being a good .NET programmer.

**See also:** [START_HERE.md](./START_HERE.md).

---

## Professional work and collaboration

### Reading existing code

A large part of a developer's work is understanding and changing code that already exists.

Practice:

- Following the flow of execution.
- Identifying entry points.
- Finding dependencies.
- Understanding contracts.
- Locating tests.
- Identifying configuration.
- Following an operation from the interface to the database.
- Understanding side effects.

### Making changes safely

Before changing:

- Understand the problem.
- Locate the origin.
- Check existing behaviors.
- Identify consumers of the functionality.
- Assess compatibility.

After changing:

- Review the diff.
- Compile.
- Run tests.
- Test manually when necessary.
- Update documentation.
- Confirm that no regressions were introduced.

### Technical communication

Good communication describes:

- Context.
- Problem.
- Expected behavior.
- Observed behavior.
- What was already investigated.
- Evidence.
- Proposed next step.

Saying "it does not work" is not useful. Explaining the error, the steps to reproduce it, and the expected result lets another person help.

### Estimates and uncertainty

Do not promise estimates without understanding the work.

When there is uncertainty:

- Divide the work into parts.
- Identify dependencies.
- Investigate the unknown first.
- Communicate risks.
- Update the estimate when new facts appear.

---

## Preparing for the first job

### What is expected of a Junior Developer?

Expectations vary between companies, but a junior should aim to demonstrate that they can:

- Write readable code.
- Understand fundamental concepts.
- Learn tools and technologies.
- Investigate errors.
- Ask for help with context.
- Receive feedback.
- Work with Git.
- Create and run basic tests.
- Understand existing code.
- Recognize when they do not know something.
- Explain decisions and limitations.

It is not expected that a recent graduate can design large-scale distributed systems alone or master every technology in a job posting.

### What to study first for a junior .NET position?

High priority:

1. C# and OOP.
2. Collections, Generics, and LINQ.
3. Async/await and error handling.
4. SQL and relational databases.
5. ASP.NET Core and REST APIs.
6. Entity Framework Core or data access with SQL.
7. Git.
8. Unit and integration testing.
9. Debugging.
10. HTTP, authentication, and basic security.

Next priority:

- Docker.
- CI/CD.
- Cloud.
- Logging and observability.
- More advanced architecture and design patterns.

Technologies such as Blazor, Native AOT, microservices, MCP, and OpenTelemetry should be explored according to the projects and roles you are targeting, not out of obligation.

### Portfolio projects

A portfolio project should demonstrate the ability to solve a problem, not just accumulate technologies.

A good project can include:

- A well-defined problem and goal.
- A clear [README](../resources/practices/PROJECT_DOCUMENTATION.md).
- An explained architecture.
- Organized code.
- Data persistence.
- Validation.
- Error handling.
- Tests.
- Instructions to run it.
- Demo data, when appropriate.
- Screenshots or a demonstration.
- Known limitations and future improvements.

It is better to have two well-explained, working projects than ten incomplete repositories.

### How to explain a project in an interview

Prepare answers for:

- What problem does it solve?
- What architectural decisions did you make?
- Why did you choose this technology?
- How did you model the data?
- How did you handle errors?
- What tests did you create?
- What was the hardest technical problem?
- What would you do differently?
- What limitations do you know?

Do not present AI-generated code as if it were a decision you understand when you cannot explain how it works.

### When you do not know the answer

A professional answer can be:

> I have not worked directly with that technology. I know the general concept, but I do not want to invent an answer. I would explain how I would investigate the problem and which documentation or tools I would consult.

It is better to show honesty and reasoning ability than to fake mastery.

**See also:** [DOTNET_INTERVIEW.md](../resources/career/DOTNET_INTERVIEW.md), [NODEJS_INTERVIEW.md](../resources/career/NODEJS_INTERVIEW.md), [PROJECTS.md](../resources/career/PROJECTS.md).

---

## Glossary

| Term | Short explanation |
| --- | --- |
| API | Interface that allows communication between components or systems. |
| ORM | Tool that maps objects to relational structures. |
| SDK | Set of tools for developing for a platform. |
| Runtime | Environment that runs an application. |
| Framework | Software structure that provides conventions and features. |
| Library | Reusable code called by the application. |
| Dependency | Component that another component needs. |
| DI | Technique for providing dependencies to components. |
| DTO | Object used to carry data across boundaries. |
| Entity | Object that represents a domain entity or a persistent row, depending on the context. |
| Middleware | Component of an HTTP processing pipeline. |
| Endpoint | Entry point of an operation in an API. |
| Serialization | Conversion of objects to a representation format. |
| Deserialization | Conversion of a representation to objects. |
| Migration | Versioned change to the database schema. |
| Transaction | Set of operations treated as a unit of consistency. |
| Mock | Test object that simulates behavior and allows verifying interactions. |
| Refactoring | Changing internal structure without changing observable behavior. |
| Regression | Error introduced into functionality that previously worked. |
| Technical debt | Future cost created by technical decisions that make changes harder. |
| CI/CD | Continuous integration and delivery/deployment practices. |
| Observability | Ability to understand the internal state of a system through its signals. |
| Scalability | Ability to handle growing load. |
| Idempotency | Property whereby repeating an operation produces the same final effect. |
| Race condition | Result that depends on the order or timing of concurrent operations. |
| Deadlock | Situation in which operations are blocked waiting for each other. |
| Latency | Time an operation takes to produce a response. |
| Throughput | Amount of work processed per unit of time. |

---

## Suggested learning plan

This plan is a reference sequence, not a mandatory calendar. Adjust it to your current knowledge, the roles you are targeting, and the time you have.

### Stage 1 — Fundamentals

- [ ] Basic and intermediate C#.
- [ ] OOP and interfaces.
- [ ] Collections and Generics.
- [ ] LINQ.
- [ ] Exceptions and Nullable Reference Types.
- [ ] Async/await.
- [ ] Basic Git.
- [ ] Debugging.

**Expected outcome:** be able to develop a small application in C#, organize the code, and investigate common errors.

### Stage 2 — Data and persistence

- [ ] SQL.
- [ ] Relational modeling.
- [ ] Joins and aggregations.
- [ ] Indexes and transactions.
- [ ] EF Core.
- [ ] Migrations.
- [ ] Handling persistence errors.

**Expected outcome:** be able to model data, persist information, and explain the queries that are executed.

### Stage 3 — Backend

- [ ] HTTP.
- [ ] REST.
- [ ] ASP.NET Core.
- [ ] Controllers or Minimal APIs.
- [ ] Dependency Injection.
- [ ] Middleware.
- [ ] Validation.
- [ ] Authentication and Authorization.
- [ ] OpenAPI.

**Expected outcome:** develop a working, documented API with persistence.

### Stage 4 — Professional quality

- [ ] Unit testing.
- [ ] Integration testing.
- [ ] Logging.
- [ ] Basic security.
- [ ] Configuration per environment.
- [ ] Git branches and pull requests.
- [ ] README and documentation.
- [ ] Code review.

**Expected outcome:** demonstrate that the application is testable, understandable, and ready for maintenance.

### Stage 5 — Delivery and specialization

- [ ] Docker.
- [ ] CI/CD.
- [ ] Deployment.
- [ ] Cloud fundamentals.
- [ ] Monitoring.
- [ ] Performance.
- [ ] A specialization aligned with the roles you are targeting.

**Expected outcome:** run and deliver the application in an environment different from the development machine.

### Criteria to advance

You do not need to master every topic. Advance when you can:

1. Explain the concept in your own words.
2. Apply it in an example without copying a tutorial in full.
3. Identify common errors.
4. Consult documentation to resolve doubts.
5. Justify the choice in a concrete situation.

---

## Official sources and documentation

Official documentation should be the main reference for confirming APIs, versions, configurations, and recommendations.

### .NET and C#

- [.NET Documentation](https://learn.microsoft.com/dotnet/)
- [C# Documentation](https://learn.microsoft.com/dotnet/csharp/)
- [.NET API Browser](https://learn.microsoft.com/dotnet/api/)
- [.NET What's New](https://learn.microsoft.com/dotnet/core/whats-new/)
- [.NET Support Policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)

### ASP.NET Core and data

- [ASP.NET Core Documentation](https://learn.microsoft.com/aspnet/core/)
- [Entity Framework Core Documentation](https://learn.microsoft.com/ef/core/)
- [SQL Server Documentation](https://learn.microsoft.com/sql/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

### Testing and tools

- [Microsoft Testing Documentation](https://learn.microsoft.com/dotnet/core/testing/)
- [xUnit](https://xunit.net/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [Docker Documentation](https://docs.docker.com/)

### Web and security

- [MDN Web Docs](https://developer.mozilla.org/)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/index.html)

### Cloud and observability

- [Microsoft Azure Documentation](https://learn.microsoft.com/azure/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

---

## See also

- [START_HERE.md](./START_HERE.md) — how to use this library and how to investigate a problem.
- [LEARNING.md](../resources/career/LEARNING.md) — roadmaps and learning resources.
- [meta/DOCUMENTATION_PRINCIPLES.md](../meta/DOCUMENTATION_PRINCIPLES.md) — how the repository documents itself.
