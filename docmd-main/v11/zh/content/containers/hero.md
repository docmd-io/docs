---
title: "首屏横幅"
description: "直接在 Markdown 中构建带分栏媒体面板、环境光晕效果和滚动吸附轮播的落地页首屏。"
type: container
---

`hero` 容器可以直接在 Markdown 中渲染全宽落地页首屏，支持图文分栏布局、径向背景光晕以及多幻灯片轮播，无需手写原始 HTML 布局代码。

## 实时预览

::: hero layout:split glow:true
<p style="font-size:2rem;font-weight:750;line-height:1.15;margin:0 0 0.5rem;">docmd</p>

同构 Markdown 编译器。专为人类读者与 AI 智能体打造的文档工具。

::: button "快速开始" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero

## 语法

```markdown
::: hero layout:slider glow:true
::: slide
# 极速静态构建
一条命令即可将 Markdown 编译为静态 HTML、离线搜索索引和 AI 输出产物。
::: /slide

::: slide
# AI 就绪的知识库
自动生成 llms.txt、OKF 概念图谱以及本地 MCP 服务器。
::: /slide
::: /hero
```

## 选项与属性

| 属性 | 可选值 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `layout` | `split` \| `slider` | 默认居中 | `split` 通过 `== side` 划分文本区与媒体区；`slider` 创建滚动吸附式轮播。 |
| `glow` | `true` \| `false` | `false` | 在首屏容器后方添加柔和的径向强调光晕。 |
| `::: slide` | 子容器 | - | 在 `layout:slider` 中包裹每一张轮播幻灯片（同时兼容旧版 `== slide` 写法）。 |
| `== side` | 分隔符 | - | 在 `layout:split` 中分隔左侧主文本与右侧媒体内容。 |

## 示例

### 分栏首屏布局

```markdown
::: hero layout:split glow:true
# docmd
专为人类读者与 AI 智能体打造的文档工具。

::: button "快速开始" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero
```

### 多幻灯片轮播

::: hero layout:slider
::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">同构核心引擎</p>

既可在构建时完成静态编译，也能直接在客户端运行以提供即时实时预览。
::: /slide

::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">AI 上下文生成</p>

每次构建都会自动输出结构化的 `llms.txt` 与 Open Knowledge Format 知识包。
::: /slide
::: /hero

::: callout tip "移动端堆叠顺序" icon:lightbulb
请将主要行动号召（`::: button`）放在 `== side` 之前，这样在窄屏设备上，标题文案和按钮会显示在图片或视频上方。
:::

## 相关文档

::: grids
    ::: grid
        ::: tile "落地页布局" url:"../../layouts/landing.md" icon:"layout-dashboard" description:"将首屏横幅与全宽落地页布局搭配使用。" /:::
    :::
    ::: grid
        ::: tile "预览磁贴" url:"./tile.md" icon:"layout-grid" description:"在首屏下方衔接可点击的特性展示磁贴。" /:::
    :::
:::
