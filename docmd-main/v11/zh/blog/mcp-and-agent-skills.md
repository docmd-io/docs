---
title: "通过 MCP 与 Agent Skills 将文档接入 Cursor 和 Claude"
description: "结合 docmd mcp 与 docmd skills，让编程智能体实时检索文档、校验断链，并准确编写符合 v0.11 规范的 Markdown，彻底告别幻觉。"
layout: article
date: "2026-12-18"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "MCP", "Skills"]
cover: "/assets/images/blog/mcp-and-agent-skills.webp"
backLabel: "返回博客"
---

AI 编程智能体在处理文档仓库时常常力不从心，背后有两个明确原因：一方面它们会凭训练记忆胡乱猜测过时的配置语法；另一方面它们只能在几十个 Markdown 文件里盲目 grep，完全不了解站点的路由和导航结构。将 **`docmd skills`** 与 **`docmd mcp`** 结合使用，无需任何外部服务即可在本地彻底解决这两大难题。

## 第 1 步：安装与版本匹配的 Agent Skills

在你的仓库中运行 `docmd skills install`，直接将精心整理好的 `SKILL.md` 指南包写入对应智能体的 skills 目录（`.cursor/skills`、`.claude/skills`、`.agents/skills`、`.github/skills`、`.gemini/skills` 或 `.windsurf/skills`）：

```bash
# 安装核心站点编写指南包
npx @docmd/core skills install

# 或一次性安装站点编写、技术写作与插件/模板开发全部指南包
npx @docmd/core skills install --all
```

每次升级 `@docmd/core` 后，运行 `npx @docmd/core skills update`，即可让智能体的指令集始终与当前安装版本的配置 Schema、容器语法（`/:::`）和 CLI 参数保持严格一致。

## 第 2 步：连接本地 stdio MCP 服务器

Agent Skills 负责教会助手 `docmd` 的*工作方式*，而内置的 Model Context Protocol 服务器（`docmd mcp`）则赋予 IDE 针对你实际文档工作区的实时读取与校验能力。

将 `docmd` 添加到 Cursor、Claude Desktop 或 Windsurf 的 MCP 配置中：

```json "mcp.json"
{
  "mcpServers": {
    "docmd": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your-docs-repo"
    }
  }
}
```

现在，你的助手可以直接查询工作区的搜索索引、检查导航树、连同完整 frontmatter 一起读取指定页面，并在提交修改前自动校验断链。

## 日常写作体验的变化

两者同时接通后：

- 当你说 *"添加一个使用 reference 布局并带有 POST 徽章的新 API 接口页面"* 时，助手一次就能产出合规的 `docmd.config.json`、`navigation.json` 以及标准的 `/:::` 容器语法。
- 当你说 *"检查重命名这个章节后有没有内部链接失效"* 时，助手会直接在工作区路由图上运行结构化校验，而不是使用脆弱的正则扫描。
- 一切均通过 stdio 在本地运行，零网络暴露。

## 延伸阅读

- [Agent Skills 参考](../reference/skills.md)
- [MCP 服务器参考](../reference/mcp-server.md)
- [Doctor 诊断与安全审计](../reference/doctor.md)
