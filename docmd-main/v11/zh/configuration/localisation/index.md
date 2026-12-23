---
title: "多语言本地化"
description: "通过语言优先路由、默认语言优雅回退、自适应紧凑切换器以及字符串模式发布多语言文档。"
type: guide
---

在 `docmd.config.json` 中配置 `i18n`，即可发布多语言版本文档。`docmd` 将默认语言部署在根路径 `/`，将其余语言挂载至 `/{id}/`，自动翻译系统 UI 字符串，并在某个页面尚未翻译时自动回退至默认语言版本。

## 最小化配置

```json "docmd.config.json"
{
  "i18n": {
    "default": "en",
    "position": "sidebar-top",
    "locales": [
      { "id": "en", "label": "English" },
      { "id": "de", "label": "Deutsch" },
      { "id": "es", "label": "Español" },
      { "id": "zh", "label": "中文" }
    ]
  }
}
```

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `default` | `string` | 首个语言 | 挂载于 `/` 的默认语言 ID。其余语言挂载于 `/{id}/`。 |
| `locales` | `Locale[]` | 必填 | 语言配置数组（支持 `id`、`label`、`dir`、`tag`、`translations`、`banners`、`layout`）。 |
| `position` | `string` | `"options-menu"` | 切换器摆放位置：`"options-menu"`、`"sidebar-top"` 或 `"sidebar-bottom"`。 |
| `stringMode` | `boolean` | `false` | 通过 `data-i18n` 属性和 JSON 词典翻译 `layout: blank` 自定义 HTML 页面。 |
| `inPlace` | `boolean` | `false` | 在客户端原地替换 `data-i18n` 字符串而不触发 URL 跳转（适用于自定义 SPA/门户页）。 |

### 语言条目字段

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 必填 | 目录名称与 URL 前缀（例如 `en`、`de`、`fr-ca`）。 |
| `label` | `string` | 同 `id` | 语言切换器中展示的语言名称。 |
| `dir` | `"ltr" \| "rtl"` | 自动判断 | 文本书写方向（对 `ar`、`he`、`fa`、`ur`、`dv`、`ps`、`yi` 自动识别为 `rtl`）。 |
| `tag` | `string \| object` | `undefined` | 可选状态徽章（例如 `"beta"` 或 `{ "text": "WIP", "color": "amber" }`）。 |
| `translations` | `object` | `{}` | 自定义 UI 字符串覆写（详见 [UI 字符串与 SEO 本地化](./ui-strings.md)）。 |

## URL 结构与多版本协同

与 [版本管理](../versioning.md) 同时使用时，语言前缀位于版本前缀之前（`/{locale}/{version}/page`）：

```text
/                       # 默认语言，当前版本
/getting-started/       # 默认语言页面
/10/                    # 默认语言，历史版本
/de/                    # 德语版本，当前版本
/de/10/                 # 德语版本，历史版本
```

切换语言时会自动保持当前所在页面与版本号不变。

## 缺失语言与单页回退机制

如果配置中声明的某个语言目录在磁盘上尚不存在，`docmd` 会在下拉列表中保留该选项并将其置为禁用状态，防止读者误点进入 404。如果非默认语言缺少某一具体页面，`docmd` 会平滑回退至默认语言页面，并展示本地化的回退提示横幅。

## 语言切换器位置与自适应紧凑模式

| 位置 | 显示行为 |
| :--- | :--- |
| `options-menu` *（默认）* | 紧凑的翻译图标（`文A`），与搜索和主题切换控件并列。 |
| `sidebar-top` | 位于侧边栏顶部，与版本切换器和项目切换器并排显示。 |
| `sidebar-bottom` | 固定在侧边栏底部的下拉菜单。 |

当 `sidebar-top` 同一行同时放置了带有 `tag` 徽章的版本切换器和语言切换器时，一旦水平空间受限，`docmd` 会自动将语言切换器折叠为翻译图标，点击后再展开完整列表。

## 空白 HTML 页面的字符串模式

目录模式（使用独立的 `en/`、`de/`、`zh/` Markdown 目录）是常规文档的默认模式。对于采用原生 HTML 编写的定制化 `layout: blank` 页面，可开启 `"stringMode": true`，结合 `data-i18n` 属性与 `assets/i18n/{locale}.json` 词典实现翻译。

完整的 `data-i18n` 语法及客户端 API 请参阅 [空白页面的字符串替换国际化](../../layouts/blank.md#string-replacement-i18n-for-custom-html)。

## 相关内容

::: grids
    ::: grid
        ::: tile "多语言内容组织" url:"./translated-content.md" icon:"languages" description:"了解目录布局、单文件回退与多语言侧边栏导航。" /:::
    :::
    ::: grid
        ::: tile "UI 字符串与 SEO" url:"./ui-strings.md" icon:"globe" description:"覆写内置 UI 文案并了解自动 hreflang 标签。" /:::
    :::
    ::: grid
        ::: tile "空白（无样式）页面" url:"../../layouts/blank.md" icon:"file-code" description:"在自定义 HTML 落地页中使用 data-i18n 字符串替换。" /:::
    :::
:::
