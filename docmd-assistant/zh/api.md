---
title: "程序化 API"
description: "DocmdAssistantEngine 完整类、方法、安全辅助函数与 TypeScript 类型参考 (docmd-assistant v0.1.26)。"
---

`docmd-assistant` 导出 `DocmdAssistantEngine` 核心类、`createStandardTools()`、安全校验辅助函数、回复净化函数以及全部 TypeScript 类型定义。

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

## 核心消息方法

### `sendMessage(content, overrideOptions?)`

记录用户消息，通过直连模式 (`aiplug@0.3.2`) 或 Cloud Relay 执行多轮工具对话，并返回 `Promise<ChatResponse>`。

### `sendMessageStream(content, callbacks, overrideOptions?)`

实时流式推送文本增量 (`onChunk`)、状态 (`onStatus`)、工具调用事件 (`onToolCall`、`onToolResult`) 及包含 OpenAI 完整流式 Token 统计的最终响应 (`onFinish`)。发生错误时自动原子回滚待处理用户消息。

## 配置、工具、历史与事件方法

```typescript
// 配置与系统提示词
assistant.updateOptions(newOptions: Partial<AssistantOptions>): this;
assistant.getOptions(): AssistantOptions;
assistant.isFetchExternalUrlsEnabled(): boolean;
assistant.setSystemPrompt(prompt: string): this;
assistant.appendSystemPrompt(additionalPrompt: string): this;
assistant.getSystemPrompt(): string;

// 工具管理
assistant.registerTool(tool: AssistantTool): this;
assistant.unregisterTool(name: string): boolean;
assistant.getTools(): AssistantTool[];
assistant.getTool(name: string): AssistantTool | undefined;
assistant.executeTool(name: string, args: any): Promise<any>;

// 历史与事件
assistant.getHistory(): ChatMessage[];
assistant.setHistory(history: ChatMessage[]): this;
assistant.clearHistory(): this;
assistant.addMessage(message: ChatMessage): this;
assistant.on(event: AssistantEventType, listener: AssistantEventListener): this;
assistant.off(event: AssistantEventType, listener: AssistantEventListener): this;
```

## 导出类型定义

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
