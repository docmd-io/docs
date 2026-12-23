---
title: "容器组件"
description: "docmd 内置及插件 Markdown 容器的完整目录，涵盖语法规则、规范 /::: 自闭合写法及嵌套用法。"
type: reference
---

`docmd` 为标准 Markdown 扩展了丰富的结构化容器，涵盖提示框、网格、同步代码组、差异对比、文件树、API 参数、调色板、交互式演练场以及行内图标。每个容器都会零样板代码地编译为语义化 HTML。

![模块化 Markdown 容器组件示意图](/assets/images/docs/containers-blocks.webp){.size-large .align-centre}

::: callout tip "兼容 VitePress 与 Docusaurus 别名" icon:sparkles
常见的提示框别名（`::: info`、`::: note`、`::: tip`、`::: warning`、`::: caution`、`::: danger`、`::: details`）以及无空格写法（`:::tabs`）均开箱即用，无需重写现有的 Markdown 文档。
:::

## 统一的块级与行内语法

块级容器以 `::: <name>` 开始，以 `:::` 或显式 `::: /<name>` 结束。单行自闭合容器（`button`、`tag`、`icon`、`embed`、`blogs`，以及单行模式的 `color`、`tile`、`diff`、`playground`、`openapi`）以规范的 `/:::` 结尾：

```markdown
::: card "架构概览" icon:"cpu" # 块级容器
支持 **Markdown**、代码块以及嵌套容器。
::: /card

::: button "快速开始" url:"/getting-started/quick-start" icon:"rocket" /:::
::: icon check color:success /:::
```

## 可用容器一览

| 容器 | 关键字 | 自闭合 | 用途 |
| :--- | :--- | :---: | :--- |
| **[提示框](callouts.md)** | `callout` | 否 | 语义化提示块（`info`、`tip`、`warning`、`danger`） |
| **[卡片](cards.md)** | `card` | 否 | 用于突出展示或网格排版的外框内容面板 |
| **[网格](grids.md)** | `grids`, `grid` | 否 | 自适应多列布局容器 |
| **[预览磁贴](tile.md)** | `tile` | 可选 | 带图标或封面横幅的可点击展示卡片 |
| **[博客与文章](blogs.md)** | `blogs`, `articles` | 是 | 支持筛选与分页的文章网格和列表 |
| **[标签页](tabs.md)** | `tabs`, `tab` | 否 | 支持跨页面状态同步的可切换内容面板 |
| **[代码组](code-group.md)** | `code-group` | 否 | 同步切换的多语言与包管理器代码标签页 |
| **[差异对比视图](diff.md)** | `diff` | 文件模式 | 基于内联代码或项目文件的统一/分栏差异视图 |
| **[文件树](filetree.md)** | `filetree` | 否 | 带高亮与注释的可视化目录树 |
| **[参数与字段](param.md)** | `param`, `field` | 否 | 带类型标签的 API、CLI 与配置参数定义 |
| **[色彩块](colors.md)** | `colors`, `color` | 单行模式 | 自动计算 WCAG 对比度的色板卡片与点击复制胶囊 |
| **[步骤条](steps.md)** | `steps`, `step` | 否 | 带锚点永久链接的编号流程时间线 |
| **[折叠区块与手风琴](collapsible.md)** | `collapsible`, `accordion-group` | 否 | 折叠面板与互斥展开的手风琴组 |
| **[演练场](playground.md)** | `playground` | 文件模式 | 交互式 JS、HTML 与 CSS 运行沙箱 |
| **[Mermaid 图表](mermaid.md)** | `mermaid` | 否 | 支持缩放控制的流程图与时序图 |
| **[首屏横幅](hero.md)** | `hero`, `slide` | 否 | 落地页分栏首屏与滚动吸附轮播 |
| **[更新日志](changelogs.md)** | `changelog`, `log` | 否 | 时间线形式的版本发布历史 |
| **[按钮](buttons.md)** | `button` | 是 | 醒目的站内或外部导航链接按钮 |
| **[标签](tags.md)** | `tag` | 是 | 彩色版本号、状态标识或带链接的徽章 |
| **[图标](icons.md)** | `icon` | 是 | 行内或独立展示的 Lucide 与 Iconify SVG 图标 |
| **[悬浮提示](tooltip.md)** | `tip`, `tooltip` | 行内 | 鼠标悬停查看的术语释义与块级包裹器 |
| **[URL 嵌入](embed.md)** | `embed` | 是 | 由 `embed-lite` 驱动的零延迟视频与媒体嵌入 |
| **[OpenAPI](../../plugins/openapi.md)** | `openapi` | 文件模式 | 交互式 OpenAPI 3.x 接口文档与在线调试台 |
| **[讨论串](../../plugins/threads.md)** | `threads` | 否 | 实时服务器行内评审讨论（`docmd serve`） |

## 属性解析规则

容器头部支持位置引号字符串、具名 `key:value` 或 `key="value"` 属性，以及行尾的 `# 注释`：

- **位置简写**：带引号的字符串会自动映射到主字段（如 `title` 或 `url`）。
- **具名覆盖**：`title:"..."`、`url:"..."`、`icon:"..."`、`color:#...` 可按任意顺序书写。
- **行内注释**：起始或闭合标记行中 `#` 之后的文本会在渲染前自动移除。

## 嵌套与显式闭合标记

当容器相互嵌套时，请使用显式具名闭合标记（`::: /callout`、`::: /card`），以确保每个区块的边界清晰无歧义：

```markdown
::: card "异步构建流水线" icon:"cpu"
    ::: callout info "增量缓存"
    未发生变更的页面会通过 `.docmd/` 跳过重新编译。
    ::: /callout
    ::: button "探索编译引擎" url:"../../engines/index.md" icon:"arrow-right" /:::
::: /card
```

## 相关文档

::: grids
    ::: grid
        ::: tile "嵌套容器" url:"./nested-containers.md" icon:"layers" description:"容器组合模式与嵌套最佳实践指南。" /:::
    :::
    ::: grid
        ::: tile "MDX 组件" url:"../mdx.md" icon:"component" description:"使用 JSX 语法调用底层相同的容器原语。" /:::
    :::
:::
