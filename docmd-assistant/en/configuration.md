---
title: "Configuration"
description: "Complete AssistantOptions reference for docmd-assistant: providers, cross-provider thinking control, Cloud Relay, external URL security, and lifecycle hooks."
---

`docmd-assistant` is configured through the `AssistantOptions` object passed to `new DocmdAssistantEngine(options)`. Any option can also be updated dynamically at runtime with `updateOptions()` or overridden per turn.

## Options Schema Reference

```typescript
interface AssistantOptions {
  provider?: string;
  model?: string;
  apiKey?: string;
  baseURL?: string;
  relayUrl?: string;
  endpoint?: string;
  projectId?: string;
  systemPrompt?: string;
  history?: ChatMessage[];
  tools?: AssistantTool[];
  temperature?: number;
  maxTokens?: number;
  thinking?: boolean | 'none' | 'minimal' | 'low' | 'medium' | 'high';
  reasoning?: boolean | 'none' | 'minimal' | 'low' | 'medium' | 'high';
  headers?: Record<string, string>;
  contextWindow?: number;
  formatToolResult?: (toolName: string, args: any, result: any) => string | any;
  compactHistory?: (history: ChatMessage[]) => ChatMessage[];
  transformContext?: (
    context: string,
    turnInfo: { turn: number; query: string; toolCalls: any[] }
  ) => string | Promise<string>;
  onPayload?: (payload: Record<string, any>) => Record<string, any> | void;
  fetchExternalUrls?: boolean;
}
```

## Parameter Details

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `provider` | `string` | Dynamic | Target `aiplug@0.3.2` provider ID (for example `'openai'`, `'anthropic'`, `'gemini'`, `'coreweave'`, `'deepseek'`, `'groq'`, `'minimax'`, `'ollama'`) |
| `model` | `string` | Dynamic | Target model identifier (for example `'gpt-4o-mini'`, `'claude-3-5-haiku-20241022'`) |
| `apiKey` | `string` | `undefined` | Provider API key for Direct Mode via `aiplug` |
| `baseURL` | `string` | `undefined` | Custom OpenAI-compatible gateway URL |
| `relayUrl` | `string` | `undefined` | Cloud Relay endpoint URL for keyless static-site routing |
| `endpoint` | `string` | `'https://api.docmd.io/v1/ai/chat'` | Alias for `relayUrl` |
| `projectId` | `string` | `undefined` | Project or site identifier sent to Cloud Relay |
| `systemPrompt` | `string` | Built-in prompt | Base instructions defining assistant identity, citation formatting, and tool policy |
| `history` | `ChatMessage[]` | `[]` | Initial conversation messages |
| `tools` | `AssistantTool[]` | `[]` | Tools registered on engine initialisation |
| `temperature` | `number` | Provider default | Sampling temperature (`0.0` to `1.0`) |
| `maxTokens` | `number` | Provider default | Maximum output tokens per turn |
| `thinking` | `boolean \| string` | `false` | Cross-provider thinking/reasoning control (`false`, `true`, `'none'`, `'minimal'`, `'low'`, `'medium'`, `'high'`) |
| `reasoning` | `boolean \| string` | `false` | Alias for `thinking` |
| `headers` | `Record<string, string>` | `{}` | Custom HTTP headers attached to Relay requests |
| `contextWindow` | `number` | `0` (uncapped) | Maximum characters of retrieved documentation context passed per turn (`0` delivers full context) |
| `fetchExternalUrls` | `boolean` | `false` | Permits `read_documentation_page` to fetch public external HTTP/HTTPS URLs (always guarded against private/loopback/metadata hosts) |
| `formatToolResult` | `function` | `undefined` | Formats or trims tool output before injecting it into model context |
| `compactHistory` | `function` | `undefined` | Compacts earlier conversation history prior to dispatch |
| `transformContext` | `function` | `undefined` | Transforms or synthesises retrieved context before final prompt assembly |
| `onPayload` | `function` | `undefined` | Intercepts or inspects the outbound Relay payload before transmission |

