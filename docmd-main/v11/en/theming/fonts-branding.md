---
title: "Fonts & Branding"
description: "Configure built-in colour palettes, custom theme.palette tokens, typography presets, brand logos, and CSS custom properties."
type: guide
---

Customise your site's visual identity without writing a stylesheet using `theme.palette`, `theme.font`, and `logo` in `docmd.config.json`, or override CSS custom properties for deeper control.

## Built-in colour palettes

Each official template ships curated palettes matched to its visual design:

| Template | Available `theme.palette` values |
| :--- | :--- |
| `default` | `default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`, `none`, or a custom colour object |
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

## Custom palette object

In the Default template, pass an object to `theme.palette` to define light and dark brand colours directly in config:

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

## Typography presets

Set `theme.font` across all three official templates to switch body and heading typography:

| Preset | Style |
| :--- | :--- |
| `"default"` | Clean geometric sans-serif with monospace code |
| `"editorial"` | High-contrast editorial serif headings with crisp sans body |
| `"geometric"` | Modern geometric sans throughout headings and prose |
| `"mono"` | Technical monospace-forward documentation styling |

## Brand logos

Supply paired light and dark logo images so your wordmark stays legible in both themes:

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

## Overriding CSS custom properties

For deeper visual customisation, register a stylesheet in `theme.customCss` and override core CSS variables (note that CSS property names use standard CSS spelling):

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

See each template's dedicated CSS Variables reference ([Default](/templates/default/css-variables/), [Classic](/templates/classic/css-variables/), [Summer](/templates/summer/css-variables/)) for the full token list.

## Related

::: grids
    ::: grid
        ::: tile "Templates Overview" url:"./templates.md" icon:"layout-template" description:"Compare Default, Classic, and Summer templates and preview live palettes." /:::
    :::
    ::: grid
        ::: tile "Custom CSS & JS" url:"./custom-css-js.md" icon:"file-code" description:"Load custom stylesheets and client scripts cleanly." /:::
    :::
:::
