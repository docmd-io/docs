---
title: "项目结构"
description: "了解 docmd 如何将文件夹、Markdown 文件、静态资源和工作区映射为整洁的 URL 与导航结构。"
type: concept
---

`docmd` 将你的文件系统作为唯一的真实来源。文件夹直接对应 URL 路径段，Markdown 文件会编译为不带 `.html` 后缀的整洁路由，共享静态资源则按可预测的层叠优先级自动解析。

## 标准项目布局

运行 `npx @docmd/core init` 会生成一个清晰的项目结构，将 Markdown 文档、静态资源、配置文件与编译产物合理分离：

::: filetree "标准项目"
my-docs/
  docs/ # Markdown 源文档目录（默认 src）
    index.md # 首页 -> /
    getting-started.md # 普通页面 -> /getting-started/
  public/ # 自动识别的根目录静态文件（CNAME、robots.txt）
  assets/ # 镜像复制到 site/assets/ 的 Web 静态资源
    css/ # 自定义样式表
    js/ # 自定义浏览器脚本
    images/ # Logo、架构图与封面图
  **docmd.config.json** # 支持 $schema 校验的核心配置文件
  .docmd/ # 增量构建缓存（已加入 gitignore）
  site/ # 生产构建输出目录（已加入 gitignore）
  package.json
:::

::: callout info "配置文件自动发现顺序" icon:settings
`docmd` 按以下顺序查找配置文件：`docmd.config.jsonc`、`docmd.config.json`、`docmd.config.ts`、`docmd.config.js`、`docmd.config.mjs` 以及 `config.js`。推荐使用 `docmd.config.json` 或 `docmd.config.ts` 以获得完整的 Schema 校验与编辑器自动补全。
:::

## 目录与 URL 映射规则

`src` 目录中的每个 Markdown 文件都会被编译为目录风格的整洁 URL：

| 源文件 | 输出 URL | 说明 |
| :--- | :--- | :--- |
| `docs/index.md` | `/` | 站点根首页 |
| `docs/api.md` | `/api/` | 顶层独立页面 |
| `docs/guides/setup.md` | `/guides/setup/` | 嵌套子章节页面 |
| `docs/guides/index.md` | `/guides/` | 章节目录首页 |

如果页面未在 YAML Frontmatter 中声明 `title`，`docmd` 会自动提取文中的第一个 `H1` 标题作为页面标题（由 `autoTitleFromH1` 控制，默认开启）。

## 多项目工作区布局

如需在同一个域名和单次 `site/` 构建下发布多个文档项目（例如核心产品文档、多语言 SDK 文档以及模板演示站），只需在各子项目目录上方放置一个根 `docmd.config.json`：

::: filetree "工作区 Monorepo"
my-docs-hub/
  **docmd.config.json** # 根工作区配置与共享默认项
  assets/ # 所有子项目共享继承的静态资源
    css/
    images/
  main-docs/ # 根项目（prefix: "/"）
    docmd.config.json # 子项目级覆盖配置
    index.md
  sdk-docs/ # 次级项目（prefix: "/sdk"）
    docmd.config.json # 子项目级覆盖配置
    index.md
  site/ # 合并后的统一构建输出（/ 与 /sdk/）
:::

### 工作区继承规则

- **级联配置**：根配置中的 `template`、`cloud`、`layout.banners` 和 `plugins` 等字段作为全局默认值，各子项目只需按需覆盖差异部分。
- **静态资源优先级**：根 `assets/` 中的共享文件在所有子项目中均可用；若子项目本地 `assets/` 中存在同名路径文件，则局部文件优先覆盖。
- **统一输出**：只需运行一次 `docmd build` 即可将所有子项目合并编译到 `./site/`，自带统一的项目切换导航，无需额外配置反向代理路由。

## 相关文档

::: grids
    ::: grid
        ::: tile "工作区配置" url:"../configuration/workspaces.md" icon:"layers" description:"配置项目分组、隐藏演示站点以及项目切换器。" /:::
    :::
    ::: grid
        ::: tile "静态资源管理" url:"../theming/assets-management.md" icon:"image" description:"管理 public/ 根目录文件、镜像资源以及静态路径解析。" /:::
    :::
    ::: grid
        ::: tile "Frontmatter" url:"../content/frontmatter.md" icon:"file-text" description:"控制页面标题、布局、元数据以及索引可见性。" /:::
    :::
:::
