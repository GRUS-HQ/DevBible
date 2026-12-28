---
title: AI Agentic Workflows
description: How to configure AI coding agents as an engineering team using persistent instructions, skills, subagents, hooks, MCP and context management.
category: practices
tags:
  - ai
  - agents
  - claude-code
  - workflow
  - developer-experience
level: intermediate
prerequisites:
  - Software development fundamentals
applies_to: AI coding agents (Claude Code, Devin, GitHub Copilot); features are tool and version specific
last_reviewed: 2026-12-28
sources:
  - Claude Code documentation, Memory
  - Claude Code documentation, Skills
  - Claude Code documentation, Subagents
  - Claude Code documentation, Hooks
  - Claude Code documentation, MCP
  - AGENTS.md open format
  - The .NET Insider Issue 40, dotnet.news
---

# AI agentic workflows

AI coding agents work better when they are configured, not just prompted. Persistent instructions, reusable procedures, specialized subagents and automated checks turn a generic assistant into something closer to an engineering team member.

This document explains the main configuration surfaces and when each one is worth the maintenance cost. It is written from a Claude Code point of view because its documentation is the most explicit, but most concepts map to other agents (Devin, Copilot, Cursor) with different names and file formats.

## Overview

A coding agent has four kinds of inputs:

- **Instructions**: rules and context loaded every session (for example `CLAUDE.md` or `AGENTS.md`).
- **Procedures**: reusable instructions loaded on demand (skills).
- **Workers**: isolated agents that run tasks in their own context (subagents).
- **Guards**: deterministic checks that run on lifecycle events (hooks).

Plus two cross-cutting concerns: **tools** (MCP servers that give the agent access to external systems) and **context** (how much the agent can remember, and how to manage it).

## Core concepts

### Persistent instructions

Files such as `CLAUDE.md` (Claude Code) and `AGENTS.md` (a vendor-neutral format supported by several tools) tell the agent how the project works: architecture, conventions, build and test commands, and quality criteria.

- Keep them short and specific. Instructions compete with each other for attention; a wall of text dilutes every rule.
- Record decisions the agent cannot derive from the code: why a pattern is used, what is forbidden, how to run tests.
- Do not duplicate what linters and tests already enforce. Configuration is not a substitute for tooling.
- Treat instructions as context, not enforcement. To block an action regardless of what the agent decides, use a hook or permissions instead.

### Skills

A skill is a `SKILL.md` file that packages a procedure: steps, checklists or reference material. It can be invoked explicitly (for example `/audit`) or loaded automatically when the agent judges it relevant.

- Use a skill for a procedure you repeat: running a test suite, auditing a PR, writing release notes.
- Use it instead of a long section in the instructions file. A skill body loads only when used, so long reference material costs almost nothing until needed.
- Write a clear description in the front matter. The agent uses it to decide when to load the skill.
- Every skill adds its description to the context. Install only what you use; a large collection of unused skills degrades decision quality and increases token cost.

Common skill patterns worth encoding, whatever the agent or product:

- **Test-first implementation:** start from a failing test, then write the smallest change that makes it pass.
- **Challenge assumptions:** ask clarifying questions about requirements and constraints before editing code.
- **Minimal diff:** change only what the task needs; do not refactor unrelated files.
- **Diff review before merge:** run the tests and review the change before proposing a commit or pull request.
- **Codebase mapping:** trace how a request flows through modules and list the files involved.
- **Output compression:** report results in a few factual lines instead of a long explanation.
- **UI polish:** check spacing, alignment, and the primary action on a screen before calling it done.

These are behaviors, not products. Implement them as project-specific skills with clear descriptions so the agent knows when to load them.

### Subagents

Subagents are specialized workers that run in their own context window and return only a summary to the main conversation.

- Use them to preserve context: exploration, log analysis and broad searches happen in the subagent, not in your main conversation.
- Use them to enforce constraints: a subagent can have a restricted tool set (for example, read-only for review work).
- Define them for tasks you repeat with the same instructions (security review, test writing, documentation).
- Each subagent's description is loaded into context. Keep descriptions short; many subagents add up.
- Subagent work still counts toward usage limits. Parallelism saves time and context, not necessarily tokens.

### Plan mode

Plan mode makes the agent propose an approach before editing files. It is the cheapest quality control available: a wrong plan costs a review, a wrong implementation costs a revert.

- Use it for non-trivial changes: new features, refactors, anything touching several files.
- A good plan states what will change, which files, which tests will verify it, and what is out of scope.
- For trivial changes (typo, one-line fix) planning adds friction without value.

### Hooks

Hooks run a script, HTTP request or MCP tool call when the agent reaches a lifecycle event such as `PostToolUse`, `PreToolUse` or `SessionStart`.

- Use hooks for deterministic checks: formatting, linting, running tests after edits.
- Use `PreToolUse` hooks for hard guards: block commands that should never run (for example, `rm -rf`, pushing to `main`).
- Hooks run without the agent deciding, which makes them reliable where instructions are not.
- Keep hook scripts fast. A slow hook taxes every tool call.

### MCP servers

The Model Context Protocol connects agents to external tools: databases, APIs, issue trackers, documentation.

- Add an MCP server only when the agent has a recurring need for that system.
- Each server exposes tools whose descriptions occupy context. An unused server is pure overhead.
- Prefer read-only access where possible, and apply the same secret-handling rules as for any credential.
- When a tool exposes tenant or user data, authorize inside the tool on every call: check the requested tenant or resource against the signed-in identity, not just that a user is authenticated. Treat the same data reachable through an API and through MCP as two surfaces that need the same tests.

