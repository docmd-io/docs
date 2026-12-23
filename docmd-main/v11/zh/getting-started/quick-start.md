---
title: "快速开始"
description: "无需任何配置，使用 npx @docmd/core dev 在一分钟内将任意 Markdown 文件夹变成静态文档网站。"
keywords: ["从 Markdown 创建文档", "快速开始", "零配置文档", "docmd cli"]
type: guide
---

只需在 Node.js 20+ 环境中运行 `npx @docmd/core dev`，即可把任意包含 Markdown（`.md`）文件的文件夹立即转化为带有全文搜索、深色模式和侧边栏导航的实时文档网站。无需配置文件，无需搭建 React 环境，也无需繁琐的打包样板；运行 `npx @docmd/core build` 即可将静态 HTML 编译到 `site/` 目录，直接部署到 GitHub Pages、Cloudflare Pages、Netlify、Vercel 或任意静态托管服务。

## 启动零配置实时预览

在包含 `.md` 文件的目录中启动开发服务器：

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

你的站点会在 `http://127.0.0.1:3000` 自动打开。如果 `3000` 端口已被占用，`docmd` 会自动绑定到下一个可用端口。传入 `--no-open` 可跳过自动打开浏览器标签页。

在零配置启动期间，`docmd` 会自动解析以下核心要素：

- **源文档目录**：自动扫描 `docs/`、`src/docs/`、`documentation/`、`content/` 或根目录下的 `.md` 文件
- **侧边栏导航**：根据文件夹层级自动构建嵌套导航树
- **页面标题**：读取 YAML Frontmatter 中的 `title`，若未设置则自动回退到首个 `H1` 标题
- **搜索索引**：为所有页面生成离线 MiniSearch 全文索引
- **增量缓存**：将构建状态写入 `.docmd/`，实现保存文件时的毫秒级增量重建

## 生成带配置的项目脚手架

如需创建标准 `docs/` 目录、`.gitignore` 以及带类型提示的 `docmd.config.json`（内置 `$schema`、`template`、`theme` 和 `cloud` 字段），请运行 `init`：

::: code-group
```bash [npm]
npx @docmd/core init
```
```bash [pnpm]
pnpm dlx @docmd/core init
```
```bash [yarn]
yarn dlx @docmd/core init
```
```bash [Bun]
bunx @docmd/core init
```
:::

传入 `-y` 可跳过交互提示直接采用默认值，传入 `--force` 可覆盖已有的脚手架文件。

## 构建生产产物并执行检查

将 Markdown 编译为 `./site/` 中的静态站点，随后运行 `doctor` 全面检查站内链接、配置有效性及静态安全响应头：

::: code-group
```bash [npm]
npx @docmd/core build && npx @docmd/core doctor
```
```bash [pnpm]
pnpm dlx @docmd/core build && pnpm dlx @docmd/core doctor
```
```bash [yarn]
yarn dlx @docmd/core build && yarn dlx @docmd/core doctor
```
```bash [Bun]
bunx @docmd/core build && bunx @docmd/core doctor
```
:::

将生成的 `./site/` 目录部署到 GitHub Pages、Cloudflare Pages、Vercel、Netlify 或任意静态文件托管平台即可上线。

## 相关文档

::: grids
    ::: grid
        ::: tile "安装指南" url:"./installation.md" icon:"download" description:"了解本地安装、全局安装、Docker 镜像及浏览器加载包。" /:::
    :::
    ::: grid
        ::: tile "项目结构" url:"./project-structure.md" icon:"folder-tree" description:"了解文件夹和 Markdown 文件如何映射为整洁的 URL。" /:::
    :::
    ::: grid
        ::: tile "配置概览" url:"../configuration/index.md" icon:"settings" description:"自定义模板、导航栏、插件以及 Cloud Relay 服务。" /:::
    :::
:::
