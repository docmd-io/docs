---
title: "告别 React 与 Webpack：Docusaurus 的轻量替代方案"
description: "从构建速度、客户端 JS 体积、依赖维护、搜索和 AI 就绪度对比 Docusaurus 与 docmd，同时说明何时仍应选择 Docusaurus。"
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["对比", "Docusaurus", "性能"]
cover: "/assets/images/blog/lightweight-alternative-to-docusaurus.webp"
backLabel: "返回博客"
---

如果你的文档需要嵌入来自产品代码库的交互式 React 应用组件，Docusaurus 依然是一个很强的选择。但对于绝大多数文档以 Markdown、表格、代码块和 OpenAPI 规范为主的程序库、CLI 工具和后端 API 而言，维护 React、Webpack 以及数百 MB 的 `node_modules` 会持续拖慢升级节奏，并迫使每位读者下载一整套 SPA 水合（hydration）代码包。

`docmd` 正是为解决这一痛点而打造的开源（MIT）静态 Markdown 文档编译器：纯静态 HTML 输出、gzip 后约 9 KB 的客户端 JavaScript、零前端框架运行时，并原生内置搜索、`llms.txt`、OKF 知识包与 MCP 支持。

## 核心架构差异一览

| 维度 | docmd v0.11 | Docusaurus v3 |
| :--- | :--- | :--- |
| **输出模型** | 静态 HTML + CSS + 约 9 KB（gzip）原生 JS | 预渲染 HTML 水合为 React SPA |
| **零配置启动** | 对任意 `.md` 目录运行 `npx @docmd/core dev` | 需通过 `create-docusaurus` 初始化脚手架与配置 |
| **冷构建耗时（112 页文档）** | 亚秒级（约 0.72 秒） | 多秒级 Webpack/Rspack 编译 |
| **增量重建** | 借助 `.docmd/` 缓存实现毫秒级重建 | 打包器 HMR / 重建 |
| **离线全文搜索** | 内置 MiniSearch（零后端） | 需配置 Algolia DocSearch 或第三方插件 |
| **离线语义向量搜索** | 内置按需启用（`docmd-search`，Int8 ONNX） | 未内置 |
| **AI 产物（`llms.txt`、OKF、MCP）** | 默认内置 | 需依赖社区插件 |
| **多仓库工作区** | 内置根级 `workspace` 清单 | 需手动编排多实例插件 |
| **提示块语法兼容** | 原生支持 `:::tip`、`:::warning`、`:::note`、`:::caution` | 原生支持 |

## 为什么在静态文档中移除 React 能在实践中带来巨大收益

1. **更快的 CI 与贡献者上手体验**：只想修改 `.md` 文件里一个错别字的贡献者，不必再苦等 Webpack 构建依赖图，也不用担心升级 Node.js LTS 后碰上 React peer-dependency 冲突。
2. **首屏秒开与离线可移植性**：静态 HTML 页面在弱网移动端、企业隔离内网甚至本地 `file://` 协议下都能流畅打开，不存在水合卡顿。
3. **可预测的搜索与 AI 摄取**：每个页面在同一次构建中同步产出语义清晰的 HTML、`search-index.json`、`llms.txt` 与 `llms-full.txt`，不必自己把四个构建步骤拼凑在一起。

## 什么时候 Docusaurus 依然是更合适的选择

切换之前不妨先客观评估实际需求。如果符合以下情况，继续留在 Docusaurus（或 VitePress / Starlight）会更合适：

- 你的文档页面直接从主前端 Monorepo 中导入了带状态的实时 React 组件。
- 你重度依赖自定义 React 主题 swizzling，或在标准交互容器之外编写了高度定制的 MDX JSX 组件树。

如果你的文档 95% 都是 Markdown 指南、API 表格、OpenAPI 规范、选项卡、提示框、图表和代码片段，那么换用静态编译器可以在不牺牲设计品质的前提下，直接省去一整层维护负担。

## 不改动源文件即可预览迁移效果

两分钟内就能测试你现有的 Docusaurus 仓库在 `docmd` 下的表现，且完全不会覆盖原始配置：

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

`docmd migrate` 会将 `docusaurus.config.js`、`sidebars.js`、frontmatter 以及版本化目录转换为 `docmd.config.json` 与 `navigation.json`，同时你原有的 `:::note`、`:::tip`、`:::warning` 和 `:::caution` 提示块全部开箱即用。

## 延伸阅读

- 分步实战教程：[十分钟内将 Docusaurus 站点迁移到 docmd](./migrating-from-docusaurus.md)
- 完整横向对比矩阵：[框架对比](../comparison.md)
- 覆盖 20 个平台的自动化 CLI：[迁移指南](../migration/index.md)
