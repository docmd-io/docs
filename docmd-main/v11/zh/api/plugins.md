---
title: "插件 SDK"
description: "使用 @docmd/api 的 definePlugin()、构建生命周期钩子、按需资源注入、Worker 任务和实时服务器 RPC Action 开发类型化 docmd 插件。"
type: reference
---

`docmd` 插件是一个 ES 模块，通过 `@docmd/api` 提供的 `definePlugin()` 导出插件描述符与类型化生命周期钩子。每次钩子调用都会经过能力校验和故障隔离，确保第三方插件不会静默破坏构建或导致构建崩溃。

## 安装与包元数据

将 `@docmd/api` 安装为开发依赖（仅包含轻量类型与辅助函数，零运行时负担）：

```bash
npm install -D @docmd/api
```

在 `package.json` 的 `"docmd"` 字段下声明插件元数据：

```json "package.json"
{
  "name": "docmd-plugin-reading-badge",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "docmd": {
    "key": "reading-badge",
    "kind": "plugin",
    "capabilities": ["markdown", "assets"]
  }
}
```

如果你的插件需要写入文件或处理 WebSocket/HTTP Action，请在描述符中设置 `"requiresLiveServer": true`（这样在静态 `docmd build` 时会自动跳过，仅在 `docmd dev` 或 `docmd serve` 模式下启用）。

## 最小化类型化插件示例

使用 `definePlugin()` 创建本地或待发布的插件：

```typescript "plugins/reading-badge.ts"
import { definePlugin } from '@docmd/api';

export default definePlugin({
  plugin: {
    name: 'reading-badge',
    capabilities: ['markdown', 'head']
  },
  phase: 'transform',
  markdownSetup(md, opts) {
    // Register markdown-it rules or custom container transforms
  },
  generateMetaTags(config, page) {
    return `<meta name="x-docmd-reading-time" content="${page.readingTime || 1}">`;
  }
});
```

在 `docmd.config.json` 中注册本地插件（出于安全原因，路径必须位于项目根目录内）：

```json "docmd.config.json"
{
  "plugins": {
    "./plugins/reading-badge.js": { "enabled": true }
  }
}
```

## 生命周期钩子

| 钩子 | 阶段 / 触发时机 | 用途 |
| :--- | :--- | :--- |
| `markdownSetup(md, opts)` | 解析器初始化 | 注册 `markdown-it` 规则和自定义容器。 |
| `onBeforeBuild(ctx)` | 构建前 | 在页面编译前拉取外部数据或准备索引。 |
| `onRouteGraph(ctx)` | 路由发现 | 检查或扩展跨页面解析出的路由图。 |
| `onBeforeRender(ctx)` | 单页渲染前 | 在模板渲染前修改 `PageContext`、frontmatter 或注入的 HTML。 |
| `generateMetaTags(config, page, root)` | 单页 `<head>` | 注入 `<meta>` 和 `<link>` 标签。 |
| `generateScripts(config, opts)` | 单页脚本 | 向 `<head>` 或 `</body>` 前注入内联或外部脚本。 |
| `getAssets(opts)` | 资源复制 | 注册 CSS/JS 资源，支持传入可选 `condition` 断言，避免输出未使用的资源。 |
| `onPostBuild(ctx)` | 构建后 | 输出清单文件（如 `llms.txt`、`sitemap.xml`、`okf/`、搜索索引等）。 |
| `onWorkspacePostBuild(ctx)` | 工作区构建后 | 在所有工作区项目完成编译后统一执行一次。 |
| `translations(localeId)` | 国际化 | 为插件组件提供多语言 UI 字符串映射。 |
| `actions` / `onServerReady` | 实时服务器（`dev`/`serve`） | 注册带鉴权的 WebSocket/HTTP RPC 处理函数（`ctx.caller`）。 |

## 按需资源注入

为资源钩子添加 `condition` 回调，使插件的 CSS 和 JS 仅在实际使用该功能的页面中注入：

```typescript
templateAssets: [
  {
    type: 'css',
    path: pathOf('../assets/css/widget.css'),
    position: 'head',
    condition: (ctx) => ctx.html.includes('class="my-widget"')
  }
]
```

## 引擎加速与 Worker 任务

通过 `ctx.runWorkerTask(taskType, payload)` 分发繁重的 I/O、Git 查询或向量计算任务。这些任务会自动路由至用户配置的执行引擎（`js`、`rust` 或 `python`）。

## 空白布局中的插件作用域控制

默认情况下，插件可以检查 `page.frontmatter.layout === 'blank'`（或旧版 `noStyle: true`），并遵循 `frontmatter.plugins` 中的单页覆写配置。

## 相关内容

::: grids
    ::: grid
        ::: tile "模板 SDK" url:"./templates.md" icon:"layout-template" description:"使用 defineTemplate() 与 12 个布局插槽开发自定义模板。" /:::
    :::
    ::: grid
        ::: tile "Node 与运行时工具" url:"./node.md" icon:"server" description:"使用 URL 规范化、插件加载器与 Action 分发器。" /:::
    :::
    ::: grid
        ::: tile "使用插件" url:"../plugins/index.md" icon:"puzzle" description:"安装、配置并限定官方与第三方插件的作用范围。" /:::
    :::
:::
