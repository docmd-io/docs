---
title: "UI 字符串与 SEO 本地化"
description: "按语言自定义系统 UI 文案，并了解 docmd 自动生成的 hreflang SEO 元标签机制。"
---

`docmd` 内置了 **13 种界面语言**，覆盖搜索占位符、翻页按钮、主题切换、目录工具栏与页面操作等系统标签，以及官方插件文案（`ai`、`git`、`search`、`threads`）。

对于尚未内置的语言或需要个性化措辞的场景，系统会平滑回退至英文，同时支持按语言逐条覆写自定义文案。

## 内置界面语言（13 种）

| 语言代码 | 语言名称 | 书写方向 | 内置覆盖范围 |
| :--- | :--- | :--- | :--- |
| `ar` | العربية（阿拉伯语） | `rtl` | 核心界面 + 官方插件 |
| `de` | Deutsch（德语） | `ltr` | 核心界面 + 官方插件 |
| `en` | English（英语） | `ltr` | 核心界面 + 官方插件（默认回退） |
| `es` | Español（西班牙语） | `ltr` | 核心界面 + 官方插件 |
| `fr` | Français（法语） | `ltr` | 核心界面 + 官方插件 |
| `hi` | हिन्दी（印地语） | `ltr` | 核心界面 + 官方插件 |
| `ja` | 日本語（日语） | `ltr` | 核心界面 + 官方插件 |
| `ko` | 한국어（韩语） | `ltr` | 核心界面 + 官方插件 |
| `pt-BR` | Português do Brasil（巴西葡萄牙语） | `ltr` | 核心界面 + 官方插件 |
| `ru` | Русский（俄语） | `ltr` | 核心界面 + 官方插件 |
| `tr` | Türkçe（土耳其语） | `ltr` | 核心界面 + 官方插件 |
| `zh` | 简体中文 | `ltr` | 核心界面 + 官方插件 |
| `zh-TW` | 繁體中文 | `ltr` | 核心界面 + 官方插件 |

欢迎提交 Pull Request 在 `packages/ui/translations/`（以及插件的 `i18n/` 目录）中添加新的 `<locale>.json` 语言包。

## 自定义 UI 字符串

在任意语言配置项的 `translations` 对象中定义自定义标签：

```json "docmd.config.json"
{
  "i18n": {
    "default": "en",
    "locales": [
      { "id": "en", "label": "English" },
      {
        "id": "ar",
        "label": "العربية",
        "dir": "rtl",
        "translations": {
          "onThisPage": "في هذه الصفحة",
          "previous": "السابق",
          "next": "التالي",
          "search": "بحث",
          "toggleTheme": "تبديل المظهر",
          "editThisPage": "تعديل هذه الصفحة",
          "selectLanguage": "اختر اللغة",
          "selectVersion": "اختر الإصدار",
          "fallbackMessage": "هذه الصفحة غير متاحة بعد باللغة {active}. عرض اللغة الافتراضية ({default})."
        }
      }
    ]
  }
}
```

翻译解析遵循严格的优先级顺序：**系统默认值 : 插件自带文案 : 用户配置覆写**。用户配置始终拥有最高优先级。

## 可用翻译键列表

完整的受支持语言列表与全部系统翻译键可在核心源码仓库中直接查阅：

**[在 GitHub 上查看翻译源文件](external:https://github.com/docmd-io/docmd/tree/main/packages/ui/translations)**

`fallbackMessage` 文案支持 `{active}` 与 `{default}` 模板占位符，会在构建时自动替换为当前激活语言和默认语言的展示名称。

## 自动生成 hreflang SEO 标签

启用 i18n 后，`docmd` 会为每个页面在所有已配置语言之间自动生成 `<link rel="alternate" hreflang="...">` 标签，并为默认语言分配 `x-default` 回退标记：

```html
<!-- 自动注入至 HTML 文档头部 -->
<link rel="alternate" hreflang="en" href="/">
<link rel="alternate" hreflang="x-default" href="/">
<link rel="alternate" hreflang="hi" href="/hi/">
<link rel="alternate" hreflang="zh" href="/zh/">
```

无需任何手动配置，引擎会在构建时自动将这些标签注入全部静态页面。

::: callout info "自定义 HTML 页面" icon:info
UI 字符串翻译系统适用于带主题的常规文档页面。对于使用 `layout: blank` 的定制 HTML 页面，请使用 [字符串替换国际化](../../layouts/blank.md#string-replacement-i18n-for-custom-html)。
:::
