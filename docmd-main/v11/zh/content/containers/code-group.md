---
title: "代码组"
description: "将多个围栏代码块组合为跨语言的同步标签页，并在 docmd 页面切换间自动记住读者的偏好。"
---

`code-group` 容器可以将标准的围栏代码块转换为标签页形式的代码片段，并通过 `localStorage` 在当前页面内以及跨页面跳转时保持同步。与仅限于包管理器的组件不同，`code-group` 会对标签名称进行标准化匹配，因此适用于任何编程语言、运行时、CLI 工具或操作系统。

## 容器语法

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

## 选项与属性

| 选项 / 语法 | 默认值 | 说明 |
| :--- | :--- | :--- |
| ```` ```lang [Label] ```` | 语言名称 | 使用方括号写法设置标签名称（会在语法高亮前自动剥离）。 |
| ```` ```lang title="Label" ```` | 语言名称 | 使用围栏代码块标准的 `title` 属性设置标签名称。 |
| ```` ```lang ```` | 自动映射 | 自动映射常见语言简称（`ts` -> `TypeScript`、`py` -> `Python`、`rs` -> `Rust`、`go` -> `Go`、`sh` -> `Shell`）。 |
| `group:"key"` | `"default"` | 具名同步通道。共享同一个 key 的代码组会联动切换，并在 `localStorage` 中持久化。 |
| `no-sync` / `sync:false` | 同步 | 让某个代码组保持独立，点击其标签页不会影响页面上的其他代码块。 |

## 实时示例

### 同步的包管理器标签页

切换第一个代码块中的标签，观察第二个代码块无需滚动页面即可同步更新：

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

### 多语言 SDK 标签页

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

### 独立的非同步代码块

该代码块启用了 `no-sync`，因此在 `Linux` 和 `macOS` 之间切换不会改变页面上其他标签组的状态：

::: code-group no-sync
```bash [macOS]
brew install docmd
```
```bash [Linux]
curl -fsSL https://docmd.io/install.sh | sh
```
:::

::: callout tip "需要在标签页中编写富文本 Markdown？" icon:layers
如果标签页内容不只是纯代码块，还需要包含段落、图片、表格或嵌套容器，请使用 [`::: tabs`](./tabs.md) 并搭配 `::: tabs sync` 或 `::: tabs group:"name"`。
:::
