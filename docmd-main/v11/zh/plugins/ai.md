---
title: "AI 助手插件"
description: "通过顶层 cloud（Cloud Relay）或自托管 BYOK 接口配置按需启用的 RAG 文档助手，并支持思考模式控制。"
type: plugin
---

::: tag "内置（按需启用）" color:"info" /::: `@docmd/plugin-ai`（由 [`docmd-assistant`](/assistant/) 和 [`aiplug`](/aiplug/) 驱动）可为你的文档站点接入基于检索增强生成（RAG）的智能问答助手。除非在顶层 `cloud` 或 `plugins.ai` 中显式配置，否则不会输出任何客户端资源。

## 快速配置

### 通过 Cloud Relay 接入静态站点（推荐）

在 `docmd.config.json` 中配置顶层 `cloud`，填入你在 [cloud.docmd.io](https://cloud.docmd.io) 创建的项目 ID：

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

请参阅 [Cloud Relay 配置指南](../configuration/cloud.md)，了解如何创建项目、限制允许访问的来源域名以及加密存储 BYOK 密钥。

### 自托管服务器（BYOK 环境变量）

如果使用 `docmd serve` 或 Node.js/Docker 自行托管，可在 `plugins.ai` 中指定模型提供商和模型名称，并通过服务端环境变量（`OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`GEMINI_API_KEY` 或 `AI_API_KEY`）注入 API 密钥：

```json "docmd.config.json"
{
  "plugins": {
    "ai": {
      "assistant": true,
      "provider": "openai",
      "model": "gpt-4o-mini",
      "thinking": false
    }
  }
}
```

## 选项参考

以下所有选项既可用于 `cloud.assistant`（以对象形式传入时），也可用于 `plugins.ai`：

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` / `assistant` | `boolean` | `false` | 启用 AI 助手客户端与界面。 |
| `projectId` | `string` | `""` | Cloud Relay 项目 ID（推荐写在顶层 `cloud.projectId`）。 |
| `endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | 对话 API 地址（配置了 `projectId` 时自动设置）。 |
| `thinking` | `boolean \| string` | `false` | 控制推理/思考令牌（`false`、`true`、`"none"`、`"minimal"`、`"low"`、`"medium"`、`"high"`；别名 `reasoning`）。默认关闭以保证响应速度。 |
| `provider` | `string` | `"openai"` | 自托管 `aiplug` 提供商 ID（`openai`、`anthropic`、`gemini`、`groq`、`deepseek`、`ollama` 等）。 |
| `model` | `string` | 提供商默认模型 | 目标模型标识符。 |
| `position` | `string` | `"bottom-center"` | 在无右侧目录停靠区的模板上的悬浮触发按钮位置（`"bottom-center"`、`"bottom-right"`、`"bottom-left"`）。 |
| `greeting` | `string` | 默认欢迎语 | 对话弹窗中展示的初始欢迎文案。 |
| `placeholder` | `string` | 默认占位符 | 输入框提示占位文本。 |
| `suggestions` | `string[]` | `[]` | 发送首条消息前展示的推荐问题标签。 |
| `systemPrompt` | `string` | 内置提示词 | 追加到文档问答系统提示词中的自定义指令。 |
| `contextLimit` | `number` | `5` | 每次查询提供的最大搜索片段数量。 |
| `captcha` | `boolean` | `true` | 在发送查询前启用轻量级工作量证明（PoW）防机器人保护。 |
| `rateLimit` | `object` | `{ maxRequests: 10, windowMs: 60000 }` | 单客户端滑动窗口限流配置。 |
| `fetchExternalUrls` | `boolean` | `false` | 允许抓取外部 HTTP/HTTPS 文档链接（别名 `allowExternalUrls`；使用 Cloud Relay 时受项目策略管控）。 |
| `messageActions` | `boolean` | `false` | 在助手回复上显示复制/重试操作按钮。 |

## 检索管线与历史压缩

1. **定向检索**：针对本地搜索索引执行单次 `search_documentation` 查询。
2. **权威页面读取**：通过 `read_documentation_page` 读取排名最高的文档页面，并在引用 URL 前校验链接是否存在。
3. **后台上下文压缩**：对话超过 6 轮后，系统会自动将早期消息压缩为简洁的事实摘要，确保请求保持快速且不超出负载限制。

## 安全与凭据隔离

模型提供商的 API 密钥绝不会嵌入静态 HTML 或客户端 JavaScript 构建包中。凭据仅以静态加密形式保存在 Cloud Relay 内，或存放在你自托管运行时的服务端环境变量中。

## 相关内容

::: grids
    ::: grid
        ::: tile "Cloud Relay 配置" url:"../configuration/cloud.md" icon:"cloud" description:"无需自建后端基础设施，直接为静态站点接入云端中继。" /:::
    :::
    ::: grid
        ::: tile "docmd-assistant 库" url:"/assistant/" icon:"bot" description:"独立助手运行时、工具协议与模型提供商适配器。" /:::
    :::
    ::: grid
        ::: tile "aiplug 库" url:"/aiplug/" icon:"plug" description:"浏览 docmd 支持的全部 434+ 官方 AI 提供商。" /:::
    :::
:::
