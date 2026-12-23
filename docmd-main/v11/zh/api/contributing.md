---
title: "参与贡献与本地环境搭建"
description: "配置 docmd 与 docs.docmd.io 工作区的本地开发环境，运行质量门禁并同步多语言翻译。"
type: guide
---

在本地克隆 `docmd` 或 `docmd-io/docs` 仓库，即可为框架功能、模板、插件或文档内容提交贡献。

## 环境要求

- **Node.js**：v20 或更高版本（推荐 v22 LTS）
- **pnpm**：v10 或更高版本

## 本地开发文档站点

```bash
git clone https://github.com/docmd-io/docs.git
cd docs
pnpm install
npx @docmd/core dev
```

本地工作区将在 `http://127.0.0.1:3000` 打开。在无头或远程环境中，可传入 `--no-open`（或设置环境变量 `DOCMD_NO_OPEN=true`）。

## 本地开发 docmd Monorepo

```bash
git clone https://github.com/docmd-io/docmd.git
cd docmd
pnpm install
pnpm build
pnpm prep
```

`pnpm prep` 会执行完整的发布前检查：ESLint（零警告）、`lite-audit` 静态安全扫描、CVE 漏洞检查、全部单元测试与集成测试，以及消费端 Tarball 验证。

## 校验与翻译工作流

1. 使用英式英语更新 `docmd-main/v11/en/` 中的权威英文源文件。
2. 运行 `npx @docmd/core build && npx @docmd/core doctor`，确认没有断链或审计问题。
3. 将结构与内容更新同步至 `de/`、`es/` 和 `zh/`，同时保持 frontmatter 键、容器标记和代码块标题完整不变。

## 相关内容

::: grids
    ::: grid
        ::: tile "GitHub 贡献指南" url:"external:https://github.com/docmd-io/docmd?tab=contributing-ov-file" icon:"github" description:"查阅 PR 规范、提交约定与发布流程。" /:::
    :::
    ::: grid
        ::: tile "插件 SDK" url:"./plugins.md" icon:"puzzle" description:"在本地开发并测试自定义 docmd 插件。" /:::
    :::
:::
