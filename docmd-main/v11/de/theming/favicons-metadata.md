---
title: "Favicons & Metadaten"
description: "Konfiguriere Website-Favicons, OpenGraph-Karten und Twitter-Metadaten in docmd für Social-Sharing und Suchmaschinen."
---

Eigene Favicons und OpenGraph-Metadaten sorgen dafür, dass deine Dokumentation in Browser-Tabs, Lesezeichen, sozialen Netzwerken und Messengern professionell dargestellt wird.

## Favicon konfigurieren

Lege deine Favicon-Datei (z. B. `favicon.svg` oder `favicon.ico`) in deinem `assets/`-Verzeichnis ab und setze die Eigenschaft `favicon` in `docmd.config.json`:

```json "docmd.config.json"
{
  "title": "Documentation Core",
  "favicon": "/assets/favicon.svg"
}
```

`docmd` übernimmt Pfadauflösung und Cache-Busting beim Kompilieren automatisch.

## Globale SEO- & Social-Metadaten

Konfiguriere das integrierte [SEO-Plugin](../plugins/seo.md) in `docmd.config.json`, um websiteweite Meta-Tags und Social-Card-Vorschauen zu erzeugen:

```json "docmd.config.json"
{
  "url": "https://docs.docmd.io",
  "plugins": {
    "seo": {
      "defaultDescription": "Technische Dokumentation für docmd.",
      "openGraph": {
        "defaultImage": "/assets/og-banner.png"
      },
      "twitter": {
        "siteUsername": "@docmd_io",
        "cardType": "summary_large_image"
      }
    }
  }
}
```

## Seitenbezogene Metadaten-Überschreibungen

Überschreibe globale SEO-Standards für einzelne Seiten über die Eigenschaft `seo` im [Seiten-Frontmatter](../content/frontmatter.md):

```yaml
---
title: "Ankündigung eines Major-Releases"
description: "Überblick über die neuen Funktionen in docmd."
seo:
  image: "/assets/v09-banner.png"
  keywords: ["release", "v09", "dokumentation", "performance"]
---
```

::: callout tip "Favicons in mehreren Auflösungen" icon:lightbulb
Die Top-Level-Option `favicon` deckt die wichtigsten Browser-Anforderungen ab. Für mehrstufige Favicon-Sets (wie Apple Touch Icons oder Android-Web-Manifeste) kannst du zusätzliche `<link>`-Tags über eigene Plugins oder Head-Slots im Template einfügen.
:::
