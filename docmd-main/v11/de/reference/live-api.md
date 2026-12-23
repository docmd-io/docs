---
title: "Live-Editor"
description: "Starte das neu gestaltete Browser-Markdown-Studio @docmd/live lokal, baue eigenständige statische Bundles oder bette Live-Kompilierung in Web-Apps ein."
type: reference
---

`@docmd/live` führt den `docmd`-Markdown-Parser und den Default-UI-v2-Renderer vollständig im Browser aus, ganz ohne Server-Backend. Nutze es lokal für komfortables Schreiben mit Live-Vorschau, deploye ein eigenständiges statisches Studio (wie [live.docmd.io](https://live.docmd.io)) oder bette `docmd.compile()` in CMS-Vorschaufenster ein.

::: button "live.docmd.io öffnen" url:"external:https://live.docmd.io" icon:"external-link" /:::

## Lokal starten

```bash
# Installiert @docmd/live bei Bedarf automatisch und öffnet das Split-Pane-Studio
npx @docmd/core live

# Kompiliert ein eigenständiges statisches Live-Editor-Bundle ohne Serverstart
npx @docmd/core live --build-only
```

`@docmd/live` ist von `@docmd/core` getrennt und wird erst bei Bedarf installiert, damit statische Website-Builds schlank bleiben.

## Studio-Funktionen

- **Default-UI-v2-Vorschau**: Live-Umschalter für alle 7 Farbpaletten (`default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`) sowie synchronisierte Syntaxhervorhebung im hellen und dunklen Modus.
- **Viewport-Umschaltung**: Wechsle mit einem Klick zwischen den Vorschaugrößen **Fluid**, **Tablet** und **Mobile**.
- **Interaktive v0.11-Vorlagen**: Integrierte Starter-Vorlagen für Container (`diff`, `colors`, `tabs`, `code-group`, `filetree`, `param`, `tile`), API-Referenz-Layouts und Mermaid-Diagramme mit `securityLevel: 'strict'`.
- **Sofort zurücksetzen**: Stelle das Standard-Starter-Markdown jederzeit wieder her.

## In Webanwendungen einbetten

Lade Stylesheet und Browser-Bundle per CDN oder über selbst gehostete statische Dateien und rendere Markdown mit `docmd.compile()` in ein isoliertes `<iframe srcdoc>`:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
<script>
  async function renderPreview(markdown) {
    const html = await docmd.compile(markdown, {
      title: "Live-Vorschau",
      theme: { appearance: "light", palette: "indigo" }
    });
    document.getElementById("preview-frame").srcdoc = html;
  }
</script>
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "Browser- & Events-API" url:"../api/browser.md" icon:"globe" description:"Vollständige Referenz zu docmd.compile(), Universal Modal und Client-Events." /:::
    :::
    ::: grid
        ::: tile "Build- & Workspace-API" url:"../api/build.md" icon:"code-2" description:"buildLive() programmatisch aus Node.js-Pipelines aufrufen." /:::
    :::
:::
