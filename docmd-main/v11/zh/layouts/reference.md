---
title: "参考布局"
description: "将文档页面扩展为宽屏双栏画布，适配 OpenAPI 交互式调试台、SDK 方法和参数表格。"
type: guide
---

设置 `layout: reference`（或别名 `layout: api` / `layout: api-reference`）可以加宽正文画布并隐藏窄幅的右侧目录栏，为 OpenAPI 请求构造器、Schema 结构树以及并排代码块提供充足的横向空间。

## 启用参考布局

```yaml
---
title: "Users API"
description: "Create, retrieve, update, and delete user accounts."
layout: reference
---
```

::: callout tip "自动识别 OpenAPI 页面" icon:sparkles
任何包含 `::: openapi` 容器或 `openapi` 代码块的页面都会自动启用 `layout: reference`，除非你显式设置了 `layout: doc`。
:::

## HTTP 方法导航徽章

将 `layout: reference` 页面与 `navigation.json` 中的 `badge` 标签配合使用，让读者在侧边栏中即可一目了然地浏览接口端点：

```json "navigation.json"
{
  "title": "Users API",
  "children": [
    { "title": "List Users", "path": "/api/list-users", "badge": "GET" },
    { "title": "Create User", "path": "/api/create-user", "badge": "POST" },
    { "title": "Update User", "path": "/api/update-user", "badge": "PATCH" },
    { "title": "Delete User", "path": "/api/delete-user", "badge": "DELETE" }
  ]
}
```

各类方法标签（`GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`WS`、`SSE`）在所有模板中都会自动应用语义化配色。

## 编写手动 SDK 与 GraphQL 参考文档

在没有 OpenAPI 文件的情况下编写 SDK 方法或 GraphQL 操作文档时，可以将 `layout: reference` 与 `::: param` 参数块及同步切换的 `::: code-group` 请求示例组合使用：

```markdown
::: param limit integer optional default:"20" in:"query"
每页返回的最大记录数（`1` 到 `100`）。
:::

::: code-group
```bash [cURL]
curl https://api.example.com/v1/users?limit=20
```
```typescript [TypeScript]
const users = await client.users.list({ limit: 20 });
```
:::
```

## 相关内容

::: grids
    ::: grid
        ::: tile "OpenAPI 插件" url:"../plugins/openapi.md" icon:"webhook" description:"渲染 OpenAPI 3.x 规范并提供交互式 Try It 调试台。" /:::
    :::
    ::: grid
        ::: tile "参数与字段" url:"../content/containers/param.md" icon:"list-tree" description:"清晰地记录请求参数与响应负载。" /:::
    :::
    ::: grid
        ::: tile "代码组" url:"../content/containers/code-group.md" icon:"folder-code" description:"创建可同步切换的多语言请求示例。" /:::
    :::
:::
