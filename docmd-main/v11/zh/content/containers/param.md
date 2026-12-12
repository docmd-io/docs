---
title: "参数与字段 (Param)"
description: "使用结构化 param 容器清晰记录 API 参数、配置项、CLI 标志和响应字段。"
---

`param` 容器（及别名 `field`、`response-field`）用于渲染结构化的 API 参数、SDK 选项、CLI 标志和配置字段，支持丰富的 Markdown 描述以及嵌套子字段。

## 容器语法

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
通过 `Authorization: Bearer` 请求头传入的项目认证密钥。
:::
```

## 支持的属性

| 属性 | 说明 |
| :--- | :--- |
| `name` | 等宽字体显示的属性名（第 1 个位置参数）。 |
| `type` | 类型标签，如 `string`、`number`、`boolean`、`object`（第 2 个位置参数）。 |
| `in` | 可选位置标签（`path`、`query`、`header`、`body`、`cookie`）。 |
| `required` / `optional` / `deprecated` | 语义化状态徽章。 |
| `default` | 默认值标签。 |
| 别名 | `::: field` 与 `::: response-field`。 |

## 实时示例

::: param name="apiKey" type="string" required in="header" default="env.DOCMD_KEY"
项目 API 密钥，通过 `Authorization: Bearer` 请求头发送。
:::

::: param name="options" type="object" optional
可选的请求配置对象。

::: param name="timeoutMs" type="number" optional default="5000"
请求超时时间（毫秒）。
:::
:::
