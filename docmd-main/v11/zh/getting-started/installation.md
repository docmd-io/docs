---
title: "安装指南"
description: "通过 npx @docmd/core 零安装即时运行 docmd，或在 Node.js 20+ 环境中进行本地安装、全局安装，也可通过 Docker 与浏览器包使用。"
type: guide
---

你可以直接通过 `npx @docmd/core dev` 立即运行 `docmd` 而无需永久安装，也可以在 **Node.js 20+** 环境中将 `@docmd/core` 安装到项目本地或系统全局。默认的 JavaScript 引擎不需要 Python、Ruby 或任何原生编译工具链。

## 本地安装

将 `@docmd/core` 作为开发依赖安装在代码仓库中，可以锁定编译器版本，确保所有协作者和 CI 运行器获得完全一致的构建结果。

::: code-group
```bash [npm]
npm install -D @docmd/core
npx docmd init
```
```bash [pnpm]
pnpm add -D @docmd/core
pnpm exec docmd init
```
```bash [yarn]
yarn add -D @docmd/core
yarn docmd init
```
```bash [Bun]
bun add -D @docmd/core
bunx docmd init
```
:::

::: callout tip "配置 package.json 脚本" icon:sparkles
在 `package.json` 中添加 `"docs:dev": "docmd dev"` 和 `"docs:build": "docmd build"`，团队成员就可以直接运行构建，无需每次输入 `npx` 前缀。
:::

## 全局安装

将 `@docmd/core` 安装到全局后，无需 `package.json` 即可在任意目录直接运行 `docmd`。

::: code-group
```bash [npm]
npm install -g @docmd/core
```
```bash [pnpm]
pnpm add -g @docmd/core
```
```bash [yarn]
yarn global add @docmd/core
```
```bash [Bun]
bun add -g @docmd/core
```
:::

安装完成后，即可直接调用 `docmd`：

```bash
docmd dev
docmd build
docmd doctor
```

## Docker 镜像

使用官方多架构容器镜像（支持 `linux/amd64` 和 `linux/arm64`），无需在本地安装 Node.js 即可运行 `docmd`：

```bash
docker pull ghcr.io/docmd-io/docmd:latest
docker run --rm -v "$(pwd)/docs:/docs" -v "$(pwd)/site:/site" ghcr.io/docmd-io/docmd:latest build
```

有关 Docker Compose 编排和生产服务器部署，请参阅 [Docker 部署指南](../deployment/docker.md)。

## 浏览器加载包

如果你正在构建在线编辑器、CMS 实时预览或应用内文档抽屉，可以通过 CDN 直接在 Web 应用中加载同构解析器：

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

关于 `docmd.compile()` 的用法和 DOM 事件，请参阅 [浏览器与事件 API](../api/browser.md)。

## 常见问题排查

### macOS 与 Linux 上的权限错误

请避免使用 `sudo` 执行全局安装。如果 npm 提示 `EACCES` 权限错误，建议通过 [nvm](https://github.com/nvm-sh/nvm) 或 [fnm](https://github.com/Schniz/fnm) 等版本管理器安装 Node.js。

### Windows 上的 PowerShell 执行策略限制

如果 Windows 在 PowerShell 中阻止运行 `docmd` 脚本，请以管理员身份打开 PowerShell，并为当前用户放行本地签名脚本：

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## 相关文档

::: grids
    ::: grid
        ::: tile "快速开始" url:"./quick-start.md" icon:"rocket" description:"不到一分钟即可预览并构建你的第一个文档站点。" /:::
    :::
    ::: grid
        ::: tile "CLI 命令参考" url:"../reference/cli-commands.md" icon:"terminal" description:"查看全部 14 个 CLI 命令与参数选项的完整参考。" /:::
    :::
:::
