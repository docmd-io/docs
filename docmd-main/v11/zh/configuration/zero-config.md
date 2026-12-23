---
title: "零配置默认行为"
description: "无需配置文件即可运行 docmd：自动发现 Markdown 目录、生成侧边栏导航、提取 H1 标题、内置离线搜索以及默认主题设置。"
type: concept
---

无需编写 `docmd.config.json`，`docmd` 就能在任意包含 Markdown 文件的目录中开箱即用。执行 `npx @docmd/core dev` 或 `npx @docmd/core build` 时，它会自动发现你的 `.md` 目录、构建嵌套侧边栏导航、生成离线 MiniSearch 索引、输出 `llms.txt` 与 OKF 知识包，并在 `.docmd/` 中缓存增量构建产物。

## 自动发现顺序

当不存在配置文件时，`docmd` 会按以下启发式规则自动解析项目结构：

::: steps
1. **源目录探测**：依次检查 `docs/`、`src/docs/`、`documentation/`、`content/`，若均不存在则回退至当前目录（`.`）。
2. **版本与语言探测**：自动识别版本目录（如 `v1`、`v09`）与两位字母语言目录（如 `en`、`de`、`es`、`zh`）。
3. **侧边栏导航**：根据文件夹层级自动构建嵌套目录树，并将文件名转换为易读标题（如 `getting-started.md` 转为 `Getting Started`）。
4. **根级静态文件**：自动探测 `public/`（或 `static/`），并将 `CNAME`、`robots.txt` 等根目录文件原样复制到 `site/`。
:::

## 推荐目录约定

- **短横线命名文件**：使用小写短横线文件名（如 `quick-start.md`），以获得简洁的 URL 和清晰的侧边栏标签。
- **栏目索引页**：在每个子目录中放置一个 `index.md`，作为该栏目的概览首页。
- **根级静态资源**：将 `CNAME`、`robots.txt` 或站点验证文件放入 `public/`。
- **整洁的构建产物**：编译结果输出至 `./site/`，增量缓存写入 `./.docmd/`（两者默认均会被忽略）。

## 默认值速查表

### 顶层默认配置

| 属性 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `template` | `"default"` | 内置 Default UI v2 模板（`@docmd/ui`）。 |
| `engine` | `"js"` | 纯 Node.js 执行引擎（`@docmd/engine-js`）。 |
| `minify` | `true` | 压缩生成的 CSS、JS 与 HTML 输出。 |
| `autoTitleFromH1` | `true` | 当省略 frontmatter `title` 时，提取首个 `# H1` 作为标题。 |
| `autoNav` | `true` | 当省略 `navigation` 时，自动生成侧边栏导航。 |
| `copyCode` | `true` | 为围栏代码块添加一键复制按钮。 |
| `pageNavigation` | `true` | 在文档页面底部渲染上一页/下一页导航链接。 |
| `static` | 自动（`public/`） | 将 `public/` 复制到站点根目录；设为 `false` 可关闭。 |

### 布局、主题与页脚默认配置

| 属性 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `theme.palette` | `"default"` | 基础模板配色方案。 |
| `theme.font` | `"default"` | 默认 UI 字体预设（`default`、`editorial`、`geometric`、`mono`）。 |
| `theme.appearance` | `"system"` | 跟随读者操作系统的浅色/深色偏好（`system`、`light`、`dark`）。 |
| `theme.codeHighlight` | `true` | 通过 `lite-hl` 实现构建期语法高亮。 |
| `layout.spa` | `true` | 无整页刷新的客户端 SPA 路由切换。 |
| `layout.transitions` | `true` | 页面切换时采用 GPU 合成的 `115ms` 内容淡入淡出过渡。 |
| `layout.breadcrumbs` | `true` | 在页面标题上方展示上下文面包屑导航。 |
| `layout.optionsMenu.position` | `"header"` | 在顶部页头放置搜索和主题切换控件。 |
| `layout.footer.style` | `"minimal"` | 单行页脚，包含版权信息、输出链接（`llms.txt`、`OKF`、`Sitemap`、`RSS`）与品牌标识。 |

### 按需启用特性

以下特性在显式配置前不会向客户端输出任何额外资源：

| 属性 | 默认值 | 指南 |
| :--- | :--- | :--- |
| `cloud` | `{ projectId: "", assistant: false }` | [Cloud Relay](./cloud.md) |
| `cookie` | `null` | [Cookie 同意提示](./cookie-consent.md) |
| `layout.banners` | `null` | [站点横幅](./site-banner.md) |
| `layout.menubar` | `null` | [菜单栏](./menubar.md) |
| `layout.focusMode` / `layout.print` | `false` | [布局与 UI](./layout-ui.md) |
| `plugins.search.semantic` | `false` | [搜索插件](../plugins/search.md) |

## 使用 init 生成脚手架配置

运行 `npx @docmd/core init`，即可生成一份开箱可编辑的 `docmd.config.json`，已预置 `$schema`、`template`、`theme` 以及顶层 `cloud` 配置块。

## 相关内容

::: grids
    ::: grid
        ::: tile "通用配置" url:"./index.md" icon:"settings" description:"查阅 docmd.config.json 与 TypeScript defineConfig 完整参考。" /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"./cloud.md" icon:"cloud" description:"将静态站点连接至 Cloud Relay，启用零后端 AI 助手。" /:::
    :::
:::
