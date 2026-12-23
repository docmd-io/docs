---
title: "Netlify 部署"
description: "通过 npx @docmd/core deploy --netlify 自动生成 netlify.toml、响应头策略及 config.redirects 导出规则，将 docmd 静态文档部署到 Netlify。"
---

一键生成与你的项目配置相匹配的 Netlify 构建清单：

```bash
npx @docmd/core deploy --netlify
```

## 生成的配置内容

自动生成的 `netlify.toml` 会完整配置构建环境、发布目录以及响应头策略：

* **构建命令**：执行 `npm install @docmd/core && npx @docmd/core build`。
* **发布目录**：自动同步自 `config.out`（默认为 `site`）。
* **缓存响应头策略**：为静态资源启用不可变强缓存，为 HTML 入口配置不缓存规则。
* **重定向规则**：当 `layout.spa: true` 时，自动配置 `/*` : `/index.html` 重写规则。

```toml "netlify.toml"
[build]
  command = "npx @docmd/core build"
  publish = "site"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

## 执行部署

在 Netlify 控制台中关联你的 Git 仓库以启用推送自动构建，或直接通过 Netlify CLI 执行部署：

```bash
npm install -g netlify-cli
netlify deploy --prod
```

::: callout tip "重新生成配置" icon:refresh-cw
每当修改了 `docmd.config.json` 中的 `out` 或 `url` 配置项后，请重新运行 `npx @docmd/core deploy --netlify --force` 同步更新配置。
:::
