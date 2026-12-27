---
title: "快速开始"
description: "安装 docmd-assistant，选择直连模式 (aiplug 0.3.2) 或 Cloud Relay，配置 thinking 思考控制并运行首个流式对话轮次。"
---

安装 `docmd-assistant`，两分钟内通过多厂商直连或免密钥 Cloud Relay 构建首个基于文档检索增强 (RAG) 的对话轮次。

## 系统要求

::: callout info "前置条件"
- **Node.js 20.0.0+**
- 现代浏览器 (Chrome、Firefox、Safari、Edge) 用于浏览器端 Cloud Relay 调用
- 支持 macOS、Linux 与 Windows
:::

## 安装方式

::: tabs
::: tab "npm" icon:package
```bash
npm install docmd-assistant
```
::: /tab

::: tab "pnpm" icon:zap
```bash
pnpm add docmd-assistant
```
::: /tab

::: tab "yarn" icon:box
```bash
yarn add docmd-assistant
```
::: /tab
::: /tabs

## 初始化引擎

::: steps

### 第 1 步: 创建引擎实例

```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: '你是该文档站点的技术专家助手。'
});
```

### 第 2 步: 发送消息或流式输出

```typescript
const response = await assistant.sendMessageStream(
  '如何配置离线语义搜索？',
  {
    onStatus: (status) => console.log(`[状态] ${status.text}`),
    onChunk: (delta) => process.stdout.write(delta),
    onFinish: (final) => console.log('\n消耗 Token:', final.usage?.totalTokens)
  }
);
```

### 第 3 步: 检查用量与历史记录

借助 `aiplug@0.3.2`，OpenAI 流式响应末尾 `choices: []` 的用量帧会被完整保留，`response.usage` 准确可靠:

```typescript
console.log('回复内容:', response.message);
console.log('历史条数:', response.history.length);
console.log('Token 用量:', response.usage);
```

:::

## 连接模式

::: grids
    ::: grid
        ::: tile "直连模式 (aiplug 0.3.2)" icon:"zap" badge:"服务端 / 本地"
        传入 `apiKey` (或本地 `provider: 'ollama'`) 即可直连 OpenAI、Anthropic、Gemini、CoreWeave Serverless Inference (`coreweave`)、Groq、DeepSeek 等 434+ 官方厂商。
        :::
    :::
    ::: grid
        ::: tile "Cloud Relay 模式" icon:"cloud" badge:"静态站点"
        传入 `relayUrl` (`https://api.docmd.io/v1/ai/chat`) 和来自 [cloud.docmd.io](https://cloud.docmd.io) 的 `projectId`，将加密 BYOK 密钥完全隔离在服务端。
        :::
    :::
:::

### CoreWeave Serverless Inference 示例

在 `v0.1.26` (`aiplug@0.3.2`) 中，可直接通过 `provider: 'coreweave'` 调用 CoreWeave Serverless Inference (同时向后兼容 `wandb` 与 `weights-and-biases` 别名):

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'coreweave',
  model: 'meta-llama/Llama-3.3-70B-Instruct',
  apiKey: process.env.COREWEAVE_API_KEY
});
```

## 下一步

::: grids
    ::: grid
        ::: tile "引擎架构" url:"./how-it-works.md" icon:"cpu" cta:"阅读架构"
        了解多轮工具执行循环、事件总线与 Cloud Relay 协议。
        :::
    :::
    ::: grid
        ::: tile "配置说明" url:"./configuration.md" icon:"settings" cta:"查看配置"
        配置 `thinking`、`fetchExternalUrls` 与生命周期钩子。
        :::
    :::
    ::: grid
        ::: tile "工具系统" url:"./tools.md" icon:"wrench" cta:"配置工具"
        内置文档工具、SSRF 安全防护与自定义工具注册。
        :::
    :::
:::
