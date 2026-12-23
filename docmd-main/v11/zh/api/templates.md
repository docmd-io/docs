---
title: "模板 SDK"
description: "使用 defineTemplate()、EJS 布局插槽、描述符驱动的 paletteCss 与按需 TemplateAssetHook 开发自定义 docmd 模板。"
type: reference
---

`docmd` 模板是一个通过 `@docmd/api` 的 `defineTemplate()` 导出的 npm 包，其本质是带有 `capabilities: ['template']` 的 `PluginModule`。模板只需覆写必要的 EJS 布局插槽，其余部分会自动回退至 `@docmd/ui`，并通过单个轻量的 `paletteCss` 文件声明配色方案与字体预设。

## 包目录结构

::: filetree "自定义模板包"
docmd-template-acme/
  **package.json** # ESM 清单 + "docmd" 模板元数据
  src/
    **index.ts** # defineTemplate() 描述符、templates[]、templateAssets[]
  templates/
    layout.ejs # 主 HTML 框架（或仅覆写特定 partial）
    partials/
      footer.ejs # 可选插槽覆写
  assets/
    css/
      acme.css # 主样式表（优先级 10）
      acme-palettes.css # 用于调色板/字体的轻量 CSS 变量覆写
    js/
      acme.js # 可选客户端交互脚本
:::

## 包元数据

在 `package.json` 中声明模板标识、支持的调色板与字体预设：

```json "package.json"
{
  "name": "docmd-template-acme",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "files": ["dist", "templates", "assets"],
  "docmd": {
    "key": "acme",
    "kind": "template",
    "displayName": "Acme",
    "capabilities": ["template"],
    "palettes": ["default", "ocean", "forest"],
    "fonts": ["default", "editorial", "mono"]
  },
  "devDependencies": {
    "@docmd/api": "^0.11.0"
  }
}
```

## 导出模板描述符

在描述符中声明 `palettes`、`fonts` 和 `paletteCss`，无需在 `layout.ejs` 中硬编码 `<link>` 标签。同时为可选 CSS/JS 分块添加 `condition` 断言，确保页面只加载实际用到的资源：

```typescript "src/index.ts"
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { defineTemplate } from '@docmd/api';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const pathOf = (rel: string) => path.resolve(__dirname, rel);

export default defineTemplate({
  plugin: {
    name: 'template-acme',
    capabilities: ['template'],
    palettes: ['default', 'ocean', 'forest'],
    fonts: ['default', 'editorial', 'mono'],
    paletteCss: pathOf('../assets/css/acme-palettes.css')
  },
  templates: [
    { type: 'layout', templatePath: pathOf('../templates/layout.ejs') }
  ],
  templateAssets: [
    {
      type: 'css',
      path: pathOf('../assets/css/acme.css'),
      priority: 10,
      position: 'head'
    }
  ]
});
```

## 描述符驱动的调色板与字体

当用户配置 `"theme": { "palette": "ocean", "font": "editorial" }` 时，`docmd` 会自动在 `<html>` 上设置 `data-palette="ocean"` 和 `data-font="editorial"`，并自动注入 `paletteCss`（当两者均为 `"default"` 时则完全省略 `paletteCss`）：

```css "assets/css/acme-palettes.css"
:root[data-palette="ocean"] {
  --accent-color: #0369a1;
}

:root[data-theme="dark"][data-palette="ocean"] {
  --accent-color: #38bdf8;
}
```

## 可覆写的布局插槽

以下 12 个 UI 插槽均可单独覆写，未覆写的插槽将自动继承自 `@docmd/ui`：
`layout`、`404`、`toc`、`navigation`、`footer`、`menubar`、`options-menu`、`project-switcher`、`version-dropdown`、`language-switcher`、`banner` 以及 `cookie-consent`。

## 本地测试

在测试站点的 `docmd.config.json` 中链接或引用你的本地模板，运行 `npx @docmd/core dev`，并在全部五种 frontmatter 布局（`doc`、`reference`、`article`、`landing`、`blank`）以及浅色和深色模式下逐一验证。

## 相关内容

::: grids
    ::: grid
        ::: tile "模板概览" url:"../theming/templates.md" icon:"palette" description:"探索 Default、Classic 与 Summer 模板以及样式层叠顺序。" /:::
    :::
    ::: grid
        ::: tile "插件 SDK" url:"./plugins.md" icon:"puzzle" description:"配合你的模板添加自定义 Markdown 容器与构建钩子。" /:::
    :::
:::
