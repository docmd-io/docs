---
title: "两分钟内从 Markdown 快速创建文档站点"
description: "只需一条命令（npx @docmd/core dev），将任意 Markdown (.md) 文件夹转换为自带离线搜索、深色模式与 llms.txt 的静态 HTML 文档网站。"
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["快速入门", "Markdown", "静态站点"]
cover: "/assets/images/blog/create-documentation-from-markdown.webp"
backLabel: "返回博客"
---

如果你已经有了一份 `README.md` 或一个存放 `.md` 文件的目录，只需要一个支持搜索的文档网站，完全不必去学 React、折腾 Webpack 或维护复杂的主题。只要安装了 Node.js 20+，在仓库中运行 `npx @docmd/core dev`，就能立刻将 Markdown 文件编译为具备侧边栏导航、深色模式、代码高亮与离线全文搜索的本地文档站点。

## 1. 零配置预览现有 Markdown 文件

在任意包含 Markdown 文件（`docs/`、`content/`，甚至是根目录 `.md` 文件）的仓库中打开终端并运行：

```bash
npx @docmd/core dev
```

`docmd` 会自动扫描你的 Markdown 目录，从 frontmatter 或 `# H1` 标题提取页面名称，依据目录结构生成嵌套侧边栏，用 MiniSearch 为每个页面建立索引，并在 `http://127.0.0.1:3000` 打开预览。修改任意 `.md` 文件都会实时热更新。

## 2. 整理清晰的 `docs/` 目录结构

你可以一直保持零配置运行，也可以在需要自定义品牌风格或侧边栏排序时，生成起步目录结构和 `docmd.config.json`：

```bash
npx @docmd/core init
```

一个易于维护的起步文档结构只需四个文件：

::: filetree "起步文档仓库"
my-project/
  docs/
    index.md # 项目概览与一键安装
    quick-start.md # 第一个可运行示例
    configuration.md # 配置项与环境变量
    troubleshooting.md # 常见报错与排查
  **docmd.config.json**
:::

建议使用小写短横线命名文件（如 `quick-start.md`），这样生成的 URL 清晰易读（`/quick-start/`）；并在每个页面顶部通过 YAML frontmatter 添加简短的 `title` 与 `description`：

````markdown "docs/quick-start.md"
---
title: "Quick Start"
description: "Install my-tool and run your first command in 60 seconds."
---

Install the package with npm and run the CLI:

```bash
npm install my-tool
npx my-tool start
```
````

## 3. 无需手写 HTML 即可添加结构化 UI 组件

标准 Markdown 足以应对标题、列表、表格和代码块。当页面需要提示框、包管理器切换标签或步骤时间线时，可以直接在 `.md` 文件中使用 `docmd` 内置容器：

````markdown
::: callout tip "Node.js 版本"
此包需要 Node.js 20 或更高版本。
::: /callout

::: code-group
```bash [npm]
npm install my-tool
```
```bash [pnpm]
pnpm add my-tool
```
:::
````

## 4. 构建静态 HTML 并检查断链

准备发布时，编译生产站点并运行内置诊断工具：

```bash
npx @docmd/core build
npx @docmd/core doctor
```

`docmd build` 会将纯静态 HTML、CSS、极简原生 JS（gzip 后约 9 KB）、离线搜索索引（`search-index.json`）、`sitemap.xml`、`llms.txt` 以及 Open Knowledge Format 知识包（`okf/`）输出至 `./site/`。`docmd doctor` 则会在上线前自动检测损坏的内部链接、缺失的图片、无效配置键和静态安全问题。

## 5. 部署到任意静态托管平台

由于 `./site/` 中全是无需服务端运行时的纯静态文件，你可以免费部署到 GitHub Pages、Cloudflare Pages、Netlify 或 Vercel，也可以直接用 NGINX、Caddy 或 Docker 提供服务：

- **Cloudflare Pages / Netlify / Vercel**：将构建命令设为 `npx @docmd/core build`，输出目录设为 `site`。
- **GitHub Pages**：添加官方 [GitHub Action](../deployment/github-action.md)，在每次推送到 `main` 分支时自动发布。

## 下一步

- 阅读完整的 [快速开始指南](../getting-started/quick-start.md) 与 [零配置默认行为](../configuration/zero-config.md)。
- 在 [外观与品牌定制](../theming/index.md) 中自定义配色和字体。
- 通过 [MCP 服务器](../reference/mcp-server.md) 将新文档直接开放给 Cursor 或 Claude Code 查询。
