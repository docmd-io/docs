---
title: "Installation"
description: "Starte docmd ohne Installation über npx @docmd/core, installiere es lokal oder global unter Node.js 20+ oder nutze Docker und das Browser-Bundle."
type: guide
---

Du kannst `docmd` sofort mit `npx @docmd/core dev` ausführen, ohne etwas dauerhaft zu installieren, oder `@docmd/core` lokal in einem Repository bzw. global unter **Node.js 20+** installieren. Für die standardmäßige JavaScript-Engine werden weder Python noch Ruby oder eine native Build-Toolchain benötigt.

## Lokale Installation

Wenn du `@docmd/core` als Entwicklungsabhängigkeit installierst, fixierst du die Compiler-Version direkt in deinem Repository, sodass alle Mitwirkenden und CI-Runner exakt identische Builds erhalten.

::: code-group
```bash [npm]
npm install -D @docmd/core
npx docmd init
```
```bash [pnpm]
pnpm add -D @docmd/core
pnpm exec docmd init
```
```bash [yarn]
yarn add -D @docmd/core
yarn docmd init
```
```bash [Bun]
bun add -D @docmd/core
bunx docmd init
```
:::

::: callout tip "Package-Skripte" icon:sparkles
Füge `"docs:dev": "docmd dev"` und `"docs:build": "docmd build"` in deine `package.json` ein, damit dein Team Builds ohne das Präfix `npx` starten kann.
:::

## Globale Installation

Installiere `@docmd/core` global, um `docmd` in jedem beliebigen Verzeichnis ohne eigene `package.json` ausführen zu können.

::: code-group
```bash [npm]
npm install -g @docmd/core
```
```bash [pnpm]
pnpm add -g @docmd/core
```
```bash [yarn]
yarn global add @docmd/core
```
```bash [Bun]
bun add -g @docmd/core
```
:::

Nach der Installation rufst du `docmd` direkt auf:

```bash
docmd dev
docmd build
docmd doctor
```

## Docker-Image

Nutze `docmd` ganz ohne lokale Node.js-Installation über das offizielle Multi-Architektur-Container-Image (`linux/amd64` und `linux/arm64`):

```bash
docker pull ghcr.io/docmd-io/docmd:latest
docker run --rm -v "$(pwd)/docs:/docs" -v "$(pwd)/site:/site" ghcr.io/docmd-io/docmd:latest build
```

In der [Docker-Deployment-Anleitung](../deployment/docker.md) findest du Beispiele für Docker Compose und Produktionsserver.

## Browser-Bundle

Lade den isomorphen Parser über ein CDN direkt in einer Webanwendung, wenn du Live-Editoren, CMS-Vorschauen oder In-App-Dokumentationspanels baust:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

Details zu `docmd.compile()` und den DOM-Events findest du in der [Browser- & Events-API](../api/browser.md).

## Fehlerbehebung

### Berechtigungsfehler unter macOS und Linux

Vermeide globale Installationen mit `sudo`. Falls npm `EACCES`-Berechtigungsfehler meldet, installiere Node.js über einen Versionsmanager wie [nvm](https://github.com/nvm-sh/nvm) oder [fnm](https://github.com/Schniz/fnm).

### PowerShell-Ausführungsrichtlinie unter Windows

Blockiert Windows die Ausführung des `docmd`-Skripts in PowerShell, öffne PowerShell als Administrator und erlaube lokal signierte Skripte für deinen Benutzer:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "Schnellstart" url:"./quick-start.md" icon:"rocket" description:"Starte deine erste Vorschau und baue deine Website in unter einer Minute." /:::
    :::
    ::: grid
        ::: tile "CLI-Befehle" url:"../reference/cli-commands.md" icon:"terminal" description:"Vollständige Referenz zu allen 14 CLI-Befehlen und Flags." /:::
    :::
:::
