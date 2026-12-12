---
title: "色卡 (Swatch)"
description: "展示支持 WCAG 自动对比度、RGB 读数与一键复制的设计系统色板卡片。"
---

`swatch` 容器（别名 `swatches`、`colors`）用于渲染设计系统与主题令牌的交互式色板卡片。每张色卡自动计算 WCAG 相对亮度以保证清晰的悬停提示，并支持点击一键复制色值。

## 容器语法

```markdown
::: swatch
#0369a1 "Ocean Primary" "链接与激活控件"
#0ea5e9 "Sky Highlight" "焦点环与徽章"
#0f172a "Slate Ink" "主标题文字"
#f8fafc "Surface Subtle" "卡片浅色表面"
:::
```

## 实时示例

::: swatch
#0369a1 "Ocean Primary" "主强调色"
#0ea5e9 "Sky Highlight" "焦点环与高亮"
#0f172a "Slate Ink" "主标题色"
#f8fafc "Surface Subtle" "浅色表面"
:::
