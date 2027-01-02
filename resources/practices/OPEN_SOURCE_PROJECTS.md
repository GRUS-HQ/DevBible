---
title: Open source project health
description: Recommended files, policies, and maintenance practices for public repositories.
category: practices
tags:
  - open-source
  - governance
  - documentation
  - community
  - maintenance
level: all
prerequisites: []
applies_to: repository
last_reviewed: 2027-01-02
sources:
  - GitHub Docs, About community profiles for public repositories
  - GitHub Docs, Adding a security policy to your repository
  - Contributor Covenant
  - Choose a License
---

# Open source project health

A public repository is more than its code. People decide whether to use or contribute to a project by looking at its documentation, license, contribution rules, and how it handles security and conflict. Missing or copied boilerplate files create confusion and legal risk.

This guide covers the files and policies a public project should have, what each one solves, and the decisions to make before adding them. It complements [Project Documentation](./PROJECT_DOCUMENTATION.md), which focuses on the README and decision records.

## Overview

GitHub's community profile checks for a set of recommended community health files, including a README, license, code of conduct, contributing guide, issue templates, and pull request template. A security policy is checked separately when present. These files give contributors and users a clear path for using, reporting, and improving the project.

Do not add files only to complete a checklist. A code of conduct with no enforcement channel, or a security policy that asks for vulnerability details in a public issue, can be worse than no file at all.

## Core files

| File | What it solves | What to decide |
|---|---|---|
| `README.md` | Shows what the project is, how to run it, and how to test it. | Audience, quick start, known limitations, links to deeper docs. See [Project Documentation](./PROJECT_DOCUMENTATION.md). |
| `LICENSE` | States what others may do with the code or content. | Permissive or copyleft license, content license, copyright holder, dependency compatibility. |
| `CONTRIBUTING.md` | Explains how to propose changes and what review expects. | Scope, branch and commit rules, tests, documentation requirements, AI assistance rules. |
| `CODE_OF_CONDUCT.md` | Sets expected behavior and how violations are reported. | An up to date template, a real private reporting channel, who enforces it, how reports are handled. |
| `SECURITY.md` | Tells researchers how to report vulnerabilities privately. | Supported versions, private contact or GitHub advisory channel, response expectations. |
| Issue and pull request templates | Ask for the details needed to reproduce a problem or review a change. | Keep them short; do not ask for secrets, logs with personal data, or unnecessary fields. |
| `CHANGELOG.md` | Summarizes user facing changes for each release. | When to start it, format, and whether releases are versioned. |
| Architecture and decision records | Explain why the system is built this way. | When a decision is worth recording. See [Project Documentation](./PROJECT_DOCUMENTATION.md). |

Larger or long lived projects may also need `GOVERNANCE.md`, `MAINTAINERS.md`, `SUPPORT.md`, `CODEOWNERS`, `FUNDING.yml`, or an organization level community health repository. Add them when the project has the people and process to maintain them, not before.

## Things to consider

### License

- The default when no license is present is "all rights reserved". Without a license, others cannot legally reuse or contribute to the project.
- Choose a license for the type of work. Software licenses fit source code. Creative works such as documentation and guides need a content license; DevBible uses CC BY-SA 4.0 for its content.
- Check that the license is compatible with dependencies and copied material. Attribution requirements apply to content pulled from other projects.
- Decide who owns the copyright. An organization, multiple contributors, and individual maintainers have different implications.

### Code of conduct

- Use a maintained template such as Contributor Covenant instead of writing rules from scratch or copying an outdated version.
- Remove copied personal emails, placeholders, and references to another project. A reporting address that reaches the wrong person is a privacy problem.
- Provide a private reporting channel you actually monitor. Do not ask for sensitive incident details in a public issue.
- Decide who reviews reports and how conflicts of interest are handled, especially when a report involves a maintainer.
- Apply the rules consistently. A code that is never enforced undermines trust.

### Security policy

- Never ask reporters to open a public issue with exploit details or proof of concept code.
- If the platform supports private vulnerability reporting or security advisories, enable it and describe it in `SECURITY.md`.
- State which versions receive fixes. For a small project, it is acceptable to support only the latest version.
- Keep response expectations realistic. Do not promise a fix time you cannot meet.

