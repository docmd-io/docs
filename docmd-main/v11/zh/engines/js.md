---
title: "JavaScript 引擎"
description: "docmd 默认的零依赖 Node.js 执行引擎 @docmd/engine-js 参考手册。"
type: engine
---

`@docmd/engine-js` 是随 `@docmd/core` 默认内置的执行引擎。它完全基于 Node.js 标准内置模块（`fs/promises` 与 `child_process.execFile`）实现，无需原生编译，无需额外运行时，在任何运行 Node.js 20 及以上版本的平台上都表现一致。

## 启用引擎

JavaScript 引擎默认处于启用状态。如需在 `docmd.config.json` 中显式声明：

```json "docmd.config.json"
{
  "engine": "js"
}
```

## 支持的平台与运行时

- **运行时**：Node.js 20+（覆盖 macOS、Linux、Windows、Docker、CI Runner，以及 ARM64、x64、musl、glibc 环境）。
- **零原生二进制**：不会被企业私有镜像源、Alpine Linux musl 镜像或受限的沙箱容器拦截。
- **通用降级兜底**：即使配置了 `"rust"` 或 `"python"`，只要宿主机缺少目标原生二进制或解释器，`@docmd/engine-js` 也会自动作为降级引擎接管任务。

## 能力与权衡

- **完整任务覆盖**：实现全部 12 项沙箱任务（`file:*`、`git:*`、`search:*`），并通过 `.docmd/` 提供确定性的增量构建缓存。
- **零序列化开销**：直接在 Node.js 事件循环内同进程执行，避免中小型文档站点（约 500 页以内）产生跨进程通信与序列化损耗。
- **何时考虑切换**：对于包含数千个页面的大型代码库，或存在密集语义向量分块与量化计算的工作负载，切换到 [Rust 引擎](./rust.md) 可借助原生多线程并行加速文件读取与向量运算。

## 插件与 API 集成

插件应通过 `ctx.runWorkerTask(taskType, payload)` 分发任务，而非直接调用引擎内部实现。有关编程式调用 `loadEngine()` 与 `registerEngine()` 的用法，请参阅 [插件 SDK](../api/plugins.md) 和 [Node 与运行时工具](../api/node.md)。

## 相关文档

::: grids
    ::: grid
        ::: tile "执行引擎概览" url:"./index.md" icon:"cpu" description:"横向对比 JavaScript、Rust 与 Python 三大执行引擎。" /:::
    :::
    ::: grid
        ::: tile "Rust 引擎" url:"./rust.md" icon:"zap" description:"借助原生 NAPI-RS 二进制为大型工作区提速。" /:::
    :::
:::
