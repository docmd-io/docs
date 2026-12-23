---
title: "Appearance & Branding"
description: "Customise templates, colour palettes, light and dark mode, typography, icons, static assets, and custom CSS or JS in docmd."
type: concept
---

`docmd` separates structural **Templates** (layout shell, navigation chrome, and CSS tokens) from per-site **Appearance** (palettes, light/dark defaults, fonts, logos, icons, and custom overrides). Change visual identity in `docmd.config.json` without editing HTML templates.

![Appearance and branding layers illustration](/assets/images/docs/appearance-overview.webp){.size-large .align-centre}

## Explore appearance guides

::: grids
    ::: grid
        ::: tile "Templates" url:"./templates.md" icon:"layout-template" description:"Switch between Default, Classic, and Summer templates or inspect live colour palettes." /:::
    :::
    ::: grid
        ::: tile "Light & Dark Appearance" url:"./light-dark-mode.md" icon:"sun-moon" description:"Configure default appearance, system-preference detection, and palette tokens." /:::
    :::
    ::: grid
        ::: tile "Fonts & Branding" url:"./fonts-branding.md" icon:"type" description:"Set logos, typography presets, Google Fonts, and custom accent palettes." /:::
    :::
    ::: grid
        ::: tile "Custom CSS & JS" url:"./custom-css-js.md" icon:"paintbrush" description:"Override CSS custom properties or inject scoped stylesheets and client scripts." /:::
    :::
    ::: grid
        ::: tile "Icons" url:"./icons.md" icon:"sparkles" description:"Use bundled Lucide icons across navigation, containers, and inline prose." /:::
    :::
    ::: grid
        ::: tile "Assets & Favicons" url:"./assets-management.md" icon:"image" description:"Serve static files, shared workspace assets, favicons, and social metadata." /:::
    :::
:::

## Minimal appearance config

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
