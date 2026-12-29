# Ego Hygiene Store · historical reference

**Looking for the shop?** Go to [egohygiene/egohygiene.io](https://github.com/egohygiene/egohygiene.io).
That repository owns the landing page, the shared shop at `/store`, the Incompris
collection and artist pages. [File new issues there](https://github.com/egohygiene/egohygiene.io/issues/new/choose)
or follow [the launch plan](https://github.com/egohygiene/egohygiene.io/issues/31).

This repository preserves the earlier React and Vite app, mock and Fourthwall
adapters, cart examples, research and MIT license. Treat it as read-only.
[Website #100](https://github.com/egohygiene/egohygiene.io/issues/100) tracks the
[handoff of all 16 issues](https://github.com/egohygiene/egohygiene.io/blob/main/docs/migration/store-retirement/backlog.md)
and GitHub archive status. See [ADR-0005](DECISIONS.md#adr-0005-select-the-website-as-the-v1-storefront-owner).

## Inspecting the reference locally

The repository boots in **mock commerce mode**, so it runs immediately without
credentials. Fourthwall mode additionally requires a Storefront token and
checkout-domain configuration; configured code is not evidence of a qualified
live purchase path.

Start architecture work with the [current handoff](docs/context/current-state.md).
It links the launch discussion and the cross-repository plan. A configured
adapter does not establish provider qualification or a production-ready shop.

## Architecture

```text
Browser
  -> storefront application
      -> commerce port
          -> mock adapter (default)
          -> Fourthwall Storefront API adapter
              -> Fourthwall hosted checkout
```

The UI never imports Fourthwall-specific response shapes. Provider data is
normalized behind `@egohygiene/commerce`, which keeps the application ready for
another provider or a server-side proxy later.

## Requirements

- Node.js 22 or newer
- Corepack
- pnpm 10

## Run locally

```bash
corepack enable
pnpm install
cp .env.example .env.local
pnpm dev:store
```

Open:

```text
http://localhost:5173/store/
```

## Historical Fourthwall setup

Edit `.env.local`:

```dotenv
VITE_COMMERCE_PROVIDER=fourthwall
VITE_FOURTHWALL_STOREFRONT_TOKEN=ptkn_replace_me
VITE_FOURTHWALL_CHECKOUT_DOMAIN=your-shop.fourthwall.com
```

Then restart the development server.

See [`docs/fourthwall-setup.md`](docs/fourthwall-setup.md).

## Commands

```bash
pnpm dev:store
pnpm build
pnpm preview:store
pnpm format
pnpm lint
pnpm typecheck
pnpm test
pnpm test:e2e
pnpm check
```

## Deployment belongs to the website

The accepted [website decision](https://github.com/egohygiene/egohygiene.io/issues/75)
uses one build for the home page, shop and artist routes. The Vercel configuration,
`/store/` base and [old proxy example](docs/domain-routing.md) are retained for
historical inspection. Do not deploy this app or connect a second shop.
[Website #89](https://github.com/egohygiene/egohygiene.io/issues/89) owns the host,
DNS, deep link and rollback checks.

## Preserved scope

Included:

- mock product catalog
- Fourthwall product collection adapter
- product listing and product-detail routes
- provider-neutral cart operations
- hosted-checkout redirect
- persistent cart identifier
- responsive shell with reduced-motion styles; accessibility qualification remains
- dark cosmic visual foundation
- unit and end-to-end test scaffolding
- Vercel and GitHub Actions configuration

Deliberately deferred:

- customer accounts
- order-history UI
- webhooks
- analytics
- search
- product reviews
- inventory administration
- custom Fourthwall Platform API operations

## License

MIT
