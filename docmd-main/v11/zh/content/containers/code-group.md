---
title: "代码组 (Code Groups)"
description: "将多个围栏代码块合并为跨语言、跨页面自动同步的标签组。"
---

`code-group` 容器可将标准围栏代码块转换为简洁的标签页，并通过 `localStorage` 在当前页面和跨页面跳转时自动记忆读者偏好。它基于归一化标签匹配，适用于任意编程语言、包管理器、CLI 或操作系统。

## 选项与属性

| 选项 / 语法 | 默认值 | 说明 |
| :--- | :--- | :--- |
| ```` ```lang [标签] ```` | 语言名称 | 使用方括号设置标签名（语法高亮前自动剥离）。 |
| ```` ```lang title="标签" ```` | 语言名称 | 使用标准代码块 `title` 属性设置标签名。 |
| ```` ```lang ```` | 自动映射 | 自动将常见简称映射为规范名称（`ts` -> `TypeScript`、`py` -> `Python`、`rs` -> `Rust`、`go` -> `Go`）。 |
| `group:"key"` | `"default"` | 命名同步组；相同键值的代码组联动切换并持久化。 |
| `no-sync` / `sync:false` | 自动同步 | 让当前代码组保持独立，不影响其他代码块。 |

## 实时示例

### 跨块同步的包管理器标签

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

### 多语言 SDK 标签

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

### 独立代码组 (`no-sync`)

::: code-group no-sync
```bash [macOS]
brew install docmd
```
```bash [Linux]
curl -fsSL https://docmd.io/install.sh | sh
```
:::
