---
title: "执行引擎"
description: "对比 docmd 的三大沙箱执行引擎（JavaScript、Rust 与 Python），了解引擎选择配置及自动降级机制。"
type: engine
---

`docmd` 通过统一的沙箱**执行引擎（Execution Engine）**契约，将 Markdown 编排逻辑与密集的文件 I/O、Git 历史查询以及向量搜索计算解耦。你可以在三种官方引擎（`js`、`rust` 和 `python`）之间自由切换，无需修改任何 Markdown 文档或插件代码。

![执行引擎架构示意图](/assets/images/docs/engines-architecture.webp){.size-large .align-centre}

## 可用引擎

| 引擎 | 配置值 | 包名 | 运行时要求 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **[JavaScript](./js.md)** *（默认）* | `"js"` | `@docmd/engine-js` | Node.js 20+（内置） | 默认适用于所有项目；无需原生二进制或额外依赖 |
| **[Rust](./rust.md)** | `"rust"` | `@docmd/engine-rust` | 预构建 NAPI-RS 平台二进制 | 大型 Monorepo 工作区、高速并行文件 I/O 及语义向量计算 |
| **[Python](./python.md)** | `"python"` | `@docmd/engine-python` | Python 3.8+ | 以 Python 技术栈为主的团队或标准化 Python CI 环境 |

## 启用引擎

在 `docmd.config.json` 的顶层设置 `engine`（省略时默认为 `"js"`）：

```json "docmd.config.json"
{
  "engine": "rust"
}
```

当你配置为 `"rust"` 或 `"python"` 时，如果缺少对应的引擎包，`docmd` 会按需自动安装；若宿主机缺少匹配的原生二进制文件或 Python 运行时，它会自动无感降级回 `"js"` 引擎。

## 统一的沙箱任务契约

三大引擎均实现了完全一致的 12 项白名单 Worker 任务：

- **文件系统**：`file:discover`、`file:read`、`file:readBatch`、`file:write`、`file:exists`
- **Git 元数据**：`git:log`、`git:status`
- **搜索与向量计算**：`search:index`、`search:chunk`、`search:chunkBatch`、`search:quantize`、`search:cosine`

由于所有引擎都严格遵循同一套强类型任务边界，切换引擎绝不会改变生成的 HTML 结构、URL 路径或插件行为。

## 引擎健康诊断

在部署前运行 `docmd doctor`，即可验证所配置的引擎二进制文件或 Python 解释器是否正常解析并通过健康检查。

## 探索引擎

::: grids
    ::: grid
        ::: tile "JavaScript 引擎" url:"./js.md" icon:"cpu" badge:"默认" description:"内置于每次 docmd 安装中的零依赖 Node.js 执行引擎。" /:::
    :::
    ::: grid
        ::: tile "Rust 引擎" url:"./rust.md" icon:"zap" description:"原生 NAPI-RS 加速引擎，提供无需 postinstall 编译的各平台预构建二进制。" /:::
    :::
    ::: grid
        ::: tile "Python 引擎" url:"./python.md" icon:"terminal" description:"支持空闲自动关闭的常驻 Python 3.8+ stdio JSON-RPC 工作进程。" /:::
    :::
:::
