---
title: "Components"
description: "Live Markdown containers, code groups, diffs, filetrees, API parameters, and tables rendered in Summer: Terracotta."
---

Live showcase of `docmd` v0.11 components rendered with **Summer: Terracotta** (`template: "summer"`, `theme.palette: "terracotta"`). Toggle light and dark mode in the header to compare surface and border contrast.

## Callouts

::: callout info "Information"
Informational callout with inline `code` and a [template overview link](./).
:::

::: callout tip "Tip"
Helpful recommendation highlighted with palette-aware styling.
:::

::: callout warning "Warning"
Important notice to verify before deploying configuration changes.
:::

::: callout danger "Danger"
High-priority alert for destructive or irreversible actions.
:::

## Synced code group

::: code-group
```bash [npm]
npm install -D @docmd/core
npx docmd dev
```
```bash [pnpm]
pnpm add -D @docmd/core
pnpm exec docmd dev
```
```bash [Bun]
bun add -D @docmd/core
bunx docmd dev
```
:::

## Diff and filetree

::: diff title="docmd.config.json"
```json [Before]
{ "template": "summer", "theme": { "palette": "default" } }
```
```json [After]
{ "template": "summer", "theme": { "palette": "terracotta", "appearance": "system" } }
```
:::

::: filetree "Project layout"
- docs/
  - **index.md** # Entry page
  - components.md
- **docmd.config.json** # Template configuration
:::

## API parameters and inline icons

::: param palette string optional default:"terracotta"
Selects the active colour palette for the Summer: Terracotta template.
:::

Status indicators render inline ::: icon check-circle color:success /::: alongside prose or inside ::: tag "v0.11.0" color:"primary" /::: badges.

## Steps and accordion

::: steps
1. Install `@docmd/core` (and `@docmd/template-summer` if external).
2. Configure `template: "summer"` and `theme.palette: "terracotta"` in `docmd.config.json`.
3. Run `npx @docmd/core dev` to preview live changes.
:::

::: accordion "Expand technical notes"
Collapsible and accordion containers keep secondary details compact without breaking reading flow.
:::

## Table and blockquote

| Option | Type | Value |
| :--- | :--- | :--- |
| `template` | `string` | `"summer"` |
| `theme.palette` | `string` | `"terracotta"` |
| `theme.appearance` | `string` | `"system"` |

> All template and palette demos share this exact component showcase so you can compare typography, contrast, and spacing directly.
