---
title: "docmd-assistant"
description: "Headless, UI-agnostic RAG AI assistant engine powered by aiplug 0.3.2 with cross-provider thinking controls, extensible tools, SSRF guards, and Cloud Relay support."
---

`docmd-assistant` is a headless, UI-agnostic RAG assistant engine for documentation sites, web applications, and developer platforms. Powered by the `aiplug@0.3.2` multi-provider runtime (434+ official cloud and local providers including OpenAI, Anthropic, Gemini, CoreWeave Serverless Inference, Groq, DeepSeek, and Ollama), it manages conversation history, streaming tool calls, cross-provider thinking controls, and secure relay routing without imposing any frontend framework or cloud backend.

::: callout info "Pure Headless Engine"
`docmd-assistant` ships zero UI components or framework dependencies. It runs conversation turns, streaming deltas, tool invocations, and security guards while leaving rendering to your own UI or `@docmd/plugin-ai`.
:::

## Key Features

::: grids
    ::: grid
        ::: tile "434+ Official Providers (aiplug 0.3.2)" icon:"cpu" badge:"Multi-Provider"
        Connect directly to OpenAI, Anthropic, Google Gemini, CoreWeave Serverless Inference (`coreweave`), Groq, DeepSeek, MiniMax, Bedrock, and Ollama with preserved OpenAI streaming usage frames and multiline SSE handling.
        :::
    :::
    ::: grid
        ::: tile "Cross-Provider Thinking Control" icon:"brain" badge:"Fast Default"
        Toggle reasoning depth uniformly with `thinking: false | true | 'none' | 'minimal' | 'low' | 'medium' | 'high'`. Defaults to `false` so documentation replies stay fast unless explicitly opted in.
        :::
    :::
    ::: grid
        ::: tile "Hardened Tool Execution" icon:"shield-check" badge:"Secure"
        Built-in documentation tools enforce same-origin navigation, block protocol-relative (`//host`) bypasses, reject loopback/RFC1918/metadata SSRF hosts, and redact bearer tokens from logged URLs.
        :::
    :::
    ::: grid
        ::: tile "Direct & Cloud Relay Modes" icon:"cloud" badge:"Flexible"
        Run in **Direct Mode** with server-side or local provider credentials, or **Cloud Relay Mode** (`cloud.docmd.io`) to keep encrypted BYOK API keys completely off static sites.
        :::
    :::
:::

## Architecture Overview

```
Application Layer (React, Vue, Svelte, CLI, @docmd/plugin-ai)
                           │
                           │ sendMessage() / sendMessageStream()
                           ▼
┌──────────────────────────────────────────────────────────┐
│                  DocmdAssistantEngine                    │
│                                                          │
│  History Manager  •  System Prompt  •  Tool Registry     │
│  Thinking Control (false by default) • Security Guards   │
└──────────────────────────┬───────────────────────────────┘
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
     Direct Mode (aiplug)        Relay Mode (HTTP)
   ┌───────────────────────┐   ┌────────────────────┐
   │ 434+ providers        │   │ Cloud Relay API    │
   │ OpenAI, Anthropic,    │   │ /v1/ai/chat        │
   │ Gemini, CoreWeave,    │   │ (Encrypted BYOK)   │
   │ Ollama, etc.          │   └────────────────────┘
   └───────────────────────┘
```

## Quick Start

::: tabs
::: tab "Direct Mode (aiplug)" icon:zap
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false, // Default: fast responses without reasoning overhead
  systemPrompt: 'You are a technical documentation assistant.'
});

const res = await assistant.sendMessage('How do I configure semantic search?');
console.log(res.message);
```
::: /tab

::: tab "Cloud Relay Mode" icon:cloud
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  relayUrl: 'https://api.docmd.io/v1/ai/chat',
  projectId: 'docmd_your_project_id',
  thinking: false
});

const res = await assistant.sendMessage('What is the default port?');
console.log(res.message);
```
::: /tab

::: tab "docmd Site Config" icon:puzzle
Enable the built-in assistant on any static `docmd` site via `docmd.config.json`:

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

## Ecosystem Integration

`docmd-assistant` works standalone in any JavaScript or TypeScript project and powers the conversational layer across the `docmd` ecosystem:

| Package | Role in Ecosystem |
| :--- | :--- |
| **`docmd-assistant`** | Headless RAG assistant engine, streaming tool loop, and security guards |
| **`aiplug`** (`^0.3.2`) | Lightweight runtime unifying 434+ official AI providers with cross-provider thinking and streaming usage preservation |
| **`@docmd/plugin-ai`** | Official `docmd` plugin wiring the docked chat popover and Cloud Relay into static sites |
| **`docmd-search`** | Offline hybrid BM25 and semantic vector search engine supplying grounded retrieval |

## Documentation Pages

::: grids
    ::: grid
        ::: tile "Getting Started" url:"./getting-started.md" icon:"rocket" cta:"Start here"
        Install `docmd-assistant`, configure Direct or Cloud Relay mode, and stream your first turn.
        :::
    :::
    ::: grid
        ::: tile "Engine Architecture" url:"./how-it-works.md" icon:"cpu" cta:"Read architecture"
        Multi-turn tool loop, streaming edit protocol, Relay payloads, and rollback safety.
        :::
    :::
    ::: grid
        ::: tile "Configuration" url:"./configuration.md" icon:"settings" cta:"Explore options"
        Full `AssistantOptions` schema, `thinking` controls, `fetchExternalUrls`, and lifecycle hooks.
        :::
    :::
    ::: grid
        ::: tile "Tool System & API" url:"./tools.md" icon:"wrench" cta:"Build tools"
        Standard documentation tools, SSRF/same-origin guards, and the full [Programmatic API](api).
        :::
    :::
:::
