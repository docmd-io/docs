---
title: "框架对比"
description: "从运行时体积、构建速度、离线搜索与 AI 就绪度等维度，将 docmd v0.11 与 Docusaurus、VitePress、MkDocs Material、Astro Starlight 和 Mintlify 进行全面对比。"
type: reference
---

`docmd` 是一款开源（MIT）的 Markdown 文档编译器，直接输出纯静态 HTML、CSS 和 gzip 后约 9 KB 的原生 JavaScript，不打包 React、Vue 或任何前端 SPA 运行时。在 112 页规模的站点上，`docmd` v0.11 的冷构建耗时不到 1 秒，并依托 `.docmd/` 缓存实现毫秒级增量重建。本对比速查表将 `docmd` 与 Docusaurus、VitePress、MkDocs Material、Astro Starlight 及 Mintlify 并列对照，助你为代码库选出最合适的工具。

## 架构与运行时开销

与依赖 React 或 Vue 客户端水合的文档工具不同，`docmd` 输出预渲染静态 HTML，并辅以轻量级渐进增强（SPA 路由切换、快捷键与按需懒加载搜索）。

| 指标 | docmd v0.11 | VitePress | MkDocs Material | Astro Starlight | Docusaurus |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **运行环境** | Node.js 20+（可选 Rust / Python 引擎） | Node.js + Vite + Vue | Python + pip | Node.js + Astro | Node.js + React + Webpack |
| **零配置启动** | `npx @docmd/core dev` | 需初始化脚手架 | 需配置 `mkdocs.yml` | 需初始化脚手架 | 需初始化脚手架 |
| **客户端 JS 策略** | 原生 JS，按需懒加载搜索与 Mermaid | Vue SPA 水合 | 原生 JS | Islands（默认零 JS） | 完整 React SPA 水合 |
| **增量构建缓存** | 内置（`.docmd/`） | Vite 缓存 | 插件支持 | Astro 缓存 | Webpack 缓存 |

## 内置能力对比矩阵

| 能力 | docmd | Docusaurus | VitePress | MkDocs Material | Starlight | Mintlify |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **离线关键词搜索** | 内置 | 插件 / Algolia | 内置 | 内置 | Pagefind | 托管服务 |
| **离线语义向量搜索** | 内置（按需开启） | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | 托管服务 |
| **AI 产物（`llms.txt`、OKF、MCP）** | 内置 | 插件支持 | 插件支持 | 插件支持 | 插件支持 | 部分支持 |
| **内置 AI 助手（BYOK / Cloud）** | 内置（按需开启） | 第三方集成 | 第三方集成 | 第三方集成 | 第三方集成 | 托管（付费） |
| **多项目工作区** | 内置 | 插件支持 | ::: icon x color:danger /::: | 插件支持 | ::: icon x color:danger /::: | 托管服务 |
| **多版本 + 多语言与优雅回退** | 内置 | 内置（缺页报 404） | 部分支持（缺页报 404） | 外部工具（`mike`） | 内置 i18n（无多版本） | 托管服务 |
| **OpenAPI 渲染器 + 在线调试台** | 内置 | 插件支持 | 插件支持 | 插件支持 | 插件支持 | 内置 |
| **内置博客与 RSS 2.0 订阅源** | 内置 | 内置 | 需自行开发 | 内置（Insiders） | 插件支持 | 需自行开发 |
| **静态安全与链接审计（`doctor`）** | 内置（`lite-audit`） | 仅检查断链 | 仅检查断链 | 严格模式 | 仅检查断链 | 托管服务 |
| **可自托管开源协议（MIT）** | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | 专有闭源 |

## 何时选择 docmd

在以下场景中，`docmd` 是最契合的选择：

- **同一编译器兼顾人类阅读与 AI 消费**：从单个 Markdown 目录同时生成 HTML 文档、离线搜索、`llms.txt`、OKF 概念图谱、Agent Skills 和本地 MCP 服务器。
- **告别前端框架维护成本**：维护技术文档无需反复升级 React、Vue 或打包工具链。
- **多项目工作区 + 多版本 + 多语言**：将多个仓库或程序库整合进同一次 `site/` 构建，并自动回退至默认语言。
- **自托管掌控权与可选 BYOK AI**：静态 HTML 可随处部署，按需接入 Cloud Relay 或自托管 AI，绝不绑定高价托管套餐。

如果你的文档页面需要重度嵌入来自主产品代码库的复杂有状态 React、Vue 或 Svelte 应用组件，则更适合选用基于前端框架的生成器（如 Docusaurus、VitePress 或 Starlight）。

## 相关内容

::: grids
    ::: grid
        ::: tile "迁移指南" url:"./migration/index.md" icon:"arrow-right-left" description:"一条 CLI 命令从 Docusaurus、MkDocs、VitePress、Starlight 等 20 种工具平滑迁移。" /:::
    :::
    ::: grid
        ::: tile "从 Docusaurus 迁移实战" url:"./blog/migrating-from-docusaurus.md" icon:"newspaper" description:"分步演示如何将生产级 Docusaurus 站点迁移至 docmd。" /:::
    :::
    ::: grid
        ::: tile "发行说明（v0.11.0）" url:"./release-notes/0-11-0.md" icon:"package-check" description:"查看 v0.11 实测构建速度与体积优化数据。" /:::
    :::
:::
