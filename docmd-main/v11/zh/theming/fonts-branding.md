---
title: "字体与品牌"
description: "配置内置配色方案、自定义 theme.palette 色彩令牌、字体排版预设、品牌 Logo 以及 CSS 自定义属性。"
type: guide
---

无需编写一行样式表，直接通过 `docmd.config.json` 中的 `theme.palette`、`theme.font` 和 `logo` 即可定制站点视觉风格；如果需要更深度的个性化定制，也可以覆盖 CSS 自定义属性。

## 内置配色方案

每个官方模板都配备了与其视觉风格高度契合的精选配色方案：

| 模板 | 可用的 `theme.palette` 取值 |
| :--- | :--- |
| `default` | `default`、`indigo`、`emerald`、`amber`、`rose`、`violet`、`slate`、`none`，或自定义颜色对象 |
| `classic` | `default`、`sky`、`ruby`、`retro` |
| `summer` | `default`、`terracotta`、`lagoon`、`marigold` |

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "default",
    "appearance": "system"
  }
}
```

## 自定义配色对象

在 Default 模板中，可以直接向 `theme.palette` 传入对象，在配置文件里定义浅色与深色模式下的品牌主色和背景色：

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": {
      "accent": "#0f766e",
      "accentDark": "#2dd4bf",
      "bg": "#ffffff",
      "bgDark": "#090b10"
    }
  }
}
```

## 字体排版预设

在全部三个官方模板中均可通过 `theme.font` 一键切换正文与标题的字体排版风格：

| 预设 | 风格说明 |
| :--- | :--- |
| `"default"` | 清爽的几何无衬线体搭配等宽代码字体 |
| `"editorial"` | 高对比度杂志衬线标题搭配利落的无衬线正文 |
| `"geometric"` | 标题与正文通篇采用现代几何无衬线字体 |
| `"mono"` | 面向极客与工程文档的等宽主导技术排版风格 |

## 品牌 Logo

同时提供浅色与深色两套 Logo 图片，确保品牌字标在两种主题模式下都清晰易读：

```json "docmd.config.json"
{
  "logo": {
    "light": "assets/images/logo-dark.png",
    "dark": "assets/images/logo-light.png",
    "alt": "Acme Docs",
    "href": "/",
    "height": "28px"
  }
}
```

## 覆盖 CSS 自定义属性

若需更深层次的视觉调整，可以在 `theme.customCss` 中注册样式表并覆盖核心 CSS 变量（注意 CSS 属性名遵循标准 CSS 拼写）：

```css "assets/css/branding.css"
:root {
  --accent-color: #0369a1;
  --link-color: #0369a1;
  --link-color-hover: #075985;
  --image-border-radius: 10px;
  --image-shadow: 0 6px 20px -6px rgba(15, 23, 42, 0.12);
}

:root[data-theme="dark"] {
  --accent-color: #38bdf8;
  --link-color: #38bdf8;
  --link-color-hover: #7dd3fc;
}
```

完整变量列表请参阅各模板专属的 CSS 变量参考文档（[Default](/templates/default/css-variables/)、[Classic](/templates/classic/css-variables/)、[Summer](/templates/summer/css-variables/)）。

## 相关内容

::: grids
    ::: grid
        ::: tile "模板总览" url:"./templates.md" icon:"layout-template" description:"对比 Default、Classic 与 Summer 模板并实时预览配色方案。" /:::
    :::
    ::: grid
        ::: tile "自定义 CSS 与 JS" url:"./custom-css-js.md" icon:"file-code" description:"规范地加载自定义样式表与客户端脚本。" /:::
    :::
:::
