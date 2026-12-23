---
title: "卡片（Cards）"
description: "在 docmd 中将信息收纳进带边框的独立卡片容器，构建特性网格与落地页模块。"
---

卡片（Cards）将相关内容封装在视觉边界清晰的带边框容器中，并支持可选标题与图标，为文档页面建立直观的视觉层次。

## 容器语法

```markdown
::: card [title:"Header Title"] [icon:icon_name] # 卡片容器起始标记
内容区块，支持 Markdown、代码片段、按钮与提示框...
::: /card # 显式结束标记
```

## 特性与支持属性

| 参数 / 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| **标题** | `"String"` \| `title:"..."` | 可选，显示在卡片顶部的标题（第 1 个位置参数或 `title:"..."`）。 |
| **图标** | `icon:NAME` | 可选，在标题文字旁插入任意 [Lucide](external:https://lucide.dev/icons) 图标。 |
| **Markdown 内容** | 自由文本 | 支持任意 Markdown 元素、代码块、列表、按钮以及嵌套容器。 |


## 使用示例

### 特性高亮卡片

使用带标题和图标的卡片来突出单一项技术能力：

```markdown
::: card title:"异步编译管线" icon:zap
核心引擎采用非阻塞 I/O 管线，可在毫秒级时间内编译数千个页面。
::: /card
```

::: card "异步编译管线" icon:zap
核心引擎采用非阻塞 I/O 管线，可在毫秒级时间内编译数千个页面。
:::

### 带操作按钮的卡片

卡片可将说明文字、行内代码、列表与操作按钮组合成自成一体的行动引导面板：

```markdown
::: card title:"多语言本地化" icon:languages
只需一份 `docmd.config.json`，即可编译多语言文档目录树，并自带自动语言切换与分语言搜索。

::: button "多语言指南" ../../configuration/localisation/index.md /:::
::: /card
```

::: card title:"多语言本地化" icon:languages
只需一份 `docmd.config.json`，即可编译多语言文档目录树，并自带自动语言切换与分语言搜索。

::: button "多语言指南" ../../configuration/localisation/index.md /:::
::: /card

### 多列网格布局

将多张卡片包裹在 `grids` 容器中，即可实现响应式多列布局：

```markdown
::: grids
    ::: grid
        ::: card title:"主节点"
        主实例的相关配置选项。
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"从节点"
        副本实例的相关配置选项。
        ::: /card
    ::: /grid
::: /grids
```

::: grids
    ::: grid
        ::: card "主节点"
        主实例的相关配置选项。
        ::: /card
    ::: /grid
    ::: grid
        ::: card "从节点"
        副本实例的相关配置选项。
        ::: /card
    ::: /grid
::: /grids
