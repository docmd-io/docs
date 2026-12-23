---
title: "落地页布局"
description: "构建全宽产品首页和展示中心，同时保留站点页头、搜索、主题切换器和页脚。"
type: guide
---

使用 `layout: landing`（别名 `page`、`full`）构建全宽产品首页、作品展示页和博客索引页。默认会隐藏左侧边栏和右侧目录，同时完整保留站点页头、菜单栏、搜索、主题切换按钮和页脚。

## 基础落地页

将 `layout: landing` 与 `::: hero`、`::: grids` 和 `::: tile` 容器搭配使用：

```markdown
---
title: "Welcome to Acme Docs"
description: "Documentation and SDK guides for Acme."
layout: landing
---

::: hero layout:split glow:true
# Build reliable APIs

Ship type-safe services with zero boilerplate.

::: button "Quick Start" url:"/getting-started/quick-start" icon:"rocket" /:::

== side
![Acme architecture](/assets/images/hero-preview.webp)
:::

::: grids
    ::: grid
        ::: tile "Quick Start" url:"/getting-started/quick-start" icon:"rocket" description:"Compile your first docs site in under a minute." /:::
    :::
    ::: grid
        ::: tile "API Reference" url:"/layouts/reference" icon:"terminal" description:"Explore REST endpoints with interactive consoles." /:::
    :::
    ::: grid
        ::: tile "Blog" url:"/blog/" icon:"newspaper" description:"Engineering deep dives and migration guides." /:::
    :::
:::
```

## 默认框架控制

`layout: landing` 会保留站点页头、菜单栏、搜索弹窗、主题切换器以及全宽页脚，同时隐藏面包屑导航、上/下一页链接、复制组件、页脚 Git 操作栏和悬浮 AI 提问栏。你可以在 frontmatter 中单独覆盖这些选项（`pageNavigation`、`copyWidgets`、`footerActions`、`sidebar`、`toc`）。

## 如何选择 landing 与 blank

- 选择 **`layout: landing`**：适合需要全宽 Markdown 容器，同时希望继承模板页头、导航、搜索和页脚的场景。
- 选择 **`layout: blank`**：适合打造完全定制的 HTML/CSS 营销页，或需要自定义导航与 `data-i18n` 字符串替换的场景。

## 相关内容

::: grids
    ::: grid
        ::: tile "首屏区块" url:"../content/containers/hero.md" icon:"sparkles" description:"在 Markdown 中构建分栏与轮播式首屏头部。" /:::
    :::
    ::: grid
        ::: tile "预览磁贴" url:"../content/containers/tile.md" icon:"layout-grid" description:"创建带图标和封面图的链接展示卡片。" /:::
    :::
    ::: grid
        ::: tile "空白（无样式）" url:"./blank.md" icon:"file-code" description:"移除所有模板框架，编写完全自定义的 HTML/CSS 页面。" /:::
    :::
:::
