---
title: "Templates"
description: "How docmd templates work, resolution priority, layout slots, and links to official template documentation."
---

In `docmd`, **Templates** control the HTML layout architecture (header, sidebar, TOC, footer, navigation, and slots) as standalone packages. Each template declares its own palettes, typography presets, and CSS tokens via its plugin descriptor.

![Template architecture elevation illustration](/assets/images/docs/templates-showcase.webp){.size-large .align-centre}

## Official Templates

Every official template has its own dedicated documentation project in the **Templates** group of the project switcher:

::: grids
    ::: grid
        ::: card title:"Default Template" icon:sparkles
        Built into `@docmd/ui`. Modern layout with curated palettes, typography presets, and zero extra packages.

        ::: button "Open Default Docs" /templates/default/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Classic Template" icon:layout-template
        Packaged as `@docmd/template-classic`. Preserved pre-0.11.0 sidebar layout with Sky, Ruby, and Retro palettes.

        ::: button "Open Classic Docs" /templates/classic/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Summer Template" icon:sun
        Packaged as `@docmd/template-summer`. Bright top-bar layout with centred search and four curated warm atmospheres (`default`, `terracotta`, `lagoon`, `marigold`).

        ::: button "Open Summer Docs" /templates/summer/ /:::
        ::: /card
    ::: /grid
::: /grids

## Selecting a Template

Set the top-level `template` key in `docmd.config.json`. The `default` template works out of the box; install external templates with `docmd add`:

```bash
npx @docmd/core add template-classic
# or
npx @docmd/core add template-summer
```

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default"
  }
}
```

### Page-Level & Section Overrides

Override templates for specific URL globs via `templates` in config, or per page in frontmatter:

```markdown
---
title: "Release History"
template: "classic"
---
```

## Resolution Priority Chain

| Priority | Source | Example |
| :--- | :--- | :--- |
| **1** | `frontmatter.template` | `template: "summer"` |
| **2** | `config.templates[glob]` | `"blog/*": "template-blog"` |
| **3** | `config.template` | `"template": "classic"` |
| **4** | `config.theme.template` *(Legacy alias)* | `"theme": { "template": "summer" }` |
| **5** | Built-in Fallback | Default template inside `@docmd/ui` |

## Supported Layout Slots

Templates can override any of the 12 UI layout slots while inheriting the rest from `@docmd/ui`:

| Slot | Default Partial Path | Purpose |
| :--- | :--- | :--- |
| `layout` | `templates/layout.ejs` | Main HTML document shell |
| `404` | `templates/404.ejs` | Not-Found error page |
| `toc` | `templates/toc.ejs` | Table of contents sidebar |
| `navigation` | `templates/navigation.ejs` | Main sidebar navigation tree |
| `footer` | `templates/partials/footer.ejs` | Site footer partial |
| `menubar` | `templates/partials/menubar.ejs` | Top navigation menubar |
| `options-menu` | `templates/partials/options-menu.ejs` | Search, theme, and action menu |
| `project-switcher` | `templates/partials/project-switcher.ejs` | Grouped multi-project workspace switcher |
| `version-dropdown` | `templates/partials/version-dropdown.ejs` | Version selector dropdown |
| `language-switcher` | `templates/partials/language-switcher.ejs` | Locale language selector |
| `banner` | `templates/partials/banner.ejs` | Announcement banner |
| `cookie-consent` | `templates/partials/cookie-consent.ejs` | Cookie consent banner |

::: callout info "Blank page isolation" icon:info
Pages with `layout: blank` (or legacy `noStyle: true`) bypass active templates completely and render with the minimal `no-style.ejs` shell.
:::

## Cascade Order

1. **Template CSS**: `docmd-main.css` (default) or the active template stylesheet (`classic.css`, `summer.css`).
2. **Palette & Font CSS**: Single lightweight stylesheet declared via `PluginDescriptor.paletteCss`, loaded automatically only when a non-default palette or font is active.
3. **Custom CSS and JS**: `theme.customCss` and `customJs` always load last.

## Related Resources

- [Template SDK](../api/templates.md): Author and publish your own template package with custom palettes.
- [Custom Styles & Scripts](custom-css-js.md): Layer custom CSS or JS on top of any template.
- [Light & Dark Appearance](light-dark-mode.md): Configure `theme.appearance`.
