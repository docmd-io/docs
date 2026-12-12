---
title: "参数与字段 (Param)"
description: "使用结构化 param 容器编写 API 参数、配置选项、CLI 标志与响应字段文档。"
---

`param` 容器（及其别名 `field`、`response-field`）用于以结构化样式展示 API 参数、SDK 选项、CLI 标志和配置字段，支持状态标签、位置标签与任意深度的子对象嵌套。

::: callout info "Param 与 OpenAPI 插件的区别" icon:info
如果你需要在 Markdown 中手写 CLI 标志、SDK 参数或配置项说明，请使用 `::: param`。如果你已经维护了 OpenAPI 3.x / Swagger 规范文件，请使用 [OpenAPI 插件](/zh/plugins/openapi)（`::: openapi ./spec.yaml /:::`）自动生成完整接口文档与交互式 API 控制台。
:::

## 支持的属性

| 属性 / 别名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `name` | 第 1 位置参数 | 粗体等宽字体显示的属性名。 |
| `type` | 第 2 位置参数 | 数据类型胶囊（`string`、`number`、`boolean`、`object`、`string[]` 等）。 |
| `in` | 无 | 可选位置标签（`path`、`query`、`header`、`body`、`cookie`）。 |
| `required` / `optional` / `deprecated` | 关闭 | 语义化状态徽章（必填红、可选灰、废弃琥珀）。 |
| `default` | 无 | 浅色默认值标签（例如 `default="5000"`）。 |
| `::: field` / `::: response-field` | 别名 | 与 `::: param` 语法完全一致，适用于配置字段和响应体。 |

## 实时示例

### 请求参数（请求头、查询参数、嵌套对象与已废弃参数）

::: param name="Authorization" type="string" required in="header"
格式为 `Bearer <token>` 的 API 访问令牌。
:::

::: param limit number optional in="query" default="25"
每页返回的最大记录数（`1` 到 `100`）。
:::

::: param name="options" type="object" optional
可选的请求行为覆盖项。

::: param name="timeoutMs" type="number" optional default="5000"
中止请求前的最大等待毫秒数。
:::

::: param name="retries" type="integer" optional default="2"
遇到 `5xx` 响应时的自动重试次数。
:::
:::

::: param name="legacyMode" type="boolean" deprecated default="false"
仅为兼容 v0.9 客户端保留，请迁移至 `options.mode`。
:::

### 响应字段（`::: response-field` 与 `::: field`）

::: response-field name="status" type="string"
任务被接收后返回 `"ok"`。
:::

::: field name="jobId" type="string"
用于通过 `GET /jobs/{jobId}` 查询构建进度的唯一 UUID。
:::
