---
title: "引擎架构"
description: "docmd-assistant 技术解析：多轮工具执行循环、aiplug 0.3.2 流式用量保留、Cloud Relay 载荷、事件总线与安全边界。"
---

`docmd-assistant` 将对话状态管理、系统提示词组装、多厂商模型传输、工具调度与安全净化彻底与 UI 渲染层解耦。

## 对话轮次执行流程

::: steps

### 第 1 步: 接收用户消息

将用户输入写入内部历史并触发 `'message'` 事件。如果后续因网络或厂商错误失败，引擎会自动原子回滚该条待处理消息，保持历史状态一致。

### 第 2 步: 组装上下文与钩子

整合系统提示词、历史消息 (可经 `compactHistory` 压缩)、已注册工具定义以及解析后的 `thinking` 设置 (默认 `false`)。

### 第 3 步: 传输路由

- **直连模式 (`aiplug@0.3.2`)**: 通过 `createLLMAdapter()` 直连 434+ 官方厂商 (含 CoreWeave Serverless Inference `coreweave`)，保留 OpenAI 流式尾部空 `choices` 用量帧，并支持上限 1 MiB 的多行 SSE `data:` 重组。
- **Cloud Relay 模式**: 将 `projectId`、`thinking`、页面上下文 (`pageUrl`、`pageTitle`) 与历史记录 POST 至中继端点。

### 第 4 步: 自主多轮工具循环

当模型请求调用工具 (`search_documentation`、`read_documentation_page` 等) 时，引擎最多自动执行 6 轮工具交互，触发 `'tool_call'`、`'tool_result'` 并通过 `onChunk(delta, { replace, turn, isFinal })` 通知流式更新。

### 第 5 步: 净化与输出

输出前对 Markdown 内容进行安全净化 (保留四反引号嵌套代码块并脱敏日志 URL 中的敏感令牌)，再写入历史并触发 `'message'` 事件。

:::

## 事件总线

| 事件类型 | 触发时机 | 数据结构 |
| :--- | :--- | :--- |
| `'message'` | 用户或助手消息写入历史 | `ChatMessage` |
| `'chunk'` | 收到实时流式文本增量 | `{ delta, meta }` |
| `'status'` | 引擎状态变化 (如检索文档中) | `StreamStatus` |
| `'tool_call'` | 开始执行工具 | `{ name, args, callId? }` |
| `'tool_result'` | 工具返回执行结果 | `{ name, args, result, callId? }` |
| `'error'` | 厂商、Relay 或工具异常 | 错误对象 |
| `'clear'` | 历史记录被清空 | `null` |

## 安全边界

- **凭证隔离**: 在静态站点使用 Cloud Relay 时，API 密钥不会出现在任何前端资源中；日志和外发 URL 中的 Bearer Token 与 API Key 参数会被自动清除。
- **同源与 SSRF 防护**: `resolveSafeSameOriginUrl()` 校验导航目标，协议相对 URL (`//host`) 会在调用 `customReader` 前先按 `window.location.origin` 解析，`isPrivateOrMetadataHost()` 全面拦截内网与云元数据地址。
