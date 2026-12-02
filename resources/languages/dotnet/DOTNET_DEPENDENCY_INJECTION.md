# 🚀 Dependency Injection (DI) Guide for .NET Developers

Dependency Injection is one of the most important concepts in ASP.NET Core. However, knowing what the acronym means is not enough to demonstrate real-world experience.

Below are 30 interview questions organized by three experience levels.

---

## 🟢 Junior (0–2 Years)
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

## 🟠 Mid-Level (2–5 Years)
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

## 🔵 Senior (5+ Years)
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

## 💡 Interview Tip

Don't just ask candidates to explain service lifetimes. Give them a practical scenario:

> *"What happens when a Singleton service depends on a Scoped service, and how would you fix it?"*

The explanation often reveals more about the candidate than memorized definitions.

---
*Based on the original DI cheatsheet for .NET.*
