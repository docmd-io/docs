---
title: "MCP 服务器"
description: "通过 npx @docmd/core mcp 基于 Model Context Protocol 将 Markdown 文档直接开放给 Cursor、Claude Desktop、Claude Code、Windsurf 和 Copilot。"
---

在任意 `docmd` 项目中运行 `npx @docmd/core mcp`，即可通过 `stdio` JSON-RPC 2.0 将你的 Markdown 文档直接开放给 Cursor、Claude Desktop、Claude Code、Windsurf 及其他兼容 MCP 的编码代理。AI 代理无需额外服务端配置，即可在本地检索文档、列出文件、读取原始 Markdown、校验失效链接并拉取完整的 `llms-full.txt` 上下文。已部署的站点也可以通过 [`docmd serve`](../deployment/docmd-serve#mcp-over-http) 以 HTTP 形式开放同一套工具。

## 启动与配置

```bash
docmd mcp
```

### Claude Desktop 集成

将以下内容添加到 `claude_desktop_config.json`：

```json "claude_desktop_config.json"
{
  "mcpServers": {
    "docmd": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your/docs/project"
    }
  }
}
```

### Cursor 与 IDE 配置

在编辑器的 MCP 配置中添加：

```json "mcp_settings.json"
{
  "command": "npx @docmd/core mcp",
  "transport": "stdio"
}
```

## 可用工具列表

MCP 服务器提供以下核心工具：

| 工具名称 | 功能说明 |
| :--- | :--- |
| **`search_docs`** | 在 Markdown 源文件中执行全文检索，返回文件路径与匹配行号。严格遵循 `config.exclude`，被排除的文件不会出现在结果中。 |
| **`list_docs`** | 列出工作区内的相对 Markdown 文件路径（可按子目录筛选）。遵循 `config.exclude`。 |
| **`read_doc`** | 读取指定路径的原始 Markdown 源文件内容，访问范围严格限制在项目根目录内。 |
| **`get_config`** | 查看解析后的站点配置参数（`docmd.config.json`），API 令牌与密钥等敏感字段会自动脱敏。 |
| **`validate_docs`** | 对 Markdown 源文件执行链接校验，返回包含具体位置的失效链接报告。遵循 `config.exclude`。 |
| **`get_llms_context`** | 获取面向大模型提示词优化的统一 `llms-full.txt` 上下文内容。 |

## 基于 HTTP 的 MCP

[`docmd serve`](../deployment/docmd-serve#mcp-over-http) 可在生产服务器的 `POST /mcp` 路径上开放这些工具。该能力默认关闭：

```json "docmd.config.json"
{
  "serve": {
    "mcp": { "enabled": true, "origins": [] }
  }
}
```

在 HTTP 模式下，所有工具均为只读：`get_llms_context` 会直接返回当前托管站点的 `llms-full.txt`，而不会触发重新构建。携带 `Origin` 请求头的请求必须匹配 `serve.mcp.origins`；不带 `Origin` 的请求（非浏览器 MCP 客户端）会被直接接受。该端点是无状态的，每次请求返回单个 JSON 响应，不维护会话状态。

```bash
claude mcp add --transport http docmd https://docs.example.com/mcp
```

## 协议兼容性说明

`docmd` 完整遵循标准 MCP 规范：

* **传输方式**：本地采用 `stdio`（通过标准输入输出传输 JSON-RPC 2.0 消息）；在 `docmd serve` 下提供无状态 HTTP 传输。
* **日志输出**：带外诊断日志通过 `stderr` 输出，不干扰协议通道。
* **生命周期流程**：`initialize` -> `notifications/initialized` -> 工具调用。
* **暴露能力**：支持 `tools`、`resources` 和 `prompts`。

## 安全控制

* **本地进程沙箱**：`docmd mcp` 严格作为子进程运行，不监听外部网络端口。HTTP 模式默认关闭、严格只读且不内置鉴权；如果文档属于私有内容，请通过前置反向代理保护该端点。
* **路径边界校验**：所有文件 I/O 操作均限制在项目根目录内，且 `read_doc` 仅允许读取源目录中的 Markdown 文件。
* **强制执行 `config.exclude`**：`search_docs`、`list_docs` 和 `validate_docs` 均遵循你在配置中定义的 `config.exclude` Glob 规则，从站点构建中排除的文件和目录同样不会对 MCP 工具可见，确保 AI 代理只能访问有意公开的文档内容。

::: callout tip "何时使用 MCP 与 llms.txt" icon:zap
当 AI 代理需要在编码过程中交互式检索文档、按需读取单页或校验链接时，使用 **MCP**；当需要在单次提示词中直接灌入整站完整文档上下文时，使用 **`llms-full.txt`**。
:::
