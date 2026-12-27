---
title: "Programmatic API"
description: "Complete class, method, helper, and TypeScript type reference for DocmdAssistantEngine and docmd-assistant v0.1.26."
---

`docmd-assistant` exports the `DocmdAssistantEngine` class, standard tool factory, security guard helpers, default prompt constant, and TypeScript type definitions.

```typescript
import {
  DocmdAssistantEngine,
  createStandardTools,
  isPrivateOrMetadataHost,
  resolveSafeSameOriginUrl,
  sanitizePageUrlForRelay,
  ENGINE_VERSION
} from 'docmd-assistant';
```

## Class: `DocmdAssistantEngine`

### Constructor

```typescript
new DocmdAssistantEngine(options?: AssistantOptions)
```

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: 'You are a technical documentation assistant.'
});
```

## Core Messaging Methods

### `sendMessage(content, overrideOptions?)`

Appends a user message to history, runs Direct (`aiplug@0.3.2`) or Cloud Relay execution with multi-turn tool support, and returns a `ChatResponse`.

```typescript
public async sendMessage(
  content: string,
  overrideOptions?: Partial<AssistantOptions>
): Promise<ChatResponse>
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `content` | `string` | User prompt text |
| `overrideOptions` | `Partial<AssistantOptions>` | Optional one-turn overrides (for example `{ thinking: 'medium' }`) |

```typescript
interface ChatResponse {
  message: string;
  role: 'assistant';
  unconfigured?: boolean;
  unconfiguredData?: any;
  toolCalls?: Array<{
    name: string;
    arguments: Record<string, any>;
    result?: any;
  }>;
  history: ChatMessage[];
  usage?: {
    promptTokens?: number;
    completionTokens?: number;
    totalTokens?: number;
  };
}
```

### `sendMessageStream(content, callbacks, overrideOptions?)`

Streams live token deltas, status updates, and tool execution events while preserving trailing usage statistics (including OpenAI streaming usage frames via `aiplug@0.3.2`).

```typescript
public async sendMessageStream(
  content: string,
  callbacks: StreamCallbacks,
  overrideOptions?: Partial<AssistantOptions>
): Promise<ChatResponse>
```

```typescript
interface StreamStatus {
  text: string;
  icon?: 'sparkles' | 'search' | 'folder-tree' | 'cog' | 'brain' | string;
}

interface StreamCallbacks {
  onStatus?: (status: StreamStatus) => void;
  onChunk?: (delta: string, meta?: { replace?: boolean; turn?: number; isFinal?: boolean }) => void;
  onToolCall?: (data: { name: string; args: any; callId?: string }) => void;
  onToolResult?: (data: { name: string; args: any; result: any; callId?: string }) => void;
  onError?: (error: Error) => void;
  onFinish?: (response: ChatResponse) => void;
}
```

### Atomic Conversation Rollback

If a turn fails due to network loss, provider errors, or Relay failures, the engine rolls back the pending user message from `getHistory()` automatically so state stays uncorrupted.

## Configuration and System Prompt Methods

```typescript
assistant.updateOptions(newOptions: Partial<AssistantOptions>): this;
assistant.getOptions(): AssistantOptions;
assistant.isFetchExternalUrlsEnabled(): boolean;

assistant.setSystemPrompt(prompt: string): this;
assistant.appendSystemPrompt(additionalPrompt: string): this;
assistant.getSystemPrompt(): string;
```

## Tool Management Methods

```typescript
assistant.registerTool(tool: AssistantTool): this;
assistant.unregisterTool(name: string): boolean;
assistant.getTools(): AssistantTool[];
assistant.getTool(name: string): AssistantTool | undefined;
assistant.executeTool(name: string, args: any): Promise<any>;
```

## History Management Methods

```typescript
assistant.getHistory(): ChatMessage[];
assistant.setHistory(history: ChatMessage[]): this;
assistant.clearHistory(): this;
assistant.addMessage(message: ChatMessage): this;
```

## Event Subscription Methods

```typescript
assistant.on(event: AssistantEventType, listener: AssistantEventListener): this;
assistant.off(event: AssistantEventType, listener: AssistantEventListener): this;
```

Supported event names: `'message'`, `'chunk'`, `'status'`, `'tool_call'`, `'tool_result'`, `'error'`, `'clear'`.

## Exported Security Helpers

```typescript
// Returns true for localhost, RFC1918, CGNAT, link-local, IPv6 ULA, and cloud metadata hosts
isPrivateOrMetadataHost(hostname: string): boolean;

// Returns a normalised same-origin path or #anchor, or null for unsafe / cross-origin URLs
resolveSafeSameOriginUrl(rawPath: string, currentOrigin: string): string | null;

// Strips bearer tokens and sensitive query parameters before logging or relaying page URLs
sanitizePageUrlForRelay(rawUrl: string): string;
```

## Exported Constants and Type Definitions

```typescript
import {
  ENGINE_VERSION,
  cleanAssistantReply,
  parseAssistantOutput
} from 'docmd-assistant';
import type {
  AssistantOptions,
  AssistantTool,
  AssistantToolParameters,
  AssistantToolParameterProperty,
  ChatMessage,
  ChatResponse,
  SearchResultItem,
  StreamStatus,
  StreamCallbacks,
  AssistantEventType,
  AssistantEvent,
  AssistantEventListener
} from 'docmd-assistant';
```
