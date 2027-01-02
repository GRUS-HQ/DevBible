---
title: Async/Await Pitfalls in .NET
description: Five async mistakes that pass in development and fail under production load.
category: languages
tags:
  - csharp
  - dotnet
  - async
  - aspnetcore
  - performance
level: intermediate
prerequisites:
  - C# basics
  - async/await fundamentals
applies_to: .NET / ASP.NET Core
last_reviewed: 2027-01-02
sources:
  - Microsoft Learn, Async programming in C#
  - Microsoft Learn, Cancellation in ASP.NET Core
---

# Async/await pitfalls in .NET

`async`/`await` looks simple: add `async`, add `await`, done. But some of the hardest production bugs come from code that looks fine and works in development. These five mistakes share a pattern: they are invisible in tests and appear under real traffic.

## 1. `async void` outside event handlers

An exception in an `async void` method cannot be caught by the caller and can crash the whole process. Return `Task` instead. The only legitimate use is UI event handlers, where no `Task` can be awaited by the caller.

## 2. `.Result` and `.Wait()` on async code

Blocking a thread-pool thread while it waits for async work. A few calls are harmless; a few hundred under load exhaust the thread pool and every request slows down. Await all the way up the call chain instead.

## 3. Ignoring the CancellationToken

When a client disconnects, the request is gone but the query keeps running. In ASP.NET Core, adding a `CancellationToken` parameter to the endpoint gives you one that is cancelled on disconnect. Pass it down to the database call.

## 4. Fire-and-forget `Task.Run` inside a request

`_ = Task.Run(...)` looks like a quick way to send an email in the background, but exceptions disappear silently and the scoped `DbContext` it captures may already be disposed when it runs. Put background work on a queue (for example a `Channel<T>` read by a `BackgroundService`) so it has its own scope and lifetime.

## 5. Awaiting independent calls one by one

If two calls do not depend on each other, start both and await `Task.WhenAll`. One important catch: never do this against the same `DbContext`. It is not thread-safe, so concurrent operations on one context throw or corrupt state.

## Best practices

- Async all the way down, or not at all. Mixing sync-over-async (`.Result`, `.Wait()`, `.GetAwaiter().GetResult()`) reintroduces blocking and deadlock risk.
- Treat `async void` as a code smell outside UI event handlers; make it a review blocker.
- Propagate `CancellationToken` through every layer that supports it: endpoint, service, repository, database.
- For real background work, use a hosted service or queue with its own DI scope, not `Task.Run` tied to the request lifetime.
- When parallelizing, check whether the shared resource (DbContext, HttpClient usage patterns, collections) is safe for concurrent access first.

## See also

- [TESTING.md](./TESTING.md): unit and integration testing in .NET
- [EF_CORE.md](./EF_CORE.md): EF Core pitfalls, including tracking behavior
