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
```python title="Python SDK"
pip install docmd-sdk
```
:::
````

## Options & Attributes

| Option / Syntax | Default | Description |
| :--- | :--- | :--- |
| ```` ```lang [Label] ```` | Language name | Sets the tab label using bracket notation (stripped before syntax highlighting). |
| ```` ```lang title="Label" ```` | Language name | Sets the tab label using the standard fenced block `title` attribute. |
| ```` ```lang ```` | Auto-mapped | Maps common short names automatically (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`, `sh` -> `Shell`). |
| `group:"key"` | `"default"` | Named sync channel. Groups sharing a key switch together and persist in `localStorage`. |
| `no-sync` / `sync:false` | Synced | Keeps a specific code group independent so clicking its tabs never affects other blocks. |

## Live Examples

### Synced Package Manager Tabs

Switch a tab in the first block and watch the second block update immediately without scrolling:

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
```bash [bun]
bun add @docmd/core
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
```bash [bun]
bunx docmd dev
```
:::

### Multi-Language SDK Tabs (Auto Labels + `title="..."`)

::: code-group group:"sdk"
```typescript
import { build } from '@docmd/core';
await build('./docmd.config.json');
```
```python
import requests
res = requests.get("https://api.example.com/v1/docs")
```
```rust title="Rust (reqwest)"
let res = reqwest::get("https://api.example.com/v1/docs").await?;
```
```go
resp, err := http.Get("https://api.example.com/v1/docs")
```
:::

### Independent Block (`no-sync`)

This block uses `no-sync`, so switching between `Linux` and `macOS` does not change any other tab group on the page:

::: code-group no-sync
```bash [macOS]
brew install docmd
```
```bash [Linux]
curl -fsSL https://docmd.io/install.sh | sh
```
:::

::: callout tip "Need Rich Markdown Inside Tabs?" icon:layers
Use [`::: tabs`](./tabs.md) with `::: tabs sync` or `::: tabs group:"name"` when tab panes need prose, images, tables, or nested containers instead of pure code blocks.
:::
