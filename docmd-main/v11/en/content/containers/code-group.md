---
title: "Code Groups"
description: "Group fenced code blocks into language-agnostic synced tabs that remember reader preferences across pages in docmd."
---

The `code-group` container turns standard fenced code blocks into clean tabbed snippets that stay synchronized across the current page and across page navigations via `localStorage`. Unlike package-manager-only widgets, `code-group` matches normalized tab labels so it works for any language, runtime, CLI, or operating system.

## Container Syntax

````markdown
::: code-group [group:"sync-key"] [no-sync]
```bash [npm]
npm install @docmd/core
```
```bash [pnpm]
pnpm add @docmd/core
```
```python [Python]
pip install docmd-sdk
```
:::
````

## Features & Attributes

| Attribute / Syntax | Description |
| :--- | :--- |
| ```` ```lang [Label] ```` | Sets the tab label using bracket notation (stripped before syntax highlighting). |
| ```` ```lang title="Label" ```` | Alternative tab label using the standard code block `title` attribute. |
| ```` ```lang ```` | Automatically maps common languages (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`, `sh` -> `Shell`, etc.). |
| `group:"key"` | Optional named sync group. Blocks sharing a group key sync together; omitted defaults to automatic label sync. |
| `no-sync` or `sync:false` | Opts a specific code group out of cross-block synchronization. |

## Live Synced Example

Switching a tab in the first block immediately updates the second block without jumping your scroll position:

::: code-group group:"install"
```bash [npm]
npm install @docmd/core
```
```bash [pnpm]
pnpm add @docmd/core
```
```bash [yarn]
yarn add @docmd/core
```
:::

::: code-group group:"install"
```bash [npm]
npx docmd dev
```
```bash [pnpm]
pnpm exec docmd dev
```
```bash [yarn]
yarn docmd dev
```
:::

## Multi-Language SDK Example

::: code-group group:"sdk"
```typescript
import { build } from '@docmd/core';
await build('./docmd.config.json');
```
```python
import requests
res = requests.get("https://api.example.com/v1/docs")
```
```go
resp, err := http.Get("https://api.example.com/v1/docs")
```
:::

::: callout tip "Need Rich Markdown Inside Tabs?" icon:layers
Use [`::: tabs`](./tabs.md) with `::: tabs sync` or `::: tabs group:"name"` when tab panes need prose, images, tables, or nested containers instead of pure code blocks.
:::
