---
title: Error Handling in .NET
description: When to use exceptions and when to use the Result pattern for expected failures.
category: languages
tags:
  - csharp
  - dotnet
  - error-handling
  - exceptions
  - result-pattern
level: intermediate
prerequisites:
  - C# basics
applies_to: csharp / .NET
last_reviewed: 2027-01-02
sources:
  - Microsoft Learn, Exception handling (C#)
---

# Error Handling in .NET

.NET offers two main ways to signal failure, and choosing between them is a design decision, not a style preference.

## Exceptions

Exceptions are designed for truly exceptional, unexpected errors outside normal program flow. When thrown, they propagate up the call stack until an appropriate handler catches them.

- Never use exceptions for routine control flow: the cost of throwing and unwinding is high compared to a normal return.
- Best for rare failures: I/O errors, database connection issues, system-level problems.

## Result pattern

The Result pattern provides an explicit alternative for expected failures. A method returns a `Result<T>` object that encapsulates either success with a value or failure with an error. Libraries such as FluentResults or language-level support in newer C# versions implement this idea.

- Error handling becomes visible at compile time: the caller must look at the result.
- Recommended for performance-sensitive scenarios and expected failure paths.
- Best for expected failures: validation errors, parsing user input, business rule violations.

## When to use each

| Situation | Pattern |
|---|---|
| Rare, unexpected failure (I/O, connectivity, system) | Exception |
| Expected failure the caller should handle (validation, parsing, business rules) | Result |
| Both in the same flow | Hybrid: Result for domain outcomes, exceptions for infrastructure surprises |

## Common mistakes and anti-patterns

- **Throwing for validation.** A failed `int.TryParse`-style check reported as an exception pays exception cost for an everyday path. Return a Result or a bool/out parameter instead.
- **Ignoring Results.** If the API returns `Result<T>` and callers discard it, failures become silent. Enforce inspection by making the failure state part of the return type.
- **Result for everything.** Wrapping infrastructure failures (database down) in a Result forces every caller to handle cases it cannot fix. Let those propagate as exceptions to a boundary handler.

## Best practices

- Keep the boundary consistent: catch exceptions once at the application edge (middleware, top-level handler) and translate to a uniform error response.
- Inside the domain, prefer Results for outcomes the business logic branches on.
- Do not mix signals for the same failure: pick one mechanism per layer and document it.

## See also

- [API_DESIGN.md](../web/API_DESIGN.md): single error format rule for APIs
- [ASYNC_PITFALLS.md](./ASYNC_PITFALLS.md): async mistakes that hide failures
