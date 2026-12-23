---
title: "Plugin-SDK"
description: "Schreibe typisierte docmd-Plugins mit @docmd/api definePlugin(), Build-Lebenszyklus-Hooks, bedingten Assets, Worker-Tasks und Live-Server-RPC-Actions."
type: reference
---

Ein `docmd`-Plugin ist ein ES-Modul, das einen Deskriptor und typisierte Lebenszyklus-Hooks über `definePlugin()` aus `@docmd/api` exportiert. Jeder Hook-Aufruf ist berechtigungsgeprüft und fehlerisoliert, sodass ein Drittanbieter-Plugin den Build nicht unbemerkt beschädigen oder zum Absturz bringen kann.

## Installation und Paket-Metadaten

Installiere `@docmd/api` als Entwicklungsabhängigkeit (schlanke Typen und Helfer ohne Runtime-Overhead):

```bash
npm install -D @docmd/api
```

Deklariere deine Plugin-Metadaten in der `package.json` unter dem Namespace `"docmd"`:

```json "package.json"
{
  "name": "docmd-plugin-reading-badge",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "docmd": {
    "key": "reading-badge",
    "kind": "plugin",
    "capabilities": ["markdown", "assets"]
  }
}
```

Setze `"requiresLiveServer": true` in deinem Deskriptor, wenn dein Plugin Dateien schreibt oder WebSocket-/HTTP-Actions verarbeitet (es wird bei statischen `docmd build`-Läufen automatisch übersprungen und unter `docmd dev` / `docmd serve` aktiviert).

## Minimales typisiertes Plugin-Beispiel

Erstelle ein lokales oder veröffentlichtes Plugin mit `definePlugin()`:

```typescript "plugins/reading-badge.ts"
import { definePlugin } from '@docmd/api';

export default definePlugin({
  plugin: {
    name: 'reading-badge',
    capabilities: ['markdown', 'head']
  },
  phase: 'transform',
  markdownSetup(md, opts) {
    // markdown-it-Regeln oder eigene Container-Transformationen registrieren
  },
  generateMetaTags(config, page) {
    return `<meta name="x-docmd-reading-time" content="${page.readingTime || 1}">`;
  }
});
```

Registriere ein lokales Plugin in `docmd.config.json` (es muss aus Sicherheitsgründen innerhalb deines Projekt-Roots liegen):

```json "docmd.config.json"
{
  "plugins": {
    "./plugins/reading-badge.js": { "enabled": true }
  }
}
```

## Lebenszyklus-Hooks

| Hook | Phase / Auslöser | Zweck |
| :--- | :--- | :--- |
| `markdownSetup(md, opts)` | Parser-Init | Registriert `markdown-it`-Regeln und eigene Container. |
| `onBeforeBuild(ctx)` | Vor dem Build | Lädt externe Daten oder bereitet Indizes vor, bevor Seiten kompiliert werden. |
| `onRouteGraph(ctx)` | Routen-Erkennung | Prüft oder erweitert den aufgelösten Routengraphen über alle Seiten hinweg. |
| `onBeforeRender(ctx)` | Pro Seite | Ändert `PageContext`, Frontmatter oder injiziertes HTML vor dem Template-Rendering. |
| `generateMetaTags(config, page, root)` | Pro Seite `<head>` | Fügt `<meta>`- und `<link>`-Elemente ein. |
| `generateScripts(config, opts)` | Pro Seite Skripte | Fügt Inline- oder externe Skripte in `<head>` oder vor `</body>` ein. |
| `getAssets(opts)` | Asset-Kopie | Registriert CSS-/JS-Assets mit optionalen `condition`-Prädikaten, damit ungenutzte Assets nie ausgegeben werden. |
| `onPostBuild(ctx)` | Nach dem Build | Erzeugt Manifeste (`llms.txt`, `sitemap.xml`, `okf/`, Suchindizes). |
| `onWorkspacePostBuild(ctx)` | Workspace nach dem Build | Läuft einmalig, nachdem alle Workspace-Projekte fertig kompiliert wurden. |
| `translations(localeId)` | i18n | Liefert lokalisierte UI-String-Maps für Plugin-Widgets. |
| `actions` / `onServerReady` | Live-Server (`dev`/`serve`) | Registriert authentifizierte WebSocket-/HTTP-RPC-Handler (`ctx.caller`). |

## Bedingte Asset-Injektion

Hänge einen `condition`-Callback an Asset-Hooks an, damit Plugin-CSS und -JS nur auf den Seiten eingebunden werden, die dein Feature tatsächlich verwenden:

```typescript
templateAssets: [
  {
    type: 'css',
    path: pathOf('../assets/css/widget.css'),
    position: 'head',
    condition: (ctx) => ctx.html.includes('class="my-widget"')
  }
]
```

## Engine-Beschleunigung und Worker-Tasks

Lagere rechenintensive I/O-Operationen, Git-Abfragen oder Vektorberechnungen über `ctx.runWorkerTask(taskType, payload)` aus. Tasks werden transparent an die Engine (`js`, `rust` oder `python`) weitergeleitet, die im Projekt konfiguriert ist.

## Plugins auf Blank-Layouts eingrenzen

Standardmäßig können Plugins `page.frontmatter.layout === 'blank'` (oder das ältere `noStyle: true`) prüfen und seitenbezogene Überschreibungen unter `frontmatter.plugins` berücksichtigen.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Template-SDK" url:"./templates.md" icon:"layout-template" description:"Erstelle eigene Templates mit defineTemplate() und 12 Layout-Slots." /:::
    :::
    ::: grid
        ::: tile "Node- & Runtime-Utilities" url:"./node.md" icon:"server" description:"Nutze URL-Normalisierung, Plugin-Loader und Action-Dispatcher." /:::
    :::
    ::: grid
        ::: tile "Plugins verwenden" url:"../plugins/index.md" icon:"puzzle" description:"Installiere, konfiguriere und grenze offizielle und Drittanbieter-Plugins ein." /:::
    :::
:::
