# ADR-0007: PostgreSQL 16 on RDS for dev, Docker locally

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev
- **Issue:** #1
- **Applies to:** api, infra

## Context

The team chose PostgreSQL and a minimal `dev` environment.

## Options considered

1. **RDS PostgreSQL, smallest burstable instance, single-AZ, encrypted, not publicly accessible.**
2. Aurora Serverless v2.
3. PostgreSQL in a container on ECS.

## Decision

Option 1 in `dev`; `postgres:16` in `docker-compose` for local runs and Testcontainers for tests.
Credentials are generated and stored by AWS (Secrets Manager), never in Terraform variables or the repo.

## Consequences

- Positive: lowest cost and simplest managed option.
- Negative: no high availability (acceptable for a demo); data is lost on `destroy-dev` unless a snapshot is kept.
- Follow-ups: `destroy-dev` skips the final snapshot by default; documented in the workflow.

## How it is enforced

Terraform module; `checkov` in CI flags public access or missing encryption.
