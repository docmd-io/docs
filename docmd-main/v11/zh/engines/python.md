---
title: "Python 引擎"
description: "借助 @docmd/engine-python，通过常驻 Python 3.8+ JSON-RPC 工作进程执行 docmd 后台任务。"
type: engine
---

`@docmd/engine-python` 通过常驻的 Python 3（`>= 3.8`）标准输入输出 JSON-RPC 工作进程（`python/runner.py --listen`）来执行 `docmd` 的沙箱任务。它在批量构建期间保持常驻热态，空闲 30 秒后自动关闭；若环境中未安装 Python 3.8+，则会自动降级回 `@docmd/engine-js`。

## 启用引擎

在 `docmd.config.json` 中设置 `"engine": "python"`：

```json "docmd.config.json"
{
  "engine": "python"
}
```

## 支持的平台与运行时

- **环境要求**：macOS、Linux 或 Windows 上的 Python 3.8 及以上版本。
- **解释器查找顺序**：
  1. `DOCMD_PYTHON` 环境变量（显式指定二进制路径，适合虚拟环境或 Conda 环境）
  2. `PATH` 中的 `python3`
  3. `PATH` 中的 `python`
- **自动降级**：若未检测到兼容的 Python 3.8+ 解释器，`docmd` 会无缝降级至 `@docmd/engine-js`。

```bash
DOCMD_PYTHON=/opt/venv/bin/python3 npx @docmd/core build
```

## 能力与权衡

- **常驻 JSON-RPC 工作进程**：在构建期间复用单个常驻 stdio 工作进程，避免为每个文件冷启动 Python 进程；若常驻管道意外断开，会自动回退至单次执行模式。
- **完整任务对齐**：完整实现与 JavaScript、Rust 引擎一致的 12 项白名单任务（`file:*`、`git:*`、`search:*`）。
- **性能权衡**：在高频次、小粒度调用场景下，stdio JSON 序列化的 IPC 开销高于同进程的 `"js"` 或原生 `"rust"` 引擎。它最适合原生 Python CI 环境，或希望围绕 Python 工具链扩展 `docmd` 的团队。

## 插件与 API 集成

插件可通过 `ctx.runWorkerTask(...)` 透明地调度任务。运行 `docmd doctor` 可验证系统是否已正确检测到 `DOCMD_PYTHON` / `python3` 且满足 `>= 3.8` 的最低版本要求。

## 相关文档

::: grids
    ::: grid
        ::: tile "执行引擎概览" url:"./index.md" icon:"cpu" description:"对比 JavaScript、Rust 与 Python 执行引擎。" /:::
    :::
    ::: grid
        ::: tile "JavaScript 引擎" url:"./js.md" icon:"cpu" description:"默认的零依赖 Node.js 执行引擎。" /:::
    :::
:::
