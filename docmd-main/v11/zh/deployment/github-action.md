---
title: "GitHub Action"
description: "使用官方 docmd-io/deploy GitHub Action 构建并将 docmd 文档部署到 GitHub Pages。"
---

`docmd-io/deploy` GitHub Action 会编译你的文档站点，并将生成的构建产物路径暴露给后续发布步骤使用。

::: button "在 GitHub Marketplace 查看" external:https://github.com/marketplace/actions/build-and-deploy-documentation-with-docmd icon:github
::: button "查看源码" external:https://github.com/docmd-io/deploy icon:code

::: callout tip "准备开始新项目？" icon:rocket
新建仓库时推荐使用 [入门模板](./starter-template)。独立的 GitHub Action 专为将 `docmd` 编译流程集成到**已有**代码仓库而设计。
:::

## 工作流配置

将以下配置添加到 `.github/workflows/docs.yml`：

```yaml ".github/workflows/docs.yml"
name: Deploy Docs

on:
  push:
    branches: [main]

permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  docs:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deploy.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/cache@v4
        with:
          path: |
            .docmd
            ~/.docmd-search/models
          key: docmd-cache-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
          restore-keys: |
            docmd-cache-${{ runner.os }}-

      - uses: docmd-io/deploy@v1
        id: build

      - uses: actions/upload-pages-artifact@v3
        with:
          path: ${{ steps.build.outputs.site-dir }}

      - uses: actions/deploy-pages@v4
        id: deploy
```

## 可复用工作流模式

如需零样板配置，可直接引用官方托管的可复用工作流：

```yaml ".github/workflows/docs.yml"
on:
  push:
    branches: [main]

jobs:
  docs:
    uses: docmd-io/deploy/.github/workflows/deploy.yml@v1
```

## Action 输入与输出

### 输入参数（Inputs）

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `node` | `string` | `"20"` | 构建执行所用的目标 Node.js 版本。 |

### 输出参数（Outputs）

| 参数 | 说明 |
| :--- | :--- |
| `site-dir` | 编译生成的静态站点输出目录的相对路径（例如 `site/`）。 |

## 构建执行步骤

该 Action 内部会按顺序执行以下流程：

1. **环境配置**：安装并配置指定版本的 Node.js 运行时。
2. **自动检测配置**：向下搜索最多 2 层目录，查找 `docmd.config.json`、`docmd.config.js` 或 `docmd.config.ts`。
3. **自动初始化**：若未发现任何配置文件，会自动执行 `npx @docmd/core init`。
4. **依赖解析**：如果存在 `package.json`，运行 `npm ci`；否则直接安装 `@docmd/core`。
5. **静态站点构建**：运行 `npx @docmd/core build` 并记录输出目录路径。

## GitHub Pages 仓库设置

将 GitHub Pages 的发布来源设置为 **GitHub Actions**：

1. 在 GitHub 上打开你的代码仓库。
2. 进入 **Settings : Pages**。
3. 在 **Build and deployment : Source** 下拉菜单中，选择 **GitHub Actions**。

## 子路径与自定义域名配置

### 子路径部署

GitHub Pages 会将项目站点托管在子路径下（`https://<username>.github.io/<repository>/`）。请在 `docmd.config.json` 中填写完整的站点 URL：

```json "docmd.config.json"
{
  "url": "https://username.github.io/my-repo"
}
```

`docmd` 会自动提取 `/my-repo/` 路径前缀，并将其应用到所有内部静态资源引用和导航链接中。

### 自定义域名

如需绑定自定义域名：

1. 在 `docs/` 目录下添加一个 `CNAME` 文件，内容为你的域名（例如 `docs.example.com`）。
2. 将 `docmd.config.json` 中的 `url` 字段更新为该域名。
3. 在仓库的 **Settings : Pages : Custom domain** 中配置你的自定义域名。

::: callout tip "锁定 Action 版本号" icon:shield-check
在生产环境中，建议将工作流步骤锁定到明确的版本标签（例如 `uses: docmd-io/deploy@v1.0.0`），以防止意外引入破坏性变更。
:::
