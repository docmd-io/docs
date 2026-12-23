---
title: "用工作区、多版本与多语言运行多项目文档中心"
description: "在单个 docmd 仓库中统一整合工作区子项目、版本管理、多语言回退、版本徽章以及隐藏式实时演示站。"
layout: article
date: "2026-12-10"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["架构", "工作区", "i18n"]
cover: "/assets/images/blog/multi-repo-workspaces.webp"
backLabel: "返回博客"
---

文档很少会永远只对应一个单一产品。一旦你的团队同时维护一个 CLI、两套 SDK 和若干配套库，往往不得不面临两难：要么拆分成彼此割裂的子域名（导航和搜索全部断开），要么在五条独立的 CI 流水线之间硬拼反向代理规则。`docmd` 在单个仓库和一次 `site/` 构建中原生支撑完整的多项目文档中心。

## 设计根级工作区结构

`docs.docmd.io` 自身就采用这一模式：通过一个根级 `docmd.config.json`，将核心文档挂载在 `/`，将配套库挂载在 `/search`、`/assistant`、`/lite-audit` 和 `/aiplug` 下，并将实时模板展示站挂载在 `/templates/*`：

```json "docmd.config.json"
{
  "template": "default",
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "title": "docmd", "prefix": "/", "src": "docmd-main" },
        { "title": "docmd search", "prefix": "/search", "src": "docmd-search" }
      ],
      "Libraries": [
        { "title": "lite-audit", "prefix": "/lite-audit", "src": "lite-audit" },
        { "title": "aiplug", "prefix": "/aiplug", "src": "aiplug" }
      ],
      "Templates": [
        { "title": "Default", "prefix": "/templates/default", "src": "templates/default" },
        { "title": "Default: Indigo", "prefix": "/templates/default-indigo", "src": "templates/default-indigo", "hidden": true }
      ]
    }
  }
}
```

三个细节让大型工作区依然对读者清爽友好：

- **分组项目切换器**：按分组标题（`Core`、`Libraries`、`Templates`）归类相关产品，而非堆砌成一条冗长的扁平列表。
- **默认简洁名称（`showPath: false`）**：除非显式设置 `showPath: true`，否则下拉菜单中自动隐藏原始 `/prefix` 路径。
- **隐藏子项目（`hidden: true`）**：可将实时调色板演示或内部沙箱同样编译进 `site/`，同时不打扰切换器菜单的整洁。

## 在核心项目中叠加多版本与多语言

子项目会自动继承根级默认配置（如 `cloud`、`layout.banners` 和共享 `assets/`），并在各自的本地 `docmd.config.json` 中独立声明 `versions` 与 `i18n`：

```json "docmd-main/docmd.config.json"
{
  "versions": {
    "current": "11",
    "position": "sidebar-top",
    "all": [
      { "id": "11", "dir": "v11", "label": "v0.11.0", "tag": "latest" },
      { "id": "10", "dir": "v10", "label": "v0.10.0" }
    ]
  },
  "i18n": {
    "default": "en",
    "position": "sidebar-top",
    "locales": [
      { "id": "en", "label": "English" },
      { "id": "de", "label": "Deutsch" },
      { "id": "es", "label": "Español" },
      { "id": "zh", "label": "中文" }
    ]
  }
}
```

当侧边栏同一行中带有 `tag` 徽章的版本下拉框与语言切换器并排显示时，`docmd` 的自适应紧凑切换器会在水平宽度受限时自动将语言选择器折叠为翻译图标，点击后再展开完整列表。

## 跨 20+ 项目的极速增量构建

默认开启 `.docmd/` 增量缓存后，修改 `docmd-main` 中的某篇指南时，未改动的配套库项目和模板演示会自动跳过重新编译。调整结构后，运行一次 `npx @docmd/core doctor` 即可全量校验所有跨项目链接。

## 延伸阅读

- [多项目工作区](../configuration/workspaces.md)
- [版本管理配置](../configuration/versioning.md)
- [多语言本地化配置](../configuration/localisation/index.md)
