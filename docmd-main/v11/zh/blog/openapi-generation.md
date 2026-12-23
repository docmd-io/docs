---
title: "基于 OpenAPI 规范构建交互式 API 参考文档"
description: "结合 layout: reference、::: openapi、同步代码块组与侧边栏 HTTP 方法徽章，发布带有 Mock 与 Live 调试台的高速双栏 API 门户。"
layout: article
date: "2026-12-15"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["API", "OpenAPI"]
cover: "/assets/images/blog/openapi-generation.webp"
backLabel: "返回博客"
---

许多文档团队把说明指南放在一个仓库里，却把 API 参考外包给独立的 Swagger 或 Redoc 托管门户，导致读者不得不在两套视觉风格和两个搜索框之间来回切换。在 `docmd` 中，你的 OpenAPI 3.x 规范可以直接与常规指南一起编译为静态 HTML，自带双栏画布和交互式 **Mock / Live API 调试台**。

## 嵌入完整规范或按单接口拆分页面

将 OpenAPI YAML 或 JSON 文件放入 `assets/` 目录，即可在页面中渲染整份规范，或为每个接口单独创建专属页面：

```markdown "docs/api/create-project.md"
---
title: "Create Project"
description: "Register a new documentation project and receive a projectId."
layout: reference
---

::: openapi ../../assets/openapi.yaml POST /v1/projects /:::
```

任何包含 `::: openapi` 的页面都会自动启用 `layout: reference`，隐藏右侧窄栏目录，让参数结构清晰展示在左侧，而联动切换的 `cURL`、`JavaScript`、`Python` 和 `Go` 请求示例固定吸顶显示在右侧。

## 在侧边栏添加彩色 HTTP 方法徽章

在 `navigation.json` 中为接口配置 `badge` 字段，让读者能够一眼扫视整个接口树：

```json "navigation.json"
{
  "title": "Projects API",
  "collapsible": true,
  "children": [
    { "title": "List Projects", "path": "/api/list-projects", "badge": "GET" },
    { "title": "Create Project", "path": "/api/create-project", "badge": "POST" },
    { "title": "Update Project", "path": "/api/update-project", "badge": "PATCH" },
    { "title": "Delete Project", "path": "/api/delete-project", "badge": "DELETE" }
  ]
}
```

`GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`WS` 和 `SSE` 徽章在 Default、Classic 与 Summer 模板中均会自动应用语义化的等宽字体配色样式。

## API 调试台的 Mock 模式与 Live 模式

吸顶在右侧的 API 调试台支持两种工作模式：

- **Mock 模式**：直接依据你的 OpenAPI `examples` 与 `schema` 定义合成逼真的 JSON 响应。即便站点 100% 纯静态部署、没有任何 CORS 或鉴权配置，读者也能在线试跑请求。
- **Live 模式**：发起真实的浏览器 `fetch()` 请求，支持自定义服务器地址、Bearer Token、路径/查询/请求头参数，并实时展示 HTTP 状态码和响应耗时。

由于 `@docmd/plugin-openapi` 会按条件动态注入样式表和调试台脚本，非 API 类型的普通指南页面不会承担任何额外的 CSS 或 JavaScript 开销。

## 延伸阅读

- [OpenAPI 插件参考](../plugins/openapi.md)
- [API 参考布局](../layouts/reference.md)
- [参数与字段容器](../content/containers/param.md)
