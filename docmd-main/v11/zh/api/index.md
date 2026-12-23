---
title: "API 参考"
description: "docmd 编程式 Node.js API、类型化插件与模板 SDK、运行时工具及浏览器 API 统一参考。"
type: reference
---

`docmd` 在三个清晰的包边界上对外提供类型完备的编程式 API：`@docmd/core` 用于编排构建与工作区，`@docmd/api` 用于开发插件与模板，`@docmd/runtime` 及浏览器端 `window.docmd` 全局对象则用于运行时扩展。

![API 与 SDK 分层架构示意图](/assets/images/docs/api-sdk-layers.webp){.size-large .align-centre}

## API 概览

| 接口层 | 包 / 全局对象 | 运行环境 | 用途 |
| :--- | :--- | :---: | :--- |
| **[构建与工作区 API](./build.md)** | `@docmd/core` | Node.js | 通过脚本执行静态构建、实时编辑器导出及多项目工作区构建 |
| **[插件 SDK](./plugins.md)** | `@docmd/api` | 开发 SDK | 使用 `definePlugin()`、生命周期钩子、Worker 任务与 RPC Action 开发类型化插件 |
| **[模板 SDK](./templates.md)** | `@docmd/api` | 开发 SDK | 使用 `defineTemplate()`、EJS 布局插槽和描述符驱动调色板开发自定义模板 |
| **[Node 与运行时工具](./node.md)** | `@docmd/runtime` | Node.js | URL 规范化、插件加载器、Action 分发器、源码工具及自定义引擎注册 |
| **[浏览器与事件 API](./browser.md)** | `window.docmd` / `@docmd/live` | 浏览器 | 客户端 `docmd.compile()`、WebSocket RPC、通用 `<dialog>` 弹窗及 DOM 生命周期事件 |

## 探索 API

::: grids
    ::: grid
        ::: tile "构建与工作区 API" url:"./build.md" icon:"hammer" description:"编程式调用 buildSite()、buildLive()、detectWorkspace() 与 defineConfig()。" /:::
    :::
    ::: grid
        ::: tile "插件 SDK" url:"./plugins.md" icon:"puzzle" description:"类型化 definePlugin() 生命周期钩子、按需资源注入与实战示例。" /:::
    :::
    ::: grid
        ::: tile "模板 SDK" url:"./templates.md" icon:"layout-template" description:"通过 12 个可覆写插槽和轻量 paletteCss 构建自定义布局。" /:::
    :::
    ::: grid
        ::: tile "Node 与运行时工具" url:"./node.md" icon:"server" description:"URL 工具、Action 分发器、引擎加载器与源码访问工具。" /:::
    :::
    ::: grid
        ::: tile "浏览器与事件 API" url:"./browser.md" icon:"globe" description:"浏览器端编译、通用弹窗 API 以及 SPA 生命周期事件。" /:::
    :::
    ::: grid
        ::: tile "参与贡献与本地环境搭建" url:"./contributing.md" icon:"git-pull-request" description:"搭建本地 Monorepo 开发环境、运行校验门禁与同步翻译。" /:::
    :::
:::
