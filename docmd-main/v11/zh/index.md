---
title: "docmd 文档 - 开源 Markdown 编译器"
description: "开源 Markdown 编译器，一条命令即可生成静态 HTML 文档、离线关键词与向量搜索、llms.txt、OKF 知识包以及本地 MCP 服务器。"
keywords: ["Markdown 文档生成器", "静态文档站点", "llms.txt 生成器", "MCP 服务器文档", "离线文档搜索", "docmd"]
titleAppend: false
type: landing
---

![docmd 文档编译器](/assets/images/docs/docmd-hero.webp){.size-large .align-centre}

# docmd

`docmd` 是一款面向 Node.js 20+ 的开源（MIT 协议）Markdown 文档编译器。只需在任意包含 `.md` 文件的目录运行 `npx @docmd/core dev`，即可基于同一份源文档一次性生成极速静态 HTML 文档站（零 React 或 Vue 运行时）、离线关键词与向量搜索、`llms.txt`、Open Knowledge Format（OKF）知识包以及本地 IDE MCP 服务器。

::: button "快速开始" url:"./getting-started/quick-start.md" icon:"rocket" /::: ::: button "API 参考" url:"./api/index.md" icon:"code-2" /::: ::: button "GitHub" url:"https://github.com/docmd-io/docmd" color:"#24292e" icon:"github" /:::

## 一条命令即可启动

在任意存放 Markdown 文件的目录中运行 `docmd`，编译器会自动识别页面、构建侧边栏导航并建立搜索索引。

::: code-group
```bash [npm]
npx @docmd/core dev
```
```bash [pnpm]
pnpm dlx @docmd/core dev
```
```bash [yarn]
yarn dlx @docmd/core dev
```
```bash [Bun]
bunx @docmd/core dev
```
:::

## 或者让你的 AI 编程代理来帮你配置

一条命令加载官方 `docmd` 技能并启动你的代理（甚至无需先安装 `@docmd/core`）：

```bash
npx docmd-skills --claude
```

预定义代理参数（其他代理可直接运行 `npx docmd-skills`）：

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

查看 [Agent Skills 指南](./reference/skills.md) 了解自定义初始提示词、`--raw`、全局安装以及 MCP 配置。

## 核心能力

所有必备的文档能力均开箱内置，仅在项目需要时按需启用插件或切换执行引擎。

::: grids
    ::: grid
        ::: tile "零配置与多执行引擎" url:"./engines/index.md" icon:"rocket" description:"一条命令启动，支持 .docmd/ 增量缓存、SPA 流畅导航，以及 JavaScript、Rust 和 Python 三大执行引擎。" /:::
    :::
    ::: grid
        ::: tile "多布局与内置博客" url:"./layouts/index.md" icon:"layout-template" description:"支持按页切换文档、文章、落地页、API 参考与空白布局，并自动生成 RSS 2.0 订阅源。" /:::
    :::
    ::: grid
        ::: tile "离线全文与语义搜索" url:"./plugins/search.md" icon:"search" description:"默认内置客户端 MiniSearch 全文搜索，可选配基于 Arctic-XS 与 Granite Multilingual 的 Int8 本地向量搜索。" /:::
    :::
    ::: grid
        ::: tile "AI 助手、MCP 与 OKF" url:"./configuration/cloud.md" icon:"sparkles" description:"通过 Cloud Relay 或 BYOK 提供基于文档的 RAG 对话，同时自动生成 llms.txt、OKF 概念图谱、Agent Skills 与本地 MCP。" /:::
    :::
    ::: grid
        ::: tile "工作区、多版本与国际化" url:"./configuration/workspaces.md" icon:"layers" description:"将多个仓库、文档版本与多语言站点合并编译为统一产物，共享静态资源并具备优雅回退机制。" /:::
    :::
    ::: grid
        ::: tile "诊断、安全与开发者 API" url:"./reference/doctor.md" icon:"shield-check" description:"内置 lite-audit 安全审计与链接检查，并提供强类型的插件、模板、Node 与浏览器 SDK。" /:::
    :::
:::

## 下一步

::: grids
    ::: grid
        ::: tile "快速开始" url:"./getting-started/quick-start.md" icon:"play" description:"不到一分钟完成你的首次本地预览与生产构建。" /:::
    :::
    ::: grid
        ::: tile "探索容器组件" url:"./content/containers/index.md" icon:"blocks" description:"直接在 Markdown 中使用提示框、同步代码组、差异视图、文件树、API 参数和行内图标。" /:::
    :::
    ::: grid
        ::: tile "浏览主题模板" url:"./theming/templates.md" icon:"palette" description:"对比 Default、Classic 与 Summer 模板，探索精选调色板与字体排版预设。" /:::
    :::
:::
