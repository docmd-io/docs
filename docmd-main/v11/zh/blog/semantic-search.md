---
title: "在 GitHub Pages 上发布离线多语言向量搜索"
description: "将 MiniSearch 关键词检索与紧凑的 q8 ONNX 嵌入模型（22 MB Arctic-XS 与 93 MB Granite Multilingual）及零网络 CI 缓存结合使用。"
layout: article
date: "2026-12-20"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["搜索", "性能"]
cover: "/assets/images/blog/semantic-search.webp"
backLabel: "返回博客"
---

当读者已经知道确切的 CLI 参数或函数名时，关键词搜索表现极佳。但当读者输入 *"如何阻止爬虫收录草稿页面"*，而你的文档里把这个功能叫做 `noindex` 和 `aiBots` 时，纯关键词匹配就会束手无策。离线向量搜索完美填补了这层语义鸿沟，而且无需 Algolia、托管向量数据库或持续的 API 费用。

## 在两个精选模型之间做选择

`docmd-search@0.2.1` 将默认嵌入模型精简为两款专为静态 CI 运行器优化的现代 `q8` 量化 ONNX 模型：

| 模型 ID | 体积 | 语言覆盖 | 最佳适用场景 |
| :--- | :---: | :--- | :--- |
| `Snowflake/snowflake-arctic-embed-xs` | 约 22 MB | 英语 | 英文技术文档与高速 GitHub Actions 构建 |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | 约 93 MB | 200+ 种语言与代码 | 多语言工作区（`en`、`de`、`es`、`zh`、`ja`） |

在 `docmd.config.json` 中启用语义搜索：

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "Snowflake/snowflake-arctic-embed-xs"
    }
  }
}
```

如果你的业务有专属领域术语或特定区域语言模型，也可以直接将任意 Hugging Face ONNX 仓库 ID（`org/model-name`）或本地目录路径（`./models/custom-embedder`）传给 `model`。构建时会自动探测输出向量维度。

## 避免在 CI 中重复下载模型

使用构建期嵌入模型最常见的痛点，是每次 Pull Request 都重新拉取模型权重。`docmd` 通过两层机制彻底解决了这个问题：

1. **零网络本地优先加载**：模型一旦下载到 `~/.docmd-search/models`，`docmd-search` 会优先检测本地文件并零请求加载（Arctic-XS 热加载仅需约 108 毫秒，无需向 Hugging Face 发起任何 HTTP 请求）。
2. **增量索引缓存**：分段向量与页面指纹持久化在 `.docmd/` 目录中，修改单篇 Markdown 页面时仅会重新计算该页面的向量嵌入。

在 `.github/workflows/docs.yml` 中同时缓存这两个目录：

```yaml ".github/workflows/docs.yml"
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-search-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-search-${{ runner.os }}-
```

当两处缓存均命中时，GitHub Actions 上的语义搜索构建速度几乎与纯关键词构建相当，同时部署产物依然保持 100% 纯静态。

## 延伸阅读

- [搜索插件参考](../plugins/search.md)
- [docmd-search 库文档](/search/)
- [GitHub Action 部署](../deployment/github-action.md)
