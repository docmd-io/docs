---
title: "docmd-search"
description: "面向文档的离线混合 BM25 与语义向量搜索引擎。本地 ONNX 向量嵌入、零网络本地模型缓存与小于 3 KB 的浏览器客户端。"
---

`docmd-search` 是一款面向文档和静态站点的离线混合 BM25 与语义向量搜索引擎。构建时通过 ONNX Runtime 和 Int8 量化在本地生成向量嵌入，浏览器客户端无需调用外部 API、无需遥测数据，也无需下载神经网络权重即可完成毫秒级检索。

::: callout tip "零配置 CLI"
在任意包含 Markdown、HTML 或文本文件的目录中直接运行 `npx docmd-search ./docs`，无需云端账号、API 密钥或手动配置文件即可开箱即用。
:::

## 使用方式

`docmd-search` 既可作为独立命令行工具使用，也可作为 [docmd](https://docmd.io) 文档站点的语义搜索插件。

::: grids
    ::: grid
        ::: tile "独立 CLI" url:"./cli.md" icon:"terminal" badge:"CLI" cta:"查看 CLI"
        运行 `npx docmd-search ./docs` 索引任意文件夹并在终端中交互式检索，添加 `--ui` 即可启动本地浏览器预览界面。
        :::
    :::
    ::: grid
        ::: tile "docmd 插件" url:"./configuration.md#与-docmd-集成" icon:"puzzle" badge:"插件" cta:"配置插件"
        在 `docmd.config.json` 中设置 `"semantic": true`，每次站点构建都会自动编译离线向量索引。
        :::
    :::
:::

## 内置精选模型与自定义模型 (BYOM)

`docmd-search` (`v0.2.1`) 内置两款 Int8 量化 (`q8`) ONNX 模型，同时支持任意 Hugging Face ONNX 仓库或本地模型目录:

| 选项 | 模型 ID | 大小 (`q8`) | 维度 | 适用场景 |
| :--- | :--- | :---: | :---: | :--- |
| **英文默认** | `Snowflake/snowflake-arctic-embed-xs` | `~22 MB` | 384d | 高速英文技术文档检索 |
| **多语言 + 代码** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | 多语言文档 (200+ 语言，52 种增强语言 + 代码，32k 上下文) |
| **自带模型 (BYOM)** | 任意 Hugging Face ONNX 仓库 ID 或本地路径 | 自定义 | 自动检测 | 区域或领域专用模型 (`--model` 或 `plugins.search.model`) |

旧版 `Xenova/*` 模型 (`Xenova/all-MiniLM-L6-v2`、`Xenova/paraphrase-multilingual-MiniLM-L12-v2`、`Xenova/multilingual-e5-small`、`Xenova/paraphrase-multilingual-mpnet-base-v2`) 保持完全向后兼容。

## 核心特性

::: grids
    ::: grid
        ::: tile "零网络本地模型缓存" icon:"wifi-off" badge:"离线"
        缓存在 `~/.docmd-search/models/` 的 ONNX 权重会以 `local_files_only: true` 优先直接加载，支持完全离线构建和高速 CI 缓存命中。
        :::
    :::
    ::: grid
        ::: tile "渐进式分批加载" icon:"zap" badge:"高速"
        加载完第 `000` 批索引后即可立即搜索。增量构建结合 Git 状态 (`-z`) 与文件 `mtime` 跳过未修改文件。
        :::
    :::
    ::: grid
        ::: tile "小于 3 KB 浏览器客户端" icon:"package" badge:"轻量"
        浏览器运行时经 gzip 压缩后不足 **3 KB**，采用零分配关键词与 Int8 余弦相似度主循环，不附带 WASM 或模型权重。
        :::
    :::
    ::: grid
        ::: tile "原子写入与断点续建" icon:"refresh-cw" badge:"可靠"
        `manifest.json` 采用原子写入，索引中断后可从最后完成的批次自动恢复。
        :::
    :::
:::

## 快速开始

::: tabs
::: tab "独立 CLI" icon:terminal
```bash
# 索引任意目录并启动交互式终端搜索
npx docmd-search ./docs

# 使用内置多语言 + 代码模型
npx docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX

# 使用中文或领域专用 BYOM 模型
npx docmd-search ./docs --model Xenova/bge-small-zh-v1.5

# 索引并启动本地浏览器预览
npx docmd-search ./docs --ui
```
::: /tab

::: tab "docmd 插件" icon:puzzle
```bash
npm install docmd-search
```

在 `docmd.config.json` 中启用语义搜索:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "onnx-community/granite-embedding-97m-multilingual-r2-ONNX"
    }
  }
}
```
::: /tab
::: /tabs

## 文档导航

::: grids
    ::: grid
        ::: tile "快速开始" url:"./getting-started.md" icon:"rocket" cta:"立即开始"
        安装依赖、选择内置或自定义模型并生成首个离线索引。
        :::
    :::
    ::: grid
        ::: tile "配置说明" url:"./configuration.md" icon:"settings" cta:"查看选项"
        四级配置优先级、BYOM 自定义模型、CI 缓存与 `docmd.config.json` 集成。
        :::
    :::
    ::: grid
        ::: tile "工作原理" url:"./how-it-works.md" icon:"cpu" cta:"阅读架构"
        能力优先引擎路由、标题分块、Int8 量化与混合评分机制。
        :::
    :::
    ::: grid
        ::: tile "CLI、API 与浏览器客户端" url:"./api.md" icon:"braces" cta:"查阅接口"
        查看 [CLI 参考](cli)、[程序化 API](api) 与 [浏览器客户端](browser-client)。
        :::
    :::
:::
