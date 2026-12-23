---
title: "部署指南"
description: "将 docmd 生成的静态文档部署到零配置模板、自托管 Web 服务器、Docker 容器或各大云平台。"
---

`docmd` 会将静态文档站点编译为自包含的输出目录（默认为 `site/`），无需任何服务端运行时即可直接托管。

![静态站点部署流水线示意图](/assets/images/docs/deployment-pipeline.webp){.size-large .align-centre}

```bash
npx @docmd/core build
```

## 选择部署方式

可根据你的基础设施需求选择合适的部署方案：

| 方案 | 主要适用场景 | 目标托管平台 |
| :--- | :--- | :--- |
| **[入门模板](./starter-template)** | 快速创建预置了 GitHub Actions 的全新文档仓库。 | GitHub Pages |
| **[GitHub Action](./github-action)** | 为现有代码仓库集成自动化 CI/CD 文档构建与发布。 | GitHub Pages / 自定义 CI |
| **[部署配置生成器 CLI](./deployer)** | 自动生成生产级服务器配置文件与容器构建文件。 | Docker、NGINX、Caddy、Vercel、Netlify |

## 入门模板

适合独立文档项目的最快启动路径。克隆官方模板仓库即可获得默认 `docmd.config.json`、示例页面以及预置的 GitHub Actions 工作流，每次推送代码自动完成部署。

::: button "入门模板指南" ./starter-template /:::

## GitHub Action

`docmd-io/deploy` GitHub Action 负责编译文档并将输出目录暴露给后续发布步骤。适合在不改动现有项目目录结构的前提下，将 `docmd` 接入已有的 CI/CD 流水线。

: [GitHub Action 指南](./github-action)

## 部署配置生成器 CLI

`deploy` 命令会读取你的 `docmd.config.json` 配置，并根据项目设置、SPA 路由选项以及资源目录自动生成可直接用于生产的配置文件：

```bash
# 自托管基础设施
npx @docmd/core deploy --docker          # 多阶段 Dockerfile + .dockerignore
npx @docmd/core deploy --nginx           # 生产级 NGINX 配置
npx @docmd/core deploy --caddy           # 支持自动 HTTPS 的 Caddyfile

# 云平台与无服务器托管
npx @docmd/core deploy --github-pages    # GitHub Actions 工作流
npx @docmd/core deploy --vercel          # vercel.json 配置文件
npx @docmd/core deploy --netlify         # netlify.toml 配置文件
```

: [部署配置生成器 CLI 参考](./deployer)

## 支持的托管平台

* **[Docker 镜像](./docker)**：适用于容器化环境的官方多架构镜像。
* **[NGINX](./nginx)**：高性能自托管反向代理与静态文件服务器配置。
* **[Caddy](./caddy)**：内置自动 TLS 证书管理的自托管 Web 服务器。
* **[Vercel](./vercel)**：自带静态资源优化的云端部署配置。
* **[Netlify](./netlify)**：基于 Git 的持续集成与部署平台。
* **[Cloudflare Pages](./cloudflare-pages)**：内置 CI/CD 的全球边缘静态站点托管。
* **[Firebase Hosting](./firebase)**：集成 GitHub Actions 的 Google CDN 部署方案。

## 生产上线检查清单

1. **规范站点 URL**：在 `docmd.config.json` 中设置 `url`，以生成准确的 canonical 标签、OpenGraph 链接和站点地图条目。
2. **路径重定向**：在站点迁移期间通过 `redirects` 配置保留历史 URL 路径。
3. **数据分析集成**：启用 `analytics` 插件追踪访问流量与站内搜索指标。
4. **AI 上下文文件**：启用 `llms` 插件自动输出机器可读的 `llms.txt` 与 `llms-full.txt` 文件。

::: callout tip "自定义 404 页面" icon:info
`docmd` 会在输出目录根路径下生成独立的 `404.html` 页面，大多数静态托管平台都会在访问未匹配路由时自动展示该文件。
:::
