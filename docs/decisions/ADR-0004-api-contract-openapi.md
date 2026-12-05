# ADR-0004: OpenAPI contract and generated TypeScript client

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev, Designer
- **Issue:** #1
- **Applies to:** api, web

## Context

Backend and frontend agents may work in parallel on the same feature. Without a shared contract, they can
each invent field names that do not match.

## Options considered

1. **OpenAPI generated from the Spring code (springdoc); typed TypeScript client generated from it.**
2. Contract-first YAML written by hand.
3. Hand-written `fetch` calls in the web app.

## Decision

Option 1. The API publishes `openapi.json`; CI regenerates the web client and fails if the committed client
differs.

## Consequences

- Positive: a contract change is visible in the PR diff; the web build breaks on a mismatch.
- Negative: generated code in the repo; a generation step in CI.
- Follow-ups: choose the generator in Phase 1 and record it in `apps/web/CLAUDE.md`.

## How it is enforced

CI "client up to date" check (Phase 1).
