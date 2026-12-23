---
title: "Deployment auf Netlify"
description: "Veröffentliche statische docmd-Dokumentationen auf Netlify mit npx @docmd/core deploy --netlify, automatisch erzeugter netlify.toml, Headern und Export von config.redirects."
---

Erzeuge Netlify-Build-Manifeste passend zu deiner Projektkonfiguration:

```bash
npx @docmd/core deploy --netlify
```

## Erzeugte Konfiguration

Die erstellte Datei `netlify.toml` konfiguriert Build-Umgebung, Ausgabeverzeichnis und Header-Richtlinien:

* **Build-Befehl**: Führt `npm install @docmd/core && npx @docmd/core build` aus.
* **Veröffentlichungsverzeichnis**: Synchronisiert mit `config.out` (`site`).
* **Header-Richtlinien**: Aktiviert unveränderliches Caching für statische Assets und No-Cache-Regeln für HTML-Einstiegsseiten.
* **Weiterleitungsregeln**: Konfiguriert Rewrites von `/*` auf `/index.html`, wenn `layout.spa: true` gesetzt ist.

```toml "netlify.toml"
[build]
  command = "npx @docmd/core build"
  publish = "site"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

## Deployment ausführen

Verbinde dein Git-Repository in Netlify für automatische Builds bei jedem Push oder veröffentliche über die Netlify CLI:

```bash
npm install -g netlify-cli
netlify deploy --prod
```

::: callout tip "Neu erzeugen" icon:refresh-cw
Führe `npx @docmd/core deploy --netlify --force` erneut aus, sobald du `out` oder `url` in `docmd.config.json` änderst.
:::
