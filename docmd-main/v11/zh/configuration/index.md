---
title: "配置指南"
description: "通过 docmd.config.json、JSONC 或带类型检查的 TypeScript defineConfig 配置 docmd 的模板、导航、多语言、版本管理、工作区、博客与 Cloud Relay。"
---

你可以通过 `docmd.config.json`、`docmd.config.jsonc`（支持注释与尾随逗号）或类型化的 `docmd.config.ts` / `docmd.config.js` 来配置 `docmd` 站点。所有配置项均为可选：省略任意字段即可继承 `docmd` 的零配置默认值，只需声明你希望覆写的部分（如品牌标识、模板、调色板、导航、`blog`、`cloud`、`i18n`、`versions`、`workspace` 与 `plugins`）。

![配置清单中控面板示意图](/assets/images/docs/configuration-overview.webp){.size-large .align-centre}

## 配置文件格式

`docmd` 支持 `docmd.config.jsonc` 和 `docmd.config.json`。两种格式均支持单行注释（`//`）、多行注释（`/* */`）以及尾随逗号：

```jsonc "docmd.config.jsonc"
{
  "$schema": "./node_modules/@docmd/core/schema/docmd.schema.json",

  // 站点品牌与规范网址
  "title": "My Technical Docs",
  "url": "https://docs.example.com",

  /* 源文件与构建输出目录 */
  "src": "docs",
  "out": "site",
  "base": "/",
}
```

对于需要读取环境变量或编写编程逻辑的动态配置，`docmd.config.ts` 和 `docmd.config.js` 可通过 `defineConfig`、`DocmdConfig` 和 `UserConfig`（同时由 `@docmd/core` 与 `@docmd/api` 导出）获得完整的 TypeScript 自动补全与拼写检查。

如需在下方示例中获得自动补全与类型检查，请先在项目中运行 `npm install -D @docmd/core` 安装本地依赖。若你未在本地安装 `docmd`，直接使用上方的 JSON 或 JSONC 格式即可。

::: code-group
```typescript [TypeScript]
import { defineConfig } from '@docmd/core';

export default defineConfig({
  title: process.env.DOCS_TITLE || 'My Technical Docs',
  src: 'docs',
  out: 'site',
  template: 'default',
  theme: {
    palette: 'indigo',
    appearance: 'system'
  }
});
```
```javascript [JavaScript]
/** @type {import('@docmd/core').UserConfig} */
const config = {
  title: process.env.DOCS_TITLE || 'My Technical Docs',
  src: 'docs',
  out: 'site'
};

module.exports = config;
```
:::

## 核心设置

以下顶层属性用于配置基础路径和全局编译选项：

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `title` | `String` | `"Documentation"` | 站点正式标题，显示于导航头部和浏览器标签页。 |
| `template` | `String` | `"default"` | 当前启用的布局模板（`"default"`、`"classic"`、`"summer"` 或任意 `@docmd/template-*` 包）。 |
| `url` | `String` | `""` | 站点规范 URL。对搜索引擎优化、Sitemap 生成和 OpenGraph 元数据至关重要。 |
| `src` | `String` | `"docs"` | 存放源 Markdown（`.md`）文件的相对目录路径。 |
| `out` | `String` | `"site"` | 编译器输出生产静态文件的相对目录路径。 |
| `base` | `String` | `"/"` | 根 URL 路径前缀（例如部署在子路径下时设为 `/docs/`）。 |
| `exclude` | `String[]` | `[]` | 采用 gitignore 风格的 glob 模式，用于从构建、MCP 工具及链接校验中排除指定文件或目录，例如 `["archive/**", "drafts/*.md"]`。 |
| `tmp` | `String` | `null` | 临时构建缓存目录。默认使用隔离的系统临时目录。 |
| `engine` | `String` | `"js"` | 执行引擎：`"js"`（默认）、`"rust"` 或 `"python"`。详见 [执行引擎](../engines/index.md)。 |
| `cloud` | `Object` | `{ projectId: "", assistant: false }` | 统一 Cloud Relay 连接配置（`projectId`、`assistant`）。详见 [Cloud Relay](./cloud.md)。 |
| `blog` | `Object` | `{ enabled: true, path: "/blog", rss: true }` | 全局博客、文章列表栏与 RSS 2.0 订阅源配置。详见 [文章与博客](../layouts/article.md)。 |
| `versions` | `Object` | `false` | 多版本文档路由与切换器配置。详见 [版本管理](./versioning.md)。 |
| `i18n` | `Object` | `false` | 多语言路由与 UI 字符串配置。详见 [多语言本地化](./localisation/index.md)。 |
| `workspace` | `Object` | `undefined` | 多项目工作区清单与切换器配置。详见 [多项目工作区](./workspaces.md)。 |
| `redirects` | `Object` | `{}` | 静态 HTML 重定向映射（`{ "/old": "/new" }`）。详见 [重定向与 404](./redirects.md)。 |
| `cookie` | `Boolean \| Object` | `null` | 按需启用的 Cookie 同意横幅。详见 [Cookie 同意提示](./cookie-consent.md)。 |
| `plugins` | `Object` | `{}` | 核心及可选插件的配置映射。详见 [插件](../plugins/index.md)。 |
| `static` | `String \| String[] \| Boolean` | `undefined` | 原样复制到输出根目录的静态资源路径。默认自动检测 `public/` 目录；设为 `false` 可关闭。 |
| `serve` | `Object` | `{ "host": "127.0.0.1", "port": 3000 }` | `docmd serve` 生产预览服务器的主机与端口配置。 |

