---
title: "Cloudflare Pages 与 Workers 部署"
description: "通过自动生成的 wrangler.jsonc、_headers 和 _redirects，将静态 docmd 文档站点部署到 Cloudflare Pages 或 Workers Static Assets。"
type: guide
---

你可以通过 `docmd deploy --cloudflare`（自动生成 `wrangler.jsonc`、`_headers`，并根据 `config.redirects` 导出 `_redirects`）或 Cloudflare Pages Git 集成，将 `docmd` 站点部署到 Cloudflare 的全球边缘网络。

## 使用 CLI 自动生成配置

一条命令即可生成可直接部署的 Cloudflare 配置文件：

```bash
npx @docmd/core deploy --cloudflare
```

该命令会创建以下文件：

- **`wrangler.jsonc`**：指向 `./site/` 目录且支持整洁目录路由的静态资源绑定配置。
- **`public/_headers`**：会被复制到站点根目录的缓存控制与基础安全响应头配置。
- **`public/_redirects`**：根据 `docmd.config.json` 中的 `redirects` 自动导出的边缘重定向规则。

使用 Wrangler 直接从终端部署：

```bash
npx @docmd/core build && npx wrangler deploy
```

## Cloudflare Pages Git 集成配置

1. 在 Cloudflare 控制台打开 **Workers & Pages -> Create -> Pages** 并关联你的代码仓库。
2. 按下表填写构建配置：

| 配置项 | 值 |
| :--- | :--- |
| **Framework preset** | `None` |
| **Build command** | `npx @docmd/core build` |
| **Build output directory** | `site` |

3. 将 `docmd.config.json` 中的 `"url"` 设置为你的自定义域名（例如 `https://docs.example.com`）。

## 相关文档

::: grids
    ::: grid
        ::: tile "部署配置生成器 CLI" url:"./deployer.md" icon:"upload-cloud" description:"一键生成 GitHub Pages、Cloudflare、Vercel、Netlify、Docker、NGINX 与 Caddy 的部署配置。" /:::
    :::
    ::: grid
        ::: tile "重定向配置" url:"../configuration/redirects.md" icon:"arrow-right-left" description:"配置静态重定向规则并自动导出到 Cloudflare _redirects。" /:::
    :::
:::
