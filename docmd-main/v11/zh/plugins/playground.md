---
title: "在线演练场插件"
description: "配置内置的 @docmd/plugin-playground 交互式沙箱、脚本源加载安全机制与按需资源加载。"
type: plugin
---

::: tag "内置" color:"success" /::: `@docmd/plugin-playground` 可将 `::: playground` 容器以及 `playground` / `live` 围栏代码块转换为可在浏览器中直接编辑并运行的 JavaScript、HTML 和 CSS 沙箱。客户端资源仅在包含演练场区块的页面中按需加载。

::: callout tip "想查看编写语法与实时示例？" icon:play
请参阅 [在线演练场容器](../content/containers/playground.md) 页面，了解编写语法、可用属性（`live`、`readonly`、`nocode`、`view`、`src`）、快捷键以及交互式示例。
:::

## 快速配置

该插件已内置并默认启用。你可以在 `docmd.config.json` 中覆盖默认设置或全局禁用：

```json "docmd.config.json"
{
  "plugins": {
    "playground": {
      "enabled": true
    }
  }
}
```

## 构建时脚本引用与安全机制

当演练场使用 `src="./path/to/file.js"` 引用外部文件时，`@docmd/plugin-playground` 会在构建阶段解析并内联该源文件：

- **项目根目录边界限制**：路径相对于当前 Markdown 文件（或工作区根目录）解析，并校验是否存在越出项目根目录的路径穿越行为。
- **缺失文件优雅降级**：若引用的源文件被移动或缺失，演练场会渲染一条行内警告提示，而不会中断整个构建。
- **隔离执行环境**：HTML/CSS 预览在沙箱 iframe 中运行；JavaScript 运行器会将 `console.log`、`console.info`、`console.warn` 和 `console.error` 输出捕获到内置控制台面板中。

## 客户端运行时集成

在 JavaScript 演练场中，代码片段可以直接读取构建时变量，并通过 `window.docmd.var.get()` 和 `window.docmd.var.set()` 读写响应式变量。

## 相关内容

::: grids
    ::: grid
        ::: tile "在线演练场容器" url:"../content/containers/playground.md" icon:"play" description:"完整语法、实时 JS/HTML 示例、src 文件引入与快捷键说明。" /:::
    :::
    ::: grid
        ::: tile "客户端运行时变量" url:"../variables/runtime-personalisation.md" icon:"braces" description:"在实时演练场中使用响应式的 docmd.var 变量。" /:::
    :::
:::
