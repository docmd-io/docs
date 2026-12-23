---
title: "文章、博客与 RSS"
description: "使用 layout: article、全局博客配置及自动生成的 RSS 2.0 订阅源，在文档站旁直接发布技术博客与更新公告。"
type: guide
---

使用 `layout: article`（别名 `blog`、`post`）即可在任意 `docmd` 站点中发布长文指南、版本公告和技术博客。文章布局默认隐藏文档侧边栏与右侧目录，将正文居中排布在舒适的编辑阅读栏中，同时展示左侧近期文章栏与悬浮分享栏，并自动生成 RSS 2.0 订阅源。

## 文章自动发现与 Frontmatter

只要满足以下任一条件，`docmd` 就会将页面注册为博客文章：

- 页面 Frontmatter 中设置了 `layout: article`（或 `blog` / `post`）。
- 文件位于 `/blog/` 或 `/articles/` 目录下（`index.md` 除外）。

设置 `draft: true` 或 `listed: false` 可将文章从列表和订阅源中排除。

```yaml
---
title: "Shipping Offline Multilingual Vector Search"
description: "How docmd indexes 200+ languages in 22 MB to 93 MB with zero external vector database."
layout: article
date: "2026-12-23"
author:
  name: "Ada Lovelace"
  role: "Core Maintainer"
tags: ["Search", "Engineering"]
cover: "/assets/images/blog/semantic-search.webp"
---
```

### 支持的文章 Frontmatter 字段

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `layout` | `"article" \| "blog" \| "post"` | - | 启用编辑风文章布局并注册为博客文章。 |
| `date` | `string` | `undefined` | ISO 发布日期（`YYYY-MM-DD`），用于时间排序和 RSS `<pubDate>`。 |
| `author` | `string \| object` | `undefined` | 作者姓名或 `{ name, role?, avatar? }` 对象。 |
| `authorRole` / `authorAvatar` | `string` | `undefined` | 当 `author` 为纯字符串时的头衔与头像简写字段。 |
| `tags` | `string[] \| string` | `[]` | 显示在文章头部及交互式 `::: blogs` 筛选器中的主题标签。 |
| `cover` | `string` | `undefined` | 文章封面图 URL（别名 `image`），同时显示在 `::: blogs` 卡片上。 |
| `excerpt` | `string` | 首段正文 | 用于文章列表摘要与 RSS `<description>` 的简介文本。 |
| `readingTime` | `number` | 自动计算 | 手动指定的阅读时长（分钟）。 |
| `featured` | `boolean` | `false` | 标记为精选文章，供 `::: blogs featured:true /:::` 筛选展示。 |
| `draft` | `boolean` | `false` | 将文章从列表与 RSS 输出中排除。 |
| `listed` | `boolean` | `true` | 设为 `false` 时页面仍可通过直接 URL 访问，但不会出现在列表中。 |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | 自定义返回博客首页的链接地址与按钮文案。 |
| `articleList` | `boolean` | `blog.articleList` | 控制本文是否显示左侧近期文章列表栏。 |
| `share` | `boolean` | `blog.share` | 控制本文是否显示侧边悬浮社交分享栏。 |

## 全局博客配置

在 `docmd.config.json` 顶层的 `blog` 字段下配置全站博客与 RSS 默认选项：

```json "docmd.config.json"
{
  "blog": {
    "enabled": true,
    "title": "Acme Engineering Blog",
    "description": "Architecture notes, migrations, and release deep dives.",
    "path": "/blog",
    "rss": true,
    "rssInFooter": true,
    "railLimit": 12,
    "share": true,
    "articleList": true,
    "pageNavigation": true
  }
}
```

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | 开启文章自动发现与 RSS 订阅源生成。 |
| `title` | `string` | `"<title> Blog"` | RSS 频道 `<title>` 标题。 |
| `description` | `string` | `""` | RSS 频道 `<description>` 描述。 |
| `path` | `string` | `"/blog"` | 博客首页及 `feed.xml` 所在的基础 URL 路径。 |
| `rss` | `boolean` | `true` | 在 `<path>/feed.xml` 生成带 Atom 自引用的 RSS 2.0 订阅源（最多包含最近 50 篇文章），并在 `<head>` 中注入 `<link rel="alternate" type="application/rss+xml">`。 |
| `rssInFooter` | `boolean` | `true` | 在页脚输出徽章栏（`llms.txt`、`OKF`、`Sitemap` 旁）显示 **RSS** 链接。 |
| `railLimit` | `number` | `12` | 左侧近期文章栏最多显示的文章条数。 |
| `share` | `boolean` | `true` | 启用侧边悬浮分享栏（复制链接、X、LinkedIn、Reddit、Hacker News、邮件）。 |
| `articleList` | `boolean` | `true` | 在桌面端视口显示左侧近期文章栏。 |
| `pageNavigation` | `boolean` | `true` | 在文章底部渲染按时间顺序排列的**上一篇 / 下一篇**翻页导航。 |

## 构建博客首页

创建 `blog/index.md`，将 `layout: landing` 与 `::: blogs` 容器搭配使用：

```markdown
---
title: "博客"
description: "工程实践指南与产品动态。"
layout: landing
pageNavigation: false
copyWidgets: false
footerActions: false
---

::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## 相关文档

::: grids
    ::: grid
        ::: tile "博客与文章容器" url:"../content/containers/blogs.md" icon:"layout-grid" description:"配置网格/列表视图、分页、标签筛选与排序规则。" /:::
    :::
    ::: grid
        ::: tile "docmd 博客" url:"../blog/index.md" icon:"newspaper" description:"浏览使用 layout: article 与自动 RSS 的真实示例。" /:::
    :::
:::
