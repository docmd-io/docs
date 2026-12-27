---
title: "Programmierbare API"
description: "Klassen-, Methoden-, Sicherheitshelfer- und TypeScript-Typ-Referenz für DocmdAssistantEngine (docmd-assistant v0.1.26)."
---

`docmd-assistant` exportiert die Klasse `DocmdAssistantEngine`, `createStandardTools()`, Sicherheitshelfer, Sanitiser-Funktionen und alle TypeScript-Typen.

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

## Kernmethoden

### `sendMessage(content, overrideOptions?)`

Fügt die Benutzernachricht hinzu, führt Direkt- (`aiplug@0.3.2`) oder Cloud-Relay-Anfragen inklusive Multi-Turn-Tools aus und gibt ein `Promise<ChatResponse>` zurück.

### `sendMessageStream(content, callbacks, overrideOptions?)`

Streamt Token-Deltas (`onChunk`), Statusmeldungen (`onStatus`), Tool-Events (`onToolCall`, `onToolResult`) und das finale `ChatResponse`-Objekt inklusive bewahrter OpenAI-Streaming-Usage (`onFinish`). Bei Fehlern wird die ausstehende Benutzernachricht atomar zurückgerollt.

## Konfiguration, Tools, Verlauf und Events

```typescript
// Optionen und System-Prompt
assistant.updateOptions(newOptions: Partial<AssistantOptions>): this;
assistant.getOptions(): AssistantOptions;
assistant.isFetchExternalUrlsEnabled(): boolean;
assistant.setSystemPrompt(prompt: string): this;
assistant.appendSystemPrompt(additionalPrompt: string): this;
assistant.getSystemPrompt(): string;

// Tools
assistant.registerTool(tool: AssistantTool): this;
assistant.unregisterTool(name: string): boolean;
assistant.getTools(): AssistantTool[];
assistant.getTool(name: string): AssistantTool | undefined;
assistant.executeTool(name: string, args: any): Promise<any>;

// Verlauf & Events
assistant.getHistory(): ChatMessage[];
assistant.setHistory(history: ChatMessage[]): this;
assistant.clearHistory(): this;
assistant.addMessage(message: ChatMessage): this;
assistant.on(event: AssistantEventType, listener: AssistantEventListener): this;
assistant.off(event: AssistantEventType, listener: AssistantEventListener): this;
```

## Exportierte Sicherheitshelfer & Typen

```typescript
import type {
  AssistantOptions,
  AssistantTool,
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
