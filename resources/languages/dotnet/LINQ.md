---
title: LINQ pitfalls
description: Common LINQ patterns that cost more than they appear and how to write them correctly.
category: languages
tags:
  - csharp
  - linq
  - dotnet
  - performance
level: beginner
prerequisites:
  - C# collections
  - Lambda expressions
applies_to: csharp >= 3
last_reviewed: 2026-12-20
sources:
  - Microsoft Learn, Enumerable.Any method
  - Microsoft Learn, Enumerable.ThenBy method
  - Microsoft Learn, Enumerable.Count method
---

# LINQ pitfalls

LINQ favors readability, but some equivalent expressions have very different cost. This document covers four common patterns in C#. Database-specific problems such as N+1 queries, tracking, and provider translation are covered in [EF_CORE.md](./EF_CORE.md).

## Use Any() instead of Count() > 0

`Count()` returns the number of elements. `Any()` only answers whether at least one exists. The cost depends on the source:

- For an `IQueryable`, `Count()` translates to `COUNT(*)` and can make the database scan every matching row. `Any()` translates to `EXISTS` and can stop at the first match.
- For an in-memory iterator that is not a collection, `Count()` enumerates every element, while `Any()` stops at the first.
- For a collection such as `List<T>`, `Count()` is already O(1). `Any()` is still clearer about the intent.

```csharp
// Works, but communicates a count when only existence matters.
if (users.Count() > 0)
{
    // ...
}

// States the intent and can stop at the first match.
if (users.Any())
{
    // ...
}
```

With a predicate, prefer `Any(predicate)` over `Where(predicate).Any()`. Both are correct, but the first makes the intent explicit and avoids an extra iterator.

```csharp
if (users.Any(user => user.IsActive))
{
    // ...
}
```

## Pass the predicate to FirstOrDefault

`Where(predicate).FirstOrDefault()` and `FirstOrDefault(predicate)` produce the same result. The second form is shorter and reads as a single operation.

```csharp
// More verbose.
var user = users
    .Where(user => user.Id == id)
    .FirstOrDefault();

// Equivalent and more direct.
var user = users.FirstOrDefault(user => user.Id == id);
```

Use `FirstOrDefault` when no match is a valid outcome. Use `First` when a missing element is an error, and `Single` or `SingleOrDefault` when the contract requires at most one match.

## Filter before materializing

`ToList()` executes the query and copies the results into memory. Any `Where` or `OrderBy` applied after it runs in memory, over the whole result set.

```csharp
// Wrong: brings every user to memory, then filters.
var activeUsers = users
    .ToList()
    .Where(user => user.IsActive)
    .ToList();

// Correct: filters first, then materializes.
var activeUsers = users
    .Where(user => user.IsActive)
    .ToList();
```

Keep the query as `IEnumerable<T>` or `IQueryable<T>` until you need the results. With a provider such as EF Core, the order decides whether the filter runs in the database or in the application.

## Use ThenBy for a second ordering

`OrderBy` starts a new primary ordering. Calling it twice means the second call becomes the primary sort, and the first only acts as a tiebreaker for equal values of the second key. That is rarely what the code intends.

```csharp
// Wrong: orders by Age, then reorders the result by Name.
var sorted = users
    .OrderBy(user => user.Age)
    .OrderBy(user => user.Name);

// Correct: orders by Age, then by Name inside each age group.
var sorted = users
    .OrderBy(user => user.Age)
    .ThenBy(user => user.Name);
```

The wrong version compiles and runs, which is why the mistake survives review. Only the resulting order reveals it.

## See also

- [EF_CORE.md](./EF_CORE.md) - database query pitfalls, including N+1 and tracking
- [SOFTWARE_DEVELOPMENT_PATH.md](../../../guides/SOFTWARE_DEVELOPMENT_PATH.md) - where LINQ fits in the learning path
