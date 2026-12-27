---
title: "docmd-assistant"
description: "基于 aiplug 0.3.2 的无头 RAG AI 助手引擎，支持跨厂商 thinking 思考模式控制、可扩展工具执行、SSRF 防护与 Cloud Relay。"
---

`docmd-assistant` 是一款面向文档站点、Web 应用与开发者平台的无头 (UI 无关) RAG AI 助手引擎。底层由 `aiplug@0.3.2` 多厂商运行时驱动 (涵盖 OpenAI、Anthropic、Gemini、CoreWeave Serverless Inference、Groq、DeepSeek、Ollama 等 434+ 官方云端与本地模型厂商)，提供对话状态管理、流式工具调用、跨厂商 `thinking` 控制与安全 Cloud Relay 路由，不绑定任何前端框架或特定后端。

::: callout info "纯粹的无头逻辑引擎"
`docmd-assistant` 不包含任何界面组件或前端框架依赖。它专注处理对话轮次、流式增量输出、工具调度与安全校验，将界面渲染完全留给你的应用或 `@docmd/plugin-ai`。
:::

## 核心特性

::: grids
    ::: grid
        ::: tile "434+ 官方厂商 (aiplug 0.3.2)" icon:"cpu" badge:"多厂商"
        直连 OpenAI、Anthropic、Google Gemini、CoreWeave Serverless Inference (`coreweave`)、Groq、DeepSeek、MiniMax、Bedrock 与 Ollama，完整保留 OpenAI 流式尾部用量帧并支持多行 SSE 重组。
        :::
    :::
    ::: grid
        ::: tile "跨厂商 Thinking 思考控制" icon:"brain" badge:"快速默认"
        通过 `thinking: false | true | 'none' | 'minimal' | 'low' | 'medium' | 'high'` 统一控制推理深度。默认为 `false`，保证文档问答快速响应。
        :::
    :::
    ::: grid
        ::: tile "安全加固的工具系统" icon:"shield-check" badge:"安全"
        内置文档工具强制同源导航、阻断协议相对 URL (`//host`) 绕过、拦截回环/内网/云元数据 SSRF 地址，并自动脱敏日志中的 Bearer Token。
        :::
    :::
    ::: grid
        ::: tile "直连与 Cloud Relay 双模式" icon:"cloud" badge:"灵活"
        既可在服务端或本地使用 **直连模式**，也可在静态站点中通过 **Cloud Relay** (`cloud.docmd.io`) 安全托管加密 BYOK 密钥，密钥永不暴露在浏览器端。
        :::
    :::
:::

## 快速开始

::: tabs
::: tab "直连模式 (aiplug)" icon:zap
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: '你是一名专业的技术文档助手。'
});

const res = await assistant.sendMessage('如何配置语义搜索？');
console.log(res.message);
```
::: /tab

::: tab "Cloud Relay 模式" icon:cloud
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  relayUrl: 'https://api.docmd.io/v1/ai/chat',
  projectId: 'docmd_your_project_id',
  thinking: false
});

const res = await assistant.sendMessage('默认预览端口是多少？');
console.log(res.message);
```
::: /tab

::: tab "docmd 站点配置" icon:puzzle
在 `docmd.config.json` 中启用静态站点内置 AI 助手:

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
::: /tabs

## 文档导航

::: grids
    ::: grid
        ::: tile "快速开始" url:"./getting-started.md" icon:"rocket" cta:"立即开始"
        安装 `docmd-assistant`，配置直连或 Cloud Relay，并运行首次流式对话。
        :::
    :::
    ::: grid
        ::: tile "引擎架构" url:"./how-it-works.md" icon:"cpu" cta:"阅读架构"
        多轮工具调用循环、事件总线、Cloud Relay 载荷与原子回滚机制。
        :::
    :::
    ::: grid
        ::: tile "配置说明" url:"./configuration.md" icon:"settings" cta:"查看选项"
        完整 `AssistantOptions` 说明、`thinking` 控制、`fetchExternalUrls` 与生命周期钩子。
        :::
    :::
    ::: grid
        ::: tile "工具系统与 API" url:"./tools.md" icon:"wrench" cta:"构建工具"
        标准文档工具、SSRF/同源防护以及完整 [程序化 API](api)。
        :::
    :::
:::
