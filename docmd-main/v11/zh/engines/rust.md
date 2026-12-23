---
title: "Rust 引擎"
description: "通过 @docmd/engine-rust 与预构建的各平台 NAPI-RS 原生二进制，为大型 docmd 工作区和语义向量计算加速。"
type: engine
---

`@docmd/engine-rust` 是使用 Rust 编译的原生 NAPI-RS 执行引擎，专为多线程文件发现、批量磁盘读取、Git 元数据采集以及 Int8 语义向量量化打造。它通过 `optionalDependencies` 分发预构建的各平台 npm 包，无需运行任何 `postinstall` 脚本，也不要求本机安装 Rust 工具链。

## 启用引擎

在 `docmd.config.json` 中设置 `"engine": "rust"`（或直接安装 `@docmd/engine-rust`）：

```json "docmd.config.json"
{
  "engine": "rust"
}
```

设置 `"engine": "rust"` 后，若项目依赖中尚未安装 `@docmd/engine-rust`，`docmd` 会在构建时按需自动安装。

## 支持的平台与分平台二进制包

npm、pnpm、yarn 和 Bun 会通过 `optionalDependencies` 仅下载与你当前操作系统和 CPU 架构匹配的单个原生二进制包：

| 平台包名 | 目标平台 | 二进制文件 |
| :--- | :--- | :--- |
| `@docmd/engine-rust-darwin-arm64` | macOS Apple Silicon | `docmd-engine-darwin-arm64.node` |
| `@docmd/engine-rust-darwin-x64` | macOS Intel | `docmd-engine-darwin-x64.node` |
| `@docmd/engine-rust-linux-x64` | Linux x64 (glibc) | `docmd-engine-linux-x64.node` |
| `@docmd/engine-rust-linux-arm64` | Linux ARM64 (glibc) | `docmd-engine-linux-arm64.node` |
| `@docmd/engine-rust-win32-x64` | Windows x64 | `docmd-engine-win32-x64.node` |

在不受支持的目标平台上（如 Linux musl 或 32 位主机），`@docmd/engine-rust` 会优雅降级至 `@docmd/engine-js`，绝不会导致构建失败。

## 能力与权衡

- **最佳适用场景**：大型多项目工作区（500 篇以上 Markdown 页面）、批量文件读取（`file:readBatch`）、递归 Glob 文件扫描（`file:discover`）以及 Int8 向量量化与余弦相似度计算（`search:quantize`、`search:cosine`）。
- **批处理的价值**：跨越 Node 与 Rust 的 NAPI 边界存在少量单次调用序列化开销。`docmd` 会对任务进行批处理（`file:readBatch`、`search:chunkBatch`），使原生吞吐优势远超边界开销；在小型站点（少于 50 页）上，`"js"` 与 `"rust"` 的表现基本相当。
- **无 `postinstall` 脚本**：在 `pnpm` 严格构建模式及启用了 `--ignore-scripts` 的 CI 环境中均可安全运行。

## 插件与 API 集成

自定义插件只要通过 `ctx.runWorkerTask(...)` 调度任务，就会自动获得 Rust 原生加速。你可以随时运行 `docmd doctor` 验证当前原生二进制文件的解析状态。

## 相关文档

::: grids
    ::: grid
        ::: tile "执行引擎概览" url:"./index.md" icon:"cpu" description:"对比三大执行引擎及共享 Worker 任务契约。" /:::
    :::
    ::: grid
        ::: tile "Python 引擎" url:"./python.md" icon:"terminal" description:"了解常驻 Python 3.8+ 工作进程执行引擎。" /:::
    :::
:::
