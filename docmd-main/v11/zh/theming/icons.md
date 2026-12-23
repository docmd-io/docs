---
title: "图标"
description: "docmd 图标系统总览：内置 Lucide SVG 图标、行内 ::: icon 容器、侧边栏导航图标以及 Iconify 集成。"
type: concept
---

`docmd` 原生内置了完整的 **Lucide** 图标库，以零依赖内联 SVG 形式直接输出，同时还可通过 `@docmd/plugin-iconify` 扩展使用 200,000+ 开源图标。所有图标均自动继承当前文本颜色，无需下载外部图标字体。

## 图标可用位置

| 使用场景 | 示例 | 参考文档 |
| :--- | :--- | :--- |
| **侧边栏导航** | `{ "title": "Search", "path": "/plugins/search", "icon": "search" }` | [导航菜单](../configuration/navigation.md) |
| **顶部菜单栏** | `{ "icon": "github", "url": "...", "ariaLabel": "GitHub" }` | [顶部菜单栏](../configuration/menubar.md) |
| **行内与块级 Markdown** | `::: icon check color:success /:::` | [图标容器](../content/containers/icons.md) |
| **容器与横幅** | `::: callout tip "Note" icon:"sparkles"`、`banners.top.icon` | [容器组件](../content/containers/index.md) |
| **Iconify 图标集** | `iconify:mdi:rocket-launch`、`iconify:solar:sparkles-bold-duotone` | [Iconify 插件](../plugins/iconify.md) |

## 内置 Lucide 图标

在任何支持 `icon` 选项的位置，直接传入 [lucide.dev/icons](https://lucide.dev/icons) 中的短横线命名（kebab-case）图标名即可：

```json "navigation.json"
[
  { "title": "Getting Started", "path": "/getting-started/quick-start", "icon": "rocket" },
  { "title": "API Reference", "path": "/api/", "icon": "code-2" }
]
```

## Markdown 与横幅中的行内图标

使用自闭合的 `::: icon` 容器，将 Lucide 或 Iconify 图标直接嵌入正文句子、表格单元格、标题或站点横幅中：

```markdown
构建已通过校验 ::: icon check-circle color:success /::: 且无任何警告。
```

更多关于尺寸（`xs` 至 `xl`）、颜色、链接和描边粗细的用法，请参阅[图标容器](../content/containers/icons.md)。

## 扩展 Iconify 图标集

如需使用 Material Design、Tabler、Phosphor、Solar、Heroicons 或各类品牌图标（`simple-icons`），请在 `docmd.config.json` 中启用 `@docmd/plugin-iconify`：

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {}
  }
}
```

随后只需为图标名称添加 `iconify:<collection>:<name>` 前缀即可使用（图标会自动缓存在 `.docmd/cache/icons/` 中）。

## 相关内容

::: grids
    ::: grid
        ::: tile "图标容器" url:"../content/containers/icons.md" icon:"sparkles" description:"行内与块级 ::: icon 的完整语法与实时示例。" /:::
    :::
    ::: grid
        ::: tile "Iconify 插件" url:"../plugins/iconify.md" icon:"shapes" description:"安装、缓存与定制 200,000+ Iconify 矢量图标。" /:::
    :::
:::
