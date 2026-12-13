# Development-tool update — 2026-12-13

Source inputs: Store #27 head `1c3682a0b4f22d0eceea0941bda4e940e9e5a922`
and verified main `f81f8ab09e7cd2ce509ca158ccb1507f6f439b54`.
The current session authorizes merging the remaining organization pull requests.
Refs [the consolidated roadmap](https://github.com/egohygiene/.github/issues/96).

The reconciliation retains main's React 19.3 and TypeScript 7 requirements,
updates the development tools, and regenerates the lock with pnpm 10.14.0.
Biome 2.6's canonical formatter also reformats existing Markdown tables and
trailing whitespace; historical source identities and ownership decisions remain.
No application behavior, commerce provider, deployment or retirement rule changes.

On Node 24.21.0, `pnpm install --ignore-scripts` and `pnpm check` passed:
workspace boundaries, formatting, lint, all type checks, two unit tests and the
Vite 8.4.2 production build. Turbo warns that no output files are configured for
several type-check-only builds/tests; it does not report a failed task.

`pnpm test:e2e` reached the single Chromium scenario but could not launch:
the exact Playwright chromium_headless_shell-1259 executable is not installed.
This is an unavailable browser prerequisite, not a passing browser test. No
browser download or hosted workflow dispatch/rerun was attempted in this sweep.

Next: merge this source checkpoint, qualify the exact supported browser lane,
and retain website #100/#115 source-preservation/retirement and provider/product
acceptance separately. Website remains the accepted sole V1 storefront owner.
