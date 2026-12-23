---
title: "Agent Skills"
description: "通过 docmd skills 将官方 docmd Agent Skills 安装并同步到 Cursor、Claude Code、GitHub Copilot、Antigravity 和 Windsurf。"
type: reference
---

`docmd skills`（由 `@docmd/skills` 驱动）可将精选且与版本精确匹配的 **Agent Skills**（`SKILL.md` 指令包）直接安装到你的项目仓库或用户主目录中，帮助编码代理准确编写 `docmd` v0.11 的配置、容器、插件和模板，避免产生过时语法幻觉。

![MCP 与 Agent Skills 工作流示意图](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## 快速安装

```bash
# 自动检测你的 IDE 技能目录并安装核心站点写作技能包
npx @docmd/core skills install

# 全局安装，跨所有项目生效
npx @docmd/core skills install --global

# 安装全部技能包（站点写作、技术文档规范与框架扩展开发）
npx @docmd/core skills install --all
```

独立命令 `npx docmd-skills`（`v2.0.0+`）已直接代理至 `@docmd/skills`，支持完全一致的子命令与参数。

## 内置技能包

| 技能包 | 参数 / 筛选名 | 用途 |
| :--- | :--- | :--- |
| **`docmd-skills`** *（默认）* | `user` / `site` | 编写 `docmd.config.json`、页面布局、容器语法（`/:::`）、Cloud Relay、多工作区以及部署配置 |
| **`docmd-writer`** | `writer` | 技术文档结构设计、表达风格、目录层级以及面向 AI 可读性的写作规范 |
| **`docmd-dev`** | `--dev` / `dev` | 使用自定义插件（`definePlugin`）、模板（`defineTemplate`）和引擎任务扩展 `docmd` |

## 自动检测的代理目录

当省略 `--target` 参数时，`docmd skills install` 会自动检测项目中已存在的代理技能目录：

- `.agents/skills`
- `.claude/skills`
- `.cursor/skills`
- `.github/skills`
- `.gemini/skills`
- `.windsurf/skills`

你也可以使用 `--target <path>`（别名 `-t`、`--dir`）显式指定目标安装目录。

## 子命令与参数

| 命令 | 说明 |
| :--- | :--- |
| `docmd skills install [dir]` | 将选定的技能包安装到自动检测或指定的目录中 |
| `docmd skills update` / `sync` | 更新已安装的技能包，使其与当前 `@docmd/core` 版本保持一致 |
| `docmd skills status` | 查看当前已安装的技能包及其版本状态 |
| `docmd skills remove` / `uninstall` | 彻底移除已安装的 `docmd` 技能目录 |

## 相关内容

::: grids
    ::: grid
        ::: tile "MCP 服务器" url:"./mcp-server.md" icon:"terminal" description:"将 Agent Skills 与 docmd mcp 搭配使用，让 IDE 能够实时检索和校验文档。" /:::
    :::
    ::: grid
        ::: tile "MCP 与 Agent Skills 博客指南" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"将 Cursor 和 Claude 接入文档仓库的实战工作流。" /:::
    :::
:::
