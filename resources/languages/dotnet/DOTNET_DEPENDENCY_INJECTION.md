# Dependency Injection (DI) Guide for .NET Developers

Dependency Injection is one of the most important concepts in ASP.NET Core. However, knowing what the acronym means is not enough to demonstrate real-world experience.

Below are 30 interview questions organized by three experience levels. The final section explains service lifetimes and captive dependencies in practice.

---

## Junior (0-2 Years)
**Focus:** Fundamentals, registration, lifetimes, and usage.

1. What is Dependency Injection (DI)?
2. What are the benefits of using DI?
3. What are the different types of DI?
4. What are Service Lifetimes in .NET (Transient, Scoped, Singleton)?
5. How do you register and resolve a dependency in .NET Core?
6. What is the role of `IServiceCollection` and `IServiceProvider`?
7. How do you inject dependencies into a controller or service?
8. What is the difference between DI and the Service Locator pattern?
9. What is constructor injection and why is it usually preferred?
10. How do you test a class that uses DI?

---

## Mid-Level (2-5 Years)
**Focus:** Design, patterns, configuration, and real-world usage.

1. How do you choose the correct lifetime for a service (Transient, Scoped, Singleton)?
2. How do you register multiple implementations of the same interface?
3. What is Keyed / Named DI and when should you use it (e.g., .NET 8 Keyed Services)?
4. How do you handle optional dependencies in DI?
5. How do you inject configuration (`IOptions`, `IOptionsMonitor`) using DI?
6. How do you use DI with `HttpClient` (`IHttpClientFactory`)?
7. How do you avoid a circular dependency?
8. How do you design and register open generic services (e.g., `IRepository<T>`)?
9. How do you manage disposable dependencies (`IDisposable` / `IAsyncDisposable`)?
10. How do you structure DI for a modular or layered application?

---

## Senior (5+ Years)
**Focus:** Architecture, scalability, performance, and advanced scenarios.

1. How do you design a clean, maintainable DI configuration for a large application?
2. How do you use DI to support extensibility (e.g., plugin/strategy pattern, feature toggles)?
3. How do you handle cross-cutting concerns (logging, metrics, caching, resilience) using DI?
4. How do you integrate third-party libraries (e.g., MediatR, AutoMapper, Polly) via DI?
5. How do you design DI for microservices and distributed systems?
6. What are the performance considerations and trade-offs (pros and cons) of DI?
7. How do you manage DI in background services / hosted services?
8. How do you handle multi-tenant scenarios using DI?
9. How do you refactor a tightly coupled system to use DI effectively?
10. What are common DI anti-patterns and how do you avoid them?

---

## Service lifetimes in practice

The container offers three lifetimes:

| Lifetime | Instance | Typical use |
|---|---|---|
| Transient | A new instance every time it is resolved | Lightweight, stateless services |
| Scoped | One instance per scope, usually one HTTP request | `DbContext`, request-scoped state |
| Singleton | One instance for the container lifetime | Configuration, caches, stateless shared services |

`AddDbContext` registers `DbContext` as Scoped by default.

### Captive dependency

A captive dependency occurs when a longer-lived service captures a shorter-lived one. The classic case is a Singleton that depends on a Scoped service:

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

// Wrong: the Singleton keeps the Scoped DbContext alive for the container lifetime.
builder.Services.AddSingleton<ReportService>();
```

The Singleton is created once and holds the `AppDbContext` reference. The context is no longer disposed at the end of each request, is shared between concurrent requests, and is not thread-safe. The mistake is easy to miss because the code compiles and may work in light testing.

### Validate scopes

The default container can validate scopes. Validation is enabled by default in the Development environment. To enable it explicitly in other environments:

```csharp
builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
```

Validation catches a Singleton that resolves a Scoped service at build or resolve time. It does not catch every case, so the lifetime choice still needs review.

### Resolve a Scoped service from a Singleton

When a Singleton genuinely needs a Scoped service, create a scope explicitly with `IServiceScopeFactory`, resolve the dependency inside it, and dispose the scope when the work is done:

```csharp
public sealed class ReportService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public ReportService(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    public async Task<int> CountUsersAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopeFactory.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        return await db.Users.CountAsync(cancellationToken);
    }
}
```

Each call gets its own scope and its own `DbContext`. Do not store the resolved service in a field, or the same problem returns.

### Choosing a lifetime

- Default to Scoped for services that depend on request state or on a `DbContext`.
- Use Transient for lightweight, stateless services that should not share state.
- Use Singleton only for state that is safe to share and thread-safe, or for stateless services with no Scoped dependencies.
- Do not register everything as Singleton to reduce allocations. Lifetime is a correctness decision before a performance one.

## See also

- [EF_CORE.md](./EF_CORE.md) - `DbContext` lifetime and query performance
- [SOFTWARE_DEVELOPMENT_PATH.md](../../../guides/SOFTWARE_DEVELOPMENT_PATH.md) - dependency injection in the learning path

---

## Interview Tip

Don't just ask candidates to explain service lifetimes. Give them a practical scenario:

> *"What happens when a Singleton service depends on a Scoped service, and how would you fix it?"*

The explanation often reveals more about the candidate than memorized definitions.

---
*Based on the original DI cheatsheet for .NET.*
