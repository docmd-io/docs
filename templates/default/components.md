---
title: "Components"
description: "Live component showcase for the Default template."
---

# Component Showcase

Live preview of Markdown containers, code blocks, tables, and interactive elements rendered with **Default Template**.

## Callouts

::: callout info "Information"
Informational callout with inline `code` and a [home link](/).
:::

::: callout tip "Tip"
Helpful recommendation highlighted with semantic styling.
:::

::: callout warning "Warning"
Important note to check before deploying configuration changes.
:::

::: callout danger "Danger"
High-priority alert for destructive or irreversible operations.
:::

## Grids & Cards

::: grids
    ::: grid
        ::: card title:"Fast Static Output" icon:zap
        Zero framework hydration overhead and instant navigation.

        ::: button "Overview" /
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"CSS Token Driven" icon:sliders
        Customize colors, spacing, and typography via CSS variables.

        ::: button "CSS Variables" /css-variables
        ::: /card
    ::: /grid
::: /grids

## Tabs

::: tabs
== tab "npm"
```bash
npm install -g @docmd/core
docmd dev
```
== tab "pnpm"
```bash
pnpm add -g @docmd/core
docmd dev
```
== tab "npx"
```bash
npx @docmd/core dev
```
:::

## Steps

::: steps
1. Install `@docmd/core` or run with `npx`.
2. Author Markdown files inside `docs/`.
3. Configure `template`, `theme.palette`, and `theme.font` in `docmd.config.json`.
:::

## Collapsible

::: collapsible "Expand technical details"
Collapsible sections keep long configuration examples and troubleshooting steps compact until needed.
:::

## Tables & Blockquotes

> Good documentation disappears into the task so readers reach answers immediately.

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `template` | `string` | `"default"` | Active layout template package or built-in name |
| `theme.appearance` | `"system" \| "light" \| "dark"` | `"system"` | Initial color scheme preference |
| `theme.palette` | `string \| object` | `"default"` | Named palette preset or custom color object |
| `theme.font` | `string` | `"default"` | Typography preset key |

