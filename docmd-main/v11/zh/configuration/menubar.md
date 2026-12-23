---
title: "菜单栏"
description: "配置顶部跨站导航链接、嵌套下拉菜单、右侧纯图标链接，以及与统一吸顶页头的融合展示。"
type: reference
---

`layout.menubar` 用于添加顶层跨站导航，例如 `Docs`、`API`、`Blog`、`Cloud` 以及社交图标链接。在 Default 模板中，启用菜单栏后它会自动融入单一吸顶顶部页头中。

## 配置 Schema

```json "docmd.config.json"
{
  "layout": {
    "menubar": {
      "enabled": true,
      "position": "top",
      "left": [
        { "text": "Docs", "url": "/" },
        { "text": "API", "url": "/api/" },
        { "text": "Blog", "url": "/blog/" },
        {
          "type": "dropdown",
          "text": "Ecosystem",
          "items": [
            { "text": "Cloud Relay", "url": "https://cloud.docmd.io", "description": "Zero-backend BYOK AI portal", "external": true },
            { "text": "Live Editor", "url": "https://live.docmd.io", "description": "Browser Markdown studio", "external": true }
          ]
        }
      ],
      "right": [
        { "icon": "message-circle", "url": "https://github.com/orgs/docmd-io/discussions", "external": true, "ariaLabel": "Discussions" },
        { "icon": "github", "url": "https://github.com/docmd-io/docmd", "external": true, "ariaLabel": "GitHub" }
      ]
    }
  }
}
```

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | 是否启用菜单栏。 |
| `position` | `"top" \| "header"` | `"top"` | 固定在视口顶部，或内联显示于页头上方（适用于 Classic 与 Summer 模板）。 |
| `left` | `MenubarItem[]` | `[]` | 对齐至左侧区域的菜单项。 |
| `right` | `MenubarItem[]` | `[]` | 对齐至右侧区域的菜单项（渲染在搜索与主题控件之前）。 |

## 支持的菜单项类型

`left` 或 `right` 中的每一项均支持 `text`（别名 `title`）、`url`（别名 `path`）、`icon`、`ariaLabel`、`description`、`external` 与 `items`：

- **标准链接**：提供 `text` 和 `url`（可选 `icon` 与 `external: true`）。
- **纯图标工具链接**：省略 `text`，提供 `icon` 和 `ariaLabel`（非常适合放在 `right` 区域的 GitHub、Discussions、Discord 或 Live Editor 图标）。
- **品牌标题**：设置 `"type": "title"` 渲染加粗的品牌头部链接。
- **嵌套下拉菜单**：设置 `"type": "dropdown"` 并传入 `items` 数组；每个子项均支持可选的 `description` 说明文字，展示在标题下方。

## Default 模板中的统一顶部页头

在 Default 模板中，启用 `layout.menubar` 会将菜单项自然并入单个吸顶顶部页头，而不会堆叠出两层导航栏：

- **左侧菜单项**紧随品牌 Logo 之后排列，当链接超出视口宽度时自动支持带边缘渐隐效果的平滑横向滚动。
- **右侧菜单项**清晰排列在搜索、主题切换与赞助按钮之前，并以一条竖直细线分隔。
- **移动端抽屉**：视口宽度小于 `1024px` 时，所有菜单栏链接和下拉菜单会自动收纳进侧滑导航抽屉。

Classic 和 Summer 模板则会渲染独立的 `position: "top"` 或 `position: "header"` 横栏。

## 工具菜单位置与自定义样式

如需在独立菜单栏（Classic/Summer）中放置全局搜索与主题切换控件，可将 `layout.optionsMenu.position` 设为 `"menubar"`。你也可以通过自定义 CSS 覆写菜单栏样式变量：

```css
:root {
  --menubar-h: 46px;
  --menubar-bg: var(--bg-color);
  --menubar-border: var(--border-color);
  --menubar-text: var(--text-color);
}
```

## 相关内容

::: grids
    ::: grid
        ::: tile "布局与 UI 区域" url:"./layout-ui.md" icon:"layout" description:"配置页头、选项菜单、目录停靠栏与页脚。" /:::
    :::
    ::: grid
        ::: tile "站点横幅" url:"./site-banner.md" icon:"megaphone" description:"在菜单栏上方添加可关闭的顶部公告条。" /:::
    :::
:::
