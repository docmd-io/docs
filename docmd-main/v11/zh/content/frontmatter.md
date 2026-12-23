---
title: "Frontmatter 参考"
description: "使用 YAML Frontmatter 配置单页元数据、页面布局、博客字段、索引可见性以及 SEO 覆盖项。"
type: reference
---

在任意 Markdown 或 MDX 文件顶部使用三条短横线（`---`）包裹 YAML Frontmatter，即可声明页面级的覆盖配置。所有字段均为可选；省略 Frontmatter 时，`docmd` 会自动回退到全局 `docmd.config.json` 配置以及页面中的第一个 `H1` 标题。

## 核心元数据

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `title` | `string` | 第一个 `H1` | 设置 HTML `<title>`、面包屑导航、搜索索引条目以及页面主标题。 |
| `description` | `string` | `seo.defaultDescription` | 用于搜索引擎、社交分享卡片、`llms.txt` 以及 OKF 清单的页面摘要描述。 |
| `keywords` | `string[] \| string` | `[]` | 注入到 `<meta name="keywords">` 并提取为 OKF 概念标签。 |
| `tags` | `string[] \| string` | `[]` | 用于 OKF 知识图谱以及交互式 `::: blogs` 筛选器的标签列表。 |
| `type` | `string` | `"concept"` | 显式指定 OKF 概念分类（例如 `guide`、`reference`、`plugin`、`api`）。 |

::: callout tip "兼顾搜索与 AI 的元数据" icon:sparkles
建议为每个页面显式设置 `title` 和 `description`。客户端搜索引擎以及 `llms.txt` / OKF 清单都会依赖这两个字段进行精准排序和摘要生成。
:::

## 布局与视口控制

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `layout` | `string` | `"doc"` | 页面外壳布局：`"doc"`、`"article"`（别名 `"blog"`、`"post"`）、`"landing"`（别名 `"page"`、`"full"`）、`"reference"`（别名 `"api"`、`"api-reference"`）或 `"blank"`（别名 `"raw"`、`"none"`、`"no-style"`）。 |
| `template` | `string` | 全局 `template` | 为当前页面覆盖所用的模板（`default`、`classic`、`summer` 或自定义模板包）。 |
| `sidebar` | `boolean` | 布局默认 | 显式显示或隐藏左侧导航侧边栏。 |
| `toc` | `boolean \| "hidden"` | 布局默认 | 显示或隐藏右侧目录大纲（TOC）栏。 |
| `pageNavigation` | `boolean` | 全局 `pageNavigation` | 显示或隐藏底部上一页/下一页翻页链接（别名 `prevNext`）。 |
| `copyWidgets` | `boolean` | 全局 `copyWidgets` | 显示或隐藏页面的“复制 Markdown / 询问 AI”操作栏（别名 `pageActions`）。 |
| `footerActions` | `boolean` | `true` | 显示或隐藏 Git 历史记录和“编辑此页”操作（别名 `git`）。 |
| `hideTitle` | `boolean` | `false` | 禁止自动将 Frontmatter 中的 `title` 渲染为页面 `H1` 标题。 |
| `titleSeparator` | `string` | 全局 `titleSeparator` | 自定义页面标题与站点标题之间的分隔符（例如 `"-"`、`"|"`）。 |
| `titleAppend` | `boolean` | `true` | 设为 `false` 可在 `<title>` 和社交卡片中省略全局站点标题后缀。 |
| `headingIds` | `"nested" \| "github"` | `"nested"` | 覆盖当前页面的 `markdown.headingIds` 锚点 ID 生成策略。 |
| `bodyClass` | `string` | `""` | 向 `<body>` 元素追加自定义 CSS 类名。 |
| `noStyle` | `boolean` | `false` | `layout: blank` 的旧版别名，可搭配 `components:` 按需重新启用特定外壳组件。 |

## 文章与博客字段

