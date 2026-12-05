# ADR-0012: Agents run in GitHub Actions; agent teams run locally

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev, PO
- **Issue:** #1
- **Applies to:** sdlc

## Context

The team wants every SDLC step to run in GitHub Actions, with a human merging each PR. Agent teams (a lead
plus teammates messaging each other) need an interactive Claude Code session and are experimental
([Claude Code docs](https://code.claude.com/docs/en/agent-teams)), so they cannot run inside a workflow.

## Options considered

1. **Claude Code GitHub Action with `ANTHROPIC_API_KEY` for every pipeline step; subagents and parallel jobs
   for parallel work; agent teams and cross-session messaging as scripted local demos.**
2. Agents only on developers' laptops.

## Decision

Option 1. Agent workflows run only for repository collaborators, with a tool allowlist, a turn limit and a
concurrency group. Each agent PR records the workflow name, run ID and model.

## Consequences

- Positive: every step leaves a run log, an issue thread and a PR.
- Negative: API cost per run; teams are shown outside the pipeline.
- Follow-ups: workflow files and limits in Phase 2; `docs/demos/agent-teams.md`.

## How it is enforced

Workflow permissions and `author_association` checks; protected `.github/workflows/` path.
