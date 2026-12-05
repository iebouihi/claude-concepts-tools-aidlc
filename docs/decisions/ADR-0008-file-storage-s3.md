# ADR-0008: Private S3 bucket with presigned URLs for files

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev, QA
- **Issue:** #1
- **Applies to:** api, web, infra

## Context

Atelier stores croquis, photos and renders, CAD files (DXF, DWG, 3ds Max) and PDF invoices and deliverables.
Some are large, and they belong to the designer's clients.

## Options considered

1. **One private S3 bucket; browser uploads and downloads through short-lived presigned URLs issued by the API.**
2. Files stored in PostgreSQL.
3. Files streamed through the API.

## Decision

Option 1. Object keys are `{projectId}/{kind}/{uuid}`; the database keeps metadata only. Block public access,
server-side encryption and versioning are on. The API checks the user's access to the project before issuing
a URL.

## Consequences

- Positive: the database stays small; the API does not carry large payloads.
- Negative: upload completion must be confirmed back to the API; orphaned objects need a cleanup rule.
- Follow-ups: size and type limits per file kind are set in the first file feature's spec.

## How it is enforced

Terraform bucket policy and public-access block; `checkov`; API authorization tests.
