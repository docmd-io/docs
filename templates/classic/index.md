---
title: "Classic Template"
description: "The preserved pre-0.10.4 docmd documentation layout, packaged as @docmd/template-classic with built-in Sky, Ruby, and Retro palettes."
---

# Classic Template

`@docmd/template-classic` preserves the original pre-0.10.4 docmd layout and bundles the classic **Sky**, **Ruby**, and **Retro** palettes.

## Installation & Setup

```bash
npx @docmd/core add template-classic
```

```json "docmd.config.json"
{
  "template": "classic",
  "theme": {
    "palette": "default",
    "appearance": "system"
  }
}
```

::: callout info "Migrating from @docmd/themes"
`@docmd/themes` was retired in v0.10.4. Existing configs using `theme.name: "sky"`, `"ruby"`, or `"retro"` automatically route to `@docmd/template-classic` with the matching palette.
:::

## Explore Classic

::: cards
::: card "Sky, Ruby & Retro Palettes" /palettes
Configure and preview the three built-in Classic palettes live.
:::
::: card "CSS Variables" /css-variables
Customize Classic layout variables and palette tokens.
:::
::: card "Components" /components
Inspect callouts, tabs, code blocks, steps, and tables in Classic.
:::
:::

