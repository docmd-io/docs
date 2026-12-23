---
title: "Mermaid-Plugin"
description: "Konfiguriere globale Mermaid-Diagramm-Themes, bedingtes ESM-Laden und Offline-IIFE-Bundles über @docmd/plugin-mermaid."
type: plugin
---

::: tag "Integriert" color:"success" /::: `@docmd/plugin-mermaid` übersetzt sowohl `::: mermaid`-Container als auch klassische `mermaid`-Codeblöcke in interaktive SVG-Diagramme mit automatischem Wechsel zwischen hellem und dunklem Design.

::: callout tip "Suchst du nach Diagramm-Syntax und Beispielen?" icon:git-branch
Auf der Seite [Mermaid-Diagramme-Container](../content/containers/mermaid.md) findest du die Container-Syntax, GFM-Codeblöcke sowie Live-Beispiele für Fluss- und Sequenzdiagramme.
:::

## Schnelleinrichtung

Mermaid ist integriert und automatisch aktiviert. Globale Standardwerte legst du in `docmd.config.json` fest:

```json "docmd.config.json"
{
  "plugins": {
    "mermaid": {
      "theme": "default",
      "darkTheme": "dark",
      "zoom": true
    }
  }
}
```

## Optionsreferenz

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Aktiviert oder deaktiviert die Mermaid-Verarbeitung global. |
| `theme` | `string` | `"default"` | Mermaid-Theme für den hellen Modus (`default`, `neutral`, `forest`, `base`). |
| `darkTheme` | `string` | `"dark"` | Mermaid-Theme für den dunklen Modus, das automatisch bei `data-theme="dark"` angewendet wird. |
| `zoom` | `boolean` | `true` | Aktiviert standardmäßig interaktive Schwenk- und Zoom-Steuerelemente. |

## Bedingtes Chunk-Laden und Offline-Modus

- **Kein Overhead auf Seiten ohne Diagramme**: Mermaid-Runtime-Skripte werden nur auf Seiten eingebunden, die mindestens ein Diagramm enthalten.
- **Code-gesplittetes ESM-Laden**: Produktions-Builds laden modulare ESM-Chunks von Mermaid erst bei Bedarf.
- **Offline-Builds (`--offline`)**: Bei einem Build mit `docmd build --offline` bündelt `@docmd/plugin-mermaid` ein eigenständiges lokales IIFE-Skript, damit Diagramme auch ohne Netzwerkzugriff gerendert werden.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Mermaid-Diagramme-Container" url:"../content/containers/mermaid.md" icon:"git-branch" description:"Container-Attribute, GFM-Codeblock-Fallback und Live-Beispiele." /:::
    :::
    ::: grid
        ::: tile "CLI-Build-Flags" url:"../reference/cli-commands.md" icon:"terminal" description:"Erfahre mehr über --offline-Builds und Asset-Bundling." /:::
    :::
:::
