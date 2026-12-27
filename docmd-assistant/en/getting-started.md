---
title: "Getting Started"
description: "Install docmd-assistant, choose Direct Mode (aiplug 0.3.2) or Cloud Relay, configure thinking mode, and run your first streaming turn."
---

Install `docmd-assistant` and run your first grounded conversational turn with multi-provider routing or keyless Cloud Relay in under two minutes.

## System Requirements

::: callout info "Prerequisites"
- **Node.js 20.0.0+**
- Modern browsers (Chrome, Firefox, Safari, Edge) for client-side Relay execution
- Works on macOS, Linux, and Windows
:::

## Installation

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

## Initialising the Engine

::: steps

### Step 1: Create an Engine Instance

Import `DocmdAssistantEngine` and pass your provider or Cloud Relay configuration:

```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: 'You are an expert guide for this documentation site.'
});
```

### Step 2: Send a Message or Stream Tokens

Call `sendMessage()` for a complete reply or `sendMessageStream()` for live token deltas and status updates:

```typescript
const response = await assistant.sendMessageStream(
  'How do I configure semantic search?',
  {
    onStatus: (status) => console.log(`[status] ${status.text}`),
    onChunk: (delta) => process.stdout.write(delta),
    onFinish: (final) => console.log('\nTokens used:', final.usage?.totalTokens)
  }
);
```

### Step 3: Inspect Usage and History

The resolved `ChatResponse` returns the synthesised answer, updated conversation history, and preserved token usage (including OpenAI trailing empty-choices streaming usage frames via `aiplug@0.3.2`):

```typescript
console.log('Message:', response.message);
console.log('History length:', response.history.length);
console.log('Usage:', response.usage);
```

:::

## Connection Modes

::: grids
    ::: grid
        ::: tile "Direct Mode (aiplug 0.3.2)" icon:"zap" badge:"Server / Local"
        Pass `apiKey` (or `provider: 'ollama'` locally) to connect directly to 434+ official providers including OpenAI, Anthropic, Gemini, CoreWeave Serverless Inference (`coreweave`), Groq, and DeepSeek.
        :::
    :::
    ::: grid
        ::: tile "Cloud Relay Mode" icon:"cloud" badge:"Static Sites"
        Pass `relayUrl` (`https://api.docmd.io/v1/ai/chat`) and your `projectId` from [cloud.docmd.io](https://cloud.docmd.io) to keep encrypted BYOK API keys off client browsers.
        :::
    :::
:::

### Cloud Relay Example

```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  relayUrl: 'https://api.docmd.io/v1/ai/chat',
  projectId: 'docmd_your_project_id',
  thinking: false,
  systemPrompt: 'Assist readers with documentation configuration questions.'
});

const response = await assistant.sendMessage('What is the default output folder?');
console.log(response.message);
```

### CoreWeave Serverless Inference Example

With `aiplug@0.3.2`, CoreWeave Serverless Inference is available directly via `provider: 'coreweave'` (retaining backwards compatibility for `wandb` and `weights-and-biases` aliases):

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'coreweave',
  model: 'meta-llama/Llama-3.3-70B-Instruct',
  apiKey: process.env.COREWEAVE_API_KEY
});
```

## Subscribing to Engine Events

Attach listeners for messages, streaming chunks, status updates, tool executions, and errors:

```typescript
assistant.on('status', (event) => {
  console.log('Status:', event.data.text);
});

assistant.on('tool_call', (event) => {
  console.log('Executing tool:', event.data.name, event.data.args);
});

assistant.on('tool_result', (event) => {
  console.log('Tool result:', event.data.result);
});

assistant.on('error', (event) => {
  console.error('Engine error:', event.data);
});
```

## Next Steps

::: grids
    ::: grid
        ::: tile "Engine Architecture" url:"./how-it-works.md" icon:"cpu" cta:"Read architecture"
        Multi-turn tool execution, streaming edit protocol, and Relay payloads.
        :::
    :::
    ::: grid
        ::: tile "Configuration" url:"./configuration.md" icon:"settings" cta:"Explore options"
        `thinking` controls, `fetchExternalUrls`, lifecycle hooks, and runtime updates.
        :::
    :::
    ::: grid
        ::: tile "Tool System" url:"./tools.md" icon:"wrench" cta:"Configure tools"
        Standard documentation tools, SSRF protection, and custom handlers.
        :::
    :::
:::
