---
title: "Blank (No-Style) Pages"
description: "Render chrome-free custom HTML and CSS pages with layout: blank, granular component opt-in, and data-i18n string replacement."
type: guide
---

Use `layout: blank` (aliases `raw`, `none`, `no-style`, or legacy `noStyle: true`) to remove all default `docmd` chrome (sidebar, header, footer, and template CSS). `docmd` still compiles Markdown, runs plugins, injects SEO meta tags, and outputs a clean HTML document where you control 100% of the markup and styling.

## Basic usage

```markdown
---
title: "Custom Showcase"
layout: blank
---

<main style="max-width: 960px; margin: 4rem auto; font-family: system-ui;">
  <h1>Built with docmd</h1>
  <p>Zero template CSS, full markup control.</p>
</main>
```

## Component opt-in controls

Start from a blank canvas and selectively re-enable core `docmd` pieces via `components:` in frontmatter:

| Component | Default | Description |
| :--- | :---: | :--- |
| `meta` | `true` | Injects `<title>`, SEO meta tags, and OpenGraph / Twitter cards. |
| `favicon` | `true` | Injects the site favicon link. |
| `css` | `false` | Loads `docmd-main.css` (needed if using built-in grid or container styles). |
| `theme` | `false` | Injects active palette variables and light/dark appearance rules. |
| `highlight` | `false` | Loads syntax highlight stylesheets for code blocks. |
| `menubar` | `false` | Renders the configured top navigation menubar. |
| `sidebar` | `false` | Renders the documentation navigation sidebar. |
| `footer` | `false` | Renders the configured site footer. |
| `scripts` | `false` | Loads interactive container scripts and client runtime. |
| `spa` | `false` | Enables SPA navigation (requires `scripts: true`). |

```yaml
---
title: "Composable Landing"
layout: blank
components:
  meta: true
  favicon: true
  css: true
  theme: true
  menubar: true
  scripts: true
---
```

## String replacement i18n for custom HTML

When [Localisation](../configuration/localisation/index.md) is configured with `stringMode: true`, `docmd` can translate custom HTML inside `layout: blank` pages via `data-i18n` attributes and JSON dictionaries in `assets/i18n/<locale>.json`.

### Setup

1. Create one flat JSON dictionary per locale in `assets/i18n/`:

```json "assets/i18n/en.json"
{
  "hero.title": "Markdown to Production Docs",
  "hero.subtitle": "One source, one command.",
  "cta.start": "Get Started"
}
```

2. Attach `data-i18n` attributes to HTML elements:

```html
<h1 data-i18n="hero.title">Markdown to Production Docs</h1>
<p data-i18n="hero.subtitle">One source, one command.</p>
<input data-i18n-placeholder="search.hint" placeholder="Search...">
<p data-i18n-html="hero.note">Static HTML. <br>Fast SPA navigation.</p>
```

- **`data-i18n="key"`**: replaces `textContent`
- **`data-i18n-{attr}="key"`**: translates attributes such as `placeholder`, `title`, or `aria-label`
- **`data-i18n-html="key"`**: replaces inner HTML

### Build-time vs in-place switching

- **Build-time (`i18n.stringMode: true`)**: resolves all `data-i18n` attributes during compilation into static `/{locale}/` HTML files for search engines.
- **In-place (`i18n.inPlace: true`)**: loads `docmd-i18n-strings.js` to swap strings dynamically without URL navigation via `window.DOCMD_I18N_STRINGS.switchLocale("de")`, firing the `docmd:i18n-applied` DOM event when complete.

::: callout info "Backwards compatibility" icon:info
Existing pages using `noStyle: true` map directly to `layout: blank` and continue to work without changes.
:::

## Related

::: grids
    ::: grid
        ::: tile "Localisation Setup" url:"../configuration/localisation/index.md" icon:"languages" description:"Configure multi-locale routing, fallbacks, and string mode." /:::
    :::
    ::: grid
        ::: tile "Landing Page Layout" url:"./landing.md" icon:"layout-dashboard" description:"Keep your template header and footer on a full-width page." /:::
    :::
:::
