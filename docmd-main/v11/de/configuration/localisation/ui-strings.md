---
title: "UI-Strings & SEO-Lokalisierung"
description: "Passe System-UI-Strings pro Sprache an und verstehe die automatischen hreflang-SEO-Meta-Tags in docmd."
---

`docmd` enthält **13 integrierte UI-Sprachen** für alle Systembeschriftungen (Such-Platzhalter, Navigationsschaltflächen, Theme-Umschalter, TOC-Leiste, Seitenaktionen) sowie offizielle Plugin-Strings (`ai`, `git`, `search` und `threads`).

Bei weiteren Sprachen oder individuellen Formulierungen fällt `docmd` sauber auf Englisch zurück und erlaubt beliebige Überschreibungen pro Sprache.

## Integrierte UI-Sprachen (13)

| Locale-ID | Sprache | Schreibrichtung | Integrierte Abdeckung |
| :--- | :--- | :--- | :--- |
| `ar` | العربية (Arabisch) | `rtl` | UI + Core-Plugins |
| `de` | Deutsch | `ltr` | UI + Core-Plugins |
| `en` | English (Englisch) | `ltr` | UI + Core-Plugins (Standard-Fallback) |
| `es` | Español (Spanisch) | `ltr` | UI + Core-Plugins |
| `fr` | Français (Französisch) | `ltr` | UI + Core-Plugins |
| `hi` | हिन्दी (Hindi) | `ltr` | UI + Core-Plugins |
| `ja` | 日本語 (Japanisch) | `ltr` | UI + Core-Plugins |
| `ko` | 한국어 (Koreanisch) | `ltr` | UI + Core-Plugins |
| `pt-BR` | Português do Brasil (Brasilianisches Portugiesisch) | `ltr` | UI + Core-Plugins |
| `ru` | Русский (Russisch) | `ltr` | UI + Core-Plugins |
| `tr` | Türkçe (Türkisch) | `ltr` | UI + Core-Plugins |
| `zh` | 简体中文 (Chinesisch vereinfacht) | `ltr` | UI + Core-Plugins |
| `zh-TW` | 繁體中文 (Chinesisch traditionell) | `ltr` | UI + Core-Plugins |

Möchtest du eine weitere Sprache beitragen? Öffne einen Pull Request mit `<locale>.json` unter `packages/ui/translations/` (und optional in den `i18n/`-Ordnern der Plugins).

## UI-Strings anpassen

Definiere eigene Beschriftungen im `translations`-Objekt einer beliebigen Sprachkonfiguration:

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

Die Übersetzungsauflösung folgt einer festen Prioritätsreihenfolge: **Systemstandards : Plugin-Strings : Konfigurations-Überschreibungen**. Deine eigene Konfiguration hat immer höchste Priorität.

## Verfügbare Übersetzungsschlüssel

Die vollständige Liste unterstützter Sprachen und System-Übersetzungsschlüssel findest du direkt im Core-Quellcode-Repository:

**[Übersetzungsquellen auf GitHub ansehen](external:https://github.com/docmd-io/docmd/tree/main/packages/ui/translations)**

Der String `fallbackMessage` unterstützt die Platzhalter `{active}` und `{default}`, die zur Build-Zeit dynamisch durch die aktiven Sprachbezeichnungen ersetzt werden.

## Automatische hreflang-SEO-Tags

Wenn i18n aktiviert ist, erzeugt `docmd` automatisch `<link rel="alternate" hreflang="...">`-Tags für jede Seite über alle konfigurierten Sprachen hinweg. Die Standardsprache erhält zusätzlich das Fallback-Tag `x-default`:

```html
<!-- Automatisch in den HTML-Dokument-Head eingefügt -->
<link rel="alternate" hreflang="en" href="/">
<link rel="alternate" hreflang="x-default" href="/">
<link rel="alternate" hreflang="hi" href="/hi/">
<link rel="alternate" hreflang="zh" href="/zh/">
```

Eine manuelle Konfiguration ist nicht nötig; die Engine fügt diese Tags automatisch in alle generierten statischen Seiten ein.

::: callout info "Eigene HTML-Seiten" icon:info
Das Übersetzungssystem für UI-Strings gilt für gestaltete Dokumentationsseiten. Für eigene HTML-Seiten mit `layout: blank` verwende [String-Ersetzungs-i18n](../../layouts/blank.md#string-replacement-i18n-for-custom-html).
:::
