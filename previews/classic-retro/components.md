---
title: "Components"
description: "Preview standard Markdown containers and UI elements in the Classic - Retro template."
---

# Component Showcase

See how headings, callouts, tabs, code blocks, and tables render in **Classic - Retro**.

## Callouts

::: callout info "Note"
Informational callout with inline `code` and a [sample link](/).
:::

::: callout tip "Tip"
Helpful advice highlighted in a tip container.
:::

::: callout warning "Warning"
Important caveat before making changes in production.
:::

::: callout danger "Danger"
Destructive action warning with high contrast.
:::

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
2. Add your Markdown files in `docs/`.
3. Configure `template` and `theme.palette` in `docmd.config.json`.
:::
