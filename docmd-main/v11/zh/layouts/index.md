---
title: "页面布局"
description: "通过 frontmatter 在所有 docmd 模板中将任意 Markdown 页面切换为 doc、article、landing、API reference 或 blank 布局。"
type: concept
---

所有 `docmd` 模板（`default`、`classic` 和 `summer`）都支持五种内置页面布局，通过 YAML frontmatter 中的 `layout` 字段即可控制。你可以在同一个项目中灵活混排技术文档、博客文章、宽屏 API 参考手册、产品落地页和自定义 HTML 画布。

![模块化页面布局组合示意图](/assets/images/docs/layouts-system.webp){.size-large .align-centre}

## 内置布局

| 布局 | 别名 | 侧边栏 | 右侧目录 | 适用场景 |
| :--- | :--- | :---: | :---: | :--- |
| `doc` *（默认）* | - | 显示 | 显示 | 标准技术指南与参考文档 |
| `reference` | `api`、`api-reference` | 显示 | 隐藏 | 宽屏 OpenAPI 调试台、SDK 参考、密集参数表格 |
| `article` | `blog`、`post` | 隐藏（近期文章栏） | 隐藏（分享栏） | 博客文章、更新日志、深度技术专栏 |
| `landing` | `page`、`full` | 隐藏 | 隐藏 | 产品首页、博客索引页、展示网格 |
| `blank` | `raw`、`none`、`no-style`、`noStyle: true` | 隐藏 | 隐藏 | 无默认框架的自定义 HTML/CSS 页面，支持按需 `components:` 启用组件 |

## 按页显式覆盖

每种布局都提供了合理的页面框架默认值，你也可以在 frontmatter 中逐项覆盖各个元素：

```yaml
---
title: "Custom Guide"
layout: article
sidebar: true
toc: true
share: false
pageNavigation: false
---
```

支持的页面框架覆盖项包括：`sidebar`、`toc`、`pageNavigation`（`prevNext`）、`copyWidgets`（`pageActions`）、`footerActions`（`git`）、`articleList` 和 `share`。

## 探索布局

::: grids
    ::: grid
        ::: tile "API 参考布局" url:"./reference.md" icon:"terminal" badge:"GET" description:"宽屏双栏画布，支持自动识别 OpenAPI 与 HTTP 方法导航徽章。" /:::
    :::
    ::: grid
        ::: tile "文章与博客" url:"./article.md" icon:"newspaper" description:"专注阅读的文章栏、全局博客配置、RSS 2.0 订阅源和文章元数据。" /:::
    :::
    ::: grid
        ::: tile "落地页布局" url:"./landing.md" icon:"layout-dashboard" description:"全宽营销与展示页面，同时保留站点页头与页脚。" /:::
    :::
    ::: grid
        ::: tile "空白（无样式）" url:"./blank.md" icon:"file-code" description:"零框架 HTML 画布，支持细粒度组件启用与 data-i18n 字符串模式。" /:::
    :::
:::
