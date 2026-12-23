---
title: "站内搜索插件"
description: "默认提供基于 MiniSearch 的离线关键词检索，并支持由 docmd-search 驱动的按需 Int8 本地向量语义搜索。"
type: plugin
---

::: tag "内置" color:"success" /::: `@docmd/plugin-search` 使用 [MiniSearch](https://github.com/lucaong/minisearch) 在零后端基础设施的情况下编译压缩后的离线关键词索引（`search-index.json`），同时支持由 [`docmd-search`](/search/) 驱动的按需离线 Int8 向量语义搜索。

![离线关键词与向量语义搜索示意图](/assets/images/blog/semantic-search.webp){.size-large .align-centre}

## 快速配置

所有站点默认都会启用关键词搜索。若希望同时开启本地语义向量搜索，只需在 `docmd.config.json` 中设置 `semantic: true`：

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

开启 `semantic: true` 后，如果缺少 `docmd-search` 及其 ONNX 依赖，`docmd` 会自动安装；若运行环境无法加载向量嵌入模型，则会自动平滑回退到关键词搜索。

## 选项参考

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | 启用或禁用搜索索引生成。 |
| `semantic` | `boolean` | `false` | 通过 `docmd-search` 启用离线 Int8 向量语义索引。 |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | 精选 Hugging Face 模型 ID 或自定义的 BYOM 仓库/本地路径。 |
| `include` / `exclude` | `string[]` | 全部页面 | 使用 Glob 模式筛选需要编入索引的页面。 |
| `chunkSize` | `number` | `512` | 语义索引分块的最大 Token 长度。 |
| `chunkOverlap` | `number` | `64` | 相邻语义分块之间的重叠 Token 数。 |

## 关键词搜索特性

- **客户端懒加载**：压缩后的 MiniSearch 运行时（原始体积约 `17.9 KB`）与 `search-index.json` 仅在读者打开搜索弹窗（<kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd>）时才会加载。
- **深层标题锚点跳转**：标题权重最高，其次是 `H2`/`H3` 标题和正文内容，支持模糊拼写容错并可直接定位至对应章节。
- **零遥测上报**：所有搜索查询完全在本地浏览器中执行。

## 精选语义模型与自定义模型（BYOM）

`docmd-search@0.2.1` 内置推荐两个针对静态托管与 CI 运行环境优化的 `q8` 量化模型，同时完全兼容旧版 `Xenova/*` 模型：

| 模型 ID | 体积（`q8`） | 向量维度 | 适用场景 |
| :--- | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *（默认）* | ~22 MB | 384d | 高速英文技术文档 |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | ~93 MB | 384d | 多语言站点（200+ 种语言与代码，32k 上下文） |

### 自带模型（BYOM）

向 `plugins.search.model` 传入任意 Hugging Face ONNX 仓库 ID（`org/model-name`）或本地目录路径（`./models/my-embedder`），构建时将自动识别输出向量维度。

## CI 中的本地优先缓存

嵌入模型只需下载一次到 `~/.docmd-search/models`，后续构建无需发起网络请求。增量语义索引缓存在 `.docmd/` 目录内。在 GitHub Actions 中同时缓存这两个路径可显著加快 CI 构建速度：

```yaml
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-cache-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-cache-${{ runner.os }}-
```

## 排除特定页面

在任意页面的 YAML frontmatter 中添加 `noindex: true`，即可将该页面同时从关键词和语义搜索索引中排除。

## 相关内容

::: grids
    ::: grid
        ::: tile "docmd-search 库" url:"/search/" icon:"search" description:"完整 API、量化性能基准与自定义模型指南。" /:::
    :::
    ::: grid
        ::: tile "GitHub Action 部署" url:"../deployment/github-action.md" icon:"upload-cloud" description:"配置 CI 缓存以加速增量构建与语义模型加载。" /:::
    :::
:::
