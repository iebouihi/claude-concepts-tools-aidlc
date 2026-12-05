# ADR-0013: MVP sign-in with Spring Security local accounts and JWT

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** PO, Senior Dev
- **Issue:** #1
- **Applies to:** api, web

## Context

The MVP needs designers to sign in and see only their own projects. The environment is a minimal `dev` demo.

## Options considered

1. **Spring Security with local accounts (email + password hashed with a modern adaptive hash), short-lived
   JWT access tokens in an HTTP-only cookie.**
2. Amazon Cognito user pool.
3. A third-party identity provider.

## Decision

Option 1. One role (`DESIGNER`) in the MVP; every query is scoped to the signed-in designer. Client access to
deliverables is out of scope until its own feature.

## Consequences

- Positive: no extra infrastructure; easy to test.
- Negative: password reset, MFA and account lockout are ours to build; a later move to an identity provider
  needs a superseding ADR.
- Follow-ups: the signing key lives in AWS Secrets Manager, never in the repo.

## How it is enforced

Authorization tests per endpoint; secret scanning; review rule 5.
