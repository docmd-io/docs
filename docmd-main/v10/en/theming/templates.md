---
title: "Templates & Palettes"
description: "Configure documentation layout templates, color palettes, and typography presets in docmd."
---

In `docmd`, **Templates** control the full HTML layout architecture (header, sidebar, TOC, footer, navigation, and slots), while **Palettes** and **Font Presets** customize color tokens and typography via CSS custom properties.

::: callout info "Templates vs. Palettes" icon:info
* **Templates**: Control structural HTML layout (`default`, `classic`, `summer`, or custom `@docmd/template-*` packages).
* **Palettes**: Customize colors and surfaces without swapping templates. Built-in default palettes (`indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`) work with the default template; legacy palettes (`sky`, `ruby`, `retro`) belong to `@docmd/template-classic`.
:::

## Live Template Previews

Explore each official template and classic palette running live as an isolated workspace project:

::: cards
::: card "Default (v0.10.4)" /
You are viewing the modern architectural default template right now.
:::
::: card "Classic" /preview/classic/
Preserved pre-0.10.4 sidebar documentation layout.
:::
::: card "Classic: Sky" /preview/classic-sky/
Classic layout with cool blue tones and a curved reading sheet.
:::
::: card "Classic: Ruby" /preview/classic-ruby/
Classic layout with Playfair Display serif headings and crimson accents.
:::
::: card "Classic: Retro" /preview/classic-retro/
Classic layout with IBM amber light mode, phosphor green dark mode, and monospace typography.
:::
::: card "Summer" /preview/summer/
Bright, spacious layout with a top search bar and warm halo accents.
:::
:::

## Quickstart Guide

### 1. Select a Template

Use the top-level `template` field in `docmd.config.json`. The `default` template ships inside `@docmd/ui` with zero extra installs. For `classic` or `summer`, install the template package (or let `docmd` auto-install it on first build):

```bash
npx @docmd/core add template-classic
# or
npx @docmd/core add template-summer
```

```json "docmd.config.json"
{
  "template": "classic",
  "theme": {
    "palette": "sky",
    "appearance": "system"
  }
}
```

### 2. Configure Default Template Palettes & Fonts

The built-in `default` template supports six curated color palettes, three typography presets (`editorial`, `mono`, `geometric`), and custom accent objects:

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "editorial",
    "appearance": "system"
  }
}
```

Or define a custom accent directly without writing CSS:

```json "docmd.config.json"
{
  "theme": {
    "palette": {
      "accent": "#7c3aed",
      "accentDark": "#a78bfa"
    }
  }
}
```

| Palette | Template | Visual Style |
| :--- | :--- | :--- |
| `default` | Default | Architectural neutral slate + cobalt blue accent |
| `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate` | Default / Summer | Curated light & dark CSS custom-property palettes |
| `sky`, `ruby`, `retro` | Classic (`@docmd/template-classic`) | Full classic themes preserved inside `@docmd/template-classic` |

::: callout tip "Backwards Compatibility" icon:sparkles
Existing configs using `theme.name: "sky"`, `"ruby"`, or `"retro"` automatically route to `@docmd/template-classic` with the matching palette. Legacy `theme.template` continues to work alongside top-level `template`.
:::

### 3. Page-Level Template Overrides

Switch templates for individual pages using frontmatter:

```markdown
---
title: "Release History"
template: "classic"
---

# Release History
```

## Resolution Priority Chain

When rendering a page, `docmd` evaluates template selection in order:

| Priority | Source | Syntax Example |
| :--- | :--- | :--- |
| **1** | `frontmatter.template` | `template: "summer"` |
| **2** | `config.templates[glob]` | `"blog/*": "template-blog"` |
| **3** | `config.template` *(Preferred)* | `"template": "classic"` |
| **4** | `config.theme.template` *(Legacy alias)* | `"theme": { "template": "summer" }` |
| **5** | Built-in Fallback | Default layout shipped inside `@docmd/ui` |

## Supported Layout Slots

Templates can override any of the 12 UI layout slots:

| Slot | Default Partial Path | Technical Purpose |
| :--- | :--- | :--- |
| `layout` | `templates/layout.ejs` | Main HTML document shell |
| `404` | `templates/404.ejs` | Not-Found error page |
| `toc` | `templates/toc.ejs` | Table of contents sidebar navigation |
| `navigation` | `templates/navigation.ejs` | Main sidebar navigation tree |
| `footer` | `templates/partials/footer.ejs` | Site footer partial |
| `menubar` | `templates/partials/menubar.ejs` | Top navigation menubar |
| `options-menu` | `templates/partials/options-menu.ejs` | Search, theme, and profile control menu |
| `project-switcher` | `templates/partials/project-switcher.ejs` | Multi-project monorepo switcher |
| `version-dropdown` | `templates/partials/version-dropdown.ejs` | Version selector dropdown |
| `language-switcher` | `templates/partials/language-switcher.ejs` | Locale language selector |
| `banner` | `templates/partials/banner.ejs` | Site-wide announcement banner |
| `cookie-consent` | `templates/partials/cookie-consent.ejs` | Cookie consent privacy dialogue |

::: callout alert "No-Style Page Isolation" icon:alert-circle
Pages configured with `noStyle: true` bypass active templates completely and render using the default `templates/no-style.ejs` layout.
:::

## Cascade Order

1. **Base / Template CSS**: `docmd-main.css` (default) or the active template stylesheet (`docmd-classic.css`, `summer.css`).
2. **Palette & Typography CSS**: `docmd-palettes.css` (or classic palette CSS) loads only when a non-default palette or font preset is configured.
3. **Custom CSS and JS**: Your `theme.customCss` and `customJs` load last and always take precedence.

## Related Resources

- [Custom Styles & Scripts](custom-css-js.md): Layer custom CSS over active templates.
- [Designing Custom Landing Pages](landing-pages.md): Customise home page layouts using Markdown containers.
- [Building Custom Templates](../development/building-templates.md): Author and publish your own template package.
