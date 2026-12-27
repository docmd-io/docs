---
title: "快速开始"
description: "安装 docmd-search，选择内置或自定义 ONNX 嵌入模型，并离线索引文档目录。"
---

安装 `docmd-search`，选择 Int8 量化嵌入模型，无需任何 API 密钥或云服务，一分钟内即可为文档生成离线混合搜索索引。

## 系统要求

::: callout info "前置条件"
- **Node.js 20.0.0+**
- 英文默认模型 (`Snowflake/snowflake-arctic-embed-xs`，约 `22 MB`) 需约 50 MB 磁盘空间；多语言模型 (约 `93 MB`) 需约 150 MB 空间
- 支持 macOS、Linux 与 Windows
:::

## 安装方式

::: tabs
::: tab "项目依赖" icon:package
```bash
npm install -D docmd-search @huggingface/transformers onnxruntime-node
```

在 `package.json` 中添加脚本:

```json "package.json"
{
  "scripts": {
    "search:index": "docmd-search ./docs",
    "search:ui": "docmd-search ./docs --ui"
  }
}
```
::: /tab

::: tab "全局安装" icon:globe
```bash
npm install -g docmd-search
npm install -g @huggingface/transformers onnxruntime-node
```
::: /tab

::: tab "使用 npx 运行" icon:zap
```bash
npx docmd-search ./docs
```

请确保项目或全局环境中已安装 `@huggingface/transformers` 和 `onnxruntime-node`。
::: /tab
::: /tabs

## 首次运行

针对任意包含 Markdown、HTML 或纯文本文件的目录运行:

```bash
docmd-search ./docs
```

### 选择嵌入模型

首次运行时，交互式向导允许你在两款内置 `q8` ONNX 模型之间选择，或输入自定义 Hugging Face 仓库 ID / 本地路径:

| 模型 | 模型 ID | 维度 | 量化体积 (`q8`) | 适用场景 |
| :--- | :--- | :---: | :---: | :--- |
| **Arctic Embed XS (默认)** | `Snowflake/snowflake-arctic-embed-xs` | 384d | `~22 MB` | 快速英文技术文档 |
| **Granite 97M Multilingual R2** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | 384d | `~93 MB` | 多语言文档 (200+ 语言，52 种增强 + 代码，32k 上下文) |
| **自带模型 (BYOM)** | 任意 Hugging Face ONNX ID 或本地目录 | 自动检测 | 自定义 | 中文或领域专用模型 (如 `Xenova/bge-small-zh-v1.5`) |

::: callout warning "中文与多语言文档"
如果文档包含中文、德语或西班牙语内容，建议选择 `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` 或中文专用模型 (`Xenova/bge-small-zh-v1.5`)。默认 Arctic Embed XS 仅针对英文优化。
:::

### 零网络本地模型缓存

模型首次下载后保存在 `~/.docmd-search/models/` 并在所有本地项目间共享。从 `v0.2.1` 起，`docmd-search` 会先检查本地磁盘缓存并以 `local_files_only: true` 直接加载，零网络请求；仅在缓存缺失或不完整时回退至远程下载。

全局偏好保存在 `~/.docmd-search/config.json`。

::: callout tip "切换模型"
随时运行 `docmd-search --settings` 更改默认模型，或通过 `--model <id>` 临时指定模型。切换模型后，`docmd-search` 会自动完整重建索引，避免混用不同模型的向量。
:::

## 索引流程

1. **并行爬取**: 按 `include`/`exclude` 规则并发扫描 `.md`、`.txt`、`.html` 文件。
2. **标题分块**: 按 Markdown 标题切分内容 (默认每块 256 tokens，重叠 32 tokens)。
3. **本地嵌入**: 使用 `q8` ONNX Runtime 在本地计算向量。
4. **Int8 量化**: 将 Float32 向量量化为有符号 Int8，节省 75% 空间。
5. **向量压缩**: 大规模语料自动启用三值或乘积量化压缩。
6. **原子保存**: 将分批 `.json`/`.bin` 文件与原子写入的 `manifest.json` 输出至 `_docmd-search/`。

## 交互式搜索与 Web 预览

索引完成后自动进入终端搜索界面。如需在本地浏览器中预览:

```bash
docmd-search ./docs --ui
```

在 CI 或无头环境中可设置 `DOCMD_NO_OPEN=1` 禁止自动打开浏览器标签页。

## 下一步

::: grids
    ::: grid
        ::: tile "配置说明" url:"./configuration.md" icon:"settings" cta:"查看配置"
        自定义分块大小、BYOM 模型、CI 缓存与 `docmd.config.json`。
        :::
    :::
    ::: grid
        ::: tile "CLI 参考" url:"./cli.md" icon:"terminal" cta:"查看参数"
        完整命令行参数、环境变量与退出码说明。
        :::
    :::
    ::: grid
        ::: tile "程序化 API" url:"./api.md" icon:"braces" cta:"Node.js 接口"
        在构建脚本和 CI 流水线中直接调用索引与读写接口。
        :::
    :::
:::
