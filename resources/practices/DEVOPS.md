---
title: DevOps levels
description: A seven-level learning model that connects version control, delivery automation, infrastructure, operations, and reliability.
category: practices
tags:
  - devops
  - ci-cd
  - docker
  - terraform
  - kubernetes
  - observability
  - sre
level: beginner
prerequisites:
  - Git basics
  - Command line
applies_to: repository
last_reviewed: 2026-12-20
sources:
  - Google, Site Reliability Engineering (error budgets)
  - Docker documentation
  - Terraform documentation
  - Kubernetes documentation
---

# DevOps levels

This document describes a seven-level learning model for the path from a code change to a reliable production system. It is a teaching sequence, not a maturity certification. Teams adopt these practices in different orders, and small systems may never need some of them.

## The model at a glance

| Level | Practice | Question it answers |
|---|---|---|
| 1 | Version control with Git | How do we record and revert changes? |
| 2 | CI/CD | Does the change build, pass the tests, and reach production? |
| 3 | Containers with Docker | Does it run the same way on every machine? |
| 4 | Infrastructure as code with Terraform | Can we recreate the server and its configuration? |
| 5 | Orchestration with Kubernetes | What keeps the application running when a process fails? |
| 6 | Metrics and observability | How do we detect a problem quickly? |
| 7 | Error budgets | When should we release, and when should we stop and fix? |

## Level 1: Git

A codebase changes constantly, and something eventually breaks. Git records each change, so a bad change can be identified and reverted.

What it provides: history, branching, review through pull requests, and a way back to a known state.

Limit: version control does not verify that the code works. It only preserves what was written.

## Level 2: CI/CD

Continuous integration builds the project and runs the tests on every push. Continuous delivery keeps the result ready to deploy. Continuous deployment publishes automatically when the checks pass.

What it provides: a failing test stops a broken change before production, and a passing change can be released in small, repeatable steps.

Limit: the pipeline only protects what the tests cover. A green pipeline with weak tests gives false confidence. Pipelines also need maintenance, secrets management, and a strategy for flaky tests.

## Level 3: Docker

An application that works on a developer machine can fail on a server with different runtime versions or system libraries. A container packages the application with its dependencies.

What it provides: a consistent runtime across development, test, and production. The same image can be promoted between environments.

Limit: containers share the host operating system kernel. They are not full virtual machines. Images need to be kept small, scanned for vulnerabilities, and rebuilt when base images change.

## Level 4: Terraform

A container still needs a server, network, and configuration. Manual setup is slow to reproduce and easy to drift. Terraform describes infrastructure in files and applies it through a plan.

What it provides: reproducible infrastructure, reviewable changes, and the ability to recreate an environment after a loss.

Limit: state management is critical and must be stored and protected. Secrets do not belong in plain Terraform files. Infrastructure as code does not replace application deployment, and a plan still needs review before apply.

## Level 5: Kubernetes

When an application runs as several replicas, something must restart a failed process, route traffic, and roll out new versions. Kubernetes manages a desired state: for example, three replicas of a service.

What it provides: self-healing, rolling updates, service discovery, and horizontal scaling.

Limit: Kubernetes adds significant operational complexity. A small application may be better served by a managed platform or a simpler container service. Running Kubernetes well requires knowledge of networking, storage, resource limits, and security.

## Level 6: Metrics and observability

Kubernetes can restart a failed process, but the team still needs to know that it happened. Metrics, logs, and traces show the state of the system.

What it provides: detection of abnormal behavior, faster diagnosis, and evidence for capacity decisions. Metrics are numeric series over time; logs carry event context; traces follow a request across components.

Limit: data without a question is noise. Collecting everything increases cost and can hide the signal. Start with the signals that support the service level objectives.

## Level 7: Error budgets

No system stays available 100% of the time. An error budget turns an availability target into an explicit allowance for failure.

For example, an SLO of 99.9% over a 30-day month allows about 43 minutes of unavailability:

```text
30 days = 43,200 minutes
0.1% of 43,200 = 43.2 minutes
```

What it provides: a shared rule for release decisions. While the budget remains, the team can keep shipping. When the budget is exhausted, the team prioritizes reliability work before new risk.

Limit: an error budget requires measurement, an agreed SLO, and the authority to pause releases. It is a management tool as much as a technical one, and it does not replace incident response.

## How to use the model

The levels build on each other: CI/CD assumes version control, containers assume a build process, and orchestration assumes containers. You can still learn them in any order.

Use the model to find the next gap, not to force every project through every level. A small team with a single service may stop at containers and managed hosting. A platform team may need all seven. The useful question is which problem each level solves for the system in front of you.

## See also

- [GIT.md](./GIT.md) - Git commands from basic to advanced
- [CODE_REVIEW.md](./CODE_REVIEW.md) - pull request review checklist
- [POST_MORTEMS.md](./POST_MORTEMS.md) - learning from production failures
- [SOFTWARE_DEVELOPMENT_PATH.md](../../guides/SOFTWARE_DEVELOPMENT_PATH.md) - Docker, CI/CD, and cloud in the learning path
