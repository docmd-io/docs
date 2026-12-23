---
title: "自定义 CSS 与 JS"
description: "在 docmd 站点中注入自定义 CSS 和 JavaScript 文件，扩展页面样式、品牌视觉与客户端交互行为。"
---

虽然 `docmd` 内置主题已经提供了灵活的视觉默认效果，但你仍可以通过 `docmd.config.json` 中的 `theme.customCss` 和 `theme.customJs` 数组选项，注入自定义样式表和交互脚本。

## 自定义样式与脚本配置

自定义样式表和客户端脚本统一配置在 `theme` 配置块下：

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "customCss": [
      "/assets/css/branding.css"
    ],
    "customJs": [
      "/assets/js/feedback-widget.js"
    ]
  }
}
```

::: callout info title:"向后兼容" icon:history
在早期版本的 `docmd` 中，自定义 JavaScript 和 CSS 分别配置在顶层 `"customJs"` 和 `"customCss"` 数组中。这两个顶层键目前仍作为兼容回退被完整支持，但推荐采用嵌套在 `"theme"` 下的现代标准写法。
:::

## 自定义 CSS 覆盖

使用 `theme.customCss` 覆盖默认主题变量或添加新的布局样式规则：

```json "docmd.config.json"
{
  "theme": {
    "customCss": [
      "/assets/css/branding.css"
    ]
  }
}
```

### 生效流程

1. 将 CSS 文件放入项目的资源目录中（例如 `docs/assets/css/branding.css`）。
2. 构建时 `docmd` 会自动将该资源复制到输出目录，并在页面头部注入对应的 `<link>` 标签。
3. 自定义 CSS 会在主题样式**之后**加载，确保你的自定义声明可以干净利落地覆盖默认主题样式。

## 自定义 JavaScript 集成

使用 `theme.customJs` 注入客户端脚本，实现自定义交互功能或接入第三方统计服务：

```json "docmd.config.json"
{
  "theme": {
    "customJs": [
      "/assets/js/feedback-widget.js"
    ]
  }
}
```

### 适配 SPA 路由生命周期

自定义脚本会加载在 `<body>` 元素的末尾。由于 `docmd` 在客户端导航时以**单页应用（SPA）**模式运行：

* 点击站内链接时不会发生整页刷新。
* 需要查询 DOM 或绑定事件监听器的脚本应订阅 SPA 路由生命周期事件，以确保切换页面后仍能重新初始化。

完整的事件签名与代码示例请参阅[浏览器与事件 API](../api/browser.md)。

## 层叠加载顺序

样式表与脚本遵循可预测的三阶段加载顺序，确保你的自定义规则始终拥有最高优先级：

1. **核心与主题**：首先加载基础样式与配色方案。
2. **模板与插件**：接着加载结构化布局模板与插件资源。
3. **自定义 CSS 与 JS**：最后加载 `customCss` 与 `customJs`，确保自定义声明能够覆盖默认规则。

如需了解结构级布局定制，请参阅[模板系统](templates.md)。

::: callout tip "隔离自定义样式作用域" icon:lightbulb
建议在 `assets/` 下分别维护 `/css` 和 `/js` 子目录，保持资源结构整洁。在 `branding.css` 中使用明确的类名可以有效避免与核心 `docmd` 容器样式产生冲突。
:::
