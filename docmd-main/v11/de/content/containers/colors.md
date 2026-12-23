---
title: "Farbblöcke"
description: "Präsentiere Design-System-Paletten, Marken-Tokens und klickbare Farbmuster zum Kopieren im Raster- oder kompakten Pill-Layout."
type: container
---

Die Container `colors` und `color` stellen interaktive Palettenkarten und kompakte Pills für Design-Systeme und Theme-Dokumentationen dar. Jeder Block berechnet die relative WCAG-Luminanz für gut lesbaren Kontrast, zeigt RGB-Werte für Hex-Angaben an und kopiert den rohen Farbwert per Klick in die Zwischenablage.

## Live-Vorschau

::: colors
#0369a1 "Ocean Primary" "Primäre Links und Akzente"
#0d9488 "Teal Accent" "Hervorhebungen und positive Zustände"
#6366f1 "Indigo Accent" "Interaktive Steuerelemente"
#0f172a "Slate Dark" "Primäre Überschriftenfarbe"
#f8fafc "Light Surface" "Sanfte Hintergrundfläche"
:::

## Syntax

### Standard-Palettenraster

```markdown
::: colors
#0369a1 "Ocean Primary" "Primäre Links und Fokusringe"
#0d9488 "Teal Accent" "Erfolgsindikatoren"
#6366f1 "Indigo Accent" "Interaktive Steuerelemente"
#f8fafc "Light Surface" "Standard-Seitenhintergrund"
:::
```

### Kompakte Pill-Leiste

Füge `compact` hinzu, um horizontale Inline-Token-Pills anzuzeigen:

```markdown
::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
:::
```

### Einzeiliger Farbblock

```markdown
::: color #0369a1 "Ocean Primary" "Markenakzent" /:::
```

## Optionen und Attribute

| Feld | Erforderlich | Beschreibung |
| :--- | :---: | :--- |
| `::: colors` / `::: color` | Ja | Öffnet einen mehrzeiligen oder einzeiligen Farbblock (`swatches` und `swatch` werden als Aliase unterstützt). |
| `compact` | Nein | Zeigt horizontale, kompakte Pills statt vollständiger Karten an. |
| Farbwert (1. Token) | Ja | Gültiger CSS-Farbwert: `#hex` (3, 4, 6 oder 8 Stellen), `rgb()`, `rgba()`, `hsl()`, `hsla()`, `oklch()` oder `oklab()`. |
| `"Label"` | Nein | Lesbarer Token-Name (standardmäßig der Farbwert in Großbuchstaben). |
| `"Note"` | Nein | Optionale Verwendungsbeschreibung, die im Kartenlayout unter den Farbwerten erscheint. |

## Beispiele

### Kompaktes Pill-Layout

::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
#8b5cf6 "Violet"
:::

### Einzeilige Deklaration

::: color #0369a1 "Ocean Primary" "Standard-Akzentfarbe von docmd" /:::

### Moderne CSS-Farbräume

::: colors
rgb(14, 165, 233) "RGB Sky" "Klassische sRGB-Kanalsyntax"
hsl(160, 84%, 39%) "HSL Emerald" "Farbton, Sättigung, Helligkeit"
oklch(0.62 0.21 259) "OKLCH Cobalt" "Wahrnehmungsgleichförmiger Farbraum"
:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "Schriftarten & Branding" url:"../../theming/fonts-branding.md" icon:"palette" description:"Konfiguriere eigene Palettenfarben und Typografie-Presets." /:::
    :::
    ::: grid
        ::: tile "Templates-Übersicht" url:"../../theming/templates.md" icon:"layout-template" description:"Sieh dir die integrierten Paletten für Default, Classic und Summer an." /:::
    :::
:::
