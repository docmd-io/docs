---
title: "Node 与运行时工具"
description: "@docmd/runtime 与 @docmd/api 服务端工具参考：涵盖 URL 规范化、插件加载、Action 分发器、源码工具以及引擎注册。"
type: reference
---

`docmd` 将公共 TypeScript 接口清晰划分为 **`@docmd/api`**（零依赖类型定义、`defineConfig`、`definePlugin`、`defineTemplate`）与 **`@docmd/runtime`**（URL 规范化、插件加载器、Action 分发器、源码工具与执行引擎注册表）。

## URL 规范化工具

从 `@docmd/runtime` 导入标准的路径与 URL 辅助函数（在插件需要的地方也会重新导出）：

- **`outputPathToSlug(outputPath)`**：将构建输出路径（如 `getting-started/index.html`）转换为标准 Slug（`getting-started`）。
- **`outputPathToPathname(outputPath)`**：将输出路径转换为根相对路径（`/getting-started/`）。
- **`outputPathToCanonical(outputPath, siteUrl)`**：生成用于 SEO 和 Sitemap 的绝对规范 URL。
- **`sanitizeUrl(url)`**：过滤不安全的协议（如 `javascript:`、`vbscript:` 及不安全的 `data:`）。
- **`buildAbsoluteUrl(base, localePrefix, versionPrefix, pagePath)`**：精准拼接支持多语言和多版本的绝对路径。
- **`resolveHref(href)`**：将相对 Markdown 引用解析为目录路由。

```typescript
import { buildAbsoluteUrl, sanitizeUrl } from '@docmd/runtime';

const url = buildAbsoluteUrl('/', 'de/', '11/', 'getting-started');
const safe = sanitizeUrl(userProvidedLink);
```

## 插件加载与 Action 分发

当需要在自定义构建工具或服务器中嵌入 `docmd` 的插件生命周期时，可使用以下基础能力：

- **`loadPlugins(config, options)`**：校验插件描述符、解析核心/可选/本地插件，并返回按顺序排列的钩子注册表。
- **`createActionDispatcher(hooks, options)`**：连接带鉴权的 WebSocket/HTTP RPC 插件 Action（适用于 `dev` 和 `serve` 模式）。
- **`createSourceTools({ projectRoot })`**：创建限定在项目根目录内的读取与搜索辅助工具，供 MCP 和 AI 插件使用。

## 引擎加载器与自定义引擎

检查当前生效的执行引擎，或注册符合 12 任务沙箱契约的自定义执行引擎实现：

- **`loadEngine(engineName)`**：加载 `'js'`、`'rust'` 或 `'python'`，不可用时自动回退至 `'js'`。
- **`registerEngine(engineName, engineInstance)`**：在调用 `buildSite()` 前注册自定义执行引擎。

```typescript
import { loadEngine, registerEngine } from '@docmd/runtime';

const engine = await loadEngine('rust');
const files = await engine.run('file:discover', { dir: './docs' });
```

## 类型导出

可直接从 `@docmd/api` 导入共享接口类型：
`DocmdConfig`、`UserConfig`、`BlogConfig`、`PluginDescriptor`、`PluginModule`、`TemplateHook`、`TemplateAssetHook`、`PageContext`、`ActionContext` 以及 `WorkerTaskType`。

## 相关内容

::: grids
    ::: grid
        ::: tile "构建与工作区 API" url:"./build.md" icon:"hammer" description:"在 Node.js 中调用 buildSite() 与 buildWorkspace()。" /:::
    :::
    ::: grid
        ::: tile "执行引擎概览" url:"../engines/index.md" icon:"cpu" description:"了解 JS、Rust 与 Python 引擎共用的 12 任务沙箱契约。" /:::
    :::
:::
