---
title: Start Here
description: How to use DevBible, how to investigate a problem, and how to ask an AI for help.
category: career
tags:
  - orientation
  - how-to
  - debugging
  - ai
level: all
prerequisites: []
applies_to: repository
last_reviewed: 2026-12-02
sources: []
---

# Start Here

DevBible is a practical knowledge base for learning, consulting, and applying software development concepts.

> **Main focus:** C#, .NET, and backend development.
>
> **Scope:** cross-cutting concepts that also apply to other languages, platforms, and areas of software engineering.
>
> **Target audience:** students, recent graduates, junior programmers, and developers who need to review concepts or investigate problems.
>
> **Goal:** explain not only *what* a technology does, but also *when*, *why*, and *how* to use it, the trade-offs involved, and the mistakes to avoid.

This library does not replace official documentation, books, courses, or hands-on experience. It is a starting point and a reference for organizing knowledge.

## Where to go next

- [SOFTWARE_DEVELOPMENT_PATH.md](./SOFTWARE_DEVELOPMENT_PATH.md) — the ordered path through the topics to learn, from fundamentals to delivery.
- `resources/` — the reference guides, grouped by topic.
- `meta/` — the conventions used across the repository.

---

## How to use this library

### Principles

- **Understand before memorizing:** understand the problem a tool solves.
- **Practice:** try the concepts in small programs and projects.
- **Consult documentation:** learn to find information in the official documentation.
- **Question abstractions:** understand what happens behind frameworks and libraries.
- **Know the alternatives:** there is rarely a single correct solution.
- **Make trade-offs explicit:** a solution can improve simplicity and hurt performance, or the other way around.
- **Do not confuse familiarity with mastery:** being able to copy an example does not mean being able to adapt or diagnose the solution.
- **Keep your knowledge up to date:** versions, APIs, recommendations, and practices change.

### How to interpret the recommendations

Recommendations in this library should be read in context:

- **General rule:** guidance that fits most projects.
- **Depends:** the choice varies with the requirements, scale, team, or environment.
- **Avoid:** a practice that tends to create problems, unless there is a concrete justification.

Do not apply patterns, architectures, or technologies just because they appear in this library.

### Levels of knowledge

| Level | Meaning |
| --- | --- |
| Recognize | Identify the concept and explain what it is for. |
| Understand | Explain how it works and its limitations. |
| Apply | Use it without depending on a step-by-step tutorial. |
| Diagnose | Investigate problems and understand unexpected behavior. |
| Evaluate | Compare alternatives and justify a technical decision. |

A junior programmer does not need to master every topic. Build solid foundations, know how to research, and be able to explain the reasoning behind your work.

---

## How to investigate a problem

Use this process as a checklist.

### Define the problem

- What should happen?
- What happened?
- Under which conditions?
- Is it reproducible?
- When did it start?
- Does it affect all users or only some?

### Collect evidence

- Full error message.
- Stack trace.
- Relevant logs.
- Runtime and dependency versions.
- Relevant configuration, without secrets.
- Steps to reproduce.
- Minimal code that demonstrates the problem.

### Form hypotheses

Create specific, testable hypotheses.

Example:

- Hypothesis: the query returns duplicates because of a 1:N relationship.
- Test: inspect the SQL and the related data.
- Result: confirm or reject the hypothesis.

Avoid changing five things at once. It makes it hard to tell which change fixed or worsened the problem.

### Validate the fix

- Reproduce the problem before the fix.
- Create a test that fails before the fix, when possible.
- Implement the change.
- Run the test.
- Run the relevant suite.
- Review side effects.
- Document non-obvious decisions.

---

## How to ask an AI for help

The quality of the answer depends heavily on the context you provide.

### Recommended structure

```text
Context:
I am developing [type of application] with [technologies and versions].

Goal:
I want [concrete result].

Problem:
Currently [observed behavior] happens.

Expected behavior:
[Expected result] should happen.

Relevant code:
[Minimal, complete excerpt needed to understand the problem.]

Error:
[Full message and stack trace, if any.]

What I already tried:
[Experiments performed and their results.]

Constraints:
[Architecture, libraries, compatibility, project rules.]

Request:
1. Explain the likely cause.
2. Separate facts from hypotheses.
3. Present alternatives and their trade-offs.
4. Recommend a justified solution.
5. Indicate how to test the solution.
6. Do not invent APIs. Flag anything that needs to be confirmed in the documentation.
```

### Useful requests

#### Understand a concept

> Explain Dependency Injection in .NET. Start with the motivation, show a simple example, then explain the lifetimes. Also compare it with creating dependencies manually.

#### Review code

> Review this code for correctness, readability, security, performance, and maintainability. Identify concrete problems first. Do not propose abstractions without justification.

#### Investigate an error

> Analyze this stack trace and the related code. Identify the first relevant failure, present hypotheses ordered by probability, and indicate how to confirm each one.

#### Compare technologies

> Compare EF Core and direct SQL access for this scenario. Consider complexity, performance, maintainability, testability, and control over the queries. Do not declare a universal winner.

#### Learn through exercises

> Create a progressive exercise about LINQ. Do not reveal the solution immediately. Give gradual hints and evaluate my solution.

### How to evaluate an AI answer

Ask:

- Does the API exist in the version I use?
- Does the code compile?
- Does the solution respect the existing architecture?
- Are there security risks?
- Are there side effects?
- Does the solution handle errors and cancellation?
- Are there tests?
- Does the explanation match the code?
- Is there a simpler alternative?

A convincing answer is not necessarily a correct answer.

---

## See also

- [SOFTWARE_DEVELOPMENT_PATH.md](./SOFTWARE_DEVELOPMENT_PATH.md) — the ordered path through the topics to learn.
- [meta/DOCUMENTATION_PRINCIPLES.md](../meta/DOCUMENTATION_PRINCIPLES.md) — how the repository documents itself.
