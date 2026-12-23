---
title: "生产服务器（docmd serve）"
description: "以生产服务器模式运行 docmd：启动时构建一次，在固定端口提供服务，并支持按需开启插件操作与基于 HTTP 的 MCP 接口。"
---

`docmd serve` 会在启动时构建一次站点，并通过 Node.js 进程对外提供服务。它是 `docmd dev` 的生产环境对应命令，类似于 Vite 中的 `preview` 或 Next.js 中的 `start`。你可以将它部署在反向代理之后、容器之中，或任何纯静态托管无法满足需求的场景（例如插件需要向站点写入数据时）。

如果只需要托管纯静态站点，运行 `docmd build` 并配合任意静态托管服务（NGINX、Caddy、Vercel 等）依然是最简单的选择。

```bash
npx @docmd/core serve [--host <address>] [--port <number>] [--config <path>]
```

## 与开发服务器的区别

| | `docmd dev` | `docmd serve` |
| :--- | :--- | :--- |
| 构建方式 | 开发模式构建，每次变更重新构建 | 生产模式构建，仅在启动时构建一次 |
| 文件监听与热重载 | 是 | 否 |
| 自动打开浏览器 | 是 | 否 |
| 端口被占用时 | 自动递增尝试下一个端口 | 以退出码 1 终止 |
| 默认监听地址 | `127.0.0.1` | `127.0.0.1` |
| 插件操作（Actions） | 对开发服务器托管的页面默认开启 | 默认关闭，需通过 `serve.actions` 开启 |
| 健康检查端点 | 无 | `GET /healthz` |

`serve` 在启动时会先绑定端口，随后清空输出目录并执行构建。在构建完成前，所有请求都会收到 `503 Service Unavailable` 及 `Retry-After: 1` 响应头。如果输出目录包含项目根目录或源文件目录，为避免误删源码，命令会直接拒绝启动。目前暂不支持多项目工作区（Workspaces）。

收到 `SIGTERM` 或 `SIGINT` 信号时，进程会执行优雅关闭：等待进行中的请求最多 4 秒完成处理，随后以退出码 0 退出。`docmd stop` 命令同样可以停止 `serve` 进程。

## 监听地址与端口

监听地址与端口按以下优先级依次解析，先命中者生效：

1. 命令行参数 `--host` 和 `--port`；
2. 环境变量 `DOCMD_HOST` 和 `PORT`；
3. 配置文件中的 `serve.host` 和 `serve.port`；
4. 默认值 `127.0.0.1` 和 `3000`。

如需接收来自其他机器或容器外部的连接，请绑定 `0.0.0.0`：

```bash
npx @docmd/core serve --host 0.0.0.0 --port 8080
```

## 配置说明

`serve` 中的所有字段均为可选。以下是默认配置：

```json "docmd.config.json"
{
  "serve": {
    "host": "127.0.0.1",
    "port": 3000,
    "actions": { "enabled": false, "origins": [], "identityHeader": null },
    "mcp": { "enabled": false, "origins": [] }
  }
}
```

