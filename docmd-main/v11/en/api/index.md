---
title: "API Reference"
description: "Unified reference for docmd programmatic Node.js APIs, typed Plugin and Template SDKs, runtime utilities, and browser APIs."
type: reference
---

`docmd` exposes clean, typed programmatic APIs across three package boundaries: `@docmd/core` for orchestrating builds and workspaces, `@docmd/api` for authoring plugins and templates, and `@docmd/runtime` plus the browser `window.docmd` global for runtime extensions.

![API and SDK package layers illustration](/assets/images/docs/api-sdk-layers.webp){.size-large .align-centre}

## API surfaces

| Surface | Package / global | Runtime | Purpose |
| :--- | :--- | :---: | :--- |
| **[Build & Workspace API](./build.md)** | `@docmd/core` | Node.js | Run static builds, Live Editor exports, and multi-project workspaces from scripts |
| **[Plugin SDK](./plugins.md)** | `@docmd/api` | Authoring SDK | Author typed plugins with `definePlugin()`, lifecycle hooks, worker tasks, and RPC actions |
| **[Template SDK](./templates.md)** | `@docmd/api` | Authoring SDK | Author custom templates with `defineTemplate()`, EJS layout slots, and descriptor-driven palettes |
| **[Node & Runtime Utilities](./node.md)** | `@docmd/runtime` | Node.js | URL normalisation, plugin loader, action dispatcher, source tools, and custom engine registration |
| **[Browser & Events API](./browser.md)** | `window.docmd` / `@docmd/live` | Browser | Client-side `docmd.compile()`, WebSocket RPC, universal `<dialog>` modal, and DOM lifecycle events |

## Explore the API

::: grids
    ::: grid
        ::: tile "Build & Workspace API" url:"./build.md" icon:"hammer" description:"Programmatic buildSite(), buildLive(), detectWorkspace(), and defineConfig()." /:::
    :::
    ::: grid
        ::: tile "Plugin SDK" url:"./plugins.md" icon:"puzzle" description:"Typed definePlugin() lifecycle hooks, conditional assets, and real recipes." /:::
    :::
    ::: grid
        ::: tile "Template SDK" url:"./templates.md" icon:"layout-template" description:"Build custom layouts with 12 overridable slots and lightweight paletteCss." /:::
    :::
    ::: grid
        ::: tile "Node & Runtime Utilities" url:"./node.md" icon:"server" description:"URL utilities, action dispatchers, engine loader, and source tools." /:::
    :::
    ::: grid
        ::: tile "Browser & Events API" url:"./browser.md" icon:"globe" description:"In-browser compilation, universal modal API, and SPA lifecycle events." /:::
    :::
    ::: grid
        ::: tile "Contributing & Setup" url:"./contributing.md" icon:"git-pull-request" description:"Set up local monorepo development, verification gates, and translations." /:::
    :::
:::
