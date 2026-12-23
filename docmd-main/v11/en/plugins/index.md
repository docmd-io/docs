---
title: "Using Plugins"
description: "Install, configure, disable, and scope docmd's 12 bundled plugins, 4 optional official plugins, and third-party packages."
type: concept
---

`docmd` ships 12 core plugins inside `@docmd/core` and 4 optional official plugins installed on demand. Add third-party plugins via your package manager or author your own using the [Plugin SDK](../api/plugins.md).

![Plugin ecosystem hub illustration](/assets/images/docs/plugins-ecosystem.webp){.size-large .align-centre}

## Managing plugins with the CLI

```bash
# Install an official plugin and register it in docmd.config.json
npx @docmd/core add iconify

# Remove a plugin and clean up docmd.config.json
npx @docmd/core remove iconify
```

Pass `-V` (`--verbose`) to inspect full package-manager logs. If you add an official plugin key directly in `docmd.config.json` before installing it, `docmd` auto-installs the matching `@docmd/plugin-*` version on the next build.

## Bundled core plugins

These 12 plugins ship inside `@docmd/core`. Eleven run automatically (disable any of them with `false` or `{ "enabled": false }`); **`ai` is opt-in** and emits zero client assets until you configure top-level `cloud` or `plugins.ai`:

| Plugin | Key | Default | Purpose |
| :--- | :--- | :---: | :--- |
| [Search](./search.md) | `search` | Enabled | Offline MiniSearch full-text search and optional Int8 semantic vectors |
| [SEO](./seo.md) | `seo` | Enabled | Meta tags, OpenGraph, Twitter cards, JSON-LD, `robots.txt`, AI bot rules |
| [Sitemap](./sitemap.md) | `sitemap` | Enabled | Generates `sitemap.xml` (requires `url` in config) |
| [Analytics](./analytics.md) | `analytics` | Enabled (idle until configured) | 9 analytics providers plus unified automatic event tracking |
| [LLMs](./llms.md) | `llms` | Enabled | Emits `llms.txt`, `llms-full.txt`, and `llms.json` |
| [OKF Bundle](./okf.md) | `okf` | Enabled | Emits Open Knowledge Format manifests and optional concept graph |
| [Mermaid](./mermaid.md) | `mermaid` | Enabled (conditional) | Renders Mermaid diagrams with conditional ESM chunk loading |
| [Git Integration](./git.md) | `git` | Enabled (if Git repo) | Last-updated timestamps, commit history, and edit links |
| [OpenAPI](./openapi.md) | `openapi` | Enabled (conditional) | Static OpenAPI 3.x docs with interactive Mock/Live API Console |
| [Playground](./playground.md) | `playground` | Enabled (conditional) | Interactive JS, HTML, and CSS sandbox runner |
| [MDX](../content/mdx.md) | `mdx` | Enabled | Build-time JSX components and sandboxed expressions via `lite-mdx` |
| [AI Assistant](./ai.md) | `ai` | **Opt-in** | Grounded RAG assistant via [Cloud Relay](../configuration/cloud.md) or self-hosted BYOK |

## Optional official plugins

Install optional plugins with `npx @docmd/core add <name>` or declare them under `plugins` for auto-installation:

| Plugin | Install command | Runtime | Purpose |
| :--- | :--- | :--- | :--- |
| [Iconify](./iconify.md) | `npx @docmd/core add iconify` | Static | 200,000+ vector icons inlined at build time and cached locally |
| [Math (KaTeX)](./math.md) | `npx @docmd/core add math` | Static | Build-time LaTeX/KaTeX equations with conditional CSS loading |
| [PWA Support](./pwa.md) | `npx @docmd/core add pwa` | Static | `manifest.webmanifest` and offline service worker caching |
| [Threads](./threads.md) | `npx @docmd/core add threads` | Live server (`docmd serve`) | Markdown-native inline review discussions and Git sync |

## Third-party plugins

Install community or internal plugins with your package manager and register them by full package name (or relative path inside your project root):

```json "docmd.config.json"
{
  "plugins": {
    "my-custom-plugin": {
      "enabled": true
    }
  }
}
```

## Page-level and blank layout scoping

Override plugins globally on `layout: blank` pages or per file in YAML frontmatter:

```yaml
---
title: "Standalone Page"
layout: blank
plugins:
  math: true
  threads: false
---
```

## Isolation and safety guarantees

Every plugin descriptor is validated at startup, hook calls are fault-isolated so one plugin cannot crash the build, and plugins can run only the capabilities declared in their descriptor.

## Related

::: grids
    ::: grid
        ::: tile "Plugin SDK" url:"../api/plugins.md" icon:"code-2" description:"Author typed plugins with definePlugin(), lifecycle hooks, and RPC actions." /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"../configuration/cloud.md" icon:"cloud" description:"Enable the opt-in AI Assistant with zero backend infrastructure." /:::
    :::
:::
