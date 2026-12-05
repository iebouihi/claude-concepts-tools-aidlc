# ADR-0001: Record decisions as ADRs in the repo

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** PO, Senior Dev
- **Issue:** #1
- **Applies to:** all

## Context

Requirements are drafted and discussed in GitHub issues. Claude agents start every run from the repository
(`CLAUDE.md` and the files it points to); issue threads are not loaded as context. Decisions that live only
in issues are invisible to agents and get re-litigated.

## Options considered

1. **ADRs in `docs/decisions/`** (MADR format), summarising the issue discussion.
2. **Decisions only in issues** or a wiki.
3. **Decisions inside `CLAUDE.md`.**

## Decision

Option 1. Every decision is a MADR file `docs/decisions/ADR-NNNN-<slug>.md` in English, linked to the issue
where it was discussed and listed in `INDEX.md`. Accepted ADRs are never edited: a new ADR supersedes them
and the old one's status becomes `Superseded by ADR-NNNN`. `CLAUDE.md` points to `INDEX.md` instead of
repeating decisions, which keeps it under one page.

## Consequences

- Positive: agents read the current decisions on every run; the git history is the audit trail.
- Negative: one extra file per decision; `INDEX.md` must be kept in sync.
- Follow-ups: module `CLAUDE.md` files list the ADRs that constrain them.

## How it is enforced

Review rule 2 in `REVIEW.md`. Phase 2 adds a hook that blocks edits to accepted ADRs and a CI check that
every ADR appears in `INDEX.md`.
