---
title: "Components"
description: "Live components rendered in Summer: Terracotta."
---

# Component Showcase

Live preview of Markdown containers, code groups, API parameters, tables, and interactive elements rendered with **Summer: Terracotta**.

## Callouts

::: callout info "Information"
Informational callout with inline `code` and a [home link](/).
:::

::: callout tip "Tip"
Helpful recommendation highlighted with palette-aware styling.
:::

::: callout warning "Warning"
Important note to check before deploying configuration changes.
:::

::: callout danger "Danger"
High-priority alert for destructive or irreversible operations.
:::

## Synced Code Group

::: code-group
```bash "npm"
npm install -D @docmd/core
npx docmd dev
```

```bash "pnpm"
pnpm add -D @docmd/core
pnpm docmd dev
```
:::

## API Parameters

::: param palette type="string" default="terracotta" optional
Selects the built-in colour palette for the Summer template.
:::

## Steps & Accordion

::: steps
1. Install `@docmd/core` or run with `npx`.
2. Author Markdown files inside `docs/`.
3. Set `template: "summer"` and `theme.palette: "terracotta"` in `docmd.config.json`.
:::

::: accordion "Expand technical details"
Accordion and collapsible containers keep long configuration examples compact until needed.
:::

## Table & Blockquote

| Option | Type | Default |
| :--- | :--- | :--- |
| `template` | `string` | `"summer"` |
| `theme.palette` | `string` | `"terracotta"` |
| `theme.appearance` | `string` | `"system"` |

> Palette previews share identical Markdown so you can compare contrast, links, surfaces, and borders directly across light and dark modes.
