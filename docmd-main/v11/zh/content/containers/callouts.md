---
title: "提示框（Callouts）"
description: "在 docmd 中使用语义化视觉区块高亮关键警告、进阶技巧与背景说明。"
---

提示框（Callouts）用于突出展示需要读者立即关注的重要信息。`docmd` 内置五种语义化提示框类型，每种均具备独立的配色强调、边框样式与专属图标。

## 容器语法

```markdown
# 标准提示框容器
::: callout type ["Header Title"] [icon:icon_name] # 容器起始标记
正文内容，完整支持 Markdown 解析、代码块与按钮...
::: # 结束标记

# 迁移兼容别名（VitePress / Docusaurus）
::: type ["Header Title"] [icon:icon_name]
正文内容...
::: /type
```

## 特性与支持属性

| 参数 / 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| **类型变体** | `info` \| `tip` \| `warning` \| `danger` \| `success` | 语义意图，决定默认的背景强调色、边框样式与图标。 |
| **标题文案** | `"String"` \| `title:"..."` | 可选标题标签（第 2 个位置参数或 `title:"..."`），用于覆写默认语义标题。 |
| **自定义图标** | `icon:NAME` | 可选。使用任意 [Lucide](external:https://lucide.dev/icons) 图标覆写默认图标。 |
| **迁移别名** | `::: tip`、`::: warning`、`::: danger`、`::: info`、`::: note`、`::: caution` | 开箱即用，直接兼容 VitePress 与 Docusaurus 写法。 |
| **闭合标签** | `:::`、`::: /tip`、`:::` | 支持显式具名闭合标签或通用 `:::` 闭合标记。 |

::: callout info "迁移友好的别名语法" icon:info
从 VitePress 或 Docusaurus 迁移时，原生提示块别名无需改写即可直接使用：
- `:::tip`、`:::warning`、`:::danger`、`:::info`（VitePress）
- `:::note`、`:::caution`（Docusaurus）

这些别名与原生 `docmd` 提示框渲染效果完全一致，同时支持无空格写法（如 `:::callout`）。
:::


### 支持的提示框类型

| 类型 | 视觉语义 |
| :--- | :--- |
| `info` | 背景补充说明或有用的非关键提示信息。 |
| `tip` | 效率捷径、性能建议或最佳实践。 |
| `warning` | 潜在注意事项或需要关注的废弃特性。 |
| `danger` | 数据丢失风险、破坏性变更或严重故障警告。 |
| `success` | 配置成功或构建通过的正向确认。 |

## 使用示例

### 基础提示框

未指定标题时，极简提示框会使用类型名称作为默认标题：

```markdown
::: callout info
旧版配置 Schema 仍然受支持，但已不再推荐使用。
:::
```

::: callout info
旧版配置 Schema 仍然受支持，但已不再推荐使用。
:::

### 自定义标题与图标

通过自定义标题和任意 Lucide 图标覆写默认显示效果：

```markdown
::: callout warning title:"破坏性变更通知" icon:alert-triangle
内部 WebSocket RPC 系统现已正式废弃。
:::
```

::: callout warning "破坏性变更通知" icon:alert-triangle
内部 WebSocket RPC 系统现已正式废弃。
:::

### 行内代码与链接

在提示框中优先使用行内代码和直接交叉引用，而非大段多行代码块，以保持内容易于快速扫读：

```markdown
::: callout tip title:"保留先前的构建产物" icon:terminal
为 `npx @docmd/core dev --preserve` 传入 `--preserve` 参数，可在本地开发期间保留已有输出文件不被清理。全部可用参数请查阅 [CLI 参考](../../reference/cli-commands.md)。
::: /callout
```

::: callout tip title:"保留先前的构建产物" icon:terminal
为 `npx @docmd/core dev --preserve` 传入 `--preserve` 参数，可在本地开发期间保留已有输出文件不被清理。全部可用参数请查阅 [CLI 参考](../../reference/cli-commands.md)。
::: /callout
