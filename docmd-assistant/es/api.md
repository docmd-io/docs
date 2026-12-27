---
title: "API Programable"
description: "Referencia de clases, métodos, utilidades de seguridad y tipos TypeScript para DocmdAssistantEngine (docmd-assistant v0.1.26)."
---

`docmd-assistant` exporta la clase `DocmdAssistantEngine`, `createStandardTools()`, ayudantes de seguridad, funciones de sanitización y todas las definiciones de tipos TypeScript.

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

## Métodos Principales

### `sendMessage(content, overrideOptions?)`

Registra el mensaje del usuario, ejecuta la petición en Modo Directo (`aiplug@0.3.2`) o Cloud Relay con bucle multi-turno de herramientas y devuelve `Promise<ChatResponse>`.

### `sendMessageStream(content, callbacks, overrideOptions?)`

Transmite deltas de tokens (`onChunk`), estados (`onStatus`), eventos de herramientas (`onToolCall`, `onToolResult`) y la respuesta final con métricas de uso conservadas de OpenAI (`onFinish`). En caso de error, revierte atómicamente el mensaje pendiente del historial.

## Configuración, Herramientas, Historial y Eventos

```typescript
// Configuración y prompt del sistema
assistant.updateOptions(newOptions: Partial<AssistantOptions>): this;
assistant.getOptions(): AssistantOptions;
assistant.isFetchExternalUrlsEnabled(): boolean;
assistant.setSystemPrompt(prompt: string): this;
assistant.appendSystemPrompt(additionalPrompt: string): this;
assistant.getSystemPrompt(): string;

// Herramientas
assistant.registerTool(tool: AssistantTool): this;
assistant.unregisterTool(name: string): boolean;
assistant.getTools(): AssistantTool[];
assistant.getTool(name: string): AssistantTool | undefined;
assistant.executeTool(name: string, args: any): Promise<any>;

// Historial y eventos
assistant.getHistory(): ChatMessage[];
assistant.setHistory(history: ChatMessage[]): this;
assistant.clearHistory(): this;
assistant.addMessage(message: ChatMessage): this;
assistant.on(event: AssistantEventType, listener: AssistantEventListener): this;
assistant.off(event: AssistantEventType, listener: AssistantEventListener): this;
```

## Tipos Exportados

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
