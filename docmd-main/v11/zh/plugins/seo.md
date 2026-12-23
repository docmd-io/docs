---
title: "SEO 优化插件"
description: "全面优化文档站点的搜索引擎收录、社交媒体卡片预览以及 AI 爬虫访问策略。"
---

`@docmd/plugin-seo` 插件为站点中的每个页面自动生成语义化 HTML 元数据与社交媒体预览标签，确保你的文档易于被搜索引擎发现、在社交平台展现规范的分享卡片，并遵循你的 AI 爬虫治理策略。

## 配置选项

在 `docmd.config.json` 中配置全站默认 SEO 选项。单页 frontmatter 中的设置可覆盖全局默认值。

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `defaultDescription` | `string` | `null` | 当页面未在 frontmatter 中填写描述时使用的回退描述。 |
| `titleSeparator` | `string` | `"-"` | `<title>` 与社交卡片中页面标题和站点标题之间的分隔符，两侧会自动补充单个空格（`" - "`）。也可在 `layout.titleSeparator` 中配置。 |
| `titleAppend` | `boolean` | `true` | 是否在页面标题后附加站点标题。设为 `false` 则仅输出页面标题。也可在 `layout.titleAppend` 中配置。 |
| `breadcrumbs` | `boolean` | `true` | 为所有非根路径页面自动注入 Schema.org `BreadcrumbList` JSON-LD 结构化数据。 |
| `organization` | `object` | `null` | 注入站点根目录/首页的 Schema.org `Organization` 结构化数据（`name`、`url`、`logo`、`sameAs`）。 |
| `webSite` | `object \| boolean` | `true` | 在站点首页输出带有 Sitelinks `SearchAction` 的 Schema.org `WebSite` 结构化数据。 |
| `aiBots` | `boolean` | `true` | 允许（`true`）或屏蔽（`false`）AI 训练爬虫（GPTBot、ChatGPT-User、Google-Extended、CCBot）。 |
| `openGraph` | `object` | `null` | Open Graph 社交媒体元数据配置（Facebook、LinkedIn 等）。 |
| `twitter` | `object` | `null` | Twitter（X）卡片设置，包括账号名与卡片类型。 |

### 全局 SEO 配置示例

```json "docmd.config.json"
{
  "layout": {
    "titleSeparator": "-",
    "titleAppend": true
  },
  "plugins": {
    "seo": {
      "defaultDescription": "Comprehensive technical documentation for the docmd platform.",
      "breadcrumbs": true,
      "organization": {
        "name": "docmd",
        "url": "https://docmd.io",
        "logo": "https://docmd.io/assets/images/docmd-logo.png",
        "sameAs": [
          "https://github.com/docmd-io/docmd",
          "https://x.com/docmd_io"
        ]
      },
      "aiBots": false,
      "twitter": {
        "siteUsername": "@docmd_io",
        "cardType": "summary_large_image"
      }
    }
  }
}
```

## 核心能力

* **自动生成 `robots.txt`**：在构建输出根目录生成标准 `robots.txt`，包含站点地图地址和 AI 爬虫规则。
* **智能摘要提取**：当页面未定义 `description` 时，自动提取正文前 150 个字符作为描述摘要。
* **AI 爬虫治理**：将 `aiBots` 设为 `false` 可在保留搜索引擎正常收录的同时屏蔽 AI 训练抓取器。
* **规范 URL 输出**：自动注入 `<link rel="canonical">` 防止重复收录问题；在 frontmatter 中设置 `canonicalUrl: false` 可关闭。
* **社交分享卡片**：自动生成标题格式和分隔符统一的 Open Graph 与 Twitter 卡片标签。
* **结构化数据（JSON-LD）**：自动注入 `BreadcrumbList`、`Organization` 和 `WebSite`（Sitelinks SearchAction）Schema，并支持在 frontmatter 中自定义 `ldJson` 数据。

## `robots.txt` 解析优先级

SEO 插件按以下从高到低的顺序处理 `robots.txt`：

1. **输出根目录（`site/robots.txt`）**：最先检查；若已存在，则保留原有内容。
2. **源资源目录（`assets/robots.txt`）**：如果源资源目录中存在该文件，构建时会自动复制到站点输出根目录（`site/robots.txt`）。
3. **自动生成默认文件**：如果未找到自定义文件，`docmd` 会根据你的插件配置动态生成 `robots.txt`。

推荐的目录组织方式：

```text
my-docs/
├── assets/
│   └── robots.txt  # 在此处编写自定义规则
├── index.md
└── docmd.config.json
```

## 页面级 SEO 覆盖

通过[页面 Frontmatter](../content/frontmatter.md) 为特定文档覆盖全站默认 SEO 配置：

```yaml
---
title: "Advanced Engine Architecture"
noindex: true # 禁止搜索引擎收录此页面
seo:
  keywords: ["docmd", "architecture", "engine"]
  aiBots: true # 允许 AI 爬虫访问此页面
  ldJson: true # 注入 Article 结构化数据
---
```

::: callout tip "配置基础 URL" icon:link
请在 `docmd.config.json` 中设置 `url` 属性（例如 `https://docs.docmd.io`），以确保生成的规范链接和社交预览图 URL 均为有效的绝对路径。
:::
