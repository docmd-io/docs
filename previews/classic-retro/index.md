---
title: "Classic (Retro)"
description: "Classic layout with the Retro palette: IBM amber light mode, phosphor green dark mode, monospace headings."
---

# Classic (Retro) Template

Classic layout with the Retro palette: IBM amber light mode, phosphor green dark mode, monospace headings.

## Configuration

```json "docmd.config.json"
{
  "template": "classic",
  "theme": {
    "palette": "retro"
  }
}
```

::: callout info "Live Template Preview"
This preview runs as an isolated project inside the docmd docs workspace. Toggle light and dark mode from the header or switch to another template below.
:::

## Switch Live Preview

::: cards
::: card "Default (v0.10.4)" ../../theming/templates/
Modern architectural layout with universal palettes and zero extra dependencies.
:::
::: card "Classic" ../classic/
Preserved pre-0.10.4 sidebar layout.
:::
::: card "Classic: Sky" ../classic-sky/
Cool blue accents and curved content sheet.
:::
::: card "Classic: Ruby" ../classic-ruby/
Playfair Display serif headings and deep crimson accents.
:::
::: card "Classic: Retro" ../classic-retro/
IBM amber light mode, phosphor green dark mode, monospace headings.
:::
::: card "Summer" ../summer/
Bright layout with a top search bar and warm halo accents.
:::
:::

## Quick Comparison

| Template | Package | Built-in Palettes |
| :--- | :--- | :--- |
| Default | Built into `@docmd/ui` | `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate` |
| Classic | `@docmd/template-classic` | `default`, `sky`, `ruby`, `retro` |
| Summer | `@docmd/template-summer` | Universal palettes + custom accent |
