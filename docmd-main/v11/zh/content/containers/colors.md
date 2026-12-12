---
title: "色块 (Colors)"
description: "在 docmd 中以卡片网格或紧凑胶囊形式展示设计系统调色板、品牌令牌并支持一键复制色值。"
---

`color` / `colors` 容器用于渲染交互式调色板卡片和紧凑色块胶囊，适用于设计系统、品牌规范和主题令牌文档。每张色块都会自动计算 WCAG 相对亮度以保证悬停提示清晰可读，自动换算十六进制色值的 RGB 数值，并支持点击一键复制到剪贴板。

## 容器语法

### 标准色板网格

```markdown
::: colors
#0369a1 "Ocean Primary" "主链接与聚焦轮廓"
#0d9488 "Teal Accent" "成功状态提示"
#6366f1 "Indigo Accent" "交互控件强调色"
#f8fafc "Light Surface" "默认浅色画布"
:::
```

### 紧凑胶囊条 (`compact`)

添加 `compact` 即可渲染轻巧的横向色块胶囊，适合行内令牌速查：

```markdown
::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
:::
```

### 单行色块

```markdown
::: color #0369a1 "Ocean Primary" "品牌主色" /:::
```

## 选项与条目语法

| 选项 / 字段 | 必填 | 说明 |
| :--- | :---: | :--- |
| `::: colors` / `::: color` | 是 | 开启多行或单行色块容器（兼容 `swatch` / `swatches` 别名）。 |
| `compact` | 否 | 切换为紧凑横向色块胶囊布局。 |
| 颜色值（首个参数） | 是 | 经过安全校验的 CSS 颜色：`#hex`（3/4/6/8 位）、`rgb()`、`rgba()`、`hsl()`、`hsla()`、`oklch()`、`oklab()`。 |
| `"名称"`（引号内） | 否 | 人类可读的令牌名称（默认显示大写色值）。 |
| `"说明"`（第二个引号） | 否 | 卡片模式下显示在色值下方的用途说明。 |

## 实时示例

### 色板卡片（点击任意卡片复制）

::: colors
#0369a1 "Ocean Primary" "主链接与强调色"
#0d9488 "Teal Accent" "高亮与成功状态"
#6366f1 "Indigo Accent" "交互控件"
#0f172a "Slate Dark" "标题文字主色"
#f8fafc "Light Surface" "柔和浅色表面"
:::

### 紧凑胶囊布局

::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
#8b5cf6 "Violet"
:::

### 单行声明

::: color #0369a1 "Ocean Primary" "docmd 默认主色调" /:::

### 现代 CSS 色彩空间 (`rgb` / `hsl` / `oklch`)

::: colors
rgb(14, 165, 233) "RGB Sky" "经典 sRGB 通道语法"
hsl(160, 84%, 39%) "HSL Emerald" "色相、饱和度、亮度"
oklch(0.62 0.21 259) "OKLCH Cobalt" "感知均匀的现代色域"
:::
