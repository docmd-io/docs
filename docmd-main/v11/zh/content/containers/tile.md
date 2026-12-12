---
title: "预览卡片 (Tile)"
description: "构建带图标、16:9 封面图、徽章和等高网格自适应的导航预览卡片。"
---

`tile` 容器（别名 `preview-tile`）可生成整卡可点击的导航预览卡片，支持 Lucide 图标徽章或 16:9 顶部封面图、可选状态徽章、Markdown 描述与底部对齐的操作链接。独立使用时自动铺满主栏宽度，放入 `::: grids` 内则自动等高对齐。

## 支持的属性

| 属性 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `title` | 第 1 位置参数 | 卡片标题。 |
| `url` / `href` / `link` | 第 2 位置参数 | 跳转链接（省略则为静态卡片；外部链接自动新标签打开并显示 `↗`）。 |
| `icon` | 无 | 显示在强调色徽章中的 Lucide 图标名。 |
| `image` / `img` / `cover` | 无 | 显示在 16:9 顶部媒体区的封面图片路径。 |
| `badge` / `tag` | 无 | 卡片右上角的可选状态徽章。 |
| `cta` | `Explore` / `Open` | 底部操作文案。 |

## 实时示例

### 等高图标网格

::: grids
::: grid
::: tile "同步代码组" url:"/zh/content/containers/code-group" icon:"code-2" badge:"新增"
跨语言、跨页面记忆读者选择的代码块标签页。
:::
:::
::: grid
::: tile "OpenAPI 接口参考" url:"/zh/plugins/openapi" icon:"terminal" badge:"交互式" cta:"查看 OpenAPI"
双栏 API 文档，支持同步示例代码与 Live / Mock 在线调试。
:::
:::
:::

### 封面图卡片与外部链接卡片

::: grids
::: grid
::: tile "可视化文档预览" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"模板" cta:"预览默认模板"
无边框编辑风排版、实时调色板切换与零配置侧边栏导航。
:::
:::
::: grid
::: tile "docmd GitHub 仓库" url:"https://github.com/docmd-io/docmd" icon:"github" badge:"开源" cta:"访问仓库"
浏览 Monorepo 源码、版本更新日志与社区插件生态。
:::
:::
:::

### 独立全宽卡片与静态信息卡片

::: tile "文件树与差异对比视图" url:"/zh/content/containers/diff" icon:"git-compare" cta:"体验 Diff"
独立放置的 `tile` 会自然撑满主阅读栏，无需外层网格包裹。
:::

::: tile "静态预览卡片（无链接）" icon:"layers" badge:"提示"
省略 `url` 即可生成干净的高亮特性说明卡，不触发页面跳转。
:::
