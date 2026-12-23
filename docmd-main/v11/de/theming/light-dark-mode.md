---
title: "Heller & dunkler Modus"
description: "Konfiguriere das Standard-Erscheinungsbild für hellen, dunklen oder System-Modus, den Umschalter sowie flackerfreie data-theme-CSS-Hooks in allen docmd-Templates."
type: guide
---

Jedes `docmd`-Template enthält aufeinander abgestimmte helle und dunkle Farb-Tokens sowie ein flackerfreies Inline-Initialisierungsskript. Den Standardmodus steuerst du über `theme.appearance` in `docmd.config.json`.

## Standard-Erscheinungsbild

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default"
  }
}
```

| Wert | Verhalten |
| :--- | :--- |
| `"system"` *(Standard)* | Folgt automatisch der Betriebssystem-Einstellung `prefers-color-scheme`. |
| `"light"` | Startet unabhängig von der Systemeinstellung im hellen Modus. |
| `"dark"` | Startet unabhängig von der Systemeinstellung im dunklen Modus. |

## Theme-Umschalter steuern

Der Umschalter für hell/dunkel im Header ist standardmäßig aktiviert. Um ihn auszublenden und deine Website auf ein festes Erscheinungsbild festzulegen, setze `layout.optionsMenu.components.themeSwitch` auf `false`:

```json "docmd.config.json"
{
  "theme": {
    "appearance": "dark"
  },
  "layout": {
    "optionsMenu": {
      "components": {
        "themeSwitch": false
      }
    }
  }
}
```

Leser können außerdem überall auf der Seite <kbd>T</kbd> drücken, um zwischen hellem und dunklem Modus zu wechseln.

## HTML-Attribut und CSS-Überschreibungen

Noch vor dem ersten Zeichnen (First Paint) setzt `docmd` `data-theme="light"` oder `data-theme="dark"` am Wurzelelement `<html>` (`:root`). So sprichst du den dunklen Modus in deinem eigenen Stylesheet sauber an:

```css "assets/css/custom.css"
:root {
  --accent-color: #0369a1;
}

:root[data-theme="dark"] {
  --accent-color: #38bdf8;
  --bg-color: #090b10;
}
```

## Speicherung der Auswahl

Wechselt ein Leser manuell zwischen hellem und dunklem Modus, wird die Wahl in `localStorage` gespeichert und bei jedem weiteren Seitenaufruf synchron noch vor dem Rendern des CSS wiederhergestellt, damit es niemals zu einem weißen Aufblitzen kommt.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Schriften & Branding" url:"./fonts-branding.md" icon:"palette" description:"Integrierte Paletten, eigene Farb-Tokens und Typografie-Voreinstellungen konfigurieren." /:::
    :::
    ::: grid
        ::: tile "Eigenes CSS & JS" url:"./custom-css-js.md" icon:"file-code" description:"Eigene Stylesheets und SPA-fähige Client-Skripte einbinden." /:::
    :::
:::