### Contributing guide

- Explain what is in scope and how to discuss a large change before writing code. This avoids wasted work.
- State the required checks: tests, linters, documentation, and version dependent notes.
- If AI tools are allowed, say so and state what the contributor must verify and disclose. Contributors remain responsible for what they submit.
- Do not create rules the maintainers cannot enforce. A short guide that is followed is better than a detailed one that is ignored.

### Templates and automation

- Issue templates should reduce back and forth, not block reports. Too many required fields discourage useful reports.
- Keep a plain channel for questions and security or conduct reports.
- Be careful with stale bots. Automatically closing old issues can hide valid bugs and discourage contributors. Use labels and a documented policy instead.
- Automate what is deterministic, such as tests, formatting, and dependency updates. Do not automate judgment calls.

### Maintainer sustainability

- Document how decisions are made and who can merge changes. For a small project, one or two maintainers is fine, but the decision path should be visible.
- Plan for absence. A repository with a single maintainer and no documented access path has a bus factor of one.
- Define what happens when a project is no longer maintained. Mark it as deprecated or archived and say what replaced it.
- Do not promise response times you cannot sustain. Burnout and abandoned PR queues hurt the community more than an honest "best effort" note.

### Privacy and copied content

- Review every copied template for leftover emails, names, internal links, and secrets. This applies to code, configuration, and documents.
- Prefer role based or project contacts over personal addresses, and get consent before publishing a personal contact.
- Keep private notes, deadlines, and internal service identifiers out of public repositories. See the public files guidance in [Security](../security/SECURITY.md).

### Discoverability and first impression

- Write a GitHub description that states what the project is and who it is for.
- Add relevant GitHub topics. Use a few broad ones and several specific ones related to the actual content.
- The first lines of the README should say what the project does without requiring the reader to scroll.
- Review the repository community profile to see which recommended files are missing.

## Minimum by project stage

| Stage | Recommended starting point |
|---|---|
| New public repository | `README.md`, `LICENSE`, `CODE_OF_CONDUCT.md`. Add `SECURITY.md` if it runs as a service or accepts untrusted input. |
| Accepting contributions | Everything above plus `CONTRIBUTING.md`, issue templates, and a pull request template. |
| Versioned library or tool | Add a `CHANGELOG.md`, release notes, and supported version policy. |
| Long lived or team project | Add maintainer and governance documentation, `CODEOWNERS`, and regular review of access and abandoned files. |

## Checklist

- [ ] README states purpose, quick start, tests, and limitations.
- [ ] LICENSE is present and appropriate for the project content.
- [ ] CODE_OF_CONDUCT.md is current and has a real private reporting channel.
- [ ] SECURITY.md explains private vulnerability reporting and supported versions.
- [ ] CONTRIBUTING.md states scope, checks, and AI assistance rules where relevant.
- [ ] Issue and pull request templates are short and do not ask for sensitive data.
- [ ] Template leftovers, personal contacts, secrets, and private notes were removed.
- [ ] Decision making and maintainer access are documented at the level the project needs.
- [ ] Repository description and topics match the actual content.

## See also

- [Project Documentation](./PROJECT_DOCUMENTATION.md) — README content and decision records.
- [Code Review](./CODE_REVIEW.md) — pull request review checklist.
- [Security](../security/SECURITY.md) — secrets, public files, and deployment safeguards.
- [Post-Mortems](./POST_MORTEMS.md) — learning from failures and recording lessons.
- [Contributing](../../CONTRIBUTING.md) — this repository's contribution rules.
- [Code of Conduct](../../CODE_OF_CONDUCT.md) — this repository's community rules.

## Further reading

- [About community profiles for public repositories](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/about-community-profiles-for-public-repositories) — GitHub Docs.
- [Adding a security policy to your repository](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy) — GitHub Docs.
- [Contributor Covenant](https://www.contributor-covenant.org/) — code of conduct templates and FAQ.
- [Choose a License](https://choosealicense.com/) — comparison of common open source licenses.
- [Open Source Guides](https://opensource.guide/) — practical guides on starting and maintaining projects.
