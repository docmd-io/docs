---
title: "布局与 UI 区域"
description: "配置页头、标题格式、页面操作胶囊、右侧目录工具停靠栏、键盘快捷键、专注模式、选项菜单以及页脚。"
type: reference
---

每个 `docmd` 页面由六个可在 `docmd.config.json` 的 `layout` 字段下配置的布局区域组成：菜单栏（Menubar）、页头（Header）、侧边栏（Sidebar）、正文区（Content Area）、页内目录（TOC）和页脚（Footer）。

## 页头与标题格式

控制顶部页头的显示状态、面包屑导航以及浏览器 `<title>` 分隔符：

```json "docmd.config.json"
{
  "layout": {
    "header": { "enabled": true },
    "breadcrumbs": true,
    "titleSeparator": "-",
    "titleAppend": true
  }
}
```

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `layout.header.enabled` | `boolean` | `true` | 显示或隐藏固定顶部页头栏。 |
| `layout.breadcrumbs` | `boolean` | `true` | 在页面标题上方展示层级面包屑导航。 |
| `layout.titleSeparator` | `string` | `"-"` | 页面标题与站点标题之间的分隔符（两侧自动加空格）。 |
| `layout.titleAppend` | `boolean` | `true` | 将全局站点标题追加到 `<title>` 和社交分享卡片中。 |
| `layout.spa` | `boolean` | `true` | 启用客户端 SPA 路由切换，无需整页刷新。 |
| `layout.transitions` | `boolean` | `true` | 启用页面切换时的平滑不透明度过渡动画。 |

可在单个页面通过 frontmatter 中的 `hideTitle: true` 或 `titleAppend: false` 进行覆写。

## 页面操作与复制组件

在 Default 模板的每篇文章上方，紧凑的操作胶囊会在悬停时展开，提供 **Copy**（复制 Markdown、AI 上下文、页面 URL）、**Export**（导出 `.md`、`.txt`、`.json` 或打印/PDF）以及 **Ask AI**（直达 **ChatGPT**、**Claude**、**Gemini**、**Grok**、**Cursor** 和 **GitHub Copilot** 的预填提问链接）：

```json "docmd.config.json"
{
  "layout": {
    "copyWidgets": {
      "enabled": true,
      "raw": true,
      "context": true,
      "aiShare": true
    },
    "print": false
  }
}
```

- `copyWidgets.enabled`：设为 `false` 时隐藏整行页面操作按钮。
- `copyWidgets.raw` / `context` / `aiShare`：分别控制各个菜单项的显示与否。
- `print`：默认关闭；设为 `true` 时，在复制组件旁和专注模式中新增打印/PDF 按钮。

## TOC 目录底部工具栏

在 Default 模板的桌面端视口（`> 1240px`）中，右侧目录栏底部固定有一个工具停靠区，包含：

- **最后更新时间**：点击可原地翻转为由 `@docmd/plugin-git` 驱动的 **近期提交记录** 列表。
- **编辑此页** 与 **返回顶部** 快捷按钮。
- **停靠式 AI 提问栏**：启用 `cloud.assistant` 或 `plugins.ai` 后，助手输入栏会优雅停靠在目录栏底部，点击即可向上展开对话浮窗。

## 键盘快捷键

内置键盘导航覆盖 Default、Classic 和 Summer 模板，并在焦点位于表单输入框或打开的弹窗内时自动屏蔽快捷键：

| 快捷键 | 功能 |
| :--- | :--- |
| <kbd>?</kbd> | 打开或关闭键盘快捷键速查弹窗 |
| <kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd> | 打开搜索弹窗 |
| <kbd>Cmd/Ctrl</kbd>+<kbd>I</kbd> | 聚焦或打开 AI 助手 |
| <kbd>[</kbd> | 折叠或展开侧边栏 |
| <kbd>T</kbd> | 切换浅色 / 深色外观 |
| <kbd>←</kbd> / <kbd>→</kbd> | 跳转至上一页 / 下一页 |
| <kbd>G</kbd> 后按 <kbd>T</kbd> | 滚动回页面顶部 |
| <kbd>Alt</kbd>+<kbd>F</kbd> | 切换专注模式（需已开启） |
| <kbd>Esc</kbd> | 关闭当前弹窗、菜单或退出专注模式 |

## 专注模式

专注模式（Focus Mode）会隐藏侧边栏、页头、右侧目录栏与悬浮组件，提供沉浸式无干扰阅读体验：

```json "docmd.config.json"
{
  "layout": {
    "focusMode": true
  }
}
```

默认关闭（`false`）。启用后，选项菜单中会出现切换开关，按下 <kbd>Alt</kbd>+<kbd>F</kbd> 即可进入专注模式，并展示一个极简悬浮工具条（包含打印按钮（若启用）、主题切换与退出按钮）。

## 选项菜单

`layout.optionsMenu` 控制全局实用控件（**搜索**、**主题切换**、**专注模式**与**赞助链接**）的摆放位置：

```json "docmd.config.json"
{
  "layout": {
    "optionsMenu": {
      "position": "header",
      "components": {
        "search": true,
        "themeSwitch": true,
        "focusMode": false,
        "sponsor": "https://github.com/sponsors/docmd-io"
      }
    }
  }
}
```

`position` 可选值为 `"header"`（默认）、`"menubar"`、`"sidebar-top"` 或 `"sidebar-bottom"`。若目标区域被禁用，控件会自动迁移至 `"sidebar-top"`。

## 页脚区域

支持在 `minimal`（单行极简栏，默认）与 `complete`（多列导航目录）之间选择：

```json "docmd.config.json"
{
  "layout": {
    "footer": {
      "style": "complete",
      "description": "Documentation built with docmd.",
      "copyright": "© 2026 Acme Inc.",
      "branding": true,
      "outputLinks": true,
      "columns": [
        {
          "title": "Community",
          "links": [
            { "text": "GitHub", "url": "https://github.com/docmd-io/docmd", "external": true }
          ]
        }
      ]
    }
  }
}
```

设置 `"outputLinks": false` 可隐藏页脚自动展示的机器可读输出胶囊（`llms.txt`、`OKF`、`Sitemap`、`RSS`）。

## 相关内容

::: grids
    ::: grid
        ::: tile "菜单栏配置" url:"./menubar.md" icon:"panel-top" description:"配置左侧导航链接、嵌套下拉菜单与右侧纯图标按钮。" /:::
    :::
    ::: grid
        ::: tile "导航配置" url:"./navigation.md" icon:"list-tree" description:"组织侧边栏分组、方法徽章与面包屑路径。" /:::
    :::
    ::: grid
        ::: tile "站点横幅" url:"./site-banner.md" icon:"megaphone" description:"配置顶部公告横幅以及侧边栏或目录卡片横幅。" /:::
    :::
:::
