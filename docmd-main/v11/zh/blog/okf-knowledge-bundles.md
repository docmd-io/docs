---
title: "为什么 AI 智能体需要知识图谱，而不仅是一份站点地图"
description: "如何组织带类型的概念节点、清晰元数据与交叉引用链接，让 Open Knowledge Format (OKF) 知识包与 llms.txt 形成互补。"
layout: article
date: "2026-12-12"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "OKF"]
cover: "/assets/images/blog/okf-knowledge-bundles.webp"
backLabel: "返回博客"
---

[`@docmd/plugin-okf`](../plugins/okf.md) 会在每次构建时同步编译一份 [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)（OKF）知识包。如果说 [`llms.txt`](../plugins/llms.md) 给 AI 模型提供的是扁平页面列表，那么 OKF 则是把整个文档站点组织成一张带类型的 Wiki 知识图谱，让智能体能够按需遍历。

## Wiki 知识图谱，而非目录树

人类读者习惯通过侧边栏自顶向下浏览文档目录；而编程智能体往往是横向跳转，从一个 API 接口跳到它的鉴权模型、错误码定义和部署约束。

OKF 将这份契约设计得极为精简：

1. **仅需一个必填字段**：每个概念都声明一个 `type`（如 `api`、`guide`、`reference`、`runbook`、`concept`）。
2. **生产者与消费者解耦**：任意构建工具都可以输出 OKF，任意智能体、搜索引擎或可视化工具都可以消费它。
3. **只定义格式，不绑定平台**：`site/okf/` 中全是纯 YAML 和 Markdown 文件，不依赖任何专有云服务。

## 生成的知识包结构剖析

::: filetree "site/okf/"
okf/
  **okf.yaml** # 带类型的概念清单，含标签、路径与描述
  index.md # 按概念类型分组的目录索引
  concepts/
    api-authentication.md
    multi-project-workspaces.md
  graph/ # 当 plugins.okf.graph 为 true 时生成
    index.html
    graph.json
  _meta/
    bundle.json
    lint-report.txt
:::

## 分配清晰准确的概念类型

`@docmd/plugin-okf` 会根据 URL 前缀自动推断 `type`（`/api/` -> `api`、`/reference/` -> `reference`、`/guides/` -> `guide`），你也可以在 frontmatter 中显式覆写：

```yaml
---
type: api
title: "Authentication API"
description: "OAuth 2.0 and JWT token verification flow for the Projects API."
tags: ["auth", "security"]
---
```

当每个页面都明确声明 `type` 和直白的 `description` 时，智能体扫描 `okf.yaml` 就能立刻分辨哪个文件是可执行的 API 规范，哪个文件是概念综述。

## 用交叉链接构建知识图谱

`graph.json` 中的节点关系直接来源于文档内部的 Markdown 链接。引入前置依赖时向前链接（例如 [MCP 与 Agent Skills](./mcp-and-agent-skills.md)），并在配套指南中建立反向引用（例如 [接入 AI 助手](./ai-assistant-setup.md)）。无需给每个重复出现的名词都加链接，保持有意义的边才能让图谱结构清晰敏锐。

## 何时同时使用 OKF 与扁平 AI 上下文

- **扁平上下文（`llms.txt`）**：最适合 50 页以下的中小型站点，智能体可以一次性读完。
- **类型化图谱（`okf/okf.yaml`）**：最适合大型文档站点，避免一次性加载全站浪费上下文窗口令牌；智能体会先阅读清单，再精准按需拉取相关概念。

如果想把某个页面从 OKF 中排除但仍保留在站内搜索里，可在 frontmatter 中设置 `okf: false`。若希望从所有下游消费者（搜索、Sitemap、`llms.txt` 和 OKF）中完全排除，则设置 `noindex: true`。

## 需要避免的四个常见误区

### 忽略显式概念类型

如果清单里 80% 的条目都回退为默认的 `concept`，智能体就无法区分操作指南和 API 参考。请在不同栏目中统一标注 `type` frontmatter。

### 留下没有任何入链的孤立页面

没有被其他页面引用的文档在 `graph.json` 中会成为孤立节点。请至少在对应的父级概览页或 **相关内容** 区块中链接到它。

### 撰写晦涩难懂的描述

使用直白完整的自然语言描述（如 *"根据事件流计算的周活跃用户数"*），而不是内部黑话缩写（如 *"WAU (ms)"*）。

### 跳过质量报告检查

每次 `docmd build` 后检查 `site/okf/_meta/lint-report.txt`，在上线前及时发现缺少类型的概念、断链和孤立节点。

## 延伸阅读

- [OKF 知识包插件参考](../plugins/okf.md)
- [LLMs 插件参考](../plugins/llms.md)
- [使用 Cloud Relay 接入 AI 助手](./ai-assistant-setup.md)
