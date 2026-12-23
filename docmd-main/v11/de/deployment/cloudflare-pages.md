---
title: "Deployment auf Cloudflare Pages & Workers"
description: "Veröffentliche statische docmd-Dokumentationen auf Cloudflare Pages oder Workers Static Assets mit automatisch erzeugten wrangler.jsonc, _headers und _redirects."
type: guide
---

Veröffentliche `docmd` im globalen Edge-Netzwerk von Cloudflare entweder über `docmd deploy --cloudflare` (erzeugt `wrangler.jsonc`, `_headers` und `_redirects` aus `config.redirects`) oder über die Git-Integration von Cloudflare Pages.

## Automatische Einrichtung per CLI

Erzeuge einsatzbereite Cloudflare-Konfigurationsdateien mit einem einzigen Befehl:

```bash
npx @docmd/core deploy --cloudflare
```

Dabei entstehen:

- **`wrangler.jsonc`**: Static-Assets-Binding auf `./site/` mit sauberem Verzeichnis-Routing.
- **`public/_headers`**: Cache-Control- und grundlegende Sicherheits-Header, die in dein Website-Stammverzeichnis kopiert werden.
- **`public/_redirects`**: Edge-Weiterleitungsregeln, die automatisch aus `redirects` in `docmd.config.json` exportiert werden.

Veröffentliche direkt aus deinem Terminal mit Wrangler:

```bash
npx @docmd/core build && npx wrangler deploy
```

## Git-Einrichtung mit Cloudflare Pages

1. Öffne im Cloudflare-Dashboard **Workers & Pages -> Create -> Pages** und verbinde dein Repository.
2. Konfiguriere die Build-Einstellungen:

| Einstellung | Wert |
| :--- | :--- |
| **Framework preset** | `None` |
| **Build command** | `npx @docmd/core build` |
| **Build output directory** | `site` |

3. Setze `"url"` in `docmd.config.json` auf deine eigene Domain (`https://docs.example.com`).

## Weiterführend

::: grids
    ::: grid
        ::: tile "Deployer-CLI" url:"./deployer.md" icon:"upload-cloud" description:"Erzeuge Konfigurationen für GitHub Pages, Cloudflare, Vercel, Netlify, Docker, NGINX und Caddy." /:::
    :::
    ::: grid
        ::: tile "Weiterleitungen" url:"../configuration/redirects.md" icon:"arrow-right-left" description:"Konfiguriere statische Weiterleitungen, die in Cloudflare-_redirects exportiert werden." /:::
    :::
:::
