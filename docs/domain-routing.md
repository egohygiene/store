# Domain Routing

## Accepted routing

[Website #75](https://github.com/egohygiene/egohygiene.io/issues/75) and
[ADR-0005](../DECISIONS.md#adr-0005-select-the-website-as-the-v1-storefront-owner)
select one build from `egohygiene/egohygiene.io`. It serves the landing page,
`/store`, collections and artist routes together. [Website #89](https://github.com/egohygiene/egohygiene.io/issues/89)
owns domain, route, asset, deep link and rollback checks. Existing documentation
subdomains may retain their own publishers.

The proxy example below is superseded. Do not use it to change DNS or deploy
another origin. The former repository name `egohygiene/website` points to
`egohygiene/egohygiene.io`.

## Earlier independent-deployment proposal

The storefront deploys independently but is presented beneath the main domain:

```text
https://egohygiene.io/store/
```

## Store project

The Vite build uses `/store/` as its public base. The store deployment includes
SPA and asset rewrites so its preview URL can resolve the prefixed paths.

## Main website gateway

The main `egohygiene/website` deployment should proxy the path while stripping
the prefix before forwarding to the independent store deployment.

Conceptual rule:

```json
{
  "source": "/store/:path*",
  "destination": "https://egohygiene-store.vercel.app/:path*"
}
```

Add an additional exact `/store` rule when the gateway platform requires it.

## Local development

The local URL is:

```text
http://localhost:5173/store/
```

React Router derives its basename from Vite's configured base path.
