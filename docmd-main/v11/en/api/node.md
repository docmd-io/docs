---
title: "Node & Runtime Utilities"
description: "Reference for @docmd/runtime and @docmd/api server-side utilities: URL normalisation, plugin loading, action dispatchers, source tools, and engine registration."
type: reference
---

`docmd` splits its public TypeScript surface cleanly between **`@docmd/api`** (zero-dependency types, `defineConfig`, `definePlugin`, `defineTemplate`) and **`@docmd/runtime`** (URL normalisation, plugin loader, action dispatcher, source tools, and execution engine registry).

## URL normalisation utilities

Import canonical path and URL helpers from `@docmd/runtime` (also re-exported where needed for plugins):

- **`outputPathToSlug(outputPath)`**: converts a build output path (`getting-started/index.html`) into a canonical slug (`getting-started`).
- **`outputPathToPathname(outputPath)`**: converts an output path into a root-relative pathname (`/getting-started/`).
- **`outputPathToCanonical(outputPath, siteUrl)`**: builds an absolute canonical URL for SEO and sitemaps.
- **`sanitizeUrl(url)`**: strips unsafe schemes (`javascript:`, `vbscript:`, unsafe `data:`).
- **`buildAbsoluteUrl(base, localePrefix, versionPrefix, pagePath)`**: composes locale- and version-aware absolute paths cleanly.
- **`resolveHref(href)`**: resolves relative Markdown references to directory routes.

```typescript
import { buildAbsoluteUrl, sanitizeUrl } from '@docmd/runtime';

const url = buildAbsoluteUrl('/', 'de/', '11/', 'getting-started');
const safe = sanitizeUrl(userProvidedLink);
```

## Plugin loader and action dispatch

Use these primitives when embedding `docmd`'s plugin lifecycle inside custom build tools or servers:

- **`loadPlugins(config, options)`**: validates descriptors, resolves core/optional/local plugins, and returns ordered hook registries.
- **`createActionDispatcher(hooks, options)`**: wires authenticated WebSocket/HTTP RPC plugin actions (`dev` and `serve`).
- **`createSourceTools({ projectRoot })`**: creates project-confined read/search helpers used by MCP and AI plugins.

## Engine loader and custom engines

Inspect active execution engines or register a custom engine implementation conforming to the 12-task sandbox contract:

- **`loadEngine(engineName)`**: loads `'js'`, `'rust'`, or `'python'` with automatic fallback to `'js'`.
- **`registerEngine(engineName, engineInstance)`**: registers a custom execution engine before invoking `buildSite()`.

```typescript
import { loadEngine, registerEngine } from '@docmd/runtime';

const engine = await loadEngine('rust');
const files = await engine.run('file:discover', { dir: './docs' });
```

## Type exports

Import shared interfaces directly from `@docmd/api`:
`DocmdConfig`, `UserConfig`, `BlogConfig`, `PluginDescriptor`, `PluginModule`, `TemplateHook`, `TemplateAssetHook`, `PageContext`, `ActionContext`, and `WorkerTaskType`.

## Related

::: grids
    ::: grid
        ::: tile "Build & Workspace API" url:"./build.md" icon:"hammer" description:"Invoke buildSite() and buildWorkspace() from Node.js." /:::
    :::
    ::: grid
        ::: tile "Engines Overview" url:"../engines/index.md" icon:"cpu" description:"Understand the 12-task sandbox contract shared by JS, Rust, and Python engines." /:::
    :::
:::
