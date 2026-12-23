---
title: "Cloudflare Pages & Workers Deployment"
description: "Deploy static docmd documentation sites to Cloudflare Pages or Workers Static Assets with generated wrangler.jsonc, _headers, and _redirects."
type: guide
---

Deploy `docmd` to Cloudflare's global edge network using `docmd deploy --cloudflare` (generating `wrangler.jsonc`, `_headers`, and `_redirects` from your `config.redirects`) or via the Cloudflare Pages Git integration.

## Automated setup with CLI

Generate ready-to-deploy Cloudflare configuration files in one command:

```bash
npx @docmd/core deploy --cloudflare
```

This creates:

- **`wrangler.jsonc`**: Static assets binding pointing to `./site/` with clean directory routing.
- **`public/_headers`**: Cache-control and baseline security headers copied to your site root.
- **`public/_redirects`**: Edge redirect rules exported automatically from `redirects` in `docmd.config.json`.

Deploy directly from your terminal with Wrangler:

```bash
npx @docmd/core build && npx wrangler deploy
```

## Cloudflare Pages Git setup

1. Open **Workers & Pages -> Create -> Pages** in the Cloudflare Dashboard and connect your repository.
2. Configure the build settings:

| Setting | Value |
| :--- | :--- |
| **Framework preset** | `None` |
| **Build command** | `npx @docmd/core build` |
| **Build output directory** | `site` |

3. Set `"url"` in `docmd.config.json` to match your custom domain (`https://docs.example.com`).

## Related

::: grids
    ::: grid
        ::: tile "Deployer CLI" url:"./deployer.md" icon:"upload-cloud" description:"Generate configs for GitHub Pages, Cloudflare, Vercel, Netlify, Docker, NGINX, and Caddy." /:::
    :::
    ::: grid
        ::: tile "Redirects" url:"../configuration/redirects.md" icon:"arrow-right-left" description:"Configure static redirects exported into Cloudflare _redirects." /:::
    :::
:::
