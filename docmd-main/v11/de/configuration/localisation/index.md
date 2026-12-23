---
title: "Lokalisierung"
description: "Stelle mehrsprachige Dokumentation mit Locale-First-Routing, eleganten Default-Locale-Fallbacks, Auto-Compact-Umschaltern und String-Modus bereit."
type: guide
---

Konfiguriere `i18n` in `docmd.config.json`, um Dokumentation in mehreren Sprachen zu veröffentlichen. `docmd` liefert die Standardsprache unter `/` aus, stellt weiteren Sprachen `/{id}/` voran, übersetzt System-UI-Texte und greift automatisch auf die Standardsprache zurück, sobald eine Seite noch nicht übersetzt wurde.

## Minimale Konfiguration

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

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `default` | `string` | Erste Sprache | Sprach-ID, die unter `/` ausgeliefert wird. Alle weiteren Sprachen laufen unter `/{id}/`. |
| `locales` | `Locale[]` | Erforderlich | Array von Sprachdefinitionen (`id`, `label`, `dir`, `tag`, `translations`, `banners`, `layout`). |
| `position` | `string` | `"options-menu"` | Platzierung des Umschalters: `"options-menu"`, `"sidebar-top"` oder `"sidebar-bottom"`. |
| `stringMode` | `boolean` | `false` | Übersetzt eigene HTML-Seiten mit `layout: blank` über `data-i18n`-Attribute und JSON-Maps. |
| `inPlace` | `boolean` | `false` | Tauscht `data-i18n`-Strings clientseitig ohne URL-Navigation aus (für eigene SPAs/Portale). |

### Felder eines Spracheintrags

| Feld | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Erforderlich | Ordnername und URL-Präfix (zum Beispiel `en`, `de`, `fr-ca`). |
| `label` | `string` | Wie `id` | Anzeigename im Sprachumschalter. |
| `dir` | `"ltr" \| "rtl"` | Automatisch | Schreibrichtung (erkennt automatisch `rtl` für `ar`, `he`, `fa`, `ur`, `dv`, `ps`, `yi`). |
| `tag` | `string \| object` | `undefined` | Optionales Status-Badge (zum Beispiel `"beta"` oder `{ "text": "WIP", "color": "amber" }`). |
| `translations` | `object` | `{}` | Eigene Überschreibungen für UI-Texte (siehe [UI-Strings & SEO](./ui-strings.md)). |

## URL-Struktur und Versionierung

In Kombination mit [Versionierung](../versioning.md) steht das Sprachpräfix an erster Stelle (`/{locale}/{version}/page`):

```text
/                       # Standardsprache, aktuelle Version
/getting-started/       # Seite in der Standardsprache
/10/                    # Standardsprache, ältere Version
/de/                    # Deutsche Sprache, aktuelle Version
/de/10/                 # Deutsche Sprache, ältere Version
```

Beim Sprachwechsel bleiben die aktive Seite und Version automatisch erhalten.

## Fehlende Sprachen und Fallbacks

Existiert ein deklarierter Sprachordner noch nicht auf der Festplatte, zeigt `docmd` ihn im Dropdown als deaktiviert an, damit Lesende nie auf einer 404-Seite landen. Fehlt eine einzelne Seite in einer nicht standardmäßigen Sprache, liefert `docmd` sauber die Version der Standardsprache samt lokalisiertem Hinweis aus.

## Platzierung des Sprachumschalters und Auto-Compact-Modus

| Position | Verhalten |
| :--- | :--- |
| `options-menu` *(Standard)* | Kompaktes Übersetzungs-Icon (`文A`) neben Suche und Theme-Umschalter. |
| `sidebar-top` | Dropdown oben in der Seitenleiste neben Versions- und Projektumschaltern. |
| `sidebar-bottom` | Dropdown am unteren Rand der Seitenleiste verankert. |

Wenn `sidebar-top` sowohl einen Versionsumschalter (mit `tag`-Badge) als auch einen Sprachumschalter in derselben Zeile enthält, verkleinert `docmd` den Sprachumschalter bei knapper Breite automatisch auf das Übersetzungs-Icon und klappt beim Klick die volle Liste aus.

## String-Modus für Blank-HTML-Seiten

Der Verzeichnismodus (getrennte Markdown-Ordner `en/`, `de/`, `zh/`) ist der Standard für Dokumentationstexte. Für maßgeschneiderte `layout: blank`-Seiten aus rohem HTML aktivierst du `"stringMode": true`, um markierte Elemente über `data-i18n`-Attribute und `assets/i18n/{locale}.json`-Wörterbücher zu übersetzen.

Siehe [String-Ersetzungs-i18n auf Blank-Seiten](../../layouts/blank.md#string-replacement-i18n-for-custom-html) für die vollständige `data-i18n`-Syntax und Details zur Client-API.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Übersetzte Inhalte" url:"./translated-content.md" icon:"languages" description:"Ordnerstruktur, dateibasierte Fallbacks und übersetzte Seitenleisten-Navigation." /:::
    :::
    ::: grid
        ::: tile "UI-Strings & SEO" url:"./ui-strings.md" icon:"globe" description:"Integrierte UI-Strings überschreiben und automatische hreflang-Tags nutzen." /:::
    :::
    ::: grid
        ::: tile "Blank-Seiten (No-Style)" url:"../../layouts/blank.md" icon:"file-code" description:"Nutze data-i18n-String-Ersetzung auf eigenen HTML-Landingpages." /:::
    :::
:::