::: callout info title:"向后兼容性" icon:history
`docmd` 对旧版配置清单保持 100% 向后兼容：
- 旧版根键（`siteTitle`、`siteUrl`、`srcDir`、`outputDir`）会自动平滑映射为新版键（`title`、`url`、`src`、`out`）。
- `customJs` 与 `customCss` 自动映射至 `theme.customJs` 与 `theme.customCss`。
- `htmlPolicy` 自动映射至 `security.html`。
- 根级 `focusMode` 与 `print` 自动映射至 `layout.focusMode` 与 `layout.print`。
:::

## 品牌与视觉标识

配置品牌 Logo、浏览器 Favicon 以及自定义样式表或客户端脚本：

```json "docmd.config.json"
{
  "logo": {
    "light": "assets/images/logo-dark.png",
    "dark": "assets/images/logo-light.png",
    "href": "/",
    "alt": "Company Logo",
    "height": "32px"
  },
  "favicon": "assets/favicon.ico",
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "default",
    "appearance": "system",
    "customCss": [
      "/assets/css/branding.css"
    ],
    "customJs": [
      "/assets/js/feedback.js"
    ]
  }
}
```

## UI 布局与交互行为

配置顶部页头、侧边栏、搜索框位置、主题切换和阅读辅助工具：

```json "docmd.config.json"
{
  "layout": {
    "spa": true,
    "header": {
      "enabled": true
    },
    "sidebar": {
      "collapsible": true,
      "defaultCollapsed": false
    },
    "optionsMenu": {
      "position": "header",
      "components": {
        "search": true,
        "themeSwitch": true
      }
    },
    "focusMode": false,
    "print": false,
    "copyCode": true,
    "pageNavigation": true,
    "copyWidgets": {
      "enabled": true,
      "raw": true,
      "context": true
    }
  }
}
```

更多视觉与交互定制选项请参阅 [布局与 UI 区域](./layout-ui.md) 指南。

## 内容解析与安全策略

精细调整 `docmd` 解析 Markdown 的方式及 HTML 安全策略：

```json "docmd.config.json"
{
  "minify": true,
  "autoTitleFromH1": true,
  "markdown": {
    "headingIds": "nested",
    "breaks": true,
    "linkify": true,
    "typographer": true,
    "linkifyDefaultScheme": "https"
  },
  "security": {
    "html": "allow"
  }
}
```

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `minify` | `Boolean` | `true` | 压缩编译后的 HTML、CSS 与 JS 资源以获得最佳加载性能。 |
| `autoTitleFromH1` | `Boolean` | `true` | 当省略 frontmatter `title` 时，自动取文档首个 `# H1` 作为页面标题。 |
| `markdown.headingIds` | `String` | `"nested"` | 标题锚点 ID 生成策略：`"nested"`（默认，带上下文层级）或 `"github"`（扁平 GitHub 兼容 Slug，保留双短横线标点）。也可在单页 frontmatter 中单独覆写。 |
| `markdown.breaks` | `Boolean` | `true` | 将软换行转为 `<br>` 换行。若你习惯按 80 列手动折行，可设为 `false`。 |
| `markdown.linkify` | `Boolean` | `true` | 自动将纯文本 URL 和裸域名转为可点击链接。设为 `false` 可关闭自动链接。 |
| `markdown.typographer` | `Boolean` | `true` | 启用语言无关的排版标点替换（引号、破折号及符号）。设为 `false` 则保持原文。 |
| `markdown.linkifyDefaultScheme` | `String` | `"https"` | 自动链接裸域名时补全的协议前缀（如 `github.com` → `https://github.com`）。仅在无 HTTPS 的内网或旧环境中设为 `"http"`。 |
| `security.html` | `String` | `"allow"` | HTML 净化模式：`"allow"`、`"escape"` 或 `"strip"`。详见 [安全指南](./security.md)。 |
| `layout.copyCode` | `Boolean` | `true` | 在语法高亮代码块上显示“复制代码”按钮。 |
| `layout.pageNavigation` | `Boolean` | `true` | 在文章底部显示“上一页”和“下一页”导航链接。 |
| `layout.focusMode` | `Boolean` | `false` | 启用无干扰专注阅读模式，支持快捷键（`Alt+F`）。 |
| `layout.print` | `Boolean` | `false` | 在文章操作行与专注模式工具栏中显示打印按钮。 |

::: callout info "Git 集成已取代 editLink" icon:git-branch
原有的独立 `editLink` 配置已统一整合至原生 [Git 插件](../plugins/git.md)，可一站式展示编辑链接、提交时间戳与贡献者信息。
:::
