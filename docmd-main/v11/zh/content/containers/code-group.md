---
title: "代码组 (Code Group)"
description: "将标准代码块组合为跨语言、跨页面自动同步的标签页组。"
---

`code-group` 容器可将多个标准 Markdown 代码块直接转换为简洁的标签页，并通过 `localStorage` 在当前页及不同页面间保持选中状态。由于按规范化标签名匹配，它适用于任意编程语言、包管理器或操作系统。

## 容器语法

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

## 支持的属性

| 属性 / 语法 | 说明 |
| :--- | :--- |
| ```` ```lang [标签] ```` | 使用方括号指定标签名称（高亮前自动剥离）。 |
| ```` ```lang title="标签" ```` | 通过代码块 `title` 属性设置标签名。 |
| ```` ```lang ```` | 自动映射常见语言名称（如 `ts` -> `TypeScript`、`py` -> `Python`、`rs` -> `Rust`、`go` -> `Go`）。 |
| `group:"key"` | 可选的命名同步分组；省略时按标签名自动同步。 |
| `no-sync` 或 `sync:false` | 为单个代码组关闭同步功能。 |

## 实时示例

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

::: callout tip "标签内需要富文本 Markdown？" icon:layers
如果标签页内需要正文、图片、表格或嵌套容器，请使用 [`::: tabs`](./tabs.md) 并添加 `sync` 或 `group:"名称"`。
:::
