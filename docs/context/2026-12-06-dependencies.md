# Dependency reference checkpoint — 2026-12-06

This checkpoint qualifies the preserved commerce reference for the production
dependency update in [Store #26](https://github.com/egohygiene/store/pull/26).
The accepted website-owned storefront boundary and separate source-retirement,
provider and publication work remain unchanged.

## Sources

- Current main before integration: `e97ee727e6c2300e804579cf2122d34d4c162158`.
- Original dependency candidate: `cf07396998f2f66b593c68a65096c09fa75e0e1a`.
- Reconciled source actually checked: `4775e9a63e3daebb2f3423cd2ee8a486e723d029`. This combines
  the current ownership documentation with the unchanged dependency candidate.
- The containing documentation commit and final provider merge are recorded by
  the PR; they are not invented here.

The frozen lock selects React/React DOM 19.3.1, React types 19.3.0,
React Router 7.18.4 and Zod 4.6.7. Package dependency direction, mock mode,
provider isolation and hosted checkout remain the existing interfaces.

## Actual validation

Using Node 24.19.0 and declared pnpm 10.14.0:

- `pnpm install --frozen-lockfile` passed.
- `pnpm check` passed workspace checks, formatting, lint, four package typechecks,
  five unit tests and the production reference build. The existing store-ui
  target explicitly has no tests; that is not additional coverage.
- Historical CI has an end-to-end failure; this checkpoint does not relabel it.
  [Store #32](https://github.com/egohygiene/store/issues/32) retains the cart and
  real hosted-checkout qualification. No browser/provider session or purchase
  was executed here.

No provider credentials, account configuration, workflow triggers, deployment,
source migration, source retirement or publication changed. The local build
establishes a buildable reference, not customer-facing deployment acceptance.

## Next action

Merge this reviewed production dependency selection, then reconcile and qualify
[Store #27](https://github.com/egohygiene/store/pull/27), including its Vitest and
Vite React plugin major updates, against the updated main. Preserve the existing
ownership and provider acceptance gates; no new product decision is required by
this dependency checkpoint.
