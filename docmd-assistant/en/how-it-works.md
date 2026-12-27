---
title: "Engine Architecture"
description: "Technical breakdown of docmd-assistant: multi-turn tool loop, aiplug 0.3.2 streaming usage preservation, Cloud Relay payloads, event bus, and security boundaries."
---

`docmd-assistant` separates conversational state management, system prompt assembly, multi-provider LLM transport, tool orchestration, and security sanitisation from UI rendering.

## Architecture Overview

```
                               ┌─────────────────────────────┐
                               │      Application Layer      │
                               │ (React, Vue, CLI, Plugin UI)│
                               └──────────────┬──────────────┘
                                              │ sendMessage / sendMessageStream
                                              ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                  DocmdAssistantEngine                                  │
│                                                                                        │
│  ┌───────────────────────┐   ┌───────────────────────┐   ┌──────────────────────────┐  │
│  │    History State      │   │ System Prompt & Hooks │   │ Tool Registry & Guards   │  │
│  └───────────────────────┘   └───────────────────────┘   └──────────────────────────┘  │
│                                                                                        │
│                  Multi-Turn Loop (up to 6 turns) + Atomic Rollback                     │
└────────────────────────────────────────┬───────────────────────────────────────────────┘
                                         │
                    ┌────────────────────┴────────────────────┐
                    │                                         │
                    ▼                                         ▼
        ┌────────────────────────┐             ┌────────────────────────┐
        │   Direct Mode          │             │      Relay Mode        │
        │   (aiplug@0.3.2)       │             │  (Cloud Relay / HTTP)  │
        └────────────────────────┘             └────────────────────────┘
```

## Conversation Turn Pipeline

When `sendMessage()` or `sendMessageStream()` runs, the engine executes five stages:

::: steps

### Step 1: User Message Ingestion

The user message is appended to internal history and emitted over the `'message'` event channel. If the turn later fails due to network or provider errors, this pending user message is rolled back atomically so conversation history stays consistent.

### Step 2: Context and Hook Preparation

The engine assembles the active system prompt, history (optionally compacted via `compactHistory`), registered tool schemas, and resolved `thinking` setting (`false` by default).

### Step 3: Transport Routing

- **Direct Mode (`aiplug@0.3.2`)**: When `apiKey` is provided or `provider === 'ollama'`, `createLLMAdapter()` connects directly to any of 434+ official providers (including OpenAI, Anthropic, Gemini, CoreWeave Serverless Inference, Groq, DeepSeek, and Ollama). Streaming responses preserve trailing empty-choices OpenAI usage frames, reassemble multiline SSE `data:` blocks (capped at 1 MiB), and surface choice-level stream errors accurately.
- **Relay Mode (Cloud Relay)**: When `relayUrl` or `endpoint` is configured without a client-side `apiKey`, the engine posts the payload (including `projectId`, `thinking`, page context, and history) to the relay endpoint, optionally transformed by `onPayload`.

### Step 4: Multi-Turn Autonomous Tool Loop

If the model emits tool calls (such as `search_documentation` followed by `read_documentation_page`), the engine runs the registered handlers (up to 6 turns per user prompt), formats outputs with `formatToolResult`, emits `'tool_call'` and `'tool_result'` events, and passes grounded results back to the model. During streaming, `onChunk(delta, { replace, turn, isFinal })` notifies the UI if an intermediate turn message is replaced by the final synthesis.

### Step 5: Sanitisation and Response Emission

Before returning, the assistant's Markdown output is sanitised (preserving four-backtick nested code fences and redacting any bearer tokens or API keys from logged/emitted URLs), appended to history, and emitted via `'message'`.

:::

## Event Bus Reference

Attach listeners with `assistant.on(event, listener)` and remove them with `assistant.off(event, listener)`:

| Event Type | Triggered When | Payload |
| :--- | :--- | :--- |
| `'message'` | A user or assistant message is committed to history | `ChatMessage` |
| `'chunk'` | A live streaming delta arrives | `{ delta, meta }` |
| `'status'` | Engine phase changes (for example `Thinking...`, `Searching documentation`) | `StreamStatus` (`{ text, icon? }`) |
| `'tool_call'` | A tool invocation starts | `{ name, args, callId? }` |
| `'tool_result'` | A tool handler finishes | `{ name, args, result, callId? }` |
| `'error'` | A provider, relay, or tool error occurs | Error object or details |
| `'clear'` | Conversation history is cleared via `clearHistory()` | `null` |

## Cloud Relay Payload Structure

In Relay Mode, `docmd-assistant` automatically includes page context and thinking configuration alongside the user query:

```json
{
  "projectId": "docmd_your_project_id",
  "siteId": "docmd_your_project_id",
  "message": "How do I configure semantic search?",
  "pageUrl": "https://docs.example.com/setup",
  "pageTitle": "Setup & Configuration",
  "history": [
    { "sender": "user", "text": "Hello" },
    { "sender": "assistant", "text": "Hi! How can I help you today?" }
  ],
  "systemPrompt": "You are docmd assistant...",
  "thinking": false,
  "reasoning": false
}
```

::: callout info "Automatic Page Context"
Sending `pageUrl` and `pageTitle` lets Cloud Relay answer questions about the page currently open in the reader's browser without extra glue code.
:::

## Security Boundaries and Error Handling

- **Credential isolation**: Provider API keys never appear in static HTML or browser bundles when using Cloud Relay; logged and emitted URLs automatically strip bearer tokens and API key query parameters.
- **Same-origin and SSRF protection**: Built-in tools verify navigation targets with `resolveSafeSameOriginUrl()`, resolve protocol-relative URLs (`//host`) against `window.location.origin` before invoking `customReader`, and reject loopback, RFC1918, CGNAT, link-local, and cloud metadata hosts via `isPrivateOrMetadataHost()`.
- **Tool and relay resilience**: Tool exceptions are returned cleanly to the model turn without crashing the engine. If Cloud Relay returns `{ unconfigured: true }`, `ChatResponse.unconfigured` lets client UIs show a setup prompt.
