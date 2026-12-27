---
title: "Agent Skills"
description: "一条命令加载官方 docmd Agent Skills 并启动 Claude Code、Codex、Gemini CLI、OpenCode、Cursor、Copilot、Windsurf 或 Antigravity。"
type: guide
---

使用 `npx docmd-skills`（可独立运行，甚至无需先安装 `@docmd/core`）或 `npx @docmd/core`，一条命令即可安装官方 `docmd` **Agent Skills**（`SKILL.md` 指令包）并启动你的 AI 编程代理。

![MCP 与 Agent Skills 工作流示意图](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## 一条命令启动代理

使用对应代理的参数运行 `npx docmd-skills`，即可将 `docmd` 技能直接安装到该代理的目录并立即启动：

```bash
# 安装 docmd 技能并启动你的编程代理
npx docmd-skills --claude

# 附带自定义初始任务启动
npx docmd-skills --claude "为当前仓库配置 docmd 文档"

# 启动不带开场提示词的空白会话
npx docmd-skills --claude --raw
```

预定义代理参数（`npx docmd-skills` 与 `npx @docmd/core` 均支持）：

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

| 参数 | 代理 | 目标技能目录 | 行为 |
| :--- | :--- | :--- | :--- |
| `--claude` | Claude Code | `.claude/skills` | 安装技能并启动 `claude` |
| `--codex` | OpenAI Codex CLI | `.agents/skills` | 安装技能并启动 `codex` |
| `--gemini` | Gemini CLI | `.gemini/skills` | 安装技能并启动 `gemini` |
| `--opencode` | OpenCode | `.agents/skills` | 安装技能并启动 `opencode` |
| `--copilot` | GitHub Copilot | `.github/skills` | 安装技能并启动 `copilot` |
| `--cursor` | Cursor | `.cursor/skills` | 安装供 Cursor 直接使用的技能 |
| `--windsurf` | Windsurf | `.windsurf/skills` | 安装供 Windsurf 直接使用的技能 |
| `--antigravity` | Antigravity | `.agents/skills` | 安装供 Antigravity 直接使用的技能 |

在任意终端代理参数旁加上 `--no-launch`（或 `--install-only`），即可仅安装技能而不启动其 CLI。

## 使用其他 AI 代理

如果你的编程代理不在上述列表中，`docmd-skills` 遵循开放的 **Agent Skills** 标准（`.agents/skills`），并支持安装到任意自定义目录：

```bash
# 自动检测已有代理目录，或默认安装到 .agents/skills
npx docmd-skills

# 安装到任意自定义代理技能目录
npx docmd-skills ./path/to/your-agent/skills

# 全局安装，跨所有仓库生效
npx docmd-skills install --global
```

你也可以通过 `npx @docmd/core mcp`（`docmd://skills/*`），将任意支持 MCP 的 IDE 直接连接到实时 `docmd` 技能与文档。

## 内置技能包

| 技能包 | 参数 / 筛选名 | 用途 |
| :--- | :--- | :--- |
| **`docmd-skills`** *（默认）* | `user` / `site` | 安装 `docmd`、编写 `docmd.config.json`、页面布局、容器语法（`/:::`）、Cloud Relay、多工作区以及部署配置 |
| **`docmd-writer`** *（默认）* | `writer` | 文档结构设计、清晰表达、目录层级以及面向 AI 可读性的写作规范 |
| **`docmd-dev`** | `--dev` / `dev` | 使用自定义插件（`definePlugin`）、模板（`defineTemplate`）和引擎任务扩展 `docmd` |

## 命令与参数

| 命令 | 说明 |
| :--- | :--- |
| `npx docmd-skills --<agent> [prompt]` | 为该代理安装技能并启动（可附带自定义初始任务） |
| `npx docmd-skills --<agent> --raw` | 安装技能并打开空白交互式会话 |
| `npx docmd-skills --<agent> --no-launch` | 为该代理安装技能但不启动其 CLI |
| `npx docmd-skills install [dir]` | 自动检测本地代理目录，或安装到 `[dir]` |
| `npx docmd-skills install --global` | 安装到用户主目录的全局代理目录（`~/.claude`、`~/.agents` 等） |
| `npx docmd-skills install --all` | 安装全部三个技能包（`docmd-skills`、`docmd-writer`、`docmd-dev`） |
| `npx docmd-skills status` | 查看检测到的代理目录及已安装的技能版本 |
| `npx docmd-skills remove [dir]` | 彻底移除已安装的 `docmd` 技能目录 |

以上所有命令同样适用于 `npx @docmd/core skills ...`，或顶层快捷形式 `npx @docmd/core --claude` / `--codex` / `--gemini`。

## 相关内容

::: grids
    ::: grid
        ::: tile "MCP 服务器" url:"./mcp-server.md" icon:"terminal" description:"将 Agent Skills 与 docmd mcp 搭配使用，让 IDE 能够实时检索和校验文档。" /:::
    :::
    ::: grid
        ::: tile "MCP 与 Agent Skills 博客指南" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"将 Cursor 和 Claude 接入文档仓库的实战工作流。" /:::
    :::
:::