### Context management

The context window is finite. Long sessions degrade: early instructions fade, and the agent may lose track of earlier decisions.

- Start a new session for a new task instead of stretching one session across unrelated work.
- Use compaction deliberately: summarize progress before context pressure peaks, not after the agent starts forgetting.
- Persistent memory features (for example auto memory) let the agent save learnings across sessions. Review what it saves; agents can record wrong or stale assumptions.

## Verifying agent work

Agents optimize for what they can test, not always for the behavior you asked for. In one reported experiment, 70 agent runs added cancellation to a small C# API. Every agent wrote unit tests against the domain class; none sent an HTTP request to the new endpoint, and seven implementations still let a canceled order ship.

Practical rules that follow from this:

- **Put the highest-level test in the definition of done.** If the change adds an endpoint, require a test that calls it over HTTP (for example `WebApplicationFactory` in .NET). Unit tests alone can pass while the route, serialization or middleware is broken.
- **Give each agent a task small enough for one pull request** and an isolated workspace, such as a Git worktree.
- **Review the PR against the spec or the failing test that started the job**, not against the agent's own summary of what it did.
- **Inspect changes to the tests themselves.** A green build can hide a test the agent decided to skip, weaken or delete.
- **Treat "flagged but not fixed" as unfinished work.** Agents sometimes detect a problem, describe it in their handoff and ask whether to fix it. Answer that before merging, or record it as a follow-up issue.

## Practical examples

A minimal `CLAUDE.md` or `AGENTS.md` for a .NET project:

```markdown
# Project rules

- Solution: src/App.sln. Target framework: net10.0.
- Build: dotnet build. Test: dotnet test.
- Follow existing patterns in src/ before proposing new ones.
- Never commit secrets or connection strings. Use user-secrets or env vars.
- Keep changes focused; do not refactor unrelated code.
```

A minimal skill front matter:

```markdown
---
name: pr-review
description: Review the current diff for correctness, security and style before opening a PR.
---

1. Run `git diff` and read every changed file.
2. Check for correctness bugs first, then security, then style.
3. Report findings ordered by severity with file and line references.
4. Do not propose refactors outside the diff.
```

## Common mistakes and anti-patterns

- **Instructions file as encyclopedia**: pasting the whole architecture document into `CLAUDE.md`. The agent needs rules, not documentation it can read on demand.
- **Skill sprawl**: dozens of overlapping skills. The agent cannot choose reliably; consolidate or remove.
- **Subagent for everything**: delegating trivial tasks adds latency and token cost without context benefit.
- **Hooks that duplicate CI**: if CI already runs the checks, a local hook may be redundant. Hooks earn their place on fast, per-edit checks.
- **Trusting memory blindly**: auto memory can store incorrect assumptions. Treat it as a hint to verify, not as ground truth.
- **One mega-prompt**: trying to fix configuration by writing longer prompts. Move stable rules into files; prompts are for the task at hand.

## Best practices

- Start small: instructions file first, then add skills, subagents and hooks only when a repeated need appears.
- Review configuration like code: it is versioned, reviewed and tested like anything else.
- Prefer deterministic enforcement (hooks, permissions, linters) over instructions for things that must not happen.
- Measure the cost: every persistent file, skill description and MCP tool description consumes context in every session.
- Keep tool-specific config minimal so the project stays portable. Put portable rules in `AGENTS.md`; keep vendor-specific files thin.

## Alternatives and tradeoffs

| Approach | Trade-off |
|---|---|
| Instructions file only | Simple, portable; weak enforcement, limited procedures |
| + Skills | Reusable procedures; context cost grows with the number of skills |
| + Subagents | Context isolation and specialization; more tokens, more moving parts |
| + Hooks | Deterministic guards; maintenance burden, must stay fast |
| + MCP | Real system access; security surface and context overhead |

The right level depends on team size, task repetition and how much the agent is trusted with autonomy.

## Security, performance and reliability

- Hooks and MCP servers execute code and reach external systems. Review them before committing them to a shared repository.
- Subagents with write access can make mistakes in parallel. Restrict tool access for review and exploration agents.
- Never put secrets in instruction files, skills or prompts. They are context, and context can leak into logs and outputs.
- A hook that hangs or fails closed can block all work. Test hooks on a clean checkout.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Agent ignores a rule | Rule is buried in a long file, or conflicts with another instruction. Shorten and sharpen it, or enforce it with a hook. |
| Agent loads the wrong skill | Skill descriptions overlap. Rewrite descriptions to state when to use and when not to use. |
| Session quality degrades over time | Context is saturated. Compact or start a new session. |
| Slow responses | Too many skills, subagents or MCP servers loading descriptions. Audit what is actually used. |
| Hook blocks everything | Hook fails on edge cases. Check its exit conditions and test it manually. |

## Further reading

- [Claude Code documentation: Memory](https://code.claude.com/docs/en/memory)
- [Claude Code documentation: Skills](https://code.claude.com/docs/en/skills)
- [Claude Code documentation: Subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code documentation: Hooks](https://code.claude.com/docs/en/hooks)
- [Claude Code documentation: MCP](https://code.claude.com/docs/en/mcp)
- [AGENTS.md](https://agents.md/)

## See also

- [DOTNET_AI_SKILLS.md](../languages/dotnet/DOTNET_AI_SKILLS.md) — Microsoft's skills and plugins for .NET agents.
- [START_HERE.md](../../guides/START_HERE.md) — how to ask an AI for help and evaluate its answers.
- [CONTRIBUTING.md](../../CONTRIBUTING.md) — repository rules for AI-assisted contributions.
