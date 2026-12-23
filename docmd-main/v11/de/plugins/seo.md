---
title: "SEO-Plugin"
description: "Optimiere deine Dokumentationsseite für Suchmaschinen-Indexierung, Social-Card-Vorschauen und KI-Crawler-Regeln."
---

Das Plugin `@docmd/plugin-seo` erzeugt semantische HTML-Metadaten und Vorschau-Tags für soziale Netzwerke auf jeder Seite deiner Website. So bleibt deine Dokumentation für Suchmaschinen leicht auffindbar, auf Social-Plattformen sauber aufbereitet und entspricht deinen Vorgaben für KI-Crawler.

## Konfigurationsoptionen

Konfiguriere globale SEO-Standardwerte in `docmd.config.json`. Einstellungen im Frontmatter einzelner Seiten überschreiben diese Vorgaben.

| Option | Typ | Standard | Technische Beschreibung |
| :--- | :--- | :--- | :--- |
| `defaultDescription` | `string` | `null` | Fallback-Beschreibung für Seiten ohne eigene Beschreibung im Frontmatter. |
| `titleSeparator` | `string` | `"-"` | Trennzeichen zwischen Seitentitel und Website-Titel in `<title>` und Social-Cards. Einzelne Leerzeichen werden automatisch ergänzt (`" - "`). Lässt sich auch über `layout.titleSeparator` festlegen. |
| `titleAppend` | `boolean` | `true` | Hängt den Website-Titel an den Seitentitel an. Setze den Wert auf `false`, um nur den Seitentitel auszugeben. Lässt sich auch über `layout.titleAppend` setzen. |
| `breadcrumbs` | `boolean` | `true` | Fügt auf allen Unterseiten automatisch strukturierte Schema.org-`BreadcrumbList`-Daten (JSON-LD) ein. |
| `organization` | `object` | `null` | Strukturierte Schema.org-`Organization`-Daten (`name`, `url`, `logo`, `sameAs`), die auf der Startseite eingebunden werden. |
| `webSite` | `object \| boolean` | `true` | Strukturierte Schema.org-`WebSite`-Daten inklusive Sitelinks-`SearchAction` für die Startseite. |
| `aiBots` | `boolean` | `true` | Erlaubt (`true`) oder blockiert (`false`) Web-Crawler für KI-Training (GPTBot, ChatGPT-User, Google-Extended, CCBot). |
| `openGraph` | `object` | `null` | Open-Graph-Metadaten für soziale Netzwerke (Facebook, LinkedIn). |
| `twitter` | `object` | `null` | Einstellungen für Twitter-(X-)Cards inklusive Handle und Kartentyp. |

### Beispiel für eine globale SEO-Konfiguration

```json "docmd.config.json"
{
  "layout": {
    "titleSeparator": "-",
    "titleAppend": true
  },
  "plugins": {
    "seo": {
      "defaultDescription": "Umfassende technische Dokumentation für die docmd-Plattform.",
      "breadcrumbs": true,
      "organization": {
        "name": "docmd",
        "url": "https://docmd.io",
        "logo": "https://docmd.io/assets/images/docmd-logo.png",
        "sameAs": [
          "https://github.com/docmd-io/docmd",
          "https://x.com/docmd_io"
        ]
      },
      "aiBots": false,
      "twitter": {
        "siteUsername": "@docmd_io",
        "cardType": "summary_large_image"
      }
    }
  }
}
```

## Kernfunktionen

* **Automatische `robots.txt`**: Erzeugt eine standardkonforme `robots.txt` im Stammverzeichnis der Ausgabe inklusive Sitemap-Pfaden und KI-Bot-Regeln.
* **Intelligente Textauszüge**: Extrahiert automatisch die ersten 150 Zeichen des Fließtexts, wenn keine Seitenbeschreibung definiert ist.
* **Steuerung von KI-Bots**: Mit `aiBots: false` blockierst du Scraper für KI-Training, während klassische Suchmaschinen-Crawler weiterhin zugelassen bleiben.
* **Kanonische URLs**: Fügt `<link rel="canonical">`-Elemente ein, um doppelte Indexierung zu vermeiden. Mit `canonicalUrl: false` im Frontmatter lässt sich das gezielt unterdrücken.
* **Social-Vorschaukarten**: Erzeugt Open-Graph- und Twitter-Card-Tags mit einheitlichen Seitentiteln und Trennzeichen.
* **Strukturierte Daten (JSON-LD)**: Bindet die Schemas `BreadcrumbList`, `Organization` und `WebSite` (Sitelinks SearchAction) ein und unterstützt eigene `ldJson`-Payloads im Frontmatter.

## Suchreihenfolge für `robots.txt`

Das SEO-Plugin wertet `robots.txt` von oben nach unten in dieser Priorität aus:

1. **Stammverzeichnis der Ausgabe** (`site/robots.txt`) - Wird zuerst geprüft; ist die Datei vorhanden, bleibt ihr Inhalt erhalten.
2. **Quell-Assets-Ordner** (`assets/robots.txt`) - Existiert die Datei in deinem Assets-Verzeichnis, wird sie automatisch in das Stammverzeichnis der Ausgabe (`site/robots.txt`) kopiert.
3. **Automatisch erzeugter Standard** - Wird keine eigene Datei gefunden, erzeugt `docmd` die `robots.txt` dynamisch anhand deiner Plugin-Konfiguration.

Empfohlene Dateistruktur:

```text
my-docs/
├── assets/
│   └── robots.txt  # Eigene Regeln hier pflegen
├── index.md
└── docmd.config.json
```

## Seitenbezogene SEO-Überschreibungen

Überschreibe globale SEO-Standards für einzelne Dokumente über das [Seiten-Frontmatter](../content/frontmatter.md):

```yaml
---
title: "Erweiterte Engine-Architektur"
noindex: true # Seite vor Suchmaschinen-Indizes verbergen
seo:
  keywords: ["docmd", "architecture", "engine"]
  aiBots: true # KI-Scraper auf dieser Seite erlauben
  ldJson: true # Article-Schema einfügen
---
```

::: callout tip "Basis-URL konfigurieren" icon:link
Lege die Eigenschaft `url` in `docmd.config.json` fest (z. B. `https://docs.docmd.io`), damit gültige absolute kanonische Links und URLs für Social-Vorschaubilder erzeugt werden.
:::
