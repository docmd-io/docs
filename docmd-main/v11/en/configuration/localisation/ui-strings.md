---
title: "UI Strings & SEO Localisation"
description: "Customise system UI strings per locale and understand automated hreflang SEO meta tags in docmd."
---

`docmd` ships with **13 built-in UI locales** covering system labels (search placeholders, navigation buttons, theme toggles, TOC docks, page actions) as well as official plugin strings (`ai`, `git`, `search`, and `threads`).

For any other language or custom phrasing, `docmd` falls back cleanly to English while allowing per-locale overrides.

## Built-in UI Languages (13)

| Locale ID | Language | Direction | Built-in Coverage |
| :--- | :--- | :--- | :--- |
| `ar` | العربية (Arabic) | `rtl` | UI + core plugins |
| `de` | Deutsch (German) | `ltr` | UI + core plugins |
| `en` | English | `ltr` | UI + core plugins (default fallback) |
| `es` | Español (Spanish) | `ltr` | UI + core plugins |
| `fr` | Français (French) | `ltr` | UI + core plugins |
| `hi` | हिन्दी (Hindi) | `ltr` | UI + core plugins |
| `ja` | 日本語 (Japanese) | `ltr` | UI + core plugins |
| `ko` | 한국어 (Korean) | `ltr` | UI + core plugins |
| `pt-BR` | Português do Brasil (Brazilian Portuguese) | `ltr` | UI + core plugins |
| `ru` | Русский (Russian) | `ltr` | UI + core plugins |
| `tr` | Türkçe (Turkish) | `ltr` | UI + core plugins |
| `zh` | 简体中文 (Simplified Chinese) | `ltr` | UI + core plugins |
| `zh-TW` | 繁體中文 (Traditional Chinese) | `ltr` | UI + core plugins |

Want to contribute another locale? Open a pull request adding `<locale>.json` to `packages/ui/translations/` (and optionally the plugin `i18n/` folders).

## Customising UI Strings

Define custom labels in the `translations` object of any locale configuration:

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

Translation resolution follows a strict priority order: **system defaults : plugin strings : configuration overrides**. User configuration always takes highest precedence.

## Available Translation Keys

The complete set of supported languages and system translation keys is available directly in the core source repository:

**[View Translation Source on GitHub](external:https://github.com/docmd-io/docmd/tree/main/packages/ui/translations)**

The `fallbackMessage` string supports `{active}` and `{default}` template placeholders, which are substituted dynamically at build time with active locale labels.

## Automated hreflang SEO tags

When i18n is enabled, `docmd` automatically generates `<link rel="alternate" hreflang="...">` tags for every page across all configured locales. The default locale is assigned the `x-default` fallback tag:

```html
<!-- Injected automatically into HTML document headers -->
<link rel="alternate" hreflang="en" href="/">
<link rel="alternate" hreflang="x-default" href="/">
<link rel="alternate" hreflang="hi" href="/hi/">
<link rel="alternate" hreflang="zh" href="/zh/">
```

No manual configuration is required; the engine injects these tags into all generated static pages automatically.

::: callout info "Custom HTML pages" icon:info
The UI strings translation system applies to themed documentation pages. For bespoke HTML pages using `layout: blank`, use [string replacement i18n](../../layouts/blank.md#string-replacement-i18n-for-custom-html).
:::