---
title: "参数与字段"
description: "在 docmd 中使用结构化的 param 容器编写 API 参数、配置选项、CLI 标志及响应载荷文档。"
---

`param` 容器（及其别名 `field` 和 `response-field`）可用于为 API 接口、SDK 选项、CLI 参数以及配置 Schema 渲染结构化的属性定义。它支持富文本 Markdown 说明、状态徽章，以及用于描述嵌套子对象属性的任意层级嵌套。

::: callout info "Param 与 OpenAPI 插件的区别" icon:info
如果你需要在 Markdown 中直接编写单个 CLI 标志、SDK 选项或手写接口参数，请使用 `::: param`。如果你已经维护了 OpenAPI 3.x 或 Swagger 规范文件，则可以使用 [OpenAPI 插件](/plugins/openapi)（`::: openapi ./spec.yaml /:::`）自动生成完整的接口文档和交互式 API 调试台。
:::

## 容器语法

### 具名属性写法

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
通过 `Authorization: Bearer` 请求头传递的项目认证令牌。
:::
```

### 位置参数简写

```markdown
::: param timeoutMs number optional default="5000"
请求超时时间（毫秒）。
:::
```

## 选项与属性

| 属性 / 别名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `name` | 第 1 个位置参数 | 以粗体等宽字体渲染的属性标识符。 |
| `type` | 第 2 个位置参数 | 类型胶囊标签，例如 `string`、`number`、`boolean`、`object` 或 `string[]`。 |
| `in` | 无 | 可选的请求位置标签（`path`、`query`、`header`、`body`、`cookie`）。 |
| `required` | 关闭 | 显示红色的 **required** 必填状态徽章。 |
| `optional` | 关闭 | 显示浅灰色的 **optional** 可选状态徽章。 |
| `deprecated` | 关闭 | 显示琥珀色的 **deprecated** 已废弃警示徽章。 |
| `default` | 无 | 以浅色胶囊形式渲染默认值（例如 `default="5000"`）。 |
| `::: field` / `::: response-field` | 别名 | 语法完全一致，适合用于记录配置字段与 JSON 响应载荷。 |

## 实时示例

### 请求参数（请求头、查询参数、嵌套对象、已废弃字段）

::: param name="Authorization" type="string" required in="header"
格式为 `Bearer <token>` 的 API 身份令牌。
:::

::: param limit number optional in="query" default="25"
每页返回的最大记录条数（范围 `1` 到 `100`）。
:::

::: param name="options" type="object" optional
可选的请求行为覆盖配置。

::: param name="timeoutMs" type="number" optional default="5000"
中止请求前的最长等待时间。
:::

::: param name="retries" type="integer" optional default="2"
遇到 `5xx` 响应时的自动重试次数。
:::
:::

::: param name="legacyMode" type="boolean" deprecated default="false"
为兼容 v0.9 客户端而保留，请迁移至 `options.mode`。
:::

### 响应字段与别名

::: response-field name="status" type="string"
任务被接收后返回 `"ok"`。
:::

::: field name="jobId" type="string"
唯一 UUID，可传入 `GET /jobs/{jobId}` 查询构建进度。
:::
