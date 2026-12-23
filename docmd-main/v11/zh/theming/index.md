---
title: "外观与品牌"
description: "在 docmd 中定制模板、配色方案、浅色与深色模式、字体排版、图标、静态资源以及自定义 CSS 或 JS。"
type: concept
---

`docmd` 将结构层面的**模板（Templates）**（布局框架、导航界面与 CSS 变量体系）与站点层面的**外观（Appearance）**（配色方案、浅色/深色默认模式、字体、Logo、图标及自定义样式覆盖）清晰分离。你只需修改 `docmd.config.json` 即可全面塑造品牌视觉，无需手改 HTML 模板。

![外观与品牌分层架构示意图](/assets/images/docs/appearance-overview.webp){.size-large .align-centre}

## 探索外观定制指南

::: grids
    ::: grid
        ::: tile "模板系统" url:"./templates.md" icon:"layout-template" description:"在 Default、Classic 和 Summer 模板之间切换，或预览实时配色方案。" /:::
    :::
    ::: grid
        ::: tile "浅色与深色模式" url:"./light-dark-mode.md" icon:"sun-moon" description:"配置默认外观模式、系统偏好检测与配色变量钩子。" /:::
    :::
    ::: grid
        ::: tile "字体与品牌" url:"./fonts-branding.md" icon:"type" description:"设置品牌 Logo、字体预设、Google Fonts 与自定义强调色板。" /:::
    :::
    ::: grid
        ::: tile "自定义 CSS 与 JS" url:"./custom-css-js.md" icon:"paintbrush" description:"覆盖 CSS 自定义属性，或注入作用域样式表和客户端脚本。" /:::
    :::
    ::: grid
        ::: tile "图标" url:"./icons.md" icon:"sparkles" description:"在导航、容器和行内正文中使用内置 Lucide 图标。" /:::
    :::
    ::: grid
        ::: tile "静态资源与 Favicon" url:"./assets-management.md" icon:"image" description:"管理静态文件、工作区共享资源、Favicon 与社交元数据。" /:::
    :::
:::

## 最简外观配置示例

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "indigo",
    "font": "default"
  },
  "logo": {
    "light": "/assets/images/logo-light.png",
    "dark": "/assets/images/logo-dark.png",
    "alt": "My Docs"
  }
}
```
