---
title: "Cloud Relay"
description: "通过顶层 cloud 配置与自有密钥（BYOK）凭据，将静态文档站点接入 Cloud Relay。"
type: guide
---

顶层 `cloud` 配置可将你的静态 `docmd` 站点连接至 **[Cloud Relay](https://cloud.docmd.io)**，无需部署或维护任何后端服务器，即可为读者提供基于文档内容的 AI 助手。你的 AI 服务商 API 密钥在 Cloud Relay 中加密存储（BYOK），并受限于你所配置的允许来源域名，绝不会暴露在客户端打包产物中。

![Cloud Relay AI 助手架构图](/assets/images/blog/ai-assistant-setup.webp){.size-large .align-centre}

## 最小化配置

在 [cloud.docmd.io](https://cloud.docmd.io) 中创建一个项目，添加你的 AI 服务商密钥（支持 OpenAI、Anthropic、Google Gemini、Groq、OpenRouter 或 `aiplug` 支持的任意服务商），然后将项目 ID 粘贴到 `docmd.config.json`：

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

配置 `cloud.projectId` 与 `cloud.assistant` 后，`docmd` 会自动激活 `@docmd/plugin-ai`，并将查询结合站点搜索索引中的上下文路由至 `https://api.docmd.io/v1/ai/chat`。

::: callout tip "按需加载资源" icon:sparkles
如果 `cloud.assistant` 为 `false`（默认值）且未配置 `plugins.ai`，`docmd` 不会向构建产物输出任何 AI 助手脚本或样式表。
:::

## 配置选项

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `cloud.projectId` | `string` | `""` | 由 [cloud.docmd.io](https://cloud.docmd.io) 分配的项目标识符（旧版别名 `siteId`）。 |
| `cloud.assistant` | `boolean \| object` | `false` | 设为 `true` 使用默认配置，或传入对象以自定义提示词、位置、思考模式或接口端点。 |
| `cloud.assistant.thinking` | `boolean \| string` | `false` | 控制模型的推理/思考令牌。默认关闭（`false`）以确保快速响应；设为 `true` 或 `"low" \| "medium" \| "high"` 可显式启用。 |
| `cloud.assistant.endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | 覆写中继 URL，用于通过自定义代理或自托管服务器转发请求。 |
| `cloud.assistant.greeting` | `string` | 默认欢迎语 | 在助手对话卡片中展示的开场白。 |
| `cloud.assistant.placeholder` | `string` | 默认占位符 | 输入框占位提示文本。 |
| `cloud.assistant.suggestions` | `string[]` | `[]` | 在发送首条消息前展示的快捷提问推荐芯片。 |
| `cloud.assistant.systemPrompt` | `string` | 内置文档约束提示词 | 追加到助手系统提示词中的自定义指令。 |
| `cloud.assistant.position` | `string` | `"bottom-center"` | 未停靠在 Default 模板右侧目录栏时，悬浮触发按钮的摆放位置（`"bottom-center"`、`"bottom-right"`、`"bottom-left"`）。 |

## 自定义助手行为

向 `cloud.assistant` 传入配置对象，即可自定义推荐提问、为推理模型开启思考模式或调整交互文案：

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "关于我们的 API 或 SDK，欢迎随时提问。",
      "suggestions": [
        "如何对 API 请求进行身份认证？",
        "展示一个 Webhook 验签示例"
      ]
    }
  }
}
```

## 来源域名管控与数据分析

在 Cloud Relay 控制台中，每个项目均支持：

- **限制允许域名**：仅接受来自白名单域名（以及本地开发期间的 localhost）的请求。
- **查看统一数据分析**：在多达 5 个免费工作区内查看总查询量、平均延迟、提问最频繁的文档页面以及按项目标记的查询日志。
- **测试服务商连接**：上线前直接在项目的 Configuration 标签页中验证 BYOK API 密钥与所选模型是否畅通。

## 相关内容

::: grids
    ::: grid
        ::: tile "AI 助手插件" url:"../plugins/ai.md" icon:"sparkles" description:"完整选项参考、自托管 BYOK 服务搭建与检索管线说明。" /:::
    :::
    ::: grid
        ::: tile "aiplug 服务商库" url:"/aiplug/" icon:"plug" description:"浏览 Cloud Relay 支持的全部 434+ 个官方 AI 服务商。" /:::
    :::
    ::: grid
        ::: tile "Cloud Relay 控制台" url:"https://cloud.docmd.io" icon:"external-link" description:"免费创建项目、绑定自有密钥并查看访问分析。" /:::
    :::
:::
