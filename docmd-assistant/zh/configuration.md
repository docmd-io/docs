---
title: "配置说明"
description: "docmd-assistant 完整 AssistantOptions 参考：厂商路由、跨厂商 thinking 思考控制、Cloud Relay、外部 URL 安全策略与生命周期钩子。"
---

`docmd-assistant` 通过 `AssistantOptions` 对象进行初始化配置，所有选项均可随时调用 `updateOptions()` 或在单轮对话中动态覆盖。

## 参数详解

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `provider` | `string` | 动态 | `aiplug@0.3.2` 目标厂商 ID (如 `'openai'`、`'anthropic'`、`'gemini'`、`'coreweave'`、`'deepseek'`、`'groq'`、`'minimax'`、`'ollama'`) |
| `model` | `string` | 动态 | 目标模型标识 (如 `'gpt-4o-mini'`、`'claude-3-5-haiku-20241022'`) |
| `apiKey` | `string` | `undefined` | 通过 `aiplug` 直连厂商的 API 密钥 |
| `baseURL` | `string` | `undefined` | 自定义 OpenAI 兼容网关地址 |
| `relayUrl` | `string` | `undefined` | 用于无密钥静态站点转发的 Cloud Relay 地址 |
| `endpoint` | `string` | `'https://api.docmd.io/v1/ai/chat'` | `relayUrl` 的别名 |
| `projectId` | `string` | `undefined` | Cloud Relay 项目或站点标识 |
| `systemPrompt` | `string` | 内置提示词 | 定义助手角色、检索策略与引用格式的系统提示词 |
| `history` | `ChatMessage[]` | `[]` | 初始对话历史 |
| `tools` | `AssistantTool[]` | `[]` | 初始化时注册的工具列表 |
| `temperature` | `number` | 厂商默认 | 采样温度 (`0.0` 到 `1.0`) |
| `maxTokens` | `number` | 厂商默认 | 单轮最大输出 token 数 |
| `thinking` | `boolean \| string` | `false` | 跨厂商思考/推理控制 (`false`、`true`、`'none'`、`'minimal'`、`'low'`、`'medium'`、`'high'`) |
| `reasoning` | `boolean \| string` | `false` | `thinking` 的别名 |
| `headers` | `Record<string, string>` | `{}` | 附加到 Relay 请求的自定义 HTTP 请求头 |
| `contextWindow` | `number` | `0` (不限制) | 每轮传递给模型的文档上下文最大字符数 |
| `fetchExternalUrls` | `boolean` | `false` | 允许 `read_documentation_page` 读取公开外部 HTTP/HTTPS 链接 (始终受 SSRF 防护约束) |
| `formatToolResult` | `function` | `undefined` | 注入上下文前格式化或精简工具输出 |
| `compactHistory` | `function` | `undefined` | 发送前压缩较早的对话轮次 |
| `transformContext` | `function` | `undefined` | 在最终组装提示词前转换检索上下文 |
| `onPayload` | `function` | `undefined` | 发送前拦截或观测外发 Relay 请求载荷 |

## 跨厂商 `thinking` 控制

从 `v0.1.25` 起，`docmd-assistant` 将 `thinking` (及别名 `reasoning`) 直接透传至 `aiplug` 与 Cloud Relay。默认关闭 (`false`)，确保普通文档问答低延迟返回。

`aiplug@0.3.2` 会将显式配置安全转换为各厂商原生参数，支持 OpenAI (`reasoning_effort`)、Anthropic (`thinking`)、Google Gemini 2.5+ (`generationConfig.thinkingConfig`)、DashScope/Qwen3 (`enable_thinking`)、Ollama (`think`)、MiniMax (`thinking`) 与 AWS Bedrock Converse。

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'o3-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: 'medium'
});
```

## 外部 URL 读取 (`fetchExternalUrls`)

默认值为 `false`。即使显式启用 `fetchExternalUrls: true`，引擎仍会严格拦截私有 RFC1918 网段、回环地址、CGNAT、链路本地地址、云元数据端点 (`169.254.169.254`) 以及协议相对 (`//host`) 绕过。

## 在 `docmd.config.json` 中集成

::: tabs
::: tab "Cloud Relay (推荐)" icon:cloud
```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false
    }
  }
}
```
::: /tab

::: tab "自托管 BYOK 服务" icon:server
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
::: /tab
::: /tabs
