# Contributing to DevBible

DevBible is a long living knowledge base for software development. It is read by developers at different levels and by AI coding agents. Every change should make the repository clearer and more reliable.

This file is the entry point for contributors. The detailed rules live in `meta/`.

## Before you start

Read these first:

- `CODE_OF_CONDUCT.md` for expected behavior and how to report incidents.
- `meta/DOCUMENTATION_PRINCIPLES.md` for the general documentation approach used in this repository.
- `meta/DOCUMENT_TEMPLATE.md` for the document structure.
- `meta/METADATA.md` for the file header fields.
- `meta/SOURCES.md` for reference rules.
- `meta/MAINTENANCE.md` for review and update rules.
- The "Guidelines for Contributors" section in `resources/security/SECURITY.md` for the safeguards that apply to every example.

Do not create another standards file. If a rule is missing, extend the files in `meta/` and explain why in the change.

## Language

All documentation is written in English. This includes headings, tables, captions and comments inside code blocks. Keep the English simple and direct. Do not mix languages inside a document. If you find non English content, report it instead of translating it in an unrelated change.

## Where a new document goes

Choose the category that already matches the topic.

| Category | Location | Examples |
|---|---|---|
| Architecture and system design | `resources/architecture/`, `resources/distributed-systems/` | patterns, distributed systems |
| Algorithms and data structures | `resources/fundamentals/`, `resources/distributed-systems/` | linked lists, sorting |
| Languages and runtimes | `resources/languages/` | .NET, PHP, Python, C |
| Databases and data | `resources/databases/` | SQL, indexes, EF Core |
| Security | `resources/security/` | checklists, vulnerabilities |
| Web | `resources/web/` | frontend, APIs |
| Platforms | `resources/platforms/` | Android, Firebase |
| Practices | `resources/practices/` | code review, Git, post-mortems |
| Tools | `resources/tools/` | app recommendations |
| Career | `resources/career/` | learning, interviews |
| Guides | `guides/` | orientation, learning path |

Rules:

- One file should cover one topic. If a file grows into several unrelated topics, split it and link the parts.
- If no category fits, propose a new category before creating it.
- Keep the existing folder structure. Do not move unrelated files inside a content change.

## Avoid duplicate content

Search before you write.

1. Search the repository for the concept, not only for your planned title.
2. If a similar document exists, improve it instead of creating a new one.
3. If content repeats across files, choose one file as the source and link the others to it.
4. Do not copy the same list of patterns or tips into another file.

## Writing style

- Explain before you list. A list of recommendations without reasons is hard to use.
- State the problem a tool or pattern solves, how it works, and when to use it.
- Show tradeoffs. Avoid presenting a recommendation as a universal rule.
- Use technical terms in a consistent way. If a term has several names, pick one and keep it.
- Prefer short sentences and active voice.
- Avoid emojis, marketing language and exaggeration.
- Avoid em dashes (—) and en dashes (–). Use a colon, comma, period or parentheses instead; in numeric ranges use a hyphen (-).
- Mark clearly what is a fact, a recommendation or an opinion.

## Examples and code

- Examples must be correct and minimal. A reader should be able to run or adapt them.
- Always set the language on a code block (`csharp`, `bash`, `sql`, and so on).
- Keep examples focused on the point being explained.
- Do not include secrets, tokens, real credentials, internal URLs or absolute paths from your machine. See the contributor rules in `resources/security/SECURITY.md`.
- When an example shows a wrong approach, label it clearly as wrong and explain the consequence.

## References

Follow `meta/SOURCES.md`. In short:

- Prefer official documentation, standards and vendor advisories.
- Do not use URL shorteners.
- Do not rely on a single blog post or social media post for a factual claim.
- Link the version you actually used.

## Version dependent information

- State the version or date when the information can change over time.
- Use the `applies_to` field in the front matter.
- When behavior differs between versions, say which version each statement refers to.
- Do not invent a version or a date.

## File header (metadata)

New reference documents start with the YAML front matter described in `meta/METADATA.md`. The front matter is optional for very short command references. Do not add metadata to existing documents in this phase.

## Internal links

- Use relative links (`./file.md`, `../category/file.md`) so links work on any host.
- Link to a heading with an anchor only when the heading is stable. Renaming a heading breaks the anchor.
- Add a short "See also" section to connect related documents in both directions when it helps.
- After renaming or moving a link target, search for the old path and update every reference.

## Reviewing and updating

- Follow `meta/MAINTENANCE.md`.
- When you touch a document, check whether the surrounding text is still correct.
- Update the review date only after a real review, not after a typo fix.
- Mark deprecated content instead of deleting it silently. Explain what replaced it.

## Corrections

To report an error:

1. Point to the file and the exact section.
2. Explain why it is wrong.
3. Provide a source when possible.

Small fixes can be made directly. For security related corrections, follow `resources/security/SECURITY.md`.

## Before you submit

- [ ] The document is in English.
- [ ] The document covers one topic and lives in the correct category.
- [ ] No similar document already existed, or the existing one was improved instead.
- [ ] Concepts are explained, not only listed.
- [ ] Tradeoffs and limits are stated.
- [ ] Code blocks have a language and are correct.
- [ ] No secrets, tokens or machine specific paths.
- [ ] References follow `meta/SOURCES.md`.
- [ ] Version dependent claims state the version.
- [ ] Internal links resolve, and no heading was renamed without updating its links.
- [ ] The template and metadata were used where relevant.
- [ ] The document is useful on its own to a reader and to an AI agent.

## Scope of a change

Keep one change focused. Do not mix a content change with a translation, a rename or a directory move. This keeps review and rollback simple.

## Questions

If a rule is unclear or two rules conflict, raise the question before making a large change. Record the decision so the next contributor can follow it.
