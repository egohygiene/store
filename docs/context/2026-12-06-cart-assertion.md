# Mock cart assertion checkpoint — 2026-12-06

This checkpoint repairs the preserved commerce reference's existing mock-cart
browser assertion. The website remains the accepted customer-facing storefront.

## Source and failure

- Main before the change: `d673126f6d0e6e6d9d07cc5eba71e5f95f589a58`.
- [Actual main CI](https://github.com/egohygiene/store/actions/runs/47631204829)
  passes Quality gates but fails the end-to-end journey at
  `tests/e2e/storefront.spec.ts:14`.
- The global text locator matches both the product's version option and the
  cart's selected-variant text, causing Playwright's strict-mode refusal.

## Repair and boundary

Scope the selected-variant assertion to the existing cart dialog and require
exact text. The assertion now proves that the cart contains the selected
variant; an option outside the cart cannot satisfy it. Existing navigation,
add-to-cart interaction and dialog-visibility checks remain in place.

Only this test and the required checkpoint notes change. The production
application, dependencies, runtime pins, workflow, mock mode, provider boundary
and disabled activation states are unchanged. No account, checkout, purchase,
deployment or source-retirement action is performed.

## Executable acceptance

The existing public CI supplies the exact candidate results through its
`Quality gates` (`pnpm check`) and `End-to-end tests` (`pnpm test:e2e`) jobs.
Those jobs retain frozen-lockfile installation and the existing Chromium setup.
The pull request records the actual immutable head and workflow result; this
note does not predict a pass before execution.

This task's execution workspace failed to start, so no local execution is
claimed. A passing mock-cart journey does not establish real hosted checkout
or provider acceptance under [#32](https://github.com/egohygiene/store/issues/32).

## Next action

Review this bounded repair against its actual public CI, then continue the
separate development-tool qualification in
[#27](https://github.com/egohygiene/store/pull/27). Preserve the website-owned
storefront and existing provider, publication and retirement gates.
