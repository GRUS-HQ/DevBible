---
title: Document Metadata Convention
description: Optional YAML front matter fields for DevBible documents.
category: meta
tags:
  - documentation
  - metadata
level: all
prerequisites: []
applies_to: repository
last_reviewed: 2026-12-02
sources:
  - meta/DOCUMENTATION_PRINCIPLES.md
---

# Document metadata convention

## Decision

DevBible adopts optional YAML front matter for reference documents.

Why:

- It gives humans and AI agents the same small set of facts about a document before reading it.
- It is easy to read and easy to parse.
- It supports indexing and search later.

When not to use it:

- Governance and repository files such as `CONTRIBUTING.md` and `README.md`. Their purpose is clear from their location.
- Very short files, such as a single command snippet.

Do not add front matter to existing documents in this phase.

## Relationship with the documentation principles

`meta/DOCUMENTATION_PRINCIPLES.md` asks each file to start with a header that summarizes what it contains, what it is for and what it connects to. The front matter is the machine readable form of that header. A short intro paragraph after the title can still do the same job in prose.

## Placement

- Put the front matter at the very top of the file, before the H1.
- Delimit it with `---` lines.
- Keep the `title` field equal to the H1.

## Fields

| Field | Required | Meaning |
|---|---|---|
| title | yes | The document title. Must match the H1. |
| description | yes | One sentence describing the content. Used in indexes and by agents. |
| category | yes | The folder or discipline the document belongs to. |
| tags | no | Short keywords for search. Lowercase, no duplicates. |
| level | no | Intended reader level: beginner, junior, intermediate, advanced or all. |
| prerequisites | no | Knowledge or documents the reader should have first. |
| applies_to | yes | What the document applies to: repository scope, language, framework or version. |
| last_reviewed | yes | Date of the last real review, in YYYY-MM-DD. |
| sources | no | Authoritative sources. Follow `meta/SOURCES.md`. |

Field rules:

- Keep values factual. Do not invent dates, versions or sources.
- Set `last_reviewed` to the date of a real review, not the date of a typo fix.
- Use a list for `tags`, `prerequisites` and `sources`.
- Keep `applies_to` short, for example `repository`, `csharp >= 12` or `postgresql >= 12`.

## Example

The values below are placeholders for illustration. Replace them with real values.

```yaml
---
title: PostgreSQL Indexing
description: How PostgreSQL indexes work and how to choose and maintain them.
category: database
tags:
  - postgresql
  - indexing
  - performance
level: intermediate
prerequisites:
  - SQL fundamentals
applies_to: postgresql >= 12
last_reviewed: 2026-12-02
sources:
  - PostgreSQL documentation, Indexes
---
```

## Notes for AI agents

- Read the front matter first. It gives scope, level and version without reading the body.
- Treat a document with an old `last_reviewed` date and a version specific `applies_to` as potentially outdated. See `meta/MAINTENANCE.md`.
