---
title: "Favicon 与元数据"
description: "在 docmd 中配置站点 Favicon、OpenGraph 社交卡片以及 Twitter 元数据，优化社交分享与搜索引擎展示效果。"
---

配置专属 Favicon 和 OpenGraph 元数据，可以让你的文档在浏览器标签页收藏夹以及各类社交平台、即时通讯工具分享链接时展现专业统一的视觉形象。

## Favicon 配置

将你的 Favicon 文件（例如 `favicon.svg` 或 `favicon.ico`）放入 `assets/` 目录，并在 `docmd.config.json` 中设置 `favicon` 属性：

```json "docmd.config.json"
{
  "title": "Documentation Core",
  "favicon": "/assets/favicon.svg"
}
```

`docmd` 会在编译时自动处理路径解析与缓存刷新控制。

## 全局 SEO 与社交元数据

在 `docmd.config.json` 中配置内置的 [SEO 优化插件](../plugins/seo.md)，即可为全站生成规范的元标签和社交分享卡片预览：

```json "docmd.config.json"
{
  "url": "https://docs.docmd.io",
  "plugins": {
    "seo": {
      "defaultDescription": "Technical documentation for docmd.",
      "openGraph": {
        "defaultImage": "/assets/og-banner.png"
      },
      "twitter": {
        "siteUsername": "@docmd_io",
        "cardType": "summary_large_image"
      }
    }
  }
}
```

## 页面级元数据覆盖

在[页面 Frontmatter](../content/frontmatter.md) 中使用 `seo` 字段，可以为单个页面覆盖全站默认的 SEO 与分享卡片配置：

```yaml
---
title: "Major Release Announcement"
description: "Overview of new features introduced in docmd."
seo:
  image: "/assets/v09-banner.png"
  keywords: ["release", "v09", "documentation", "performance"]
---
```

::: callout tip "多分辨率 Favicon" icon:lightbulb
顶层 `favicon` 配置已可满足主流浏览器的基础图标需求。如果站点还需要提供多分辨率图标集（例如 Apple Touch Icons 或 Android Web Manifest），可以通过自定义插件或模板头部插槽注入额外的 `<link>` 标签。
:::
