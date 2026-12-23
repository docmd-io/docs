---
title: "Plugin SDK"
description: "Author typed docmd plugins using @docmd/api definePlugin(), build lifecycle hooks, conditional assets, worker tasks, and live-server RPC actions."
type: reference
---

A `docmd` plugin is an ES module exporting a descriptor and typed lifecycle hooks using `definePlugin()` from `@docmd/api`. Every hook invocation is capability-checked and fault-isolated so a third-party plugin cannot silently corrupt or crash the build.

## Installation and package metadata

Install `@docmd/api` as a development dependency (lightweight types and helpers with zero runtime bloat):

```bash
npm install -D @docmd/api
```

Declare your plugin metadata inside `package.json` under the `"docmd"` namespace:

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

Set `"requiresLiveServer": true` on your descriptor if your plugin writes files or handles WebSocket/HTTP actions (it will be skipped automatically on static `docmd build` runs and enabled under `docmd dev` / `docmd serve`).

## Minimal typed plugin example

Create a local or published plugin using `definePlugin()`:

```typescript "plugins/reading-badge.ts"
import { definePlugin } from '@docmd/api';

export default definePlugin({
  plugin: {
    name: 'reading-badge',
    capabilities: ['markdown', 'head']
  },
  phase: 'transform',
  markdownSetup(md, opts) {
    // Register markdown-it rules or custom container transforms
  },
  generateMetaTags(config, page) {
    return `<meta name="x-docmd-reading-time" content="${page.readingTime || 1}">`;
  }
});
```

Register a local plugin in `docmd.config.json` (must stay inside your project root for security):

```json "docmd.config.json"
{
  "plugins": {
    "./plugins/reading-badge.js": { "enabled": true }
  }
}
```

## Lifecycle hooks

| Hook | Phase / trigger | Purpose |
| :--- | :--- | :--- |
| `markdownSetup(md, opts)` | Parser init | Register `markdown-it` rules and custom containers. |
| `onBeforeBuild(ctx)` | Pre-build | Fetch external data or prepare indexes before pages compile. |
| `onRouteGraph(ctx)` | Route discovery | Inspect or augment the resolved route graph across pages. |
| `onBeforeRender(ctx)` | Per-page | Modify `PageContext`, frontmatter, or injected HTML before template rendering. |
| `generateMetaTags(config, page, root)` | Per-page `<head>` | Inject `<meta>` and `<link>` elements. |
| `generateScripts(config, opts)` | Per-page scripts | Inject inline or external scripts into `<head>` or `</body>`. |
| `getAssets(opts)` | Asset copy | Register CSS/JS assets with optional `condition` predicates so unused assets are never emitted. |
| `onPostBuild(ctx)` | Post-build | Emit manifests (`llms.txt`, `sitemap.xml`, `okf/`, search indexes). |
| `onWorkspacePostBuild(ctx)` | Workspace post-build | Run once after all workspace projects complete compilation. |
| `translations(localeId)` | i18n | Supply localised UI string maps for plugin widgets. |
| `actions` / `onServerReady` | Live server (`dev`/`serve`) | Register authenticated WebSocket/HTTP RPC handlers (`ctx.caller`). |

## Conditional asset injection

Attach a `condition` callback to asset hooks so plugin CSS and JS are injected only on pages that actually use your feature:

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

## Engine acceleration and worker tasks

Dispatch heavy I/O, Git queries, or vector maths through `ctx.runWorkerTask(taskType, payload)`. Tasks route transparently to whichever engine (`js`, `rust`, or `python`) the user configured.

## Scoping plugins on blank layouts

By default, plugins can check `page.frontmatter.layout === 'blank'` (or legacy `noStyle: true`) and honour per-page overrides under `frontmatter.plugins`.

## Related

::: grids
    ::: grid
        ::: tile "Template SDK" url:"./templates.md" icon:"layout-template" description:"Author custom templates using defineTemplate() and 12 layout slots." /:::
    :::
    ::: grid
        ::: tile "Node & Runtime Utilities" url:"./node.md" icon:"server" description:"Use URL normalisation, plugin loaders, and action dispatchers." /:::
    :::
    ::: grid
        ::: tile "Using Plugins" url:"../plugins/index.md" icon:"puzzle" description:"Install, configure, and scope official and third-party plugins." /:::
    :::
:::
