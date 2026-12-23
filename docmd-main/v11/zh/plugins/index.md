---
title: "使用插件"
description: "安装、配置、禁用以及按页面控制 docmd 的 12 个内置插件、4 个可选官方插件以及第三方插件包。"
type: concept
---

`docmd` 在 `@docmd/core` 中内置了 12 个核心插件，并提供 4 个按需安装的可选官方插件。你也可以通过包管理器添加第三方插件，或使用 [插件 SDK](../api/plugins.md) 自行编写插件。

![插件生态中心示意图](/assets/images/docs/plugins-ecosystem.webp){.size-large .align-centre}

## 使用 CLI 管理插件

```bash
# 安装官方插件并自动注册到 docmd.config.json
npx @docmd/core add iconify

# 移除插件并清理 docmd.config.json 中的对应配置
npx @docmd/core remove iconify
```

传入 `-V`（`--verbose`）可查看完整的包管理器日志。如果你在安装前就直接在 `docmd.config.json` 中添加了官方插件配置键，`docmd` 会在下次构建时自动安装对应版本的 `@docmd/plugin-*`。

## 内置核心插件

以下 12 个插件随 `@docmd/core` 一同提供。其中 11 个默认自动启用（可通过设为 `false` 或 `{ "enabled": false }` 禁用）；**`ai` 为按需启用**，在配置顶层 `cloud` 或 `plugins.ai` 之前不会输出任何客户端资源：

| 插件 | 配置键 | 默认状态 | 用途 |
| :--- | :--- | :---: | :--- |
| [站内搜索](./search.md) | `search` | 启用 | 离线 MiniSearch 全文搜索与可选的 Int8 语义向量检索 |
| [SEO 优化](./seo.md) | `seo` | 启用 | 元标签、OpenGraph、Twitter 卡片、JSON-LD、`robots.txt` 与 AI 爬虫策略 |
| [站点地图](./sitemap.md) | `sitemap` | 启用 | 生成 `sitemap.xml`（需要在配置中设置 `url`） |
| [数据分析](./analytics.md) | `analytics` | 启用（配置后生效） | 支持 9 种统计服务商以及统一的自动事件追踪 |
| [LLMs](./llms.md) | `llms` | 启用 | 生成 `llms.txt`、`llms-full.txt` 和 `llms.json` |
| [OKF 知识包](./okf.md) | `okf` | 启用 | 输出 Open Knowledge Format 清单及可选的概念图谱 |
| [Mermaid 图表](./mermaid.md) | `mermaid` | 启用（按需加载） | 渲染 Mermaid 图表，按需加载 ESM 分块 |
| [Git 集成](./git.md) | `git` | 启用（在 Git 仓库中） | 最后更新时间、提交记录与编辑链接 |
| [OpenAPI](./openapi.md) | `openapi` | 启用（按需加载） | 静态 OpenAPI 3.x 文档及交互式 Mock/Live API 调试台 |
| [在线演练场](./playground.md) | `playground` | 启用（按需加载） | 交互式 JS、HTML 与 CSS 沙箱运行器 |
| [MDX 组件](../content/mdx.md) | `mdx` | 启用 | 基于 `lite-mdx` 的构建时 JSX 组件与沙箱表达式 |
| [AI 助手](./ai.md) | `ai` | **按需启用** | 通过 [Cloud Relay](../configuration/cloud.md) 或自托管 BYOK 提供 RAG 问答助手 |

## 可选官方插件

使用 `npx @docmd/core add <name>` 安装可选插件，或在 `plugins` 下声明配置以触发自动安装：

| 插件 | 安装命令 | 运行环境 | 用途 |
| :--- | :--- | :--- | :--- |
| [Iconify](./iconify.md) | `npx @docmd/core add iconify` | 静态构建 | 构建时内联 200,000+ 矢量图标并缓存至本地 |
| [数学公式（KaTeX）](./math.md) | `npx @docmd/core add math` | 静态构建 | 构建时渲染 LaTeX/KaTeX 公式，按需加载 CSS |
| [PWA 支持](./pwa.md) | `npx @docmd/core add pwa` | 静态构建 | 生成 `manifest.webmanifest` 与离线 Service Worker 缓存 |
| [讨论串（Threads）](./threads.md) | `npx @docmd/core add threads` | 动态服务（`docmd serve`） | 基于 Markdown 的行内评审讨论与 Git 同步 |

## 第三方插件

使用你的包管理器安装社区插件或内部插件，并在配置中通过完整包名（或项目根目录下的相对路径）注册：

```json "docmd.config.json"
{
  "plugins": {
    "my-custom-plugin": {
      "enabled": true
    }
  }
}
```

## 页面级与空白布局作用域控制

你可以在 `layout: blank` 页面上或单个文件的 YAML frontmatter 中覆盖全局插件设置：

```yaml
---
title: "Standalone Page"
layout: blank
plugins:
  math: true
  threads: false
---
```

## 隔离与安全保障

每个插件的描述符都会在启动时经过校验，钩子调用相互故障隔离，单个插件异常不会导致整个构建崩溃，且插件只能执行其描述符中声明的能力。

## 相关内容

::: grids
    ::: grid
        ::: tile "插件 SDK" url:"../api/plugins.md" icon:"code-2" description:"使用 definePlugin()、生命周期钩子与 RPC 动作编写强类型插件。" /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"../configuration/cloud.md" icon:"cloud" description:"零后端基础设施启用按需加载的 AI 助手。" /:::
    :::
:::
