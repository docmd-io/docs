---
title: "图标"
description: "在正文或独立行中嵌入 Lucide 与 Iconify SVG 图标，自动匹配当前文字大小，并支持颜色、尺寸与链接。"
---

`icon` 容器可在正文、标题、表格、列表、提示框和横幅中直接渲染清晰的 SVG 图标。除非手动指定，图标默认自动继承上下文文字大小（`1em`）与颜色。

## 容器语法

```markdown
::: icon <名称> [color:值] [size:值] [url:[external:]地址] [title:"说明"] [stroke:数值] /:::
```

独占一行时闭合 `:::` 可省略；嵌入句子或表格单元格中时，使用 `/:::`（或 `::: /icon`）闭合。

## 功能与支持属性

| 参数 / 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| **图标名称** | `name` \| `icon:名称` | 任意内置 [Lucide](external:https://lucide.dev/icons) 图标名称（如 `rocket`、`check`、`github`），或在启用 `@docmd/plugin-iconify` 时使用 `iconify:前缀:名称`。 |
| **颜色** | `color:值` | 语义预设（`success`、`warning`、`danger`、`error`、`info`、`primary`、`muted`）或安全 CSS 颜色（Hex、`rgb()`、`hsl()`、`oklch()`、`var()`）。 |
| **尺寸** | `size:值` | 预设（`xs`、`sm`、`md`、`lg`、`xl`）或显式 CSS 尺寸（`1.2em`、`18px`、`1.5rem`），默认为 `1em`。 |
| **链接地址** | `url:URL` | 将图标包裹为超链接；添加 `external:` 前缀可在新标签页打开。 |
| **无障碍标签** | `title:"..."` | 添加 `role="img"`、`aria-label` 与 `title`；未设置 `title` 时默认 `aria-hidden="true"`。 |
| **描边宽度** | `stroke:数值` | 可选的 Lucide SVG 描边宽度（默认为 `2`）。 |

## 使用示例

### 正文行内图标

```markdown
构建状态：::: icon check-circle color:success /::: 通过，::: icon alert-triangle color:warning /::: 2 条警告，::: icon x-circle color:danger /::: 0 个错误。
```

构建状态：::: icon check-circle color:success /::: 通过，::: icon alert-triangle color:warning /::: 2 条警告，::: icon x-circle color:danger /::: 0 个错误。

### 表格状态图标

```markdown
| 能力 | 状态 |
| :--- | :---: |
| 静态 HTML 输出 | ::: icon check color:success /::: 支持 |
| 部分迁移 | ::: icon alert-triangle color:warning /::: 手动 |
| 框架锁定 | ::: icon x color:danger /::: 无 |
```

| 能力 | 状态 |
| :--- | :---: |
| 静态 HTML 输出 | ::: icon check color:success /::: 支持 |
| 部分迁移 | ::: icon alert-triangle color:warning /::: 手动 |
| 框架锁定 | ::: icon x color:danger /::: 无 |

### 自定义尺寸与颜色

```markdown
::: icon sparkles color:primary size:sm /::: ::: icon sparkles color:#8b5cf6 size:md /::: ::: icon sparkles color:#f59e0b size:lg /::: ::: icon sparkles color:#10b981 size:xl /:::
```

::: icon sparkles color:primary size:sm /::: ::: icon sparkles color:#8b5cf6 size:md /::: ::: icon sparkles color:#f59e0b size:lg /::: ::: icon sparkles color:#10b981 size:xl /:::

### 带链接的图标

```markdown
访问仓库 ::: icon github url:external:https://github.com/docmd-io/docmd title:"GitHub 上的 docmd" /::: 或查看安装指南 ::: icon book-open url:/getting-started/installation title:"安装" /:::。
```

访问仓库 ::: icon github url:external:https://github.com/docmd-io/docmd title:"GitHub 上的 docmd" /::: 或查看安装指南 ::: icon book-open url:/getting-started/installation title:"安装" /:::。
