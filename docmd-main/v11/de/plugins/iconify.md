---
title: "Iconify-Plugin"
description: "Bette über 200.000 Open-Source-Vektor-Icons von Iconify direkt zur Build-Zeit ein, mit lokalem Festplatten-Cache und ganz ohne Client-JavaScript."
type: plugin
---

::: tag "Optional" color:"info" /::: `@docmd/plugin-iconify` erweitert die integrierten Lucide-Icons von `docmd` um über 200.000 Icons aus mehr als 100 Open-Source-Sets (Material Design Icons, Carbon, Tabler, Solar, Phosphor, Simple Icons). Die Icons werden einmalig zur Build-Zeit abgerufen, in `.docmd/cache/icons/` zwischengespeichert und als gestochen scharfe SVGs ganz ohne Runtime-JS eingebettet.

## Schnelleinrichtung

Installiere das Plugin über die CLI (oder trage `"iconify": {}` in `docmd.config.json` ein, um es beim Build automatisch installieren zu lassen):

```bash
npx @docmd/core add iconify
```

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {
      "enabled": true
    }
  }
}
```

## Optionsreferenz

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Aktiviert die bedarfsgesteuerte Iconify-SVG-Auflösung und das Caching. |

## Icon-Syntax

Stelle jedem Icon-Namen das Präfix `iconify:<collection>:<icon>` (oder `iconify:<collection>-<icon>`) voran, egal ob in Navigationseinträgen, Bannern, Containern oder im Inline-Container `::: icon`:

```markdown
::: icon iconify:mdi:rocket-launch color:primary /:::
::: callout tip "Verifiziert" icon:"iconify:solar:shield-check-bold"
Die End-to-End-Build-Verifizierung ist aktiv.
:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"iconify:carbon:logo-github" /:::
```

Normale Icon-Namen ohne das Präfix `iconify:` werden weiterhin über die integrierten Lucide-Icons aufgelöst.

## Beliebte Icon-Sammlungen

- **UI & Allgemein**: `lucide`, `tabler`, `ph` (Phosphor), `heroicons`, `solar`, `mdi` (Material Design)
- **Entwicklung & Marken**: `simple-icons`, `logos`, `carbon`, `octicon`, `devicon`

Durchsuche alle verfügbaren Icon-Namen auf [icon-sets.iconify.design](https://icon-sets.iconify.design/).

## Caching und Diagnose

Heruntergeladene SVGs werden in `.docmd/cache/icons/` abgelegt, sodass wiederholte Builds auch offline funktionieren. Schlägt ein Netzwerkabruf bei einem frischen Build fehl, verhindert ein sicherer SVG-Platzhalter fehlerhafte Layouts. Mit `docmd doctor` prüfst du den Zustand des Icon-Caches.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Icons-Übersicht" url:"../theming/icons.md" icon:"shapes" description:"Integrierte Lucide-Icons, Inline-Icons und Iconify im Vergleich." /:::
    :::
    ::: grid
        ::: tile "Icons-Container" url:"../content/containers/icons.md" icon:"sparkles" description:"Inline- und Block-Icons mit eigenen Größen, Farben und Links einbetten." /:::
    :::
:::
