---
title: "迁移指南"
description: "通过 npx @docmd/core migrate --auto 将文档从 Docusaurus、MkDocs、VitePress、Starlight、Mintlify、GitBook 等 20 种工具迁移至 docmd。"
type: guide
---

使用一条命令 `npx @docmd/core migrate --auto`，即可将现有文档站点从 **Docusaurus、MkDocs、VitePress、Astro Starlight、Mintlify、GitBook、ReadMe、Sphinx、Docsify、Nextra、Hugo、Jekyll 以及其他 8 个平台** 迁移到 `docmd`。加上 `--dry-run` 可在修改任何文件前预览所有计划进行的配置、侧边栏和 frontmatter 变更；VitePress 和 Docusaurus 的提示框别名（`:::tip`、`:::warning`、`:::note`）均原生兼容，无需重写 Markdown。

![文档迁移示意图](/assets/images/docs/migration-overview.webp){.size-large .align-centre}

## 自动迁移命令

在现有文档仓库目录中运行 `migrate --auto`（建议先加上 `--dry-run` 预览所有变更而不写入文件）：

::: code-group
```bash [自动检测]
npx @docmd/core migrate --auto
```
```bash [预演预览]
npx @docmd/core migrate --auto --dry-run
```
```bash [指定源平台]
npx @docmd/core migrate --from docusaurus
# 或使用简写参数：
npx @docmd/core migrate --docusaurus
```
```bash [升级旧版 docmd 配置]
npx @docmd/core migrate --upgrade
```
:::

## 自动迁移的内容

- **站点配置**：自动提取站点标题、基础 URL、Logo、Favicon、主题外观以及社交和仓库链接，写入 `docmd.config.json`。
- **导航结构**：将各平台侧边栏文件（`sidebars.js`、`mkdocs.yml`、`.vitepress/config.ts`、`mint.json`、`SUMMARY.md`、`_sidebar.md`）转换为 `navigation.json`。
- **Markdown 与 frontmatter**：规范化 frontmatter 字段、保留相对路径链接，并将常见提示框（`:::note`、`:::tip`、`:::warning`、`:::danger`、`:::details`）直接映射到原生 `docmd` 容器。
- **多语言与版本**：自动识别现有的多语言目录和版本化文档目录。

## 支持的平台

### React 与 MDX 框架

| 平台 | CLI 参数 | 检测的源配置 | 常见手动后续调整 |
| :--- | :--- | :--- | :--- |
| **Docusaurus** | `--docusaurus` | `docusaurus.config.*`、`sidebars.*` | 原生 MDX `<Tabs>` / `<Callout>` 可通过 `@docmd/plugin-mdx` 直接工作；仅需替换自定义 React 组件 |
| **Mintlify** | `--mintlify` | `mint.json` / `docs.json` | 将 `<ParamField>` / `<ResponseField>` 映射为 `::: param`，将 OpenAPI 规范映射为 `::: openapi` |
| **Nextra** | `--nextra` | `theme.config.*`、`_meta.json` | 内置的 `<Callout>`、`<Cards>`、`<Steps>`、`<Tabs>` 通过 `@docmd/plugin-mdx` 开箱即用 |
| **Fumadocs** | `--fumadocs` | `meta.json`、`source.config.*` | 将 Next.js App Router 布局替换为 `layout: doc` / `landing` / `reference` |
| **Vocs** | `--vocs` | `vocs.config.*` | 检查自定义 React 导入以及代码组标签 |
| **GitBook** | `--gitbook` | `SUMMARY.md`、`.gitbook.yaml` | 将 Liquid 语法 `{% hint %}` / `{% tabs %}` 转换为 `::: callout` 和 `::: tabs` |

### Vue 与 Vite 生成器

