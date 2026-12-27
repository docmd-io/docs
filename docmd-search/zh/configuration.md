---
title: "配置说明"
description: "通过默认值、全局配置、项目配置、CLI 参数、BYOM 自定义模型、CI 缓存与 docmd.config.json 配置 docmd-search。"
---

`docmd-search` 采用四级配置解析体系，按优先级从低到高自动合并。

## 配置优先级

1. **内置默认值**: `DEFAULT_CONFIG` 默认参数。
2. **全局配置** (`~/.docmd-search/config.json`): 向导或 `--settings` 保存的全局模型偏好。
3. **项目配置** (`_docmd-search/config.json`): 仓库级自定义配置。
4. **CLI 参数 / 编程覆盖**: 通过 `--model` 或 `indexDirectory()` 传入的运行时覆盖项。

## 默认配置结构

```json
{
  "model": "Snowflake/snowflake-arctic-embed-xs",
  "chunkSize": 256,
  "chunkOverlap": 32,
  "include": ["**/*.md", "**/*.txt", "**/*.html"],
  "exclude": [
    "**/node_modules/**",
    "**/dist/**",
    "**/build/**",
    "**/site/**",
    "**/.git/**",
    "**/_docmd-search/**",
    "**/.cache/**",
    "**/.next/**",
    "**/.nuxt/**",
    "**/coverage/**",
    "**/.svn/**",
    "**/.hg/**",
    "**/vendor/**"
  ],
  "outDir": "_docmd-search",
  "incremental": true,
  "topK": 10
}
```

## 配置项一览

| 配置项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | 内置模型 ID、兼容旧模型 ID、Hugging Face ONNX 仓库 ID 或本地模型目录 |
| `chunkSize` | `number` | `256` | 每个分块的最大 token 数 |
| `chunkOverlap` | `number` | `32` | 相邻分块之间的重叠 token 数 |
| `include` | `string[]` | `["**/*.md", "**/*.txt", "**/*.html"]` | 包含的文件 glob 模式 |
| `exclude` | `string[]` | *(见上方默认结构)* | 排除的文件与目录 glob 模式 |
| `outDir` | `string` | `"_docmd-search"` | 相对于项目根目录的索引输出目录 |
| `incremental` | `boolean` | `true` | 基于 Git 与 `mtime` 跳过未修改文件 |
| `topK` | `number` | `10` | 每次查询返回的最大结果数 |

## 内置模型、BYOM 与向后兼容

所有模型默认以 **Int8 量化 (`q8`)** 形式加载:

| 模型 ID | 大小 (`q8`) | 维度 | 池化方式 | 适用场景 |
| :--- | :---: | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *(默认)* | `~22 MB` | 384d | `cls` | 英文技术文档高速检索 |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | `cls` | 多语言文档 (200+ 语言，52 种增强 + 代码，32k 上下文) |

### 自定义模型 (BYOM)

`getModelProfile()` 支持任意有效的 Hugging Face ONNX 仓库 ID (`org/model-name`) 或本地路径 (`./`、`../`、`/...`)。运行时会自动检测向量输出维度，切换模型时会自动执行全量重建。

```bash
docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX
docmd-search ./docs --model Xenova/bge-small-zh-v1.5
docmd-search ./docs --model ./models/custom-embedder
```

### 旧模型向后兼容

原有配置中使用的 `Xenova/all-MiniLM-L6-v2`、`Xenova/paraphrase-multilingual-MiniLM-L12-v2`、`Xenova/multilingual-e5-small` 与 `Xenova/paraphrase-multilingual-mpnet-base-v2` 均保留在 `LEGACY_MODEL_PROFILES` 中，无需改动即可继续使用。

## 与 docmd 集成

在 `docmd.config.json` 的 `plugins.search` 下启用语义搜索:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "onnx-community/granite-embedding-97m-multilingual-r2-ONNX",
      "chunkSize": 512,
      "chunkOverlap": 64
    }
  }
}
```

### 托管预构建索引

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "indexDir": "_docmd-search"
    }
  }
}
```

## 在 CI 中缓存模型

在 GitHub Actions 中同时缓存 `.docmd` 与 `~/.docmd-search/models`，即可在后续构建中实现零网络本地加载:

```yaml ".github/workflows/deploy.yml"
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-search-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-search-${{ runner.os }}-
```
