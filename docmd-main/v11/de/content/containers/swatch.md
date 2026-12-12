---
title: "Farbmuster (Swatch)"
description: "Zeigen Sie Design-System-Farbpaletten mit automatischem WCAG-Kontrast, RGB-Werten und Klick-zum-Kopieren in docmd."
---

Der `swatch`-Container (Aliase `swatches` und `colors`) rendert interaktive Farbkarten für Design-Systeme und Theme-Tokens. Jede Karte berechnet automatisch den WCAG-Kontrast und kopiert den Farbwert per Klick in die Zwischenablage.

## Container-Syntax

```markdown
::: swatch
#0369a1 "Ocean Primary" "Links und aktive Steuerelemente"
#0ea5e9 "Sky Highlight" "Hover- und Fokus-Ringe"
#0f172a "Slate Ink" "Überschriften"
#f8fafc "Surface Subtle" "Kartenhintergrund"
:::
```

## Live-Beispiel

::: swatch
#0369a1 "Ocean Primary" "Primärer Akzent"
#0ea5e9 "Sky Highlight" "Fokusringe & Badges"
#0f172a "Slate Ink" "Primärer Text"
#f8fafc "Surface Subtle" "Helle Fläche"
:::
