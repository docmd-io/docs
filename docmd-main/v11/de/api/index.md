---
title: "API-Referenz"
description: "Einheitliche Referenz für die programmatischen Node.js-APIs von docmd, typisierte Plugin- und Template-SDKs, Runtime-Utilities und Browser-APIs."
type: reference
---

`docmd` bietet übersichtliche, typisierte programmatische APIs über drei Paketgrenzen hinweg: `@docmd/core` zur Orchestrierung von Builds und Workspaces, `@docmd/api` zum Entwickeln von Plugins und Templates sowie `@docmd/runtime` plus das globale `window.docmd`-Objekt im Browser für Runtime-Erweiterungen.

![Illustration der API- und SDK-Paketschichten](/assets/images/docs/api-sdk-layers.webp){.size-large .align-centre}

## API-Bereiche

| Bereich | Paket / Global | Laufzeit | Zweck |
| :--- | :--- | :---: | :--- |
| **[Build- & Workspace-API](./build.md)** | `@docmd/core` | Node.js | Statische Builds, Live-Editor-Exporte und Multi-Projekt-Workspaces per Skript ausführen |
| **[Plugin-SDK](./plugins.md)** | `@docmd/api` | Authoring-SDK | Typisierte Plugins mit `definePlugin()`, Lebenszyklus-Hooks, Worker-Tasks und RPC-Actions schreiben |
| **[Template-SDK](./templates.md)** | `@docmd/api` | Authoring-SDK | Eigene Templates mit `defineTemplate()`, EJS-Layout-Slots und deskriptorgesteuerten Paletten erstellen |
| **[Node- & Runtime-Utilities](./node.md)** | `@docmd/runtime` | Node.js | URL-Normalisierung, Plugin-Loader, Action-Dispatcher, Source-Tools und eigene Engine-Registrierung |
| **[Browser- & Events-API](./browser.md)** | `window.docmd` / `@docmd/live` | Browser | Clientseitiges `docmd.compile()`, WebSocket-RPC, universelles `<dialog>`-Modal und DOM-Lebenszyklus-Events |

## Die API erkunden

::: grids
    ::: grid
        ::: tile "Build- & Workspace-API" url:"./build.md" icon:"hammer" description:"Programmatisches buildSite(), buildLive(), detectWorkspace() und defineConfig()." /:::
    :::
    ::: grid
        ::: tile "Plugin-SDK" url:"./plugins.md" icon:"puzzle" description:"Typisierte definePlugin()-Lebenszyklus-Hooks, bedingte Assets und Praxisbeispiele." /:::
    :::
    ::: grid
        ::: tile "Template-SDK" url:"./templates.md" icon:"layout-template" description:"Erstelle eigene Layouts mit 12 überschreibbaren Slots und schlanker paletteCss." /:::
    :::
    ::: grid
        ::: tile "Node- & Runtime-Utilities" url:"./node.md" icon:"server" description:"URL-Helfer, Action-Dispatcher, Engine-Loader und Source-Tools." /:::
    :::
    ::: grid
        ::: tile "Browser- & Events-API" url:"./browser.md" icon:"globe" description:"Kompilierung im Browser, universelle Modal-API und SPA-Lebenszyklus-Events." /:::
    :::
    ::: grid
        ::: tile "Mitwirken & Setup" url:"./contributing.md" icon:"git-pull-request" description:"Lokale Monorepo-Entwicklung, Qualitäts-Gates und Übersetzungen einrichten." /:::
    :::
:::
