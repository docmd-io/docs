---
title: "Components"
description: "Live showcase of Markdown components rendered in the Classic template."
---

# Component Showcase

See how headings, callouts, tabs, code blocks, cards, steps, and tables render in **Classic Template**.

## Callouts

::: callout info "Note"
Informational callout with inline `code` and a [return link](/).
:::

::: callout tip "Tip"
Helpful advice highlighted in a tip container.
:::

::: callout warning "Warning"
Important caveat before making changes in production.
:::

::: callout danger "Danger"
Destructive action warning with clear visual emphasis.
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
1. Install `@docmd/core` or run directly with `npx`.
2. Write Markdown pages inside `docs/`.
3. Configure `template` and `theme` in `docmd.config.json`.
:::

## Tables & Blockquotes

> Good documentation disappears into the task so the reader finds an answer in seconds.

| Feature | Default | Configurable |
| :--- | :--- | :--- |
| Dark mode | System preference | `theme.appearance` |
| Palettes | Built-in CSS tokens | `theme.palette` |
| Typography | System + Inter stack | `theme.font` |

