---
title: Source and Reliability Policy
description: Rules for choosing and using references in DevBible.
category: meta
tags:
  - documentation
  - references
  - reliability
level: all
prerequisites: []
applies_to: repository
last_reviewed: 2026-12-02
sources:
  - meta/DOCUMENTATION_PRINCIPLES.md
---

# Source and reliability policy

A reference is a claim that a reader or an AI agent can check. Choose sources that are stable, authoritative and specific to the version you used.

## Source priority

Use the highest available source on this list.

1. Official documentation of the language, framework or tool.
2. Standards and specifications. For example W3C, IETF RFC, ISO, OASIS.
3. Official vendor documentation and security advisories. For example NVD, CVE and vendor security bulletins.
4. Reputable technical publications and books.
5. Community discussions. Use them only when they add practical experience the sources above do not cover.

A lower ranked source can support a higher ranked one. It cannot replace it for a factual or normative claim.

## Rules by source type

### URL shorteners

Do not use shorteners such as `lnkd.in` or `bit.ly` as references.

- They hide the real destination.
- They can stop working.
- They cannot be checked without following them.

Action: resolve the destination. Cite the destination if it is authoritative. If the destination is a social media post, find a primary source instead.

### Personal blog posts

Allowed as supplementary reading. Not allowed as the only source for a factual or normative claim. If a post is the only source, look for the official documentation behind it.

### Social media posts

Not valid references. They often summarize a stronger source. Follow the trail to the primary source and cite that.

### Outdated references

- Prefer the current version of a document.
- If you cite an older version on purpose, say why and keep the version in the link.
- When a reference no longer supports the claim, replace it or remove the claim.

### Version specific documentation

- Link the documentation for the version you used, not the latest version, when behavior differs.
- Record the version in the `applies_to` field. See `meta/METADATA.md`.
- When a claim applies to several versions, state the range.

### Claims that cannot be verified

- If a claim cannot be verified, either remove it or label it clearly as unverified.
- Never present an unverified claim as a fact.
- When a claim is common but you cannot confirm it, say so in the text.

## How to cite

- Link the source near the claim it supports, or list it in the `sources` field and a short "Further reading" section.
- Use the source title as the link text, not a bare URL.
- Link to a specific page or section when possible, not to a home page.
- Keep one list of sources per document. Do not scatter the same link many times.

## Checklist

- [ ] Every factual or normative claim has a source, or is marked as unverified.
- [ ] No shorteners as references.
- [ ] No social media post as a reference.
- [ ] Version specific claims link the matching version.
- [ ] Links point to authoritative sources where they exist.

## Scope

This policy defines how to choose references. Replacing the references that already exist in the repository is a separate task.
