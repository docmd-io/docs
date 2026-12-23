---
title: "Live Editor"
description: "Run the redesigned @docmd/live browser Markdown studio locally, build standalone static bundles, or embed live compilation in web apps."
type: reference
---

`@docmd/live` runs the `docmd` Markdown parser and Default UI v2 renderer entirely inside the browser with zero server backend. Use it locally for split-pane authoring, deploy a standalone static studio (like [live.docmd.io](https://live.docmd.io)), or embed `docmd.compile()` inside CMS preview panes.

::: button "Open live.docmd.io" url:"external:https://live.docmd.io" icon:"external-link" /:::

## Launching locally

```bash
# Auto-installs @docmd/live on demand and opens the split-pane studio
npx @docmd/core live

# Compile a standalone static Live Editor bundle without starting a server
npx @docmd/core live --build-only
```

`@docmd/live` is detached from `@docmd/core` and installed on demand so static site builds stay slim.

## Studio features

- **Default UI v2 preview**: Live 7-palette switcher (`default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`) and synchronised light/dark editor syntax highlighting.
- **Viewport framing**: Toggle between **Fluid**, **Tablet**, and **Mobile** preview widths with one click.
- **Interactive v0.11 presets**: Built-in starter presets covering containers (`diff`, `colors`, `tabs`, `code-group`, `filetree`, `param`, `tile`), API reference layouts, and `securityLevel: 'strict'` Mermaid diagrams.
- **Instant reset**: Restore default starter Markdown anytime.

## Embedding in web applications

Load the stylesheet and browser bundle via CDN or self-hosted static files, then render Markdown into an isolated `<iframe srcdoc>` using `docmd.compile()`:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
<script>
  async function renderPreview(markdown) {
    const html = await docmd.compile(markdown, {
      title: "Live Preview",
      theme: { appearance: "light", palette: "indigo" }
    });
    document.getElementById("preview-frame").srcdoc = html;
  }
</script>
```

## Related

::: grids
    ::: grid
        ::: tile "Browser & Events API" url:"../api/browser.md" icon:"globe" description:"Full docmd.compile(), universal modal, and client event reference." /:::
    :::
    ::: grid
        ::: tile "Build & Workspace API" url:"../api/build.md" icon:"code-2" description:"Call buildLive() programmatically from Node.js pipelines." /:::
    :::
:::
