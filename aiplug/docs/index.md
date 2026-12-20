---
title: "aiplug"
description: "Lightweight runtime unifying 430+ official AI providers behind a single OpenAI-compatible SDK, CLI, and local server."
---

# aiplug

`aiplug` is a lightweight TypeScript runtime that connects your application to over 430 official cloud and local AI providers (OpenAI, Anthropic, Google Gemini, Groq, Ollama, Bedrock, DeepSeek, MiniMax, and more) through one consistent interface. It powers BYOK and local LLM execution inside `docmd-assistant`, and works cleanly as a standalone library or local OpenAI-compatible gateway.

## Installation

```bash
npm install aiplug
```

## Quick Start

```js
import { AIPlug } from 'aiplug';

const client = AIPlug.fromModel('groq/llama-3.3-70b-versatile', {
  apiKey: process.env.GROQ_API_KEY
});

const reply = await client.chat({
  messages: [{ role: 'user', content: 'Summarise docmd in one sentence.' }]
});

console.log(reply.message.content);
```

## Key Capabilities

* **Lazy Provider Loading**: Transports are resolved dynamically from the built-in registry on first use, keeping startup fast.
* **Normalised Streaming**: Unified `stream()` and `streamText()` async iterators across SSE and NDJSON providers, with isolated per-stream UTF-8 decoding.
* **Automatic Failover & Middleware**: Compose fallback chains with `AIPlug.fallback([...])` and intercept requests with `client.use(middleware)`.
* **Auto-Detection**: `AIPlug.detect()` scans environment variables, `.env` files, AWS profiles, and local runtimes (Ollama, LM Studio, vLLM, llama.cpp) in parallel without returning raw credentials.
