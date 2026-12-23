---
title: "重定向与 404 页面"
description: "无需后端服务器，在 docmd.config.json 中配置静态 HTML 重定向与品牌化自定义 404 错误页面。"
---

静态托管环境通常缺乏动态服务端路由引擎（如 Nginx 重写规则）。`docmd` 会自动生成原生 HTML 兜底文件，稳妥处理 URL 重定向与自定义错误页状态。

## 无服务器 HTML 重定向

在 `redirects` 对象中声明路径映射，即可将旧 URL 流量无缝转发至新文档地址：

```json "docmd.config.json"
{
  "redirects": {
    "/setup": "/getting-started/installation", 
    "/v1/api": "/api-reference"                  
  }
}
```

### 技术实现机制

声明重定向映射后，编译器会在对应的旧路径下生成一个包含 `<meta http-equiv="refresh">` 标签的 `index.html` 文件：

1. **即时用户跳转**：读者访问旧地址后会立即跳转至新目标路由。
2. **保留 SEO 权重**：搜索引擎能够识别 meta refresh 跳转意图，延续外链权重与索引权威度。
3. **保留统计追踪**：客户端统计脚本可在跳转触发前正常记录来访页面浏览量。

## 自定义品牌化 404 错误页

当访客请求不存在的 URL 路径时，静态托管平台会自动返回根目录下的 `404.html`。`docmd` 默认编译一份完整的自定义 `404.html`，继承站点的品牌样式、侧边栏导航和 SPA 运行时。

### 自定义 404 错误文案

在 `docmd.config.json` 中自定义 404 页面的标题和正文提示：

```json "docmd.config.json"
{
  "notFound": {
    "title": "404: Page Not Found",
    "content": "We couldn't locate the requested page. Use the sidebar navigation to return to active documentation."
  }
}
```

::: callout tip "在本地测试错误页面" icon:lightbulb
`docmd` 本地开发服务器在遇到不存在的文件路由时，会自动展示你的自定义 404 页面。
:::
