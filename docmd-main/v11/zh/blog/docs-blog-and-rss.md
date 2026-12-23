---
title: "在文档站点中同步上线技术博客与 RSS 订阅源"
description: "在现有 docmd 项目中直接发布工程技术文章、版本更新日志、标签筛选器、分享栏与自动生成的 RSS 2.0 订阅源。"
layout: article
date: "2026-12-05"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["博客", "布局"]
cover: "/assets/images/blog/docs-blog-and-rss.webp"
backLabel: "返回博客"
---

把工程博客放在独立的 CMS 里很快就会带来摩擦：作者得学习第二套编辑器，代码片段的高亮风格难以统一，读者也无法同时检索文档和更新公告。在 `docmd` v0.11 中，博客和 RSS 2.0 订阅源已直接内置于核心编译器中。

## 第 1 步：配置全局博客默认值

在 `docmd.config.json` 中添加顶层 `blog` 配置块和顶部菜单栏链接：

```json "docmd.config.json"
{
  "blog": {
    "enabled": true,
    "title": "Acme Engineering Blog",
    "description": "Release notes, architecture deep dives, and migration guides.",
    "path": "/blog",
    "rss": true,
    "rssInFooter": true,
    "share": true,
    "articleList": true
  },
  "layout": {
    "menubar": {
      "enabled": true,
      "left": [
        { "text": "Docs", "url": "/" },
        { "text": "Blog", "url": "/blog/" }
      ]
    }
  }
}
```

## 第 2 步：创建博客首页

使用 `layout: landing` 和自闭合的 `::: blogs` 容器创建 `blog/index.md`：

```markdown "docs/blog/index.md"
---
title: "Blog"
description: "Engineering notes and product updates."
layout: landing
pageNavigation: false
copyWidgets: false
footerActions: false
---

# Blog

::: blogs view:grid limit:8 cols:2 filter:true /:::
```

读者将获得响应式卡片网格（或切换为 `view:list` 以展示紧凑的文章归档列表）、即时客户端标签筛选芯片以及自动分页功能。

## 第 3 步：撰写你的第一篇文章

放在 `blog/` 目录下的任意 Markdown 文件（或任意声明了 `layout: article` 的页面）都会自动拥有居中阅读栏、阅读时长估算、左侧近期文章栏、吸顶分享栏以及按时间排序的上一篇/下一篇文章导航：

```markdown "docs/blog/shipping-v1.md"
---
title: "Shipping v1.0"
description: "Highlights from our first stable release."
layout: article
date: "2026-12-23"
author:
  name: "Ada Lovelace"
  role: "Engineering"
tags: ["Release", "Engineering"]
cover: "/assets/images/blog/v1-cover.webp"
---

Start writing in standard Markdown with full access to `::: code-group`, `::: diff`, and `::: changelog` containers.
```

## 自动生成 RSS 2.0 订阅源

只要站点包含至少一篇非草稿文章，`docmd build` 就会在 `/blog/feed.xml` 生成符合规范的 RSS 2.0（含 Atom 自引用链接）订阅源，自动在 `<head>` 中注入 `<link rel="alternate" type="application/rss+xml">`，并在页脚与 `llms.txt`、`OKF`、`Sitemap` 并列展示 **RSS** 徽章。

## 延伸阅读

- [文章、博客与 RSS 指南](../layouts/article.md)
- [博客与文章列表容器](../content/containers/blogs.md)
- [菜单栏配置](../configuration/menubar.md)
