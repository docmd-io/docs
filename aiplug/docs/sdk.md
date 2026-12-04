---
title: "SDK & Transports"
description: "Using AIPlug clients, streaming, fallback chains, and provider introspection."
---

# SDK & Transports

## Streaming Responses

```js
for await (const delta of client.streamText({
  messages: [{ role: 'user', content: 'Explain zero-config builds.' }]
})) {
  process.stdout.write(delta);
}
```

## Automatic Failover Chains

```js
const resilient = AIPlug.fallback([
  { transport: 'openai', model: 'gpt-4o-mini', apiKey: process.env.OPENAI_API_KEY },
  { transport: 'ollama', model: 'llama3.2' }
]);
```

## Provider Introspection

Query the bundled provider catalogue without importing provider SDKs:

```js
const providers = AIPlug.searchProviders('gemini');
const schema = AIPlug.configSchema('anthropic');
const report = await AIPlug.detect();
```