::: callout tip "Default System Prompt"
When `systemPrompt` is omitted, `docmd-assistant` applies `DEFAULT_SYSTEM_PROMPT`, instructing the model to search documentation before answering, verify links before citing them, and respond with crisp Markdown.
:::

## Cross-Provider Thinking Control

Starting with `v0.1.25`, `docmd-assistant` forwards `thinking` (and its `reasoning` alias) directly to `aiplug` and Cloud Relay. It defaults to `false` so documentation answers return quickly without burning hidden reasoning tokens on simple lookups.

`aiplug@0.3.2` translates explicit `thinking` values safely to vendor-native wire formats across OpenAI / OpenAI-compatible (`reasoning_effort`), Anthropic (`thinking`), Google Gemini 2.5+ (`generationConfig.thinkingConfig`), DashScope / Qwen3 (`enable_thinking`), Ollama (`think`), MiniMax (`thinking`), and AWS Bedrock Converse (`additionalModelRequestFields.thinking`), without sending unsupported fields to non-reasoning models.

```typescript
// Opt in to reasoning for complex troubleshooting assistants
const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'o3-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: 'medium'
});

// Or enable/disable for a single turn
await assistant.sendMessage('Compare both caching strategies', {
  thinking: true
});
```

## External URL Fetching (`fetchExternalUrls`)

By default, `fetchExternalUrls` is `false`, confining `read_documentation_page` strictly to same-origin documentation paths. Set `fetchExternalUrls: true` to allow reading public external HTTP/HTTPS documentation links:

```typescript
const assistant = new DocmdAssistantEngine({
  relayUrl: 'https://api.docmd.io/v1/ai/chat',
  projectId: 'docmd_your_project_id',
  fetchExternalUrls: true
});
```

Even when `fetchExternalUrls: true` is enabled, `docmd-assistant` blocks private RFC1918 networks, loopback interfaces, link-local addresses, CGNAT ranges, cloud metadata endpoints (`169.254.169.254`, `metadata.google.internal`), and protocol-relative (`//host`) bypasses.

## Lifecycle Hooks

Register non-invasive hooks to condense tool outputs, compact history, transform context, or inspect outbound Relay payloads:

```typescript
const assistant = new DocmdAssistantEngine({
  formatToolResult: (toolName, args, result) => {
    if (toolName === 'search_documentation' && Array.isArray(result)) {
      return result.slice(0, 4);
    }
    return result;
  },
  compactHistory: (history) => {
    return history.length > 8 ? history.slice(-6) : history;
  },
  transformContext: async (context, { turn }) => {
    return turn > 1 ? context.slice(0, 12000) : context;
  },
  onPayload: (payload) => {
    console.debug('Outbound relay payload:', payload);
    return payload;
  }
});
```

## Runtime Updates and System Prompts

Update options or adjust system instructions dynamically during an active session:

```typescript
assistant.updateOptions({
  provider: 'coreweave',
  model: 'meta-llama/Llama-3.3-70B-Instruct',
  temperature: 0.2,
  thinking: false
});

assistant.setSystemPrompt('You are a support engineer for an API platform.');
assistant.appendSystemPrompt('Use British English and cite exact configuration keys.');
const activePrompt = assistant.getSystemPrompt();
```

## docmd Integration (`docmd.config.json`)

When using `docmd-assistant` through `@docmd/plugin-ai` inside a `docmd` project, configure Cloud Relay under top-level `cloud` or self-hosted providers under `plugins.ai`:

::: tabs
::: tab "Cloud Relay (Recommended)" icon:cloud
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

::: tab "Self-Hosted BYOK Server" icon:server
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

## Custom Relay Headers

Attach authentication or tenant routing headers when connecting through a private enterprise gateway:

```typescript
const assistant = new DocmdAssistantEngine({
  relayUrl: 'https://internal-ai-gateway.company.com/v1/chat',
  headers: {
    'Authorization': 'Bearer my_enterprise_token',
    'X-Custom-Tenant-ID': 'tenant_12345'
  }
});
```
