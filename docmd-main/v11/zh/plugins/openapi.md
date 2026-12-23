---
title: "OpenAPI 插件"
description: "在构建时直接从 OpenAPI 3.x 规范渲染静态 API 参考文档。"
---

`@docmd/plugin-openapi` 插件可以将 OpenAPI 3.x 规范文件（JSON 或 YAML）转换为结构清晰、支持全文检索的 API 参考页面。秉承 `docmd` 零多余 JS 运行时的理念，所有接口端点、参数表格和 Schema 模型都会在构建阶段直接编译为静态 HTML。

![静态 OpenAPI 编译示意图](/assets/images/blog/openapi-generation.webp){.size-large .align-centre}

## 配置选项

在 `docmd.config.json` 中配置全局 OpenAPI 渲染参数：

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `info` | `boolean` | `true` | 展示规范 `info` 区块中的 API 标题、版本与描述。 |
| `download` | `boolean` | `false` | 为原始 JSON/YAML 规范文件添加直接下载链接。 |
| `summaryOnly` | `boolean` | `false` | 仅渲染高层级的请求方法与路径摘要，不展开完整参数 Schema。 |
| `console` | `boolean` | `true` | 在每个接口旁渲染吸顶的多语言代码片段选项卡（`cURL`、`JavaScript`、`Python`、`Go`）及交互式 **Live / Mock** API 调试台（也接受别名 `tryIt`）。 |
| `allowRawHtml` | `boolean` | `false` | 允许在规范描述字符串中保留未转义的原始 HTML。 |

### 全局配置示例

```json "docmd.config.json"
{
  "plugins": {
    "openapi": {
      "info": true,
      "download": true,
      "summaryOnly": false
    }
  }
}
```

## 用法与语法

使用 `::: openapi` 容器或 `openapi` 围栏代码块嵌入完整规范，或筛选单个接口端点：

### 容器语法（完整规范或单个端点）

```markdown
<!-- 渲染完整 OpenAPI 规范 -->
::: openapi ./assets/openapi.yaml /:::

<!-- 在独立页面中仅渲染指定端点 -->
::: openapi ./assets/openapi.yaml POST /v1/users/{id} /:::
```

### 围栏代码块语法

````markdown
```openapi
assets/openapi.json
```
````

## API 参考模式与交互式调试台

包含 OpenAPI 区块的页面会自动进入 **API 参考模式**（也可以在自定义页面的 frontmatter 中设置 `layout: reference` 手动开启）。参考模式会隐藏窄幅右侧目录栏，并在 Default、Classic 和 Summer 模板中将画布扩展为双栏布局：

- **左栏**：请求方法徽章、可一键复制的端点路径、参数表格、请求体 Schema 以及可展开的响应模型。
- **右侧吸顶栏**：
  - **同步代码示例**：自动生成 `cURL`、`JavaScript`、`Python` 和 `Go` 代码片段，并通过 `localStorage` 在各端点之间同步语言偏好。
  - **交互式 API 调试台**：支持在 **Mock** 模式（直接依据 OpenAPI 的 `examples` 和 `schema` 合成逼真的 JSON 响应，静态站点可离线体验且无 CORS 问题）与 **Live** 模式（真实的浏览器 `fetch()` 请求，支持自定义服务器 URL、Bearer 令牌、路径/查询/请求头参数、JSON 请求体，并展示 HTTP 状态徽章和实测耗时）之间自由切换。

::: callout tip "按需零冗余加载资源" icon:zap
OpenAPI 样式表与交互式 API 调试台脚本**仅会**注入到实际渲染了 OpenAPI 区块的页面中。普通非 API 页面不会引入任何额外的 CSS 或 JavaScript。
:::

### 实时渲染效果

以下是 `assets/docmd-api.json` 的交互式实时渲染效果：

```openapi
assets/docmd-api.json
```

### 规范解析输出内容

插件会自动解析并渲染以下内容：

* **HTTP 方法徽章**：按语义着色的请求方法标签（`GET`、`POST`、`PUT`、`PATCH`、`DELETE`）。
* **端点路径**：高亮展示带参数的路径字符串。
* **参数表格**：包含参数名、位置（`path`、`query`、`header`、`cookie`）、数据类型、是否必填以及字段说明。
* **请求与响应模型**：结构化 Schema 表格，展示字段类型、格式、约束条件与默认值。
* **示例与负载**：支持多格式请求体与响应负载示例（`application/json`、`application/xml` 等）。
* **受限容器内滚动**：深层嵌套的 Schema 表格会在 `.oa-table-wrap` 容器内平滑横向滚动，避免撑破页面视口。
* **废弃提醒横幅**：为标记了 `deprecated: true` 的接口自动显示行内警告。

::: callout tip "零 JS 构建时编译" icon:zap
所有 OpenAPI 规范都在编译期间解析为静态 HTML，运行时无需加载庞大的前端解析库，不仅加载极快，还能被站内搜索和搜索引擎完整索引。
:::

## 技术兼容性

| 规范特性 | 兼容程度 |
| :--- | :--- |
| OpenAPI 3.x (JSON) | 原生支持 |
| OpenAPI 3.x (YAML) | 支持（依赖 `js-yaml`） |
| Swagger 2.0 | 旧版格式（请在构建前转换为 OpenAPI 3.x） |
| 请求与响应示例 | 完整支持（单示例与多示例映射） |
| 内部 `$ref` Schema | 完整解析 |
| 多态 `oneOf` / `anyOf` | 渲染为联合类型 |
| 废弃接口操作 | 原生行内展示 |
