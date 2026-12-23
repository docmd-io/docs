---
title: "UI-Strings & SEO-Lokalisierung"
description: "Passe System-UI-Strings pro Sprache an und verstehe die automatischen hreflang-SEO-Meta-Tags in docmd."
---

`docmd` liefert integrierte Übersetzungen für gängige Systemtexte in allen großen Sprachen mit. Sobald eine unterstützte Sprache konfiguriert wird, werden Systembeschriftungen wie Such-Platzhalter, Navigationsschaltflächen und Theme-Umschalter automatisch übersetzt.

Bei nicht unterstützten Sprachen oder individuellen Formulierungen fällt das System auf Englisch zurück und erlaubt eigene String-Überschreibungen pro Sprache.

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
