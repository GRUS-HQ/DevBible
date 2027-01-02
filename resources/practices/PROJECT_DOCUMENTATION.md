---
title: Project documentation
description: What a project README and decision records should answer, and how to keep them useful.
category: practices
tags:
  - documentation
  - readme
  - adr
  - decisions
  - maintainability
level: all
prerequisites: []
applies_to: repository
last_reviewed: 2027-01-01
sources:
  - Michael Nygard, Documenting Architecture Decisions
---

# Project documentation

Code shows what a system does. Project documentation explains why it exists, why it is built this way, and what was left out. That context is the first thing a new contributor, a reviewer, or a future version of yourself will look for.

This guide covers the documentation that lives with a software project: a `README` for orientation and decision records for choices that are easy to forget. It does not replace API reference documentation, architecture diagrams, or commit history.

## Overview

Most projects document how to install and run the software, then stop. The missing part is usually context:

- Why does this repository exist?
- Why this stack, database, or deployment model instead of another?
- Why is the data modeled this way?
- Which tests exist, and what do they actually prove?
- Which decisions were made along the way, and are they still valid?

Write these answers for the next reader, not to justify yourself. A short explanation with a stated tradeoff is more useful than a long document that only lists choices.

## What the README should answer

The `README` is the entry point. It should let a reader understand the project and run it without reading the source first. Adapt the sections to the size of the project; a small library does not need every heading.

| Question | What to include |
|---|---|
| What is this project for? | The problem it solves, who it is for, and what is in scope. One short paragraph is enough. |
| How do I run it? | Prerequisites, install steps, configuration, and the minimum command to start it. Link to a longer guide instead of expanding the README. |
| What does the system look like? | A short description of the main components and how they fit together. Link to diagrams or architecture documents. |
| Why this stack, database, or platform? | The requirements that drove the choice and the main tradeoffs accepted. Do not present it as the only correct option. |
| Why is the data or code modeled this way? | The constraints behind the main model, especially where a different design looks obvious. Link to the decision record for details. |
| Which tests exist? | The test types, how to run them, and what they cover. State what is not covered instead of implying full coverage. |
| What decisions were made? | A short list or link to the decision records. Long explanations belong in the records, not in the README. |
| What are the known limitations? | Known gaps, unfinished areas, and workarounds. This sets expectations and prevents false assumptions. |
| How can a feature be disabled safely? | The switch or mechanism to disable it, what remains available, and which other features become unavailable instead of failing. Also state which features cannot be isolated. |

