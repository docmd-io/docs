---
title: "导航配置"
description: "在 docmd 中组织侧边栏导航、划分文档分类，并为读者与搜索引擎配置语义化图标与徽章。"
---

`docmd` 让你对站点的导航层级拥有完全明确的控制权。结构清晰的侧边栏不仅能构建合理的阅读动线，还能同时优化单页应用（SPA）浏览体验与搜索引擎收录效果。

## 导航 Schema

`docmd.config.json` 中的 `navigation` 数组用于控制侧边栏结构。数组中的每个对象可以是一个直接的页面链接，也可以是一个嵌套分类分组：

```json "docmd.config.json"
{
  "navigation": [
    { "title": "Overview", "path": "/", "icon": "home" },
    { "title": "Quick Start", "path": "/getting-started/quick-start", "icon": "rocket" }
  ]
}
```

## 支持的链接属性

导航数组中的每一项均支持以下属性：

| 属性 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `title` | `String` | 是 | 显示在侧边栏中的菜单标题。 |
| `path` | `String` | 否 | 目标 URL 路由。站内相对路径必须以斜杠（`/`）开头。 |
| `icon` | `String` | 否 | 任意 [Lucide 图标](external:https://lucide.dev/icons) 的短横线命名（例如 `git-branch`）。 |
| `children` | `Array` | 否 | 定义子菜单的嵌套导航项数组。 |
| `collapsible`| `Boolean`| 否 | 设为 `true` 时，允许用户展开或折叠该分类分组。 |
| `external` | `Boolean`| 否 | 设为 `true` 时，在新浏览器标签页中打开目标链接。 |
| `badge` | `String \| Object` | 否 | 渲染在右侧边缘的胶囊徽章或 HTTP 方法标签（别名：`tag`）。 |

## 组织导航分组

侧边栏支持两种主要的分组模式：

### 可交互分类标题（概览页 + 子项）

同时为分类节点提供 `path` 与 `children`。点击该标题时会跳转至对应概览页并切换子项展开状态：

```json "docmd.config.json"
{
  "title": "Cloud Services",
  "path": "/cloud/overview", 
  "children": [
    { "title": "AWS Setup", "path": "/cloud/aws" },
    { "title": "GCP Setup", "path": "/cloud/gcp" }
  ]
}
```

### 静态分类标签（仅作分组标题）

省略 `path` 属性。此时该分类标题仅作为不可点击的分组名称，用于归类相关链接：

```json "docmd.config.json"
{
  "title": "Formatting & Elements",
  "icon": "layout-grid",
  "children": [
    { "title": "Syntax Guide", "path": "/content/syntax" },
    { "title": "Rich Containers", "path": "/content/containers" }
  ]
}
```

## 上下文面包屑导航

引擎会为每个页面动态解析上下文面包屑，并渲染在主标题上方：

- **自动路径追溯**：引擎沿导航树回溯当前激活路由，自动生成面包屑层级。
- **当前页标识**：当前文档作为末尾不可点击项展示。
- **响应式适配**：面包屑会在移动端小屏下自动适配排版。

如需全局关闭面包屑，可修改 `layout.breadcrumbs`：

```json "docmd.config.json"
{
  "layout": {
    "breadcrumbs": false
  }
}
```

## 级联导航解析机制

`docmd` 采用“就近优先”的级联解析策略，使多版本或多语言子目录无需重复复制全局配置即可定义专属侧边栏：

```text
my-project/
├── docmd.config.json         [第 3 级：全局配置] - 默认回退
├── docs-v1.0/ 
│   ├── navigation.json       [第 2 级：版本导航] - 覆写全局配置
│   └── zh/
│       └── navigation.json   [第 1 级：语言导航] - 最高优先级
```

1. **第 1 级（语言专属）**：语言子目录内的 `navigation.json` 会覆写该语言和版本下的导航。
2. **第 2 级（版本专属）**：版本目录内的 `navigation.json` 会覆写该版本的全局导航。
3. **第 3 级（全局基础）**：`docmd.config.json` 中的 `navigation` 数组作为兜底配置。

### 断链容错保护

在执行第 2 级或第 3 级回退解析时，引擎会自动校验目标文件是否存在于磁盘上。不存在的路径会自动从渲染后的侧边栏中过滤掉。

## 图标系统集成

`docmd` 原生内置了完整的 **Lucide** 图标集。传入任意官方 Lucide 图标的 kebab-case 名称（如 `settings`、`folder-open`、`book-marked`）即可直接使用。

::: callout tip "为 AI 引擎优化侧边栏标题" icon:sparkles
保持侧边栏标题清晰简洁。结构规整的导航树有助于 AI 智能体通过编译生成的 `llms.txt` 端点高效理解你的文档架构。
:::

## 导航徽章与 HTTP 方法标签

在 `navigation.json` 中为任意条目添加 `badge`（或 `tag`），即可在 Default、Classic 与 Summer 模板中高亮标出新页面、Beta 功能或 API HTTP 方法：

```json "navigation.json"
[
  { "title": "Blog", "path": "/blog/", "badge": "New" },
  { "title": "List Users", "path": "/api/users", "badge": "GET" },
  { "title": "Create User", "path": "/api/create", "badge": "POST" },
  { "title": "Delete User", "path": "/api/delete", "badge": "DELETE" },
  { "title": "Custom Color", "path": "/v2", "badge": { "text": "v2", "color": "#e11d48" } }
]
```

- **自动 HTTP 方法配色**：`GET`（绿色）、`POST`（蓝色）、`PUT`/`PATCH`（琥珀色）、`DELETE`（红色）与 `WS`/`SSE`（紫色）会自动渲染为等宽字体的方法标签。
- **预设与自定义色彩**：支持传入 `{ "text": "Beta", "color": "purple" }`，可选预设包括 `accent`、`green`、`blue`、`amber`、`red`、`purple`、`gray`，也支持任意 `#hex` 色值。
