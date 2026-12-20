---
title: Union types in C#
description: How C# 15 union types model a value that is one of a closed set of types, with exhaustive pattern matching.
category: languages
tags:
  - csharp
  - dotnet
  - union-types
  - pattern-matching
level: intermediate
prerequisites:
  - C# pattern matching
  - Switch expressions
applies_to: csharp >= 15 (.NET 11)
last_reviewed: 2026-12-20
sources:
  - Microsoft Learn, Union types (C# reference)
  - Microsoft Learn, What's new in C# 15
  - .NET Blog, Explore union types in C# 15
---

# Union types in C#

C# 15, released with .NET 11 in November 2026, adds union types. A union represents a value that is exactly one of a fixed set of case types. This document covers the declaration syntax, matching behavior, and tradeoffs. It does not cover discriminated unions in other languages such as F#.

## The problem unions solve

Before C# 15, a method that returns one of several types had imperfect options:

- `object` accepts any type, so the compiler cannot check which alternatives are valid.
- A marker interface or an abstract base class restricts the set, but anyone can implement or derive from it, so the set is never closed.
- A custom `Result<T>` type works, but every project reinvents it.

A union declares a closed set of case types. The types do not need to share a base class, and no other type can be added. The compiler uses the list to check that pattern matching handles every case.

## Declaring a union

Use the `union` keyword and list the case types:

```csharp
public record class Cat(string Name);
public record class Dog(string Name);
public record class Bird(string Name);

public union Pet(Cat, Dog, Bird);
```

A union is a type union, not a tagged or discriminated union. It composes existing types. Discriminated unions can be expressed with fresh case types or with closed hierarchies, another related C# 15 feature.

## Using a union

A union provides implicit conversions from each case type:

```csharp
Pet pet = new Dog("Rex");
```

A `switch` expression over a union is exhaustive when it covers every case type. No `default` arm is required:

```csharp
string name = pet switch
{
    Dog dog => dog.Name,
    Cat cat => cat.Name,
    Bird bird => bird.Name,
};
```

If a case is missing, the compiler reports that the switch expression is not exhaustive. This turns a runtime surprise into a compile-time check.

## Example: a result or an error

A common use case is returning either a success value or an error without exceptions:

```csharp
public record class User(int Id, string Name);
public record class Error(string Message);

public union Result(User, Error);

public static class UserService
{
    public static Result GetUser(int id)
    {
        if (id <= 0)
        {
            return new Error("Invalid id");
        }

        return new User(id, "Test");
    }
}
```

The caller must handle both alternatives:

```csharp
var message = GetUser(id) switch
{
    User user => $"User {user.Name}",
    Error error => $"Error: {error.Message}",
};
```

Union declarations can also be generic. A generic `Result<T>` union is possible when the success type varies between operations.

## Behavior and tradeoffs

- **Storage:** a union declaration compiles to a struct that stores its content in a single object reference. Value-type case types are boxed on entry. This keeps the union compact but allocates for value types.
- **Matching:** patterns applied to a union are matched against its contained value; the compiler unwraps the union.
- **Nullability:** the compiler tracks the null state of the union content.
- **Closure:** the set of case types is fixed at the declaration. Adding a new alternative requires updating every exhaustive switch, which is the intended safety property.

## When to use a union

Use a union when a value must be one of a fixed set of alternatives and the caller should handle all of them:

- Result-or-error returns where failure is an expected outcome.
- Message or command dispatch over a closed set of types.
- Replacing a marker interface or abstract base class that exists only to group types for pattern matching.

Do not replace exceptions with unions for truly exceptional conditions. Exceptions remain appropriate for programming errors and unexpected failures. Unions fit expected alternatives that the caller must handle.

Before C# 15, the usual alternatives were a custom `Result<T>` type, a library such as OneOf, marker interfaces, or exceptions. A union removes most of the boilerplate, but it does not make error handling free: the caller still has to decide what to do with each case.

## Further reading

- [Union types - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union)
- [What's new in C# 15](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)
- [Explore union types in C# 15](https://devblogs.microsoft.com/dotnet/csharp-15-union-types)

## See also

- [DOTNET.md](./DOTNET.md) - .NET roadmap and learning path
- [SOFTWARE_DEVELOPMENT_PATH.md](../../../guides/SOFTWARE_DEVELOPMENT_PATH.md) - modern C# features in the learning path