适用于 `layout: article`（以及位于 `/blog/` 或 `/articles/` 目录下的任意 Markdown 文件）：

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `date` | `string` | `undefined` | ISO 格式发布日期（`"2026-12-23"`），用于时间排序和 RSS `<pubDate>`。 |
| `author` | `string \| object` | `undefined` | 作者姓名，或 `{ name, role, avatar }` 对象。 |
| `authorRole` | `string` | `undefined` | 当 `author` 为纯字符串时的作者头衔简写。 |
| `authorAvatar` | `string` | `undefined` | 当 `author` 为纯字符串时的头像 URL 简写。 |
| `cover` | `string` | `undefined` | 文章顶部封面图 URL（别名 `image`），同时展示在 `::: blogs` 卡片上。 |
| `excerpt` | `string` | 首段正文 | 显示在 `::: blogs` 列表卡片和 RSS 订阅源中的自定义摘要。 |
| `readingTime` | `number` | 自动计算 | 手动指定的预计阅读时长（分钟）。 |
| `featured` | `boolean` | `false` | 标记为精选文章，供 `::: blogs featured:true /:::` 筛选展示。 |
| `draft` | `boolean` | `false` | 标记为草稿，将其从 `::: blogs` 列表与 RSS 订阅源中排除。 |
| `listed` | `boolean` | `true` | 设为 `false` 可保持 URL 可直接访问，但从列表中隐藏该文章。 |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | 自定义文章头部与侧边栏的返回链接地址和文案。 |
| `articleList` | `boolean` | `blog.articleList` | 显示或隐藏左侧近期文章列表栏。 |
| `share` | `boolean` | `blog.share` | 显示或隐藏侧边悬浮社交分享栏。 |

## 索引、SEO 与插件覆盖

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `noindex` | `boolean` | `false` | 将页面从搜索索引、`sitemap.xml`、`llms.txt` 以及 OKF 知识包中排除。 |
| `llms` | `boolean` | `true` | 设为 `false` 仅将该页面从 `llms.txt` 和 `llms-full.txt` 中排除。 |
| `okf` | `boolean` | `true` | 设为 `false` 仅将该页面从 `/okf/` 知识包中排除。 |
| `aiBots` | `boolean` | `seo.aiBots` | 设为 `false` 将为 AI 爬虫输出 `noindex` 指令。 |
| `image` | `string` | `seo.openGraph.defaultImage` | OpenGraph 与 Twitter 社交分享预览图 URL。 |
| `canonicalUrl` | `string \| false` | 自动生成 | 自定义规范链接 URL，或设为 `false` 禁用 canonical 标签。 |
| `ldJson` | `object \| array` | `undefined` | 注入到 `<head>` 中的自定义 Schema.org JSON-LD 数据。 |
| `seo` | `object` | `{}` | 针对 `@docmd/plugin-seo` 的单页覆盖配置。 |

## 空白页按需启用组件

使用 `layout: blank`（或 `noStyle: true`）时，可以通过 `components` 有选择地重新启用部分页面外壳组件：

```yaml
---
title: "Custom Landing"
layout: blank
components:
  meta: true
  favicon: true
  css: true
  theme: true
  menubar: true
  scripts: true
---
```

完整的组件开关矩阵以及 `data-i18n` 文案替换模式，请参阅 [空白（无样式）页面](../layouts/blank.md)。

## 相关文档

::: grids
    ::: grid
        ::: tile "布局概览" url:"../layouts/index.md" icon:"layout-template" description:"了解文档、文章、落地页、API 参考与空白页面布局。" /:::
    :::
    ::: grid
        ::: tile "文章与博客" url:"../layouts/article.md" icon:"newspaper" description:"配置全局博客默认项、RSS 2.0 订阅源与文章元数据。" /:::
    :::
    ::: grid
        ::: tile "SEO 插件" url:"../plugins/seo.md" icon:"search-check" description:"配置站点级 OpenGraph 卡片、JSON-LD 与 AI 爬虫规则。" /:::
    :::
:::
