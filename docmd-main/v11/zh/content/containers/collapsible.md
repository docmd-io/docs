---
title: "折叠区块"
description: "在 docmd 中嵌入交互式手风琴折叠面板，适用于常见问题解答、深入技术细节和可选阅读内容。"
---

`collapsible` 容器会生成一个可交互展开和收起的原生 HTML `<details>` 折叠面板。它非常适合用于 FAQ 常见问题解答或冗长的配置说明，在保持主文档视图简洁的同时，让次要细节随时可查。

## 容器语法

```markdown
::: collapsible [open] [title:"折叠栏摘要标题"] [icon:icon_name] # 折叠区块起始标记
交互式内部内容（Markdown 文本、代码块、列表、提示框等）...
::: /collapsible # 显式闭合标记
```

## 功能与支持的属性

| 参数 / 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| **展开标记** | `open` | 可选。在页面初次加载时以展开状态渲染折叠面板。 |
| **摘要标题** | `"String"` \| `title:"..."` | 显示在折叠切换栏上的标题文本（支持第 1 个位置参数或 `title:"..."`）。 |
| **图标** | `icon:NAME` | 可选。在摘要标题前添加一个 [Lucide](external:https://lucide.dev/icons) 图标。 |
| **别名** | `::: accordion`, `::: details` | 原生支持 `::: accordion`、`::: details` 以及无空格写法 `:::collapsible` 作为别名。 |
| **分组** | `::: accordion-group [exclusive]` | 将多个堆叠的折叠面板合并为带分割线的单个卡片；`exclusive` 会在展开某一项时自动收起其他同级项。 |
| **闭合标记** | `::: /collapsible`, `::: /accordion`, `::: /details`, `:::` | 支持显式具名闭合标记或通用的 `:::` 闭合标记。 |


## 使用示例

### 默认收起状态

折叠区块默认处于收起状态，可有效降低页面初始的视觉密度：

```markdown
::: collapsible title:"如何更新 @docmd/core？"
运行 `npm update -g @docmd/core` 即可安装最新稳定版引擎。
::: /collapsible
```

::: collapsible "如何更新 @docmd/core？"
运行 `npm update -g @docmd/core` 即可安装最新稳定版引擎。
:::

### 默认展开的折叠面板

使用 `open` 关键字可以让区块在初次渲染时默认展开，同时仍允许读者手动收起：

```markdown
::: collapsible open title:"环境前置要求"
1. Node.js 20+（推荐使用 LTS 版本）
2. pnpm、npm 或 yarn 包管理器
::: /collapsible
```

::: collapsible open "环境前置要求"
1. Node.js 20+（推荐使用 LTS 版本）
2. pnpm、npm 或 yarn 包管理器
:::

### 富文本 Markdown 内容

折叠容器支持任意 Markdown 内容，包括代码片段和嵌套提示框：

````markdown
::: collapsible title:"API 响应载荷示例"
```json
{
  "status": "success",
  "data": { "version": "0.11.0" }
}
```
:::
````

::: collapsible "API 响应载荷示例"
```json
{
  "status": "success",
  "data": { "version": "0.11.0" }
}
```
:::

### 手风琴分组（堆叠与互斥模式）

使用 `::: accordion-group`（别名 `::: collapsible-group`）包裹多个 `::: accordion`（或 `::: collapsible`）区块，可以将它们合并为带有清晰分割线的统一卡片。添加 `exclusive` 标记后，展开其中一项会自动收起同级其他项：

```markdown
::: accordion-group exclusive
::: accordion open "互斥模式是如何工作的？"
展开该分组中的其他项时，当前面板会自动收起。
:::
::: accordion "可以混用 ::: accordion 和 ::: collapsible 吗？"
可以。两种写法都会生成完全相同的无障碍 HTML `<details>` 结构。
:::
:::
```

::: accordion-group exclusive
::: accordion open "互斥模式是如何工作的？"
展开该分组中的其他项时，当前面板会自动收起。
:::
::: accordion "可以混用 ::: accordion 和 ::: collapsible 吗？"
可以。两种写法都会生成完全相同的无障碍 HTML `<details>` 结构。
:::
:::

::: callout tip "搜索与 AI 索引" icon:sparkles
折叠容器中的内容会被客户端搜索引擎完整索引，并包含在 `llms.txt` 上下文流中。这样既能让 AI 智能体获取完整的次要技术细节，又能为人类读者保持清爽的主界面。
:::
