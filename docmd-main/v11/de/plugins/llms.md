---
title: "LLM-Kontext-Plugin"
description: "Erzeuge bei jedem docmd-Build automatisch llms.txt, llms-full.txt und llms.json, damit ChatGPT, Claude, Cursor und Perplexity sauberes Dokumentations-Markdown verarbeiten können."
---

`docmd` erzeugt bei jedem Build über `@docmd/plugin-llms` automatisch `/llms.txt`, `/llms-full.txt` und `/llms.json` im Stammverzeichnis deines kompilierten `site/`-Ordners (**standardmäßig aktiviert**, ganz ohne Einrichtung). Lege auf oberster Ebene [`url`](../configuration/index.md) in `docmd.config.json` fest, damit kanonische absolute URLs für KI-Suchmaschinen, Cursor, Claude und ChatGPT ausgegeben werden.

## Erzeugte Ausgabedateien

Während der Website-Kompilierung werden drei Dateien im Stammverzeichnis des Build-Ausgabeordners abgelegt:

* `llms.txt`: Strukturierte Übersicht mit Seitentiteln, Beschreibungen und kanonischen URLs.
* `llms-full.txt`: Vollständiger Dokumentationskontext mit dem rohen Markdown-Inhalt hinter jedem Eintrag.
* `llms.json`: Maschinenlesbares JSON-Manifest mit typisierten Metadaten (Titel, URL, Beschreibung, Priorität).

Entsprechende `<link>`-Tags zur Erkennung werden automatisch in den `<head>`-Bereich der Seiten eingefügt.

## Konfigurationsoptionen

Konfiguriere die Parameter für den LLM-Kontext in `docmd.config.json`:

| Option | Typ | Standard | Technische Beschreibung |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Aktiviert oder deaktiviert die Erzeugung der LLM-Kontextdateien. |
| `fullContext` | `boolean` | `true` | Erzeugt `llms-full.txt` mit den vollständigen Markdown-Inhalten. |
| `maxTokenLimit` | `number` | `null` | Optionale Obergrenze für Zeichen oder Tokens in den Kontext-Bundles. |
| `i18n` | `boolean` | `false` | Schreibt zusätzlich zum Standard-Set sprachspezifische Dateien (`llms.<locale>.txt`). |

### Beispiel für eine globale Konfiguration

```json "docmd.config.json"
{
  "url": "https://docs.docmd.io",
  "plugins": {
    "llms": {
      "fullContext": true,
      "i18n": false
    }
  }
}
```

## Verhalten für die Standardsprache

Standardmäßig erzeugt das Plugin Dateien ohne Sprach-Suffix (`llms.txt`, `llms-full.txt`, `llms.json`) für die **Standardsprache**. So bleibt die Kompatibilität mit KI-Tools gewahrt, die diese Dateinamen direkt im Stammverzeichnis erwarten.

Bei einsprachigen Websites entsteht genau ein Satz Stammdateien. Bei mehrsprachigen Websites werden die Inhalte der Standardsprache unter den Pfaden ohne Suffix bereitgestellt.

## Mehrsprachige Kontext-Bundles

Um eigene Kontextdateien für weitere Sprachen zu erzeugen, setze `i18n: true`:

```json "docmd.config.json"
{
  "plugins": {
    "llms": {
      "i18n": true
    }
  }
}
```

Wenn diese Option aktiv ist, enthält die Build-Ausgabe folgende Dateien:

```text
site/llms.txt  # Standardsprache (ohne Suffix)
site/llms-full.txt  # Standardsprache (ohne Suffix)
site/llms.json  # Standardsprache (ohne Suffix)
site/llms.de.txt  # Deutsch (mit Suffix)
site/llms-full.de.txt  # Deutsch (mit Suffix)
site/llms.zh.txt  # Chinesisch (mit Suffix)
site/llms-full.zh.txt  # Chinesisch (mit Suffix)
```

Die Standardsprache behält ihre Pfade ohne Suffix, damit bestehende externe Integrationen reibungslos weiterlaufen.

## Sicherheit & Bereinigung

Alle benutzergesteuerten Zeichenketten (Titel und Beschreibungen) werden vor der Ausgabe streng bereinigt:

* **Link-Integrität**: Markdown-Steuerzeichen (`` ` ``, `[`, `]`, Zeilenumbrüche) in Seitentiteln werden maskiert, damit keine kaputte `[title]\(target-path\)`-Syntax entsteht.
* **Schutz vor CSV-/Tabellenkalkulations-Injection**: Zeichenketten, die mit `=`, `+`, `-` oder `@` beginnen, erhalten ein vorangestelltes einfaches Anführungszeichen (`'`), um eine ungewollte Formelausführung in Zellen zu neutralisieren.

## Inhaltsseiten ausschließen

Um interne Notizen, Entwürfe oder sicherheitsrelevante Dokumente aus den KI-Kontextdateien auszuschließen, setze `llms: false` im [Seiten-Frontmatter](../content/frontmatter.md):

```yaml
---
title: "Interne Release-Checkliste"
llms: false # Schließt die Seite aus llms.txt und llms-full.txt aus
---
```

Ausgeschlossene Seiten bleiben in der regulären HTML-Ausgabe und in der lokalen Suche weiterhin sichtbar.

::: callout tip "Strukturierte Wissensgraphen" icon:cpu
Für tief strukturierte KI-Kontext-Graph-Bundles (inklusive typisierter Konzeptgraphen und Knotenvisualisierungen) kombiniere dieses Plugin mit dem [OKF-Bundle-Plugin](./okf.md).
:::