The last point matters during incidents and while fixing a broken feature. A feature that fails in isolation can be disabled while the rest of the system keeps running. A feature that other components assume is always present can take them down with it. Document the safe switches and the dependencies between features where operators will look for them. See [Feature isolation and graceful degradation](#feature-isolation-and-graceful-degradation).

### Minimum README example

For a small project, this structure is enough:

```markdown
# Project Name

What the project does and the problem it solves.

## Quick start

Prerequisites, configuration, and the command to run it.

## Architecture

Main components, data flow, and links to diagrams or decision records.

## Tests

What is tested, how to run the suite, and what is not covered.

## Decisions and limitations

Known limitations, feature switches, and a link to the decision log.
```

## Feature isolation and graceful degradation

When it is reasonable, give each feature a way to be turned off without stopping the rest of the project. The goal is to let developers disable a broken feature on the main branch while they fix it on a development branch, without other features crashing. Features that depend on the disabled one should stay up and show it as unavailable or skip the part that needs it.

Prefer an explicit mechanism over commenting out production code:

- A feature flag or configuration switch that disables the feature at runtime.
- A narrow interface or capability check so callers can ask whether the feature is available.
- A graceful fallback for dependents: hide the related UI, return a clear "unavailable" response, or skip the optional step.

Dependents must treat the dependency as optional when it can be optional. For example, a checkout page that uses a recommendation service should still work when recommendations are disabled. If a feature is mandatory for the system to work, for example authentication or the primary database, say so explicitly instead of pretending it can be disabled safely.

Record in the README or an operations note:

- Which switches exist and how to use them.
- What becomes unavailable when each switch is off.
- Which features are coupled and will degrade with it.
- Which features cannot be disabled independently.

There is a tradeoff. Feature flags and fallback paths add states that must be tested, and old flags become clutter if they are never removed. Remove a flag when the feature is stable and the old path is no longer needed. Commenting out code on the main branch should be a last resort, not the normal mechanism: if it is used, keep callers guarded and verify that missing functionality produces an unavailable state instead of a crash.

## Decision records

A decision record captures a significant choice while its context is still fresh. The most common format is the Architecture Decision Record (ADR). It is a short file with a status, the context, the decision, and its consequences.

Significant decisions include choices that change the structure of the system, its non functional characteristics, its dependencies, its interfaces, or the way the team works. Examples: selecting a database, choosing a modular monolith over services, defining an authentication boundary, or deciding how data is partitioned.

Small implementation details usually do not need a record. They live in code, commit messages, and pull requests. If a choice would surprise a new contributor or would be expensive to reverse, it is worth recording.

### Record structure

Each record answers these questions:

- **Title:** short noun phrase describing the decision.
- **Status:** proposed, accepted, deprecated, or superseded.
- **Context:** the forces and constraints at the time, including the ones in tension.
- **Decision:** what was chosen, in the active voice.
- **Consequences:** what becomes easier, what becomes harder, and what is accepted as a tradeoff.

Keep each record short, usually one or two pages. Write it for a future developer who does not have the current team's context.

### Example

```markdown
# ADR 001: Use SQLite for the local runtime

## Status

Accepted.

## Context

The tool runs on developer machines and must start without a server.
The data set is small, single user, and does not need concurrent access.

## Decision

We will store local state in a single SQLite file.

## Consequences

Installation has no external database dependency.
Concurrent writers are not supported, so background jobs run in the same process.
If multi user access is added later, this decision must be revisited.
```

### Keep a lightweight log instead of full ADRs?

Small projects often need less structure. A single `DECISIONS.md` file with dated entries is easier to maintain than many files. Use it when the project has few decisions and no separate architecture process.

| Approach | Good fit | Cost |
|---|---|---|
| ADR folder (`adr/001-...md`) | Multiple contributors, long lived or architecturally complex projects | More files and naming discipline |
| Single `DECISIONS.md` log | Small projects, prototypes, personal repositories | Becomes long and hard to navigate over time |
| README section only | Very small projects with one or two choices | Mixes overview with history; usually outgrows the README |

Whichever format you choose, number or date the entries so they can be referenced. Do not rewrite history: when a decision changes, add a new entry and mark the old one as superseded with a link to its replacement.

## What not to put in the README

A README is not a diary or a full design document.

- Do not list every debugging attempt or test run. Summarize what the tests cover and link to details.
- Do not explain the whole architecture in the README. Give an overview and link to a separate document.
- Do not duplicate decision records. Link to them.
- Do not write for an interviewer only. A README that explains the project also serves an interviewer better than a list of buzzwords.

Some questions are useful in a portfolio or interview, such as the hardest problem solved and what you would do differently. Put that material in a project case study or a post-mortem, not in the installation instructions. See [Projects](../career/PROJECTS.md) and [Post-Mortems](./POST_MORTEMS.md).

## Keeping documentation accurate

- Update the README when behavior, setup, or limitations change. A stale quick start is worse than no quick start.
- Add a decision record when a choice is made, not months later.
- Supersede old decisions instead of deleting them, so the reasoning remains visible.
- Review links and commands when the project structure changes.
- Keep the reader's goal in mind: can a new person run the project, understand the main choices, and know what is unfinished?

## See also

- [Open source project health](./OPEN_SOURCE_PROJECTS.md) — files and policies for public repositories.
- [Code Review](./CODE_REVIEW.md) — checklist that includes documentation updates.
- [Testing in .NET](../languages/dotnet/TESTING.md) — test types and what they cover.
- [Projects](../career/PROJECTS.md) — portfolio project ideas and documenting decisions.
- [Software Development Path](../../guides/SOFTWARE_DEVELOPMENT_PATH.md) — portfolio project expectations and interview questions.
- [Post-Mortems](./POST_MORTEMS.md) — recording failures and lessons.

## Further reading

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — Michael Nygard, 2011. The original ADR proposal.
