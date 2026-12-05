# ADR-0002: One monorepo

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev
- **Issue:** #1
- **Applies to:** all

## Context

Each stage commits an artifact (intent, spec, plan, code, tests, infra) and the next stage builds on it.
Agents need the spec, the decisions and the code in one context.

## Options considered

1. **Monorepo**: `apps/api`, `apps/web`, `services/`, `infra/`, `evals/`, `docs/`, `.claude/`.
2. **One repo per component** (api, web, infra).

## Decision

Option 1.

## Consequences

- Positive: one PR can carry spec, code, infra and ADR together; one `CLAUDE.md` hierarchy; one issue tracker.
- Negative: CI must run only the jobs for changed paths; repo-wide permissions are coarser.
- Follow-ups: path filters in every CI workflow (Phase 1).

## How it is enforced

Folder layout documented in `README.md` and `CLAUDE.md`; CI path filters.
