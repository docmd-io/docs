---
title: "实时编辑器"
description: "在本地运行全新设计的 @docmd/live 浏览器 Markdown 工作室、构建独立静态部署包，或在 Web 应用中嵌入实时编译能力。"
type: reference
---

`@docmd/live` 完全在浏览器内运行 `docmd` Markdown 解析器与 Default UI v2 渲染器，无需任何服务端后端。你可以在本地使用它进行分栏写作，也可以将其导出为独立的静态工作室进行托管（例如 [live.docmd.io](https://live.docmd.io)），或将 `docmd.compile()` 嵌入 CMS 预览面板中。

::: button "打开 live.docmd.io" url:"external:https://live.docmd.io" icon:"external-link" /:::

## 本地启动

```bash
# 按需自动安装 @docmd/live 并启动分栏工作室
npx @docmd/core live

# 仅编译独立静态实时编辑器产物，不启动本地服务器
npx @docmd/core live --build-only
```

`@docmd/live` 与 `@docmd/core` 解耦并按需安装，以确保常规静态站点构建保持轻量。

## 工作室特性

- **Default UI v2 实时预览**：支持 7 套配色方案实时切换（`default`、`indigo`、`emerald`、`amber`、`rose`、`violet`、`slate`），编辑器语法高亮与浅色/深色模式保持同步。
- **多端视口预览**：一键在 **自适应（Fluid）**、**平板（Tablet）** 与 **移动端（Mobile）** 预览宽度之间切换。
- **交互式 v0.11 预设模板**：内置丰富示例，覆盖各类容器（`diff`、`colors`、`tabs`、`code-group`、`filetree`、`param`、`tile`）、API 参考布局以及 `securityLevel: 'strict'` 模式下的 Mermaid 图表。
- **一键重置**：随时恢复默认示例 Markdown 内容。

## 嵌入到 Web 应用中

通过 CDN 或自托管静态文件加载样式表与浏览器构建包，随后使用 `docmd.compile()` 将 Markdown 渲染到隔离的 `<iframe srcdoc>` 中：

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
<script>
  async function renderPreview(markdown) {
    const html = await docmd.compile(markdown, {
      title: "Live Preview",
      theme: { appearance: "light", palette: "indigo" }
    });
    document.getElementById("preview-frame").srcdoc = html;
  }
</script>
```

## 相关内容

::: grids
    ::: grid
        ::: tile "浏览器与事件 API" url:"../api/browser.md" icon:"globe" description:"完整的 docmd.compile()、通用弹窗与客户端事件参考。" /:::
    :::
    ::: grid
        ::: tile "构建与工作区 API" url:"../api/build.md" icon:"code-2" description:"在 Node.js 流水线中以编程方式调用 buildLive()。" /:::
    :::
:::
