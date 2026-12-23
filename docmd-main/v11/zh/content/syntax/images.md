---
title: "图片与视觉媒体"
description: "使用内置尺寸类、对齐方式、阴影边框样式、HTML5 图注、响应式画廊和灯箱缩放来嵌入图片。"
type: reference
---

使用标准 Markdown 图片语法即可嵌入视觉媒体。建议将图片统一存放在 `assets/images/`（或 `public/`）目录下，以确保多版本和多项目工作区中的资源路径始终一致。

```markdown
![架构示意图](/assets/images/architecture.png "可选的悬停提示标题")
```

![多项目工作区示意图](/assets/images/blog/multi-repo-workspaces.webp){.size-medium .align-centre}

在 Default 模板中，Markdown 图片默认采用无边框样式，并带有柔和的浅色悬浮阴影（`--image-shadow`）和圆角（`--image-border-radius: 12px`）。

## 尺寸工具类

在图片语法后紧跟 `{ }` 属性块，即可控制图片的最大显示宽度：

| 类名 | 最大宽度 | 常见用途 |
| :--- | :--- | :--- |
| `.size-small` | `300px` | Logo、徽章、窄屏移动端截图 |
| `.size-medium` | `500px` | 终端输出与局部界面面板 |
| `.size-large` | `800px` | 宽幅架构图与完整页面截图 |

```markdown
![小图标预览](/assets/icon.png){.size-small}
![终端截图](/assets/terminal.webp){.size-medium}
![架构总览](/assets/diagram.webp){.size-large}
```

## 对齐与边框样式类

可以在同一个属性块中组合使用对齐类与边框/阴影类：

| 类名 | 效果 |
| :--- | :--- |
| `.align-centre` / `.align-center` | 以块级元素水平居中显示图片 |
| `.align-left` / `.float-left` | 向左浮动图片，使正文环绕在右侧 |
| `.align-right` / `.float-right` | 向右浮动图片，使正文环绕在左侧 |
| `.no-shadow` | 移除默认的 `--image-shadow` 阴影（适合透明底 Logo 或扁平插画） |
| `.with-border` | 使用 `--image-border-color` 添加清晰的 1px 边框 |
| `.with-shadow` | 在 Classic 和 Summer 模板中显式应用悬浮阴影 |

```markdown
![居中透明背景图表](/assets/diagram.svg){.align-centre .no-shadow}
![带边框的界面截图](/assets/dashboard.webp){.size-large .with-border}
```

## CSS 自定义属性

你可以在自定义样式表中覆盖 Default、Classic 和 Summer 模板的图片设计变量：

| 变量名 | 用途 |
| :--- | :--- |
| `--image-shadow` | 正文图片的默认悬浮阴影 |
| `--image-border-radius` | 图片圆角半径（Default 模板默认为 `12px`） |
| `--image-border-color` | `.with-border` 所使用的边框颜色 |
| `--image-caption-text` | `<figcaption>` 图注文字颜色 |
| `--lightbox-bg` / `--lightbox-text` | 灯箱缩放模态框的背景与标题文字颜色 |

## HTML5 图注（Figure Captions）

当图片下方需要显示清晰可见的说明文字时，可以使用 `<figure>` 和 `<figcaption>`：

```html
<figure>
  <img src="/assets/diagram.png" alt="多区域部署拓扑">
  <figcaption>图 1：多区域静态 CDN 部署拓扑。</figcaption>
</figure>
```

## 响应式图片画廊

将多个 `<figure>` 元素包裹在 `<div class="image-gallery">` 中即可渲染为响应式网格，且 `.image-gallery` 内的所有图片都会自动获得灯箱点击缩放能力：

```html
<div class="image-gallery">
  <figure>
    <img src="/assets/analytics.webp" alt="数据分析仪表盘">
    <figcaption>统一项目数据分析</figcaption>
  </figure>
  <figure>
    <img src="/assets/settings.webp" alt="工作区设置">
    <figcaption>BYOK 模型提供商配置</figcaption>
  </figure>
</div>
```

## 灯箱放大浮层

为任意 Markdown 图片添加 `.lightbox` 类即可开启点击放大查看模式。灯箱脚本仅在包含 `.lightbox` 或 `.image-gallery` 的页面中按需加载。

```markdown
![系统架构原理图](/assets/schematic.webp){.lightbox}
```

点击启用了灯箱的图片后，系统会通过 [浏览器与事件 API](../../api/browser.md) 在屏幕中央弹出高分辨率缩放浮层。按 `Escape` 键、点击遮罩背景或点击关闭按钮即可退出。

::: callout tip "兼顾无障碍与 AI 的 Alt 文本" icon:sparkles
请为每张图片编写具有描述性的 `alt` 文本。屏幕阅读器会朗读它，同时 `llms.txt` 也会完整保留该文本，帮助 AI 智能体准确理解截图和图表所表达的内容。
:::

## 相关文档

::: grids
    ::: grid
        ::: tile "静态资源管理" url:"../../theming/assets-management.md" icon:"folder" description:"了解如何在 assets/、public/ 和共享工作区根目录中组织图片资源。" /:::
    :::
    ::: grid
        ::: tile "字体与品牌定制" url:"../../theming/fonts-branding.md" icon:"palette" description:"覆盖图片、颜色与字体排版相关的 CSS 变量。" /:::
    :::
:::
