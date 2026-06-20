---
name: team-specialization
description: Team specialties, tech stack, architecture, epics, scrum, tech-lead workflow. Use when defining or changing project team specialties, architecture style, tech stack, epics, or cross-agent process.
---

# Team Specialization

Use this skill when a task involves team composition, agent specialties, architecture style, tech stack, epics, scrum ceremonies, technical leadership, or changes to how work is routed.

## Core idea

Team specialties are project-specific and may evolve. The current project can start with defaults, but the `tech-lead` proposes the technical shape and the `team-lead` approves it before implementation.

## Default agent map

| ID | Agent | Default specialty |
| --- | --- | --- |
| 0 | `team-lead` | Task triage, model fairness, approval, logging, integration governance |
| 1 | `scrum-master` | Epics, backlog shape, acceptance criteria, meetings, dependencies |
| 2 | `tech-lead` | Architecture, tech stack, module boundaries, engineering tradeoffs |
| 3 | `product-owner` | Product vision, MVP scope, feature priority, business acceptance criteria |
| 4 | `ux-designer` | User journeys, interaction design, accessibility, visual acceptance criteria |
| 5 | `platform-devops` | Deployment, environments, CI/CD, observability, operational risk |
| 6 | `domain-specialist` | Project-specific domain rules, terminology, workflows, quality criteria |
| n/a | `frontend-worker` | UI implementation, React, styling, accessibility, visual QA |
| n/a | `backend-worker` | APIs, services, data flow, persistence, server-side tests |
| n/a | `qa-worker` | Repro, tests, Playwright, API probes, verification evidence |
| n/a | `reviewer` | Diff review, regression risk, missing tests, integration risk |
| n/a | `explorer` | Read-only context gathering and codebase discovery |

## Specialty contract template

When defining or changing project specialties, capture:

```markdown
# Project Team Specialization

- status: draft|approved|superseded
- proposed_by: tech-lead|scrum-master|team-lead|other
- approved_by: team-lead|pending
- approved_at: <ISO-8601 or pending>

## Product/context constraints

<What the project needs and what risks matter.>

## Architecture

- style: <modular monolith|service split|serverless|data pipeline|other>
- rationale: <why this fits now>
- alternatives_rejected: <tradeoffs>

## Tech stack

- backend: <Go|Python|other + rationale>
- frontend: <Vite React|other + rationale>
- persistence: <choice + rationale>
- infrastructure: <choice + rationale>
- verification: <test/QA strategy>

## Team specialties

| Agent | Specialty | Scope | Escalates to |
| --- | --- | --- | --- |

## Change policy

<What evidence allows the team to revisit stack, architecture, or specialties.>
```

## Architecture defaults

- Start from modular monolith when there is no concrete reason to split services.
- Prefer explicit module boundaries and simple deployment over premature distribution.
- Prefer Go for production backends when APIs, services, concurrency, strong typing, and deployable binaries are central.
- Prefer Python when ML/data, scripting, automation, notebooks, scientific ecosystems, or rapid prototyping dominate.
- Prefer Vite + React for frontend unless product constraints justify another frontend stack.

## Epic formation standard

1. `product-owner` captures product goal, target users, MVP scope, non-goals, priority, and business acceptance criteria.
2. `scrum-master` captures scope, epics, stories, acceptance criteria, dependencies, and meeting notes.
3. `tech-lead` proposes architecture, stack, module boundaries, and technical slices.
4. `ux-designer`, `platform-devops`, and `domain-specialist` join when UX, ops, or domain risk matters.
5. Developers join refinement to identify implementation risks and verification steps.
6. `team-lead` approves stack/architecture/specialty changes and chooses fair agents/models.
7. Work is split into epics, stories, owners, worktrees, and verification commands.

## Change policy

Stack, architecture, and team specialty can change during development, but each change needs:

- evidence or new constraint,
- proposed adjustment,
- tradeoff and migration plan,
- verification plan,
- `team-lead` approval before implementation.
