---
title: Class vs Record vs Struct in C#
description: How class, record and struct differ in semantics and when each one is the right choice.
category: languages
tags:
  - csharp
  - dotnet
  - types
  - immutability
level: intermediate
prerequisites:
  - C# basics
applies_to: csharp >= 9
last_reviewed: 2027-01-02
sources:
  - Microsoft Learn, Records (C# reference)
  - Microsoft Learn, Structs (C# programming guide)
---

# Class vs record vs struct in C#

`class`, `record` and `struct` look almost the same at the declaration site. They behave very differently once data starts moving around the application, because they differ in three independent choices: reference vs value semantics, identity vs value equality, and mutability.

## Core concepts

### class

- Reference type: two variables can point at the same object.
- Equality checks identity by default, not the values inside.
- Best for entities with behavior, lifecycle and identity (a `User`, an `Order`, a `DbContext`).
- A change made through one reference is visible through every other reference to the same object.

### record

- Value-based equality: two records with the same data are equal.
- Positional syntax and init-only properties make immutability the easy path.
- `with` expressions create a modified copy instead of changing the original.
- Best for data that moves between layers: DTOs, API requests and responses, events, messages.

### struct

- Value type: copied on assignment and when passed by value.
- Can avoid heap allocations for small, short-lived data.
- Large or mutable structs get copied silently and cause confusing bugs.
- Best for small values: coordinates, ranges, a price with a currency.

`record struct` also exists, combining value-type storage with value equality.

## How to choose

The defaults that cover most cases:

- **class** for things with identity and behavior.
- **record** for data that crosses a boundary (API, queue, cache) or that benefits from value equality.
- **struct** only when it is small, immutable and the allocation saving is measured, not assumed.

The reasoning generalizes beyond C#: the real decision is whether the type has identity (class), is an immutable value (record), or is a tiny performance-critical value (struct). Language features like `record` just make the second option cheap to write.

## Common mistakes and anti-patterns

- **class for everything, then hand-written `Equals`/`GetHashCode` on DTOs.** A `record` gives value equality in one line.
- **Big mutable structs.** A change "doesn't stick" because it modified a copy. Keep structs small and immutable, or use a class.
- **Sharing a mutable class where a value was expected.** Two references to the same object mean a change in one place is visible everywhere.

## Best practices

- Prefer `init` properties or `with` expressions over public setters on data types. Immutability removes a whole class of aliasing bugs.
- Do not pick `struct` for performance without measuring. Modern .NET allocates short-lived objects cheaply; the copy cost of a large struct often exceeds the allocation it saves.
- Keep records out of hot mutation paths. If the object changes constantly, the copy-on-write model fights you; a class is the honest choice.

## See also

- [UNION_TYPES.md](./UNION_TYPES.md): union types in C# 15
- [DOTNET.md](./DOTNET.md): .NET roadmap and performance notes
