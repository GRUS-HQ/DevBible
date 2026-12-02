---
title: Maintenance and Review Policy
description: How DevBible documents are reviewed and kept accurate over time.
category: meta
tags:
  - documentation
  - maintenance
  - review
level: all
prerequisites: []
applies_to: repository
last_reviewed: 2026-12-02
sources:
  - meta/DOCUMENTATION_PRINCIPLES.md
  - meta/SOURCES.md
---

# Maintenance and review policy

DevBible is maintained by a small number of contributors. This policy is intentionally light. Its goal is to keep the content accurate without adding process that no one follows.

## Ownership

- The repository owner decides on structure, scope and standards.
- Any contributor can fix errors, improve explanations and add sources.
- Large changes, such as new categories or a change of standards, need the owner's agreement first.

## When to review a document

Review a document when one of these happens:

- The technology it covers changes in a way that affects the content.
- A security advisory changes the content of a security document.
- A reader reports an error.
- The document is edited for another reason and the surrounding text looks stale.
- The review date is old, especially for time sensitive content.

There is no fixed calendar for every document. Use the cadence below for time sensitive content.

## Time sensitive content

Content is time sensitive when it depends on a version or on a fast changing field. Examples:

- Version features and release notes, for example the PHP document.
- Security advisories and vulnerability lists.
- Framework, cloud and tooling guides.

Recommended cadence:

- Security content: review when a relevant advisory is published, and at least every few months.
- Version specific content: review when the technology releases a new version.
- Everything else: review on edit, or when a report arrives.

## Recording review dates

- Record the date of the last real review in the `last_reviewed` field. See `meta/METADATA.md`.
- Update it only after reading the document for accuracy, not after a typo fix.
- If front matter is not used, a "Last reviewed" line at the end of the document is acceptable.
- Do not invent a date. If a document has never been reviewed, leave the field empty or do not claim a date.

## Deprecated technologies and versions

- When a technology or version is superseded, keep the document if it still explains something useful, and mark it as deprecated at the top.
- Add a short note that says what replaced it and link to the replacement.
- Do not delete content silently. Removal is a decision for the owner when the content is unused and untrustworthy.

## Reporting incorrect information

To report a problem:

1. Identify the file and the exact section.
2. Explain what is wrong and why.
3. Provide a source when possible.

Small corrections can be submitted directly. Security related corrections follow the contributor rules in `resources/security/SECURITY.md`.

## Facts, recommendations and opinions

Keep the three apart in the text.

| Type | How to write it | Example wording |
|---|---|---|
| Fact | State it plainly. It should be checkable. | "PostgreSQL uses MVCC for concurrency control." |
| Recommendation | Give the reason and the context. | "For most read heavy services, add a read replica." |
| Opinion | Mark it as a personal view. | "In my experience, this adds more complexity than it saves." |

Do not present a recommendation as a fact. Do not present an opinion as a recommendation.

## Review checklist

- [ ] The content is still accurate for the versions stated.
- [ ] Sources are valid and follow `meta/SOURCES.md`.
- [ ] Facts, recommendations and opinions are distinguishable.
- [ ] Deprecated content is marked.
- [ ] Internal links still resolve.
- [ ] The review date is updated after a real review.

## Scope

This policy defines the review and update process only. It does not change existing content.
