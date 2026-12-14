---
title: "Blank (No-Style) Pages"
description: "Render chrome-free raw HTML, custom CSS, or standalone interactive apps with layout: blank."
---

## Usage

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

## What Still Runs

Even with template chrome removed, `docmd` still processes frontmatter metadata, SEO tags, custom stylesheets, variables, and Markdown content inside the page body.

## Backward Compatibility

::: callout info "Legacy noStyle Support" icon:info
Existing pages using `noStyle: true` continue to work identically and map directly to `layout: blank`.
:::
