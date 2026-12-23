---
title: "Erscheinungsbild & Branding"
description: "Passe Templates, Farbpaletten, hellen und dunklen Modus, Typografie, Icons, statische Assets sowie eigenes CSS oder JS in docmd an."
type: concept
---

`docmd` trennt strukturelle **Templates** (Layout-Rahmen, Navigations-Oberfläche und CSS-Tokens) vom projektbezogenen **Erscheinungsbild** (Farbpaletten, Hell-/Dunkel-Standard, Schriften, Logos, Icons und eigene Überschreibungen). So änderst du den visuellen Auftritt direkt in `docmd.config.json`, ohne HTML-Templates anzufassen.

![Illustration der Ebenen für Erscheinungsbild und Branding](/assets/images/docs/appearance-overview.webp){.size-large .align-centre}

## Leitfäden zum Erscheinungsbild

::: grids
    ::: grid
        ::: tile "Templates" url:"./templates.md" icon:"layout-template" description:"Zwischen Default-, Classic- und Summer-Templates wechseln oder Farbpaletten live testen." /:::
    :::
    ::: grid
        ::: tile "Heller & dunkler Modus" url:"./light-dark-mode.md" icon:"sun-moon" description:"Standard-Erscheinungsbild, automatische Systemerkennung und Paletten-Tokens konfigurieren." /:::
    :::
    ::: grid
        ::: tile "Schriften & Branding" url:"./fonts-branding.md" icon:"type" description:"Logos, Typografie-Voreinstellungen, Google Fonts und eigene Akzentpaletten einrichten." /:::
    :::
    ::: grid
        ::: tile "Eigenes CSS & JS" url:"./custom-css-js.md" icon:"paintbrush" description:"CSS Custom Properties überschreiben oder abgegrenzte Stylesheets und Client-Skripte laden." /:::
    :::
    ::: grid
        ::: tile "Icons" url:"./icons.md" icon:"sparkles" description:"Integrierte Lucide-Icons in Navigation, Containern und im Fließtext verwenden." /:::
    :::
    ::: grid
        ::: tile "Assets & Favicons" url:"./assets-management.md" icon:"image" description:"Statische Dateien, gemeinsame Workspace-Assets, Favicons und Social-Metadaten bereitstellen." /:::
    :::
:::

## Minimale Konfiguration fürs Erscheinungsbild

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "indigo",
    "font": "default"
  },
  "logo": {
    "light": "/assets/images/logo-light.png",
    "dark": "/assets/images/logo-dark.png",
    "alt": "My Docs"
  }
}
```
