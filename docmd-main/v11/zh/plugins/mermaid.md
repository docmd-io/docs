---
title: "Mermaid 插件"
description: "通过 @docmd/plugin-mermaid 配置全局 Mermaid 图表主题、按需 ESM 加载以及离线 IIFE 打包。"
type: plugin
---

::: tag "内置" color:"success" /::: `@docmd/plugin-mermaid` 可将 `::: mermaid` 容器以及标准的 `mermaid` 围栏代码块编译为支持自动浅色/深色主题切换的交互式 SVG 图表。

::: callout tip "想查看图表语法与示例？" icon:git-branch
请参阅 [Mermaid 图表容器](../content/containers/mermaid.md) 页面，了解容器语法、GFM 代码块用法以及可交互的流程图与时序图示例。
:::

## 快速配置

Mermaid 已内置并默认自动启用。你可以在 `docmd.config.json` 中配置全站默认值：

```json "docmd.config.json"
{
  "plugins": {
    "mermaid": {
      "theme": "default",
      "darkTheme": "dark",
      "zoom": true
    }
  }
}
```

## 选项参考

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | 全局启用或禁用 Mermaid 图表处理。 |
| `theme` | `string` | `"default"` | 浅色模式下的 Mermaid 主题（`default`、`neutral`、`forest`、`base`）。 |
| `darkTheme` | `string` | `"dark"` | 当 `data-theme="dark"` 时自动应用的深色模式主题。 |
| `zoom` | `boolean` | `true` | 默认启用交互式平移与缩放控制。 |

## 按需分块与离线模式

- **非图表页面零开销**：只有包含至少一个图表的页面才会注入 Mermaid 运行时脚本。
- **代码分割 ESM 加载**：生产构建会按需加载模块化的 ESM Mermaid 分块。
- **离线构建（`--offline`）**：使用 `docmd build --offline` 构建时，`@docmd/plugin-mermaid` 会打包一份自包含的本地 IIFE 脚本，确保图表在无网络环境下也能正常渲染。

## 相关内容

::: grids
    ::: grid
        ::: tile "Mermaid 图表容器" url:"../content/containers/mermaid.md" icon:"git-branch" description:"容器属性、GFM 代码块回退写法与实时示例。" /:::
    :::
    ::: grid
        ::: tile "CLI 构建参数" url:"../reference/cli-commands.md" icon:"terminal" description:"了解 --offline 离线构建与静态资源打包。" /:::
    :::
:::
