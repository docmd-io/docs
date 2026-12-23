---
title: "标签页"
description: "在 docmd 中将多选一的代码片段、不同平台操作说明及多语言内容组织为可切换的标签页。"
---

标签页（Tabs）适用于展示互斥或并列的可选内容（例如不同包管理器的命令或不同操作系统的配置步骤），能够将技术说明收拢到整洁的交互式容器中。

## 容器语法

```markdown
::: tabs # 外层标签组起始标记
::: tab [title:"标签名称"] [icon:icon_name] # 单个标签页起始标记
标签页 1 内容（代码块、文本、列表等）...
::: /tab # 显式标签页闭合标记

::: tab [title:"标签名称 2"] [icon:icon_name] # 第二个标签页起始标记
标签页 2 内容...
::: /tab
::: /tabs # 显式标签组闭合标记
```

## 功能与支持的属性

| 参数 / 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| **标签名称** | `"String"` \| `title:"..."` | 显示在标签切换按钮上的文字（第 1 个位置参数或 `title:"..."`）。 |
| **图标** | `icon:NAME` | 可选。在标签名称前添加一个 [Lucide](external:https://lucide.dev/icons) 图标。 |
| **子容器** | `::: tab` ... `::: /tab` | 显式标签项包裹块，同时也完全兼容旧版 `== tab` 语法。 |
| **同步联动** | `sync` \| `group:"key"` | 可选。在当前页面所有匹配的标签组之间同步选中状态，并通过 `localStorage` 实现跨页面持久化。 |
| **闭合标记** | `::: /tabs`, `::: /tab`, `:::` | 支持显式具名闭合标记或通用的 `:::` 闭合标记。 |


## 使用示例

### 包管理器切换

使用显式子容器和行内注释展示不同包管理器的安装命令：

````markdown
::: tabs # 包管理器选项
::: tab "pnpm" icon:box # 推荐的包管理器
```bash
pnpm add @docmd/core
```
::: /tab

::: tab "npm" icon:terminal
```bash
npm install @docmd/core
```
::: /tab

::: tab "yarn" icon:package
```bash
yarn add @docmd/core
```
::: /tab
::: /tabs
````

::: tabs # 包管理器选项
::: tab "pnpm" icon:box # 推荐的包管理器
```bash
pnpm add @docmd/core
```
::: /tab

::: tab "npm" icon:terminal
```bash
npm install @docmd/core
```
::: /tab

::: tab "yarn" icon:package
```bash
yarn add @docmd/core
```
::: /tab
::: /tabs

### 多语言代码片段

结合标签图标与具名闭合标记来组织不同编程语言的实现：

````markdown
::: tabs
::: tab title:"TypeScript" icon:hexagon
```typescript
import { build } from '@docmd/core';
await build('./docmd.config.json');
```
::: /tab

::: tab title:"JavaScript" icon:braces
```javascript
const { build } = require('@docmd/core');
build('./docmd.config.json');
```
::: /tab
::: /tabs
````

::: tabs
::: tab title:"TypeScript" icon:hexagon
```typescript
import { build } from '@docmd/core';
await build('./docmd.config.json');
```
::: /tab

::: tab title:"JavaScript" icon:braces
```javascript
const { build } = require('@docmd/core');
build('./docmd.config.json');
```
::: /tab
::: /tabs

## 跨页面同步标签页

添加 `sync` 或 `group:"<name>"` 即可让页面上所有匹配的标签组保持联动切换，并通过 `localStorage` 在 SPA 页面跳转间持久化用户偏好，同时避免视口滚动跳动：

````markdown
::: tabs group:"os"
::: tab "macOS"
运行 `brew install node`
::: /tab
::: tab "Linux"
运行 `sudo apt install nodejs`
::: /tab
::: /tabs
````

::: callout tip "只有纯代码块？试试 ::: code-group" icon:code-2
如果标签页里只包含围栏代码块，[`::: code-group`](./code-group.md) 无需用 `::: tab` 逐个包裹，并且默认开启跨语言标签同步。
:::

## 兼容旧版标签页语法

此前在 `::: tabs` 中使用 `== tab` 分隔符的文档无需修改即可继续正常解析：

```markdown
::: tabs
== tab "JavaScript"
console.log("Legacy syntax");
::: /tabs
```