| 平台 | CLI 参数 | 检测的源配置 | 常见手动后续调整 |
| :--- | :--- | :--- | :--- |
| **VitePress** | `--vitepress` | `.vitepress/config.*` | 提示框（`::: tip`、`::: details`）原生可用；替换自定义 Vue `<script setup>` 代码块 |
| **VuePress** | `--vuepress` | `.vuepress/config.*` | 将旧版 Vue 组件替换为原生容器或 `::: playground` |
| **Rspress** | `--rspress` | `rspress.config.*`、`_meta.json` | 检查自定义 MDX 组件和代码组语法 |
| **Docus** | `--docus` | `app.config.*`、`content/` | 将 Nuxt MDC `::alert` 块转换为 `::: callout` |

### Astro、Go、Ruby 与 Rust 生成器

| 平台 | CLI 参数 | 检测的源配置 | 常见手动后续调整 |
| :--- | :--- | :--- | :--- |
| **Astro Starlight** | `--starlight` | `astro.config.*` | 提示框（`:::note`、`:::caution`）原生可用；替换 `<Aside>` / `<CardGrid>` 或通过 `@docmd/plugin-mdx` 映射 |
| **Hugo** | `--hugo` | `hugo.toml` / `config.yaml` | 将 Go 短代码（`{{< notice >}}`）转换为 `::: callout` 或 `::: tabs` |
| **Jekyll** | `--jekyll` | `_config.yml` | 将 Liquid `{% include %}` 标签替换为标准 Markdown 或变量 |
| **mdBook** | `--mdbook` | `book.toml`、`src/SUMMARY.md` | 检查 `{{#include ...}}` 指令（改用 `::: playground src="..."` 或 `::: diff before="..."`） |
| **Docsify** | `--docsify` | `index.html`、`_sidebar.md` | 移除客户端运行时脚本标签，路由会自动编译为静态 HTML |

### Python、API 与 Wiki 平台

| 平台 | CLI 参数 | 检测的源配置 | 常见手动后续调整 |
| :--- | :--- | :--- | :--- |
| **MkDocs** | `--mkdocs` | `mkdocs.yml` | 将 Python-Markdown 的 `!!! note` 和 `=== "Tab"` 块转换为 `::: callout` 和 `::: tabs` |
| **ReadMe** | `--readme` | OpenAPI + Markdown 导出文件 | 将 `::: openapi` 与 `layout: reference` 搭配使用，获得交互式 API 调试台 |
| **Fern** | `--fern` | `docs.yml` | 使用 `::: openapi` 和 `::: param` 容器接入 OpenAPI 规范 |
| **Redocly** | `--redocly` | `redocly.yaml`、`sidebars.yaml` | 直接使用 `::: openapi ./spec.yaml /:::` 嵌入规范文件 |
| **GitHub Wiki** | `--github-wiki` | `_Sidebar.md`、`Home.md` | 将 `[[Wiki Links]]` 改为标准的相对路径 Markdown 链接 |

## 迁移后预览与校验

迁移完成后，立即运行本地构建与健康检查，及时发现失效链接、未迁移的短代码或缺失资源：

```bash
npx @docmd/core dev
npx @docmd/core build && npx @docmd/core doctor
```

::: callout tip "从旧版 docmd 升级" icon:sparkles
在现有 `docmd` 项目中运行 `npx @docmd/core migrate --upgrade`，即可自动将旧版配置键（`siteTitle`、`theme.name`、`noStyle`、`projects`）升级为最新的 v0.11 配置结构。
:::

## 相关内容

::: grids
    ::: grid
        ::: tile "从 Docusaurus 迁移（博客）" url:"../blog/migrating-from-docusaurus.md" icon:"newspaper" description:"完整实战演练：如何在 10 分钟内将生产环境 Docusaurus 站点迁移至 docmd。" /:::
    :::
    ::: grid
        ::: tile "Doctor 与安全审计" url:"../reference/doctor.md" icon:"shield-check" description:"迁移完成后检查失效链接、配置键与构建产物规范性。" /:::
    :::
    ::: grid
        ::: tile "MDX 组件" url:"../content/mdx.md" icon:"component" description:"让现有的 <Callout>、<Card>、<Tabs> 和 <Steps> JSX 标签继续生效。" /:::
    :::
:::
