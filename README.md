# Claude concepts & tools in an AI-native SDLC

This repo shows Claude Code concepts working together on a realistic product, following Anthropic's
[AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).

**The product — Atelier.** A workspace where an interior designer manages croquis, images, invoices and
deliverables in one place, and requests AutoCAD / 3ds Max drafts from an external AI. The app is
available in French (default) and English, for a Moroccan context.

**The team.** Product Owner, UI/UX Designer, Senior Developer and QA. Each human works with a Claude
persona that drafts and challenges; the human always has the final word.

## What it demonstrates

| Concept | Where to look |
| --- | --- |
| Living context (`CLAUDE.md`, decision records) | [`CLAUDE.md`](CLAUDE.md), [`docs/decisions/`](docs/decisions/INDEX.md) |
| Skills (institutional knowledge) | `.claude/skills/` *(Phase 2)* |
| Agents and subagents with scoped tools | `.claude/agents/` *(Phase 2)* |
| Hooks as deterministic guardrails | `.claude/settings.json`, `.claude/hooks/` *(Phase 2)* |
| Parallel work (subagents, parallel jobs, worktrees) | `.github/workflows/` *(Phase 2)*, [`docs/demos/`](docs/demos/README.md) |
| Agent teams and cross-session messaging | [`docs/demos/`](docs/demos/README.md) *(local, interactive)* |
| MCP (mock CAD-generation service) | `services/cad-generator-mock/` *(Phase 2)* |
| Headless Claude in CI, PR review, `@claude` | `.github/workflows/` *(Phase 2)*, [`REVIEW.md`](REVIEW.md) |
| Anti-hallucination, guardrails, governance | [`docs/sdlc/guardrails.md`](docs/sdlc/guardrails.md) |

## How work flows

Every change starts as a GitHub issue and ends as a merged PR. See [`docs/sdlc/README.md`](docs/sdlc/README.md).

1. **Propose** — the stage owner opens an issue from a template.
2. **Draft and challenge** — the Claude persona replies with a draft and a Challenges checklist.
3. **Discuss** — the human answers each challenge; `@claude` revises.
4. **Approve** — the human adds the `approved` label; the challenge gate checks every challenge is ticked.
5. **Condense** — the agent opens a PR with the stage artifact and any decision record.
6. **Merge** — a human merges. That is the final word, and it opens the next stage.

## Stack

Next.js + React · Spring Boot · PostgreSQL · Terraform on AWS (`eu-north-1`, one `dev` environment).
Reasons are in the [decision records](docs/decisions/INDEX.md).

## Status

| Phase | Content | State |
| --- | --- | --- |
| 0 | Governance basics: this README, `CLAUDE.md`, `REVIEW.md`, ADRs, templates, labels | In review (#1) |
| 1 | Technical foundation: api, web, docker-compose, CI, Terraform, deploy/destroy | Not started |
| 2 | Agent configuration: settings, hooks, agents, skills, loop workflows, CAD mock, demos | Not started |
| 3 | First feature, opened by the PO | Not started |

## Required repository setup

- Secrets: `ANTHROPIC_API_KEY`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (dedicated CI IAM user).
- The Claude GitHub App installed on this repo.
- Branch protection on `main`: see [`docs/sdlc/branch-protection.md`](docs/sdlc/branch-protection.md).
