---
title: "Eigenes CSS & JS"
description: "Binde eigene CSS- und JavaScript-Dateien in deine docmd-Website ein, um Layout-Stile, Markenauftritt und Client-Verhalten zu erweitern."
---

Während `docmd`-Themes bereits flexible visuelle Standards bieten, kannst du über die Array-Optionen `theme.customCss` und `theme.customJs` in `docmd.config.json` eigene Stylesheets und interaktive Skripte einbinden.

## Konfiguration für eigenes CSS & JS

Eigene Stylesheets und clientseitige Skripte werden symmetrisch im `theme`-Block konfiguriert:

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "customCss": [
      "/assets/css/branding.css"
    ],
    "customJs": [
      "/assets/js/feedback-widget.js"
    ]
  }
}
```

::: callout info title:"Abwärtskompatibilität" icon:history
In früheren Versionen von docmd wurden eigenes JavaScript über ein Top-Level-Array `"customJs"` und eigenes CSS über `"customCss"` konfiguriert. Beide Top-Level-Schlüssel werden weiterhin als Fallback unterstützt, die Verschachtelung unter `"theme"` ist jedoch der empfohlene moderne Standard.
:::

## Eigene CSS-Überschreibungen

Verwende `theme.customCss`, um Standard-Theme-Variablen zu überschreiben oder eigene Layout-Regeln hinzuzufügen:

```json "docmd.config.json"
{
  "theme": {
    "customCss": [
      "/assets/css/branding.css"
    ]
  }
}
```

### Ablauf

1. Lege deine CSS-Datei im Assets-Verzeichnis deines Projekts ab (z. B. `docs/assets/css/branding.css`).
2. `docmd` kopiert Assets beim Build in das Ausgabeverzeichnis und fügt die `<link>`-Tags automatisch in den `<head>`-Bereich der Seiten ein.
3. Eigene CSS-Dateien werden **nach** den Theme-Styles geladen, sodass deine Regeln die Standardwerte sauber überschreiben.

## Integration von eigenem JavaScript

Verwende `theme.customJs`, um Client-Skripte für zusätzliche Interaktivität oder Drittanbieter-Analytics einzubinden:

```json "docmd.config.json"
{
  "theme": {
    "customJs": [
      "/assets/js/feedback-widget.js"
    ]
  }
}
```

### Lebenszyklus des SPA-Routers beachten

Eigene Skripte werden am Ende des `<body>`-Elements geladen. Da `docmd` bei der Navigation im Client als **Single Page Application (SPA)** arbeitet, gilt:

* Beim Klick auf interne Links erfolgt kein vollständiges Neuladen der Seite.
* Skripte, die DOM-Elemente auslesen oder Event-Listener registrieren, sollten sich an die Lebenszyklus-Events des SPA-Routers hängen.

Vollständige Event-Signaturen und Code-Beispiele findest du in der [Browser- & Events-API](../api/browser.md).

## Ladereihenfolge (Kaskade)

Stylesheets und Skripte werden in einer klar definierten dreistufigen Reihenfolge geladen, damit deine eigenen Regeln immer Vorrang haben:

1. **Core und Theme**: Basisstile und Farbpaletten werden zuerst geladen.
2. **Templates und Plugins**: Strukturelle Layout-Templates und Plugin-Assets folgen danach.
3. **Eigenes CSS und JS**: Deine `customCss`- und `customJs`-Dateien werden zuletzt geladen und überschreiben damit zuverlässig die Standards.

Mehr zu strukturellen Layout-Anpassungen findest du unter [Templates](templates.md).

::: callout tip "Abgegrenzte eigene Stile" icon:lightbulb
Halte deine Assets sauber organisiert, indem du Unterordner wie `/css` und `/js` unter `assets/` trennst. Klare, spezifische Klassennamen in `branding.css` verhindern Stilkonflikte mit den Kern-Container-Regeln von `docmd`.
:::
