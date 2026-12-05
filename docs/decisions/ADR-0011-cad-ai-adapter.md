# ADR-0011: External CAD AI behind an adapter, mocked for now

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** PO, Senior Dev
- **Issue:** #1
- **Applies to:** api, services

## Context

Atelier asks an external AI to turn croquis and room dimensions into AutoCAD and 3ds Max drafts. No vendor is
chosen. Generated plans can contain wrong dimensions, which would mislead a client if delivered unchecked.

## Options considered

1. **A `CadGenerator` port in the `cad` package; an HTTP adapter per vendor; a mock service for dev and tests.**
2. Call one vendor's API directly from the feature code.

## Decision

Option 1. Generation is an asynchronous job (`requested → running → succeeded | failed`). The mock in
`services/cad-generator-mock/` exposes the same contract over HTTP and as an MCP server, returns a real DXF
built from the input dimensions and a placeholder `.max` file. Every generated file is labelled
**AI draft** and cannot become a deliverable until a designer validates it.

## Consequences

- Positive: agents and tests can run the whole flow without a vendor; swapping vendors touches one adapter.
- Negative: the mock's DXF is simple geometry, not a realistic plan.
- Follow-ups: dimension validation rules and evals for generated output are defined in the CAD feature spec.

## How it is enforced

ArchUnit rule: only the adapter package calls external HTTP; API rule: no AI draft becomes a deliverable
without a validation record.
