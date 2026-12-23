---
title: "使用 Cloud Relay 为静态文档添加零后端 AI 助手"
description: "通过顶层 cloud 配置，五分钟内将托管在 GitHub Pages、Cloudflare 或 Netlify 上的静态文档接入基于自有密钥（BYOK）的文档问答 AI 助手。"
layout: article
date: "2026-12-22"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "Cloud Relay"]
cover: "/assets/images/blog/ai-assistant-setup.webp"
backLabel: "返回博客"
---

GitHub Pages、Cloudflare Pages 和 Netlify 等静态文档托管服务既经济稳定又加载飞快，但要加入一个 AI 问答助手，通常却会迫使你搭建 API 网关、轮换密钥并维护代理服务器。**Cloud Relay** 彻底消除了这层后端负担：你的 Markdown 站点依然保持 100% 纯静态，同时通过锁定来源域名的中继服务，使用你自己的加密 AI 服务商密钥提供有据可依的文档问答。

## 为什么顶层 cloud 配置很重要

在 `docmd` v0.11 中，`@docmd/plugin-ai` 默认为按需启用，因此普通文档站点不会附带任何多余的 AI 脚本或 CSS。当你准备好开启助手时，只需在 `docmd.config.json` 中声明一个顶层 `cloud` 配置块：

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "关于我们的 SDK、CLI 或部署配置，欢迎随时提问。",
      "suggestions": [
        "如何配置多项目工作区？",
        "离线语义搜索是如何工作的？"
      ]
    }
  }
}
```

## 连接你的 BYOK 服务商密钥

::: steps
1. 登录 [cloud.docmd.io](https://cloud.docmd.io)，为你的文档站点创建一个项目。
2. 打开项目的 **Configuration** 标签页，添加生产域名（例如 `docs.acme.dev`），并仅在本地调试期间保留 localhost 测试权限。
3. 选择任意 `aiplug` 官方支持的服务商（OpenAI、Anthropic、Google Gemini、Groq、DeepSeek 或 OpenRouter），挑选一个响应迅速的模型，粘贴你的 API 密钥，然后点击 **Test connection**。
4. 从 **Integration** 面板复制生成的 `projectId` 填入 `docmd.config.json`，并执行 `npx @docmd/core build`。
:::

你的服务商密钥在 Cloud Relay 中以静态加密方式保存，绝不会出现在编译后的 HTML 或客户端 JavaScript 中。

## 通过 thinking 控制优化响应延迟

推理模型在流式输出第一个字之前，往往需要额外花费数秒生成隐藏的思考令牌，这在快捷文档检索浮窗中会显得迟缓。`docmd` 默认将 `thinking` 设为 `false`，让答案能够立即开始流式呈现。

如果你的文档涉及复杂的数学推导或深层架构排错，更看重深度推理而非首字速度，可以显式开启：

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": "low"
    }
  }
}
```

## 复盘真实读者提问

上线后，打开 Cloud Relay 的 **Analytics** 标签页，即可查看总查询量、平均延迟以及提问最频繁的文档页面。那些反复触发同类助手提问的页面，正是最明确的信号：说明对应文档的标题、示例或错误说明值得进一步打磨。

## 延伸阅读

- [Cloud Relay 配置](../configuration/cloud.md)
- [AI 助手插件参考](../plugins/ai.md)
- [aiplug 服务商目录](/aiplug/)
