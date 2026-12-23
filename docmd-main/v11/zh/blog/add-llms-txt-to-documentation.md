---
title: "如何为文档站点添加 llms.txt、OKF 知识包与 MCP 服务器"
description: "为什么传统 HTML 文档难以被 AI 助手有效读取，以及 docmd 如何自动生成 llms.txt、llms-full.txt、Open Knowledge Format 知识图谱和本地 MCP 服务器。"
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "llms.txt", "MCP", "OKF"]
cover: "/assets/images/blog/add-llms-txt-to-documentation.webp"
backLabel: "返回博客"
---

如今，越来越多开发者在点击侧边栏链接之前，会先通过 Cursor、Claude Code、ChatGPT 或 Perplexity 来发现和学习工具。当 AI 爬虫或编程智能体抓取常规 SPA 文档站点时，往往会撞上 JavaScript 空壳、大量导航样板代码和零碎的 HTML，而不是清晰的技术正文。

三种开放格式在不同层级上干净地解决了这一问题：**`llms.txt`** 面向 Web 发现，**Open Knowledge Format (OKF)** 面向结构化概念图谱，**MCP (Model Context Protocol)** 面向本地 IDE 实时查询。`docmd` 无需安装任何额外插件，开箱即原生内置全部三项能力。

## 1. 自动生成 `llms.txt`、`llms-full.txt` 与 `llms.json`

每次执行 `docmd build` 都会自动运行 `@docmd/plugin-llms`，并在站点根目录写入三个机器可读文件：

- `/llms.txt`：简洁的 Markdown 索引，列出每个页面的标题、简介和规范 URL。
- `/llms-full.txt`：完整的单文件 Markdown 语料，可直接粘贴或流式输入到长上下文大语言模型中。
- `/llms.json`：类型化 JSON 清单，便于自动化数据摄取流水线消费。

在 `docmd.config.json` 中配置规范的 `url`，确保生成的链接均为绝对地址：

```json "docmd.config.json"
{
  "title": "My Library Docs",
  "url": "https://docs.example.com"
}
```

`docmd` 还会自动在页面的 `<head>` 头部注入 `<link rel="alternate">` 发现标签。

## 2. Open Knowledge Format（`okf/`）知识包

`llms-full.txt` 非常适合小型站点，但对于多版本或超过 500 页的大型文档仓库而言，往往会超出实用的提示词预算。默认启用的 `@docmd/plugin-okf` 会将文档编译为结构化的 `site/okf/` 知识包，包含 `okf.yaml` 元数据、带类型的概念文件以及显式的跨页关联关系，让 RAG 流水线只精准检索所需概念。

## 3. 使用 `docmd mcp` 进行本地 IDE 实时查询

当贡献者或用户在 Cursor、Claude Desktop 或 Claude Code 中工作时，无需复制文件，即可通过 `stdio` JSON-RPC 2.0 直接查询本地文档：

```json "claude_desktop_config.json"
{
  "mcpServers": {
    "my-docs": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your/docs"
    }
  }
}
```

内置 MCP 服务器对外暴露了六个受沙箱保护的工具（`search_docs`、`list_docs`、`read_doc`、`get_config`、`validate_docs` 与 `get_llms_context`），并自动屏蔽 `stdout` 上的终端横幅，确保 JSON-RPC 数据流能够干净解析。

## 4. 编写更易于 AI 智能体精准检索的文档

生成这些文件只是第一步，正文结构决定了智能体能否引用到正确答案：

- **开篇直接给出答案**：在每个页面标题或 `H2` 标题下的前两句话中，写明核心定义、环境要求和主要命令。
- **保持标题简洁直观**：避免在标题中放入代码围栏或晦涩缩写（`H2` 和 `H3` 既构成人类阅读目录，也充当 RAG 分块标签）。
- **明确写出默认值与约束**：写清确切的默认条件（如 `Node.js 20+`、默认 `false`、`MIT 许可证`），不要使用含糊表述。
- **配合 Agent Skills 使用**：运行 `npx @docmd/core skills install`，直接将与当前版本匹配的 `SKILL.md` 指南写入你的 IDE 目录。

## 相关参考

- [LLM 上下文插件（`llms.txt`）](../plugins/llms.md)
- [OKF 知识包插件](../plugins/okf.md)
- [MCP 服务器参考](../reference/mcp-server.md)
- [Agent Skills](../reference/skills.md)
