# ADR-0010: Approval model — demo mode now, team mode later

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** PO
- **Issue:** #1
- **Applies to:** sdlc

## Context

One human plays PO, Designer, Senior Dev and QA for the demo; a real team would have four accounts. GitHub
does not let a PR author approve their own PR, so required reviews per role cannot work with one account.

## Options considered

1. **Demo mode:** the PR template has a sign-off checkbox per role; a required `role-signoff` check reads them.
   **Team mode:** `CODEOWNERS` maps paths to role teams and branch protection requires their review.
2. Require reviews now and bypass them as admin.

## Decision

Option 1. Demo mode is active. `.github/CODEOWNERS` is prepared but its rules are commented out.

## Consequences

- Positive: the workflow is identical in both modes; only settings change.
- Negative: in demo mode separation of duties between humans is simulated, and the docs say so.
- Follow-ups: switching to team mode = create the four teams, uncomment `CODEOWNERS`, require code-owner review
  (see `docs/sdlc/branch-protection.md`).

## How it is enforced

Branch protection on `main`; `role-signoff` check (Phase 2).
