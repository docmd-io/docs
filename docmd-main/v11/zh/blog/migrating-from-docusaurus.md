---
title: "十分钟内将 Docusaurus 站点迁移到 docmd"
description: "手把手演示如何通过 docmd migrate --docusaurus 转换现有 Docusaurus 仓库、保留提示块与 MDX 组件，并用 docmd doctor 验证链接。"
layout: article
date: "2026-12-08"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["迁移", "Docusaurus"]
cover: "/assets/images/blog/migrating-from-docusaurus.webp"
backLabel: "返回博客"
---

Docusaurus 是一款成熟的 React 文档框架，但许多工程团队发现，自己花在升级 Webpack、React 和维护数百 MB `node_modules` 上的时间，甚至超过了写文档本身。把以 Markdown 为主的 Docusaurus 仓库迁移到 `docmd` 只需一条 CLI 命令，而且原有的正文、提示块和常见 JSX 标签都能直接继续工作。

## 第 1 步：用试运行模式预览迁移结果

在现有的 Docusaurus 仓库中，先不改动任何文件，预览 `docmd migrate` 将会生成哪些内容：

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

确认方案无误后，执行正式转换：

```bash
npx @docmd/core migrate --docusaurus
```

`docmd` 会解析 `docusaurus.config.*` 和 `sidebars.*`，生成整洁的 `docmd.config.json` 与 `navigation.json`，自动映射你的 `docs/` 目录结构，并在你完成新站点验证之前保留所有原有 Docusaurus 文件不动。

## 第 2 步：无需重写 Markdown 即可无缝保留的内容

两层内置兼容机制省去了绝大多数手动查找替换工作：

- **提示块别名兼容**：Docusaurus 的提示块语法（`:::note`、`:::tip`、`:::info`、`:::caution`、`:::danger`）无需任何修改即可原生编译为 `docmd` 提示框。
- **内置 MDX 映射（`@docmd/plugin-mdx`）**：常见的 `<Tabs>`、`<Tab>`、`<Callout>`、`<Card>`、`<Cards>` 与 `<Steps>` 组件通过 `lite-mdx` 在构建期直接编译，客户端零 React 打包开销。

对于仅用于包裹代码块的 Docusaurus `<Tabs>`，后续可以逐步切换为 `::: code-group`，既能获得跨页面同步的选项卡状态，又能让 Markdown 源码更清爽。

## 第 3 步：切换上线前先本地预览并审计

启动本地预览服务器，并执行严格构建和工作区全面审计：

```bash
npx @docmd/core dev
npx @docmd/core build --strict && npx @docmd/core doctor
```

`docmd doctor` 会精准标出残留的 Docusaurus 专属 React 导入、失效的相对路径链接或缺失的静态图片，让你在几分钟内全部修复。

## 第 4 步：移除旧依赖并部署上线

待 `docmd doctor` 报告零问题后，即可从 `package.json` 中移除 `@docusaurus/*`、`react` 和 `react-dom`（仅在 `devDependencies` 中保留 `@docmd/core`），接着通过 `npx @docmd/core deploy --github-pages`（或 `--cloudflare`、`--vercel`、`--netlify`）生成部署工作流并推送代码。

## 延伸阅读

- [迁移指南（覆盖全部 20 个平台）](../migration/index.md)
- [MDX 组件参考](../content/mdx.md)
- [框架对比速查表](../comparison.md)
