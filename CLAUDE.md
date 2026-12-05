# CLAUDE.md

Atelier: a workspace for interior designers (croquis, images, invoices, deliverables, AI CAD drafts).
Monorepo: `apps/api` (Spring Boot), `apps/web` (Next.js), `services/`, `infra/` (Terraform), `docs/`.

## Before you act

- Read [`docs/decisions/INDEX.md`](docs/decisions/INDEX.md). Accepted ADRs are binding. If your change
  contradicts one, stop and propose a new ADR instead.
- Read the `CLAUDE.md` of the module you touch (`apps/api/`, `apps/web/`, `infra/`).
- Work from an issue. Every PR links its issue and cites requirement IDs (`REQ-F001-03`) when they exist.

## Your role

You draft and challenge; humans decide. You never approve, merge, or deploy.
- Cite a source for every claim: issue, file path, ADR, or URL. If you cannot, list it under **Assumptions**.
- Say "I don't know" rather than guess. Never invent APIs, libraries, versions or figures.
- Prove work is done with test or build output, not with a statement.

## Conventions

- English for code, docs, issues, PRs and ADRs. User-facing text goes through i18n keys (`fr` default, `en`).
- Feature artifacts live in `docs/features/F-NNN-<slug>/` (`intent.md`, `spec.md`, `design.md`, `plan.md`, `test-plan.md`).
- New decision → new ADR from [`docs/decisions/template.md`](docs/decisions/template.md) + a line in `INDEX.md`.
  Never edit an accepted ADR; supersede it.
- One logical change per PR. Conventional commit messages (`feat:`, `fix:`, `docs:`, `chore:`, `infra:`).

## Commands

Added in Phase 1 (build, test, lint, local run).

## Recurring mistakes to avoid

None recorded yet. Add one line here each time a review catches the same mistake twice.
