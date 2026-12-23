---
title: "Mermaid 图表"
description: "使用 ::: mermaid 容器或标准 GFM 代码围栏编写流程图、时序图与架构图。"
type: container
---

`docmd` 通过内置的 `@docmd/plugin-mermaid` 原生支持 Mermaid 图表渲染。你可以选择使用 `::: mermaid` 容器来配置单图标题、对齐方式和缩放控制，也可以使用标准的 `mermaid` 围栏代码块以保持与 GitHub Markdown 的通用兼容性。

## 实时预览

::: mermaid title:"OAuth2 令牌流程" icon:shield-check align:center zoom:true
sequenceDiagram
    autonumber
    Client->>AuthServer: POST /token
    AuthServer-->>Client: 200 OK (Access Token)
::: /mermaid

## 语法

### Mermaid 容器

```markdown
::: mermaid title:"构建流水线" icon:"refresh-cw" align:center zoom:true
graph TD
    A[Markdown] --> B[解析器]
    B --> C[模板渲染]
    C --> D[静态站点]
::: /mermaid
```

### 标准围栏代码块

标准 GFM 代码围栏会自动应用全局 `plugins.mermaid` 默认配置，同时在 GitHub 和各类 IDE 预览器中保持良好的可移植性：

````markdown
```mermaid
graph LR
    A[Source] --> B[docmd build] --> C[site/]
```
````

## 选项与属性

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `title` | `string` | `""` | 显示在图表上方的标题文本。 |
| `icon` | `string` | `""` | 显示在标题旁的 Lucide 或 Iconify 图标。 |
| `align` | `"left" \| "center" \| "right"` | `"center"` | 图表在正文栏中的水平对齐方式。 |
| `zoom` | `boolean` | `true` | 开启交互式平移与缩放控制。 |
| `download` | `boolean` | `false` | 显示下载按钮，方便保存渲染后的 SVG 图像。 |
| `theme` | `string` | 自动 | 覆盖单张图表的主题（`default`、`dark`、`forest`、`neutral`）。 |

## 全局默认配置

你可以在 `docmd.config.json` 的 `plugins.mermaid` 字段下配置站点级的浅色/深色 Mermaid 主题和分块加载策略。Mermaid 脚本仅在包含图表的页面中按需加载。

## 相关文档

::: grids
    ::: grid
        ::: tile "Mermaid 插件参考" url:"../../plugins/mermaid.md" icon:"git-branch" description:"了解全局插件配置、ESM 分块加载与离线打包选项。" /:::
    :::
    ::: grid
        ::: tile "交互式演练场" url:"./playground.md" icon:"play" description:"在页面内直接运行交互式 JS、HTML 与 CSS 示例。" /:::
    :::
:::
