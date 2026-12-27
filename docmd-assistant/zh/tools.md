---
title: "工具系统"
description: "创建自定义工具并使用经过同源导航、协议相对 URL 校验与 SSRF 防护加固的 docmd-assistant 标准文档工具。"
---

`docmd-assistant` 提供可扩展的工具执行体系，使模型能够检索文档索引、读取完整页面、执行同源页面跳转、复制代码片段或调用应用内自定义逻辑。

## 定义自定义工具

```typescript
import type { AssistantTool } from 'docmd-assistant';

const statusTool: AssistantTool = {
  name: 'get_service_status',
  description: '查询指定 API 区域的实时服务状态。',
  parameters: {
    type: 'object',
    properties: {
      region: { type: 'string', enum: ['eu-west', 'us-east', 'ap-south'] }
    },
    required: ['region']
  },
  execute: async ({ region }) => {
    const res = await fetch(`/api/status/${encodeURIComponent(region)}`);
    return await res.json();
  }
};
```

## 标准文档工具

`createStandardTools(customSearch?, customReader?)` 预置四个常用文档工具:

| 工具名 | 参数 | 说明 |
| :--- | :--- | :--- |
| `search_documentation` | `{ query, version?, project? }` | 查询文档搜索索引 (支持版本与项目过滤)，未提供回调时回退到 DOM 标题扫描 |
| `read_documentation_page` | `{ path }` | 抓取并提取同源页面或显式开启的公开外部 URL 为结构化 Markdown |
| `navigate_to_page` | `{ path }` | 跳转到经校验的同源路由或平滑滚动至页面 `#anchor` |
| `copy_code_snippet` | `{ code }` | 直接将代码复制到用户剪贴板 |

## 内置工具安全防护

- **同源导航守卫 (`resolveSafeSameOriginUrl`)**: 仅放行同源 HTTP(S) 路径与 `#anchor`，拦截 `javascript:`、`data:`、`vbscript:`、`//evil.com` 及跨源重定向。
- **协议相对 URL 防护 (`//host`)**: 从 `v0.1.23` 起，`read_documentation_page` 在调用 `customReader` 之前先基于 `window.location.origin` 解析路径。
- **SSRF 拦截 (`isPrivateOrMetadataHost`)**: 即使开启 `fetchExternalUrls: true`，也会阻断 `localhost`、RFC1918 内网、CGNAT、链路本地、IPv6 ULA 及云元数据端点 (`169.254.169.254`、`metadata.google.internal`)。
