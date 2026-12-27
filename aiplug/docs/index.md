---
title: "aiplug"
description: "Lightweight runtime unifying 430+ official AI providers behind one OpenAI-compatible SDK, CLI, and local HTTP gateway."
---

# aiplug

`aiplug` is a lightweight TypeScript transport layer and OpenAI-compatible HTTP gateway that connects applications to 430+ official cloud and local AI providers through one consistent interface. It ships with native wire adapters for OpenAI, Anthropic, Google Gemini, Amazon Bedrock (SigV4 Converse), Ollama, and MiniMax, alongside 434 official providers (829 registered routes with aliases) across 14 categories and a single runtime dependency (`yaml`).

## Installation

```bash
npm install aiplug
```

Requires Node.js `>=18.17.0`.

## Quick Start

```ts
import { AIPlug } from 'aiplug';

const client = AIPlug.fromModel('anthropic/claude-sonnet-4-5', {
  apiKey: process.env.ANTHROPIC_API_KEY
});

const reply = await client.chat({
  messages: [{ role: 'user', content: 'Summarise aiplug in one sentence.' }]
});

console.log(reply.message.content);
```

## Key Capabilities

* **430+ Official Providers, One Interface**: Strictly targets documented vendor APIs and local runtimes with zero unofficial scrapers. Transports load lazily from the built-in registry on first use to keep startup fast.
* **Normalised Streaming**: Unified `stream()` and `streamText()` async iterators across SSE, NDJSON, and Bedrock EventStream, with preserved final OpenAI streaming usage frames and multiline SSE framing.
* **Cross-Provider Thinking Control**: Configure reasoning effort or token budgets once with `thinking` across OpenAI, Anthropic, Google Gemini, Amazon Bedrock, Ollama, MiniMax, and DashScope/Qwen3 without breaking non-reasoning models.
* **Automatic Failover & Middleware**: Compose multi-provider resilience chains with `AIPlug.fallback([...])` and intercept requests via `client.use(middleware)`.
* **Auto-Detection & Introspection**: `AIPlug.detect()` scans environment variables, `.env` files, AWS profiles, and local runtimes (`Ollama`, `LM Studio`, `vLLM`, `llama.cpp`) without exposing raw credentials.
