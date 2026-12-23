---
title: "参考手册"
description: "docmd CLI 命令、doctor 诊断工具、Agent Skills、本地 MCP 服务器与实时编辑器的完整参考。"
type: reference
---

本参考手册涵盖日常 CLI 命令、站点诊断、AI 代理工具以及浏览器端实时编译能力。如果你需要查阅 Node.js 编程接口以及插件/模板开发文档，请参阅 [API 参考](../api/index.md)。

![CLI 与开发者工具参考示意图](/assets/images/docs/reference-cli.webp){.size-large .align-centre}

## 参考页面列表

| 页面 | 说明 |
| :--- | :--- |
| **[CLI 命令](./cli-commands.md)** | 全部 14 个 `docmd` 命令（`init`、`dev`、`build`、`serve`、`live`、`migrate`、`deploy`、`stop`、`add`、`remove`、`skills`、`doctor`、`mcp`、`validate`）及完整参数 |
| **[Doctor 与安全审计](./doctor.md)** | 支持工作区的配置校验、失效链接、标题锚点以及 `lite-audit` 静态安全检查 |
| **[Agent Skills](./skills.md)** | 将与版本匹配的 `SKILL.md` 写作技能包安装到 Cursor、Claude Code、Copilot、Windsurf 和 Antigravity |
| **[MCP 服务器](./mcp-server.md)** | 通过 Model Context Protocol（`docmd mcp`）向编码代理开放你的文档库 |
| **[实时编辑器](./live-api.md)** | 通过 `docmd live` 与 `@docmd/live` 实现免安装的浏览器端实时编译 |
