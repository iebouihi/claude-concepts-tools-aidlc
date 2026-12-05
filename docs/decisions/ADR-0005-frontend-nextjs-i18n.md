# ADR-0005: Frontend on Next.js with French and English

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Designer, Senior Dev
- **Issue:** #1
- **Applies to:** web

## Context

The team chose Next.js and React. The app targets Moroccan interior designers and must support French and
English. Next.js 16 is the current major line; 16.4.1 and later carry the October 2026 security fixes
([nextjs.org blog](https://nextjs.org/blog)).

## Options considered

1. **Next.js 16 App Router, React, TypeScript, `next-intl`; locale in the URL (`/fr`, `/en`), `fr` default.**
2. A client-only React SPA with an i18n library.

## Decision

Option 1. All user-facing text uses message keys in `messages/fr.json` and `messages/en.json`. Money is shown
in MAD and dates in the locale's format. Tests: Vitest for units, Playwright for end-to-end.

## Consequences

- Positive: server rendering and routing out of the box; shareable localized URLs.
- Negative: two message files to keep in sync.
- Follow-ups: CI check that both locales have the same keys (Phase 1). Arabic and right-to-left layout are out
  of scope.

## How it is enforced

i18n key-parity check in CI; review rule for hard-coded strings.
