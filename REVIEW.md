# Review policy

Used by the `reviewer` agent and by human reviewers. A PR is mergeable only when every **Blocking** item
passes. The reviewer agent comments; it never approves or merges.

## Blocking

1. **Traceability** — the PR links an issue. Code PRs cite the requirement IDs they implement, and each
   cited requirement has at least one test.
2. **Decisions** — the change respects accepted ADRs. A change to architecture, dependencies, the data
   model, security or infrastructure adds or cites an ADR.
3. **Evidence** — build and test output is green in CI. "It works" without output does not count.
4. **No invented facts** — new libraries, APIs and versions exist and are cited (official docs or registry).
5. **Secrets and data** — no credentials, tokens or real client data in the diff, logs or fixtures.
6. **Tests not weakened** — no deleted or loosened assertions to make a build pass, unless the PR explains why
   and the QA sign-off is ticked.
7. **Role sign-off** — the PR template's sign-off for the owning role is ticked (demo mode) or the code owner
   approved (team mode).

## Non-blocking (comment, don't block)

- Naming, readability, duplication.
- Missing i18n keys for user-facing text (blocking once Phase 1 adds the i18n check).
- Docs and `CLAUDE.md` updates that would help the next agent.

## How to comment

- One comment per finding, anchored to the line.
- Start with **Blocking:** or **Suggestion:**.
- State the rule, the evidence, and the smallest fix.
