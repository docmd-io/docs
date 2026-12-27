---
title: "Dokumentation für docmd - Open-Source-Markdown-Compiler"
description: "Open-Source-Markdown-Compiler, der mit einem Befehl statische HTML-Dokumentation, Offline-Stichwort- und Vektorsuche, llms.txt, OKF-Bundles und einen lokalen MCP-Server erzeugt."
keywords: ["markdown dokumentationsgenerator", "statische dokumentationsseite", "llms.txt generator", "mcp server docs", "offline dokumentationssuche", "docmd"]
titleAppend: false
type: landing
---

![docmd Dokumentations-Compiler](/assets/images/docs/docmd-hero.webp){.size-large .align-centre}

# docmd

`docmd` ist ein Open-Source-Markdown-Dokumentations-Compiler (MIT) für Node.js 20+. Richte ihn mit `npx @docmd/core dev` auf einen beliebigen Ordner voller `.md`-Dateien, um aus einer einzigen Quelle eine schnelle statische HTML-Dokumentation (ohne React- oder Vue-Runtime), Offline-Stichwort- und Vektorsuche, `llms.txt`, Open-Knowledge-Format-Bundles (OKF) sowie einen lokalen IDE-MCP-Server zu erzeugen.

::: button "Schnellstart" url:"./getting-started/quick-start.md" icon:"rocket" /::: ::: button "API-Referenz" url:"./api/index.md" icon:"code-2" /::: ::: button "GitHub" url:"https://github.com/docmd-io/docmd" color:"#24292e" icon:"github" /:::

## Mit einem Befehl starten

Führe `docmd` in einem beliebigen Verzeichnis mit Markdown-Dateien aus. Der Compiler erkennt deine Seiten, baut die Seitenleisten-Navigation auf und erstellt automatisch den Suchindex.

::: code-group
```bash [npm]
npx @docmd/core dev
```
```bash [pnpm]
pnpm dlx @docmd/core dev
```
```bash [yarn]
yarn dlx @docmd/core dev
```
```bash [Bun]
bunx @docmd/core dev
```
:::

## Oder lass deinen KI-Coding-Agent alles einrichten

Lade offizielle `docmd`-Skills und starte deinen Agent mit einem Befehl (funktioniert auch schon vor der Installation von `@docmd/core`):

```bash
npx docmd-skills --claude
```

Vordefinierte Agent-Flags (oder führe `npx docmd-skills` für jeden anderen Agent aus):

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

Siehe den [Leitfaden zu Agent-Skills](./reference/skills.md) für eigene Start-Prompts, `--raw`, globale Installationen und die MCP-Einrichtung.

## Kernfunktionen

Alle wichtigen Dokumentationsfunktionen sind bereits integriert. Ergänze Plugins oder wechsle die Execution Engine erst dann, wenn dein Projekt sie wirklich braucht.

::: grids
    ::: grid
        ::: tile "Zero-Config & Engines" url:"./engines/index.md" icon:"rocket" description:"Starte mit einem Befehl samt inkrementellem .docmd/-Cache, SPA-Navigation sowie JavaScript-, Rust- oder Python-Execution-Engines." /:::
    :::
    ::: grid
        ::: tile "Layouts & integrierter Blog" url:"./layouts/index.md" icon:"layout-template" description:"Wechsle pro Seite zwischen doc-, article-, landing-, API-Referenz- und blank-Layouts inklusive automatischer RSS-2.0-Feeds." /:::
    :::
    ::: grid
        ::: tile "Offline- & semantische Suche" url:"./plugins/search.md" icon:"search" description:"Standardmäßige clientseitige MiniSearch-Volltextsuche sowie optionale lokale Int8-Vektorsuche mit Arctic-XS und Granite Multilingual." /:::
    :::
    ::: grid
        ::: tile "KI-Assistent, MCP & OKF" url:"./configuration/cloud.md" icon:"sparkles" description:"Faktenbasierter RAG-Chat über Cloud Relay oder BYOK sowie automatische llms.txt, Open-Knowledge-Format-Graphen, Agent Skills und lokaler MCP-Server." /:::
    :::
    ::: grid
        ::: tile "Workspaces, Versionen & i18n" url:"./configuration/workspaces.md" icon:"layers" description:"Kompiliere mehrere Repositories, Releases und Sprachen in einen einheitlichen Build mit gemeinsamen Assets und sauberen Fallbacks." /:::
    :::
    ::: grid
        ::: tile "Doctor, Sicherheit & APIs" url:"./reference/doctor.md" icon:"shield-check" description:"Integrierte lite-audit-Sicherheits- und Linkprüfungen zusammen mit typisierten Plugin-, Template-, Node- und Browser-SDKs." /:::
    :::
:::

## Nächste Schritte

::: grids
    ::: grid
        ::: tile "Schnellstart" url:"./getting-started/quick-start.md" icon:"play" description:"Starte deine erste lokale Vorschau und deinen ersten Produktions-Build in unter einer Minute." /:::
    :::
    ::: grid
        ::: tile "Container entdecken" url:"./content/containers/index.md" icon:"blocks" description:"Nutze Callouts, synchronisierte Code-Gruppen, Diffs, Dateibäume, API-Parameter und Inline-Icons direkt in Markdown." /:::
    :::
    ::: grid
        ::: tile "Templates ansehen" url:"./theming/templates.md" icon:"palette" description:"Vergleiche die Templates Default, Classic und Summer mit kuratierten Farbpaletten und Typografie-Presets." /:::
    :::
:::
