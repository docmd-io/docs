---
title: "Schriften & Branding"
description: "Konfiguriere integrierte Farbpaletten, eigene theme.palette-Tokens, Typografie-Voreinstellungen, Markenlogos und CSS Custom Properties."
type: guide
---

Passe das visuelle Erscheinungsbild deiner Website ganz ohne eigenes Stylesheet über `theme.palette`, `theme.font` und `logo` in `docmd.config.json` an, oder überschreibe CSS Custom Properties für noch feinere Kontrolle.

## Integrierte Farbpaletten

Jedes offizielle Template bringt kuratierte Farbpaletten mit, die auf sein Design abgestimmt sind:

| Template | Verfügbare Werte für `theme.palette` |
| :--- | :--- |
| `default` | `default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`, `none` oder ein eigenes Farb-Objekt |
| `classic` | `default`, `sky`, `ruby`, `retro` |
| `summer` | `default`, `terracotta`, `lagoon`, `marigold` |

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "default",
    "appearance": "system"
  }
}
```

## Eigenes Paletten-Objekt

Im Default-Template kannst du ein Objekt an `theme.palette` übergeben, um helle und dunkle Markenfarben direkt in der Konfiguration festzulegen:

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": {
      "accent": "#0f766e",
      "accentDark": "#2dd4bf",
      "bg": "#ffffff",
      "bgDark": "#090b10"
    }
  }
}
```

## Typografie-Voreinstellungen

Mit `theme.font` wechselst du in allen drei offiziellen Templates die Typografie für Fließtext und Überschriften:

| Voreinstellung | Stil |
| :--- | :--- |
| `"default"` | Klare geometrische Sans-Serif mit Monospace-Code |
| `"editorial"` | Kontrastreiche redaktionelle Serifen-Überschriften mit klarem Sans-Fließtext |
| `"geometric"` | Moderne geometrische Sans-Serif für Überschriften und Fließtext |
| `"mono"` | Technisches, Monospace-betontes Dokumentations-Design |

## Markenlogos

Hinterlege abgestimmte Logo-Bilder für den hellen und dunklen Modus, damit dein Schriftzug in beiden Themes gut lesbar bleibt:

```json "docmd.config.json"
{
  "logo": {
    "light": "assets/images/logo-dark.png",
    "dark": "assets/images/logo-light.png",
    "alt": "Acme Docs",
    "href": "/",
    "height": "28px"
  }
}
```

## CSS Custom Properties überschreiben

Für tiefergehende visuelle Anpassungen registriere ein Stylesheet unter `theme.customCss` und überschreibe zentrale CSS-Variablen (beachte, dass CSS-Eigenschaftsnamen die übliche englische CSS-Schreibweise verwenden):

```css "assets/css/branding.css"
:root {
  --accent-color: #0369a1;
  --link-color: #0369a1;
  --link-color-hover: #075985;
  --image-border-radius: 10px;
  --image-shadow: 0 6px 20px -6px rgba(15, 23, 42, 0.12);
}

:root[data-theme="dark"] {
  --accent-color: #38bdf8;
  --link-color: #38bdf8;
  --link-color-hover: #7dd3fc;
}
```

Die vollständige Liste aller Tokens findest du in der jeweiligen CSS-Variablen-Referenz jedes Templates ([Default](/templates/default/css-variables/), [Classic](/templates/classic/css-variables/), [Summer](/templates/summer/css-variables/)).

## Weiterführend

::: grids
    ::: grid
        ::: tile "Templates-Übersicht" url:"./templates.md" icon:"layout-template" description:"Default-, Classic- und Summer-Templates vergleichen und Farbpaletten live ansehen." /:::
    :::
    ::: grid
        ::: tile "Eigenes CSS & JS" url:"./custom-css-js.md" icon:"file-code" description:"Eigene Stylesheets und Client-Skripte sauber einbinden." /:::
    :::
:::