| 字段 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `host` | `127.0.0.1` | 绑定的网络接口地址。 |
| `port` | `3000` | 监听端口号。 |
| `actions.enabled` | `false` | 是否在同一端口通过 WebSocket 接收 [插件操作](#plugin-actions)。仅在值为 `true` 时启用。 |
| `actions.origins` | `[]` | 允许建立操作 WebSocket 连接的完整源地址列表，例如 `https://docs.example.com`。启用 actions 时必填。 |
| `actions.identityHeader` | `null` | 由负责身份认证的反向代理注入的请求头名称。未配置时，插件发起的所有写入操作都会被拒绝。 |
| `mcp.enabled` | `false` | 是否在 `POST /mcp` 提供 [基于 HTTP 的 MCP 工具](#mcp-over-http)。仅在值为 `true` 时启用。 |
| `mcp.origins` | `[]` | 允许从浏览器发起 `/mcp` 调用的完整源地址列表。 |

`build` 和 `dev` 会忽略 `serve` 配置块。`serve` 会在启动时进行严格校验：如果某条 origin 不是完整的 `http(s)` 源地址（不接受通配符 `*`）、开启了 actions 却未配置 origins，或者 `identityHeader` 不是合法的请求头名称（例如误填为 `cookie`），进程会列出全部问题并以退出码 1 退出。

启动横幅会清晰显示当前启用的功能状态：

```text
Local Access    http://127.0.0.1:3000
Serving from    ./site
Actions         on (origins: https://docs.example.com; writes need x-auth-request-user)
MCP             on at POST /mcp (read-only; no browser origins)
```

## 服务端点

| 路径 | 说明 |
| :--- | :--- |
| `GET`/`HEAD /healthz` | 站点构建完成后返回 `200` 及 `{"status":"ok","version":"<docmd version>"}`，构建前返回 `503`。适用于容器与负载均衡健康检查。 |
| `POST /mcp` | 当 `serve.mcp.enabled` 为 `true` 时提供基于 HTTP 的 MCP 接口；否则 `/mcp` 仅作为普通站点路径处理。 |
| WebSocket 升级请求 | 当 `serve.actions.enabled` 为 `true` 时处理插件操作连接；否则返回 `404`。 |
| 其他所有路径 | 从输出目录提供已构建的站点文件。 |

## 插件操作 {#plugin-actions}

声明了 `requiresLiveServer` 并注册了 `actions` 的插件（例如 [Threads 讨论串](../plugins/threads)）仅在实时服务器托管时生效。`dev` 模式下始终开启；在 `serve` 模式下需显式配置开启：

```json "docmd.config.json"
{
  "serve": {
    "actions": {
      "enabled": true,
      "origins": ["https://docs.example.com"],
      "identityHeader": "x-auth-request-user"
    }
  }
}
```

开启插件操作后：

* 构建产物会包含实时服务器插件的客户端资源以及 `docmd-api.js` 桥接脚本；当页面通过 HTTPS 提供服务时，脚本会自动通过 `wss://` 回连。
* WebSocket 升级请求必须携带列在 `origins` 中的 `Origin` 请求头，其他源地址或缺失该头部的请求都会返回 `403`。这里应填写读者访问的公网源地址，而非服务器内部地址。
* 读取操作、Worker 任务以及重建请求对所有通过校验的连接开放。
* 通过 `ctx.writeFile` 和 `ctx.source` 执行的写入操作需要可信身份：仅当配置了 `identityHeader` **且** WebSocket 升级请求携带了非空的该请求头时才允许写入，其值会作为 `ctx.caller.identity` 传递给插件。
* 由插件操作写入的文件会触发重新构建，并通过 `system:rebuilt` 事件通知所有已连接的客户端。`serve` 不会强制刷新用户的页面。

如果某个插件在 `onServerReady` 钩子中执行失败，`serve` 会以退出码 1 退出，不会开启端口监听。

### 反向代理后的身份传递

`docmd` 本身不内置用户登录系统。`identityHeader` 用于指定带认证功能的反向代理为每个转发请求注入的请求头，例如 oauth2-proxy 注入的 `X-Auth-Request-User`。

请使用传递稳定用户 ID 的请求头，不要使用电子邮箱地址。插件可能会将该身份写入站点文件：例如 [Threads](../plugins/threads#under-docmd-serve-identity) 会将其写入 Markdown 源文件以及嵌入每个页面的数据文件中，并且会主动拒绝看起来像电子邮箱的身份写入请求。

::: callout warning "只信任受你反向代理完全控制的请求头" icon:shield-alert
`docmd` 无法判断请求头是由谁设置的。仅在同时满足以下两个条件时该请求头才可信：

* 反向代理会为每个转发的请求设置该请求头，并清除客户端自行发送的同名请求头；
* 客户端无法绕过反向代理直接访问 `serve` 端口（将地址绑定到 `127.0.0.1`，或将端口隔离在私有网络内）。

只要上述任一条件不成立，任何人都可能冒充他人执行写入操作。保持 `identityHeader` 未设置即可始终拒绝写入。
:::

## 基于 HTTP 的 MCP 接口 {#mcp-over-http}

设置 `serve.mcp.enabled: true` 可在 `POST /mcp` 暴露 [MCP 服务器](../reference/mcp-server) 的所有工具，让 AI 智能体无需本地拉取代码仓库即可搜索和阅读已部署的在线文档。

```json "docmd.config.json"
{
  "serve": {
    "mcp": { "enabled": true }
  }
}
```

* **只读模式**：提供与 `docmd mcp` 相同的工具，但通过 HTTP 调用不会向磁盘写入任何内容；`get_llms_context` 会直接返回当前托管站点的 `llms-full.txt`，而不是重新构建。
* **复用服务器配置**：所有工具共享 `serve` 启动时使用的配置文件（包括 `--config` 参数），且 `read_doc` 仅返回源目录内的 Markdown 文件，绝不返回被 `exclude` 排除的页面。
* **源地址校验规则**：携带 `Origin` 请求头（所有浏览器在发送 `POST` 请求时都会附带）的请求必须匹配 `mcp.origins`，否则返回 `403`。不携带 `Origin` 的请求（来自非浏览器的 MCP 客户端）会被正常放行。这可以防止恶意网站（及 DNS 重绑定攻击）通过读者的浏览器调用工具。
* **传输协议**：无状态 HTTP MCP 传输：每次 `POST` 返回单条 JSON 响应，支持批量请求，不维护会话也不使用事件流。请求体上限为 1 MiB，非 `POST` 请求返回 `405`。

该端点本身不包含认证逻辑。如果你的文档属于私有站点，请使用与站点其余部分相同的反向代理来保护 `/mcp`。

以 Claude Code 为例连接该端点：

```bash
claude mcp add --transport http docmd https://docs.example.com/mcp
```

## Docker

官方 [Docker 镜像](./docker) 默认运行 `docmd serve --host 0.0.0.0`，其内置健康检查会自动请求 `/healthz`。
