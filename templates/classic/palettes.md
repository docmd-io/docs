---
title: "Classic Palettes"
description: "Configure and preview the Sky, Ruby, and Retro palettes bundled inside @docmd/template-classic."
---

# Classic Palettes

`@docmd/template-classic` includes three dedicated palettes alongside its default look. Only the active palette stylesheet is linked on each page.

## Live Previews

::: cards
::: card "Classic Default" /
Standard neutral Classic sidebar layout (currently active).
:::
::: card "Classic: Sky" ../classic-sky/
Cool blue accents, soft pill sidebar groups, and curved content sheet.
:::
::: card "Classic: Ruby" ../classic-ruby/
Playfair Display serif headings, crimson accents, and gradient hover underlines.
:::
::: card "Classic: Retro" ../classic-retro/
IBM amber light mode, phosphor green dark mode, and IBM Plex Mono typography.
:::
:::

## Configuration

Set `template: "classic"` and pick a `theme.palette`:

```json "docmd.config.json"
{
  "template": "classic",
  "theme": {
    "palette": "sky",
    "appearance": "light"
  }
}
```

| Palette | Typography | Visual Character |
| :--- | :--- | :--- |
| `default` | Inter + JetBrains Mono | Neutral grey chrome, cobalt links |
| `sky` | Inter + JetBrains Mono | Curved sheet, sky-blue pill nav groups |
| `ruby` | Playfair Display + Source Sans Pro | Serif headings, crimson & purple gradient accents |
| `retro` | IBM Plex Mono + Fira Code | Solarized amber light / phosphor green terminal dark |

