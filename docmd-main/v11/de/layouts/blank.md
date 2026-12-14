---
title: "Leere Seiten (No-Style)"
description: "Chrome-freies HTML oder eigene Apps ohne Standard-Layout ueber layout: blank."
---

## Verwendung

Use `layout: blank` (or legacy `noStyle: true`) to strip all default `docmd` chrome, sidebar, header, and stylesheets. The engine still compiles Markdown, runs plugins, injects SEO meta tags, and outputs a clean HTML document where you control 100% of the markup and CSS.

```yaml
---
title: "Custom Marketing Page"
layout: blank
---

<main style="max-width: 960px; margin: 4rem auto; font-family: system-ui;">
  <h1>Built with docmd</h1>
  <p>Zero framework CSS, full control.</p>
</main>
```

::: callout info "Backward Compatibility" icon:info
Existing pages using `noStyle: true` continue to work identically and map directly to `layout: blank`.
:::

## Rueckwaertskompatibilitaet

