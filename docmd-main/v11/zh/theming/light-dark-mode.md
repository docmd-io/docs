---
title: "浅色与深色模式"
description: "在所有 docmd 模板中配置默认浅色、深色或跟随系统外观、主题切换按钮以及无闪烁的 data-theme CSS 钩子。"
type: guide
---

每个 `docmd` 模板都内置了成套的浅色与深色配色变量以及无闪烁内联初始化脚本。通过 `docmd.config.json` 中的 `theme.appearance` 即可控制默认外观模式。

## 默认外观模式

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default"
  }
}
```

| 取值 | 行为说明 |
| :--- | :--- |
| `"system"` *（默认）* | 自动跟随读者操作系统的 `prefers-color-scheme` 外观偏好。 |
| `"light"` | 无论系统偏好如何，默认使用浅色模式。 |
| `"dark"` | 无论系统偏好如何，默认使用深色模式。 |

## 主题切换开关

页头的浅色/深色切换按钮默认开启。如需隐藏该按钮并将站点锁定为单一外观，可将 `layout.optionsMenu.components.themeSwitch` 设为 `false`：

```json "docmd.config.json"
{
  "theme": {
    "appearance": "dark"
  },
  "layout": {
    "optionsMenu": {
      "components": {
        "themeSwitch": false
      }
    }
  }
}
```

读者也可以在页面任意位置按下快捷键 <kbd>T</kbd> 快速切换浅色和深色模式。

## HTML 属性与 CSS 覆盖

在浏览器首次绘制前，`docmd` 会在根 `<html>` 元素（`:root`）上设置 `data-theme="light"` 或 `data-theme="dark"`。你可以在自定义样式表中精准编写深色模式规则：

```css "assets/css/custom.css"
:root {
  --accent-color: #0369a1;
}

:root[data-theme="dark"] {
  --accent-color: #38bdf8;
  --bg-color: #090b10;
}
```

## 偏好持久化

当读者手动切换浅色或深色模式后，选择结果会保存在 `localStorage` 中，并在后续每次页面加载 CSS 绘制之前同步恢复，彻底消除白屏闪烁现象。

## 相关内容

::: grids
    ::: grid
        ::: tile "字体与品牌" url:"./fonts-branding.md" icon:"palette" description:"配置内置配色方案、自定义色彩变量与字体排版预设。" /:::
    :::
    ::: grid
        ::: tile "自定义 CSS 与 JS" url:"./custom-css-js.md" icon:"file-code" description:"加载自定义样式表与适配 SPA 生命周期的客户端脚本。" /:::
    :::
:::
