---
title: "SDK & Transports"
description: "Using AIPlug clients, normalised streaming, cross-provider thinking control, failover chains, CoreWeave Serverless Inference, and provider introspection."
---

# SDK & Transports

The `aiplug` TypeScript SDK exposes a unified client surface for chat completions, streaming, cross-provider reasoning controls, automatic failover, middleware hooks, and dynamic provider introspection.

## Streaming Responses

Use `streamText()` for plain text deltas or `stream()` for full typed `StreamChunk` events (`text-delta`, `reasoning-delta`, `tool-call-delta`, `tool-call`, `cache-read`, `cache-write`, `usage`, `finish`, and `error`):

```ts
import { AIPlug } from 'aiplug';

const client = AIPlug.fromModel('openai/gpt-4o-mini', {
  apiKey: process.env.OPENAI_API_KEY
});

for await (const delta of client.streamText({
  messages: [{ role: 'user', content: 'Explain zero-config builds.' }]
})) {
  process.stdout.write(delta);
}
```

### OpenAI Streaming Usage & Multiline SSE Framing

The OpenAI transport requests `stream_options: { include_usage: true }` automatically and guarantees deterministic stream completion:

* **Final usage before finish**: Trailing empty-choices usage frames (and usage attached to the terminal choice) are emitted as a `usage` chunk before the `finish` event.
* **Multiline SSE framing**: Split `data:` lines arriving across read boundaries are joined cleanly, with bounded buffering on unterminated events and safe recovery after malformed frames.
* **Strict error handling**: Explicit upstream or choice-level errors reject immediately with `STREAM_ERROR` before finalising incomplete tool calls, and socket termination is only tolerated after a complete choice has already finished.

## Cross-Provider Thinking Control

Pass the optional `thinking` option on any `ChatRequest` or as a client default in `AiplugConfig` to control reasoning uniformly across native transports. Leaving `thinking` unset preserves each provider's native default behaviour.

```ts
export type ThinkingEffort = 'none' | 'minimal' | 'low' | 'medium' | 'high';

export interface ThinkingConfig {
  enabled?: boolean;
  effort?: ThinkingEffort;
  budgetTokens?: number;
}

export type ThinkingOption = boolean | ThinkingEffort | ThinkingConfig;
```

```ts
// Disable thinking safely on reasoning-capable models (ignored on non-reasoning models)
const fast = await client.chat({
  model: 'claude-sonnet-4-5',
  thinking: false,
  messages: [{ role: 'user', content: 'Return a JSON array of three colours.' }]
});

// Enable thinking with an explicit effort level or token budget
const deep = await client.chat({
  model: 'gemini-2.5-flash',
  thinking: { enabled: true, budgetTokens: 3000 },
  messages: [{ role: 'user', content: 'Prove that the square root of 2 is irrational.' }]
});
```

| Provider | Wire Mapping | Non-Reasoning Safety |
| :--- | :--- | :--- |
| **OpenAI** | `reasoning_effort` (`none`, `minimal`, `low`, `medium`, `high` depending on model family) | Omitted on non-reasoning models such as `gpt-4o-mini` |
| **DashScope / Qwen3** | `enable_thinking` (`true` or `false`) | Mapped directly for Qwen3 endpoints |
| **Anthropic** | `thinking: { type: 'disabled' }` or `{ type: 'enabled', budget_tokens }` | Omitted on legacy models such as `claude-3-5-haiku` |
| **Google Gemini** | `generationConfig.thinkingConfig.thinkingBudget` (`0` to disable) | Applied to Gemini 2.5 and 3 models; omitted on Gemini 1.5 |
| **Amazon Bedrock** | `additionalModelRequestFields.thinking` (`budget_tokens`) on Converse API | Applied to Claude models when enabled |
| **Ollama** | Native `think` boolean (`true` or `false`) | Omitted unless `thinking` is explicitly set |
| **MiniMax** | `thinking: { type: 'disabled' }` when off; keeps `{ type: 'adaptive' }` when unset | Preserves native adaptive reasoning by default |

## Automatic Failover Chains & Middleware

Route requests across an ordered chain of providers on `429` rate limits, timeouts, or upstream outages, and attach lifecycle middleware with `client.use()`:

```ts
import { AIPlug } from 'aiplug';

const resilient = AIPlug.fallback(
  [
    { transport: 'openai', model: 'gpt-4o-mini', apiKey: process.env.OPENAI_API_KEY },
    { transport: 'groq', model: 'llama-3.3-70b-versatile', apiKey: process.env.GROQ_API_KEY },
    { transport: 'ollama', model: 'llama3.2' }
  ],
  {
    onFailover: (from, to, err) => console.warn(`Failover ${from} -> ${to}: ${err.message}`)
  }
);

resilient.use(async (req, next, ctx) => {
  const start = Date.now();
  const res = await next(req);
  console.log(`${ctx.transportName} completed in ${Date.now() - start}ms`);
  return res;
});
```

## Provider Introspection & CoreWeave Serverless Inference

Query the bundled catalogue of 434 official providers, inspect configuration schemas, fetch live model lists, or probe local runtimes without importing third-party SDKs:

```ts
import { AIPlug } from 'aiplug';

const providers = AIPlug.searchProviders('gemini');
const schema = AIPlug.configSchema('anthropic');
const report = await AIPlug.detect();

// CoreWeave Serverless Inference (retains wandb and weights-and-biases aliases)
const coreweave = AIPlug.describeProvider('coreweave');
const models = await AIPlug.getDynamicModels('coreweave', process.env.WANDB_API_KEY);
```

CoreWeave Serverless Inference is registered under the primary `coreweave` transport slug (backed by `https://api.inference.wandb.ai/v1` and `WANDB_API_KEY`) with dynamic model discovery, while keeping full compatibility for the `wandb` and `weights-and-biases` aliases.
