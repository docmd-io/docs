---
title: "Farbblöcke"
description: "Zeigen Sie Design-System-Paletten, Marken-Tokens und Klick-zum-Kopieren-Farbchips als Karten oder kompakte Pills in docmd."
---

Der `color`- / `colors`-Container rendert interaktive Farbkarten und kompakte Pills für Design-Systeme, Markenrichtlinien und Theme-Tokens. Jede Karte berechnet automatisch die relative WCAG-Luminanz für gut lesbare Hover-Hinweise, zeigt RGB-Werte für Hex-Farben an und kopiert den Farbwert per Klick in die Zwischenablage.

## Container-Syntax

### Standard-Palettengitter

```markdown
::: colors
#0369a1 "Ocean Primary" "Primäre Links und Fokusrahmen"
#0d9488 "Teal Accent" "Erfolgsindikatoren"
#6366f1 "Indigo Accent" "Interaktive Steuerelemente"
#f8fafc "Light Surface" "Standard-Seitenhintergrund"
:::
```

### Kompakte Pill-Leiste

Mit `compact` werden platzsparende horizontale Farb-Pills dargestellt:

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

## Optionen & Syntax

| Option / Feld | Pflicht | Beschreibung |
| :--- | :---: | :--- |
| `::: colors` / `::: color` | Ja | Öffnet einen mehr- oder einzeiligen Farb-Container (`swatch` / `swatches` funktionieren als Aliase). |
| `compact` | Nein | Rendert horizontale Farb-Pills statt hoher Palettenkarten. |
| Farbwert (1. Token) | Ja | Validierter CSS-Farbwert: `#hex` (3, 4, 6 oder 8 Stellen), `rgb()`, `rgba()`, `hsl()`, `hsla()`, `oklch()` oder `oklab()`. |
| `"Label"` (in Anführungszeichen) | Nein | Lesbarer Token-Name (Standard: Farbcode in Großbuchstaben). |
| `"Hinweis"` (2. Zeichenkette) | Nein | Optionale Verwendungsnotiz im Kartenmodus. |

## Live-Beispiele

### Palettenkarten (Klicken zum Kopieren)

::: colors
#0369a1 "Ocean Primary" "Primäre Links und Akzente"
#0d9488 "Teal Accent" "Hervorhebungen und Erfolg"
#6366f1 "Indigo Accent" "Interaktive Elemente"
#0f172a "Slate Dark" "Überschriftenfarbe"
#f8fafc "Light Surface" "Helle Oberfläche"
:::

### Kompaktes Pill-Layout

::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
#8b5cf6 "Violet"
:::

### Einzeilige Deklaration

::: color #0369a1 "Ocean Primary" "Standard-Akzent von docmd" /:::

### Moderne CSS-Farbräume (`rgb`, `hsl`, `oklch`)

::: colors
rgb(14, 165, 233) "RGB Sky" "Klassische sRGB-Syntax"
hsl(160, 84%, 39%) "HSL Emerald" "Farbton, Sättigung, Helligkeit"
oklch(0.62 0.21 259) "OKLCH Cobalt" "Wahrnehmungsgleicher Farbraum"
:::
