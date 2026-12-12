---
title: "预览卡片 (Tile)"
description: "构建带图标、封面图、徽章和等高网格对齐的整卡链接预览组件。"
---

`tile` 容器（别名 `preview-tile`）可创建整卡可点击的导航预览卡片，支持 Lucide 图标或 16:9 封面图、状态徽章、Markdown 描述及底部对齐的行动箭头。单独使用时占满整行宽度，放入 `::: grids` 内则自动等高对齐。

## 容器语法

```markdown
::: tile "快速开始" url:"/getting-started/quick-start" icon:"rocket" badge:"指南" cta:"查看指南"
在 30 秒内安装 docmd 并构建您的第一个文档站点。
:::
```

## 支持的属性

| 属性 | 说明 |
| :--- | :--- |
| `title` | 卡片标题（第 1 个位置参数）。 |
| `url` / `href` / `link` | 跳转链接（第 2 个位置参数），外部链接自动在新标签页打开。 |
| `icon` | 可选 Lucide 图标。 |
| `image` / `img` / `cover` | 可选 16:9 顶部封面图。 |
| `badge` / `tag` | 右上角状态徽章。 |
| `cta` | 底部操作文案（内部链接默认 `Explore`，外部链接默认 `Open`）。 |

## 实时示例

::: grids
::: grid
::: tile "代码组" url:"/content/containers/code-group" icon:"code-2" badge:"新增"
跨语言自动同步的代码标签页，记住读者的语言或工具偏好。
:::
:::
::: grid
::: tile "OpenAPI 参考" url:"/plugins/openapi" icon:"terminal" badge:"交互式"
双栏接口参考布局，内置多语言示例与 Live / Mock 在线调试面板。
:::
:::
:::
