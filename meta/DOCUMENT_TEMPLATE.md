---
title: Documentation Template
description: Reusable template and section guidance for DevBible reference documents.
category: meta
tags:
  - documentation
  - template
  - standards
level: all
prerequisites: []
applies_to: repository
last_reviewed: 2026-12-02
sources:
  - meta/DOCUMENTATION_PRINCIPLES.md
  - meta/METADATA.md
---

# Documentation template

A copy ready template for reference documents in DevBible, plus guidance on when to use each part.

## How to use it

- Copy the block below into a new file and delete what is not relevant.
- Not every section is required. Match the document to its purpose.
- A short command reference should not use the full structure. A deep guide should use most of it.

## Template

```markdown
---
title: <Document title>
description: <One sentence describing what the document covers.>
category: <architecture | algorithms | languages | database | security | web | tools | career | meta>
tags:
  - <tag>
level: <beginner | junior | intermediate | advanced | all>
prerequisites:
  - <Prerequisite document or knowledge>
applies_to: <Repository scope, language, framework or version this applies to>
last_reviewed: <YYYY-MM-DD>
sources:
  - <Authoritative source>
---

# <Title>

<One paragraph of scope. Say what this document covers and what it does not.>

## Overview

<What the topic is and why it matters.>

## Prerequisites

<What the reader should already know. Link to related documents.>

## Core concepts

<The essential ideas. Explain each one before it is used.>

## How it works

<The mechanism. What happens internally, step by step.>

## Practical examples

<Correct, minimal, runnable examples with the language set.>

## Real-world use cases

<Where this is used in real systems.>

## Common mistakes and anti patterns

<What people get wrong and why it fails.>

## Best practices

<Recommendations, each with the reason behind it.>

## Alternatives and tradeoffs

<Other options and when they are a better fit.>

## Security, performance and reliability

<What can go wrong in production and how to reduce the risk.>

## Troubleshooting

<Symptoms and how to diagnose them.>

## Further reading

<Authoritative sources. See meta/SOURCES.md.>

## See also

<Related documents in this repository.>
```

## Choosing sections

| Document type | Recommended sections |
|---|---|
| Short command reference | Title, scope, core concepts, examples, sources |
| Standard topic | Title, overview, prerequisites, core concepts, how it works, examples, common mistakes, best practices, see also |
| Deep guide | Most sections, including alternatives, production considerations and troubleshooting |
| Checklist | Title, scope, grouped items, short explanations, sources |

## Separating kinds of material

Keep these apart so a reader knows what is general and what is not.

| Kind | How to mark it |
|---|---|
| General concepts | Default content. Language neutral explanations and examples. |
| Language specific | Name the language in the heading or in a short intro note. |
| Framework specific | Name the framework and version. Do not present it as a general rule. |
| Version dependent | State the version in the text and in the `applies_to` field. |

## Notes

- Keep one H1 per file. Use H2 and H3 for the rest.
- Keep terminology consistent with the rest of the repository.
- Keep the document useful on its own. A reader or an agent may open it without reading the others first.
