---
title: "Menüleiste"
description: "Konfiguriere obere Navigationslinks, verschachtelte Dropdowns, rechtsseitige Icon-Links und die nahtlose Integration in den fixierten Header."
type: reference
---

`layout.menubar` fügt eine übergeordnete Navigation für Bereiche wie `Docs`, `API`, `Blog`, `Cloud` sowie Social-Icon-Links hinzu. Im Default-Template verschmilzt die aktivierte Menüleiste nahtlos mit dem einzigen fixierten oberen Header.

## Konfigurationsschema

```json "docmd.config.json"
{
  "layout": {
    "menubar": {
      "enabled": true,
      "position": "top",
      "left": [
        { "text": "Docs", "url": "/" },
        { "text": "API", "url": "/api/" },
        { "text": "Blog", "url": "/blog/" },
        {
          "type": "dropdown",
          "text": "Ecosystem",
          "items": [
            { "text": "Cloud Relay", "url": "https://cloud.docmd.io", "description": "Zero-backend BYOK AI portal", "external": true },
            { "text": "Live Editor", "url": "https://live.docmd.io", "description": "Browser Markdown studio", "external": true }
          ]
        }
      ],
      "right": [
        { "icon": "message-circle", "url": "https://github.com/orgs/docmd-io/discussions", "external": true, "ariaLabel": "Discussions" },
        { "icon": "github", "url": "https://github.com/docmd-io/docmd", "external": true, "ariaLabel": "GitHub" }
      ]
    }
  }
}
```

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | Aktiviert die Menüleiste. |
| `position` | `"top" \| "header"` | `"top"` | Fixiert am oberen Viewport-Rand oder inline über dem Seitenheader (Classic und Summer). |
| `left` | `MenubarItem[]` | `[]` | Elemente im linken Bereich. |
| `right` | `MenubarItem[]` | `[]` | Elemente im rechten Bereich (werden vor Suche und Theme-Umschalter gerendert). |

## Unterstützte Elementtypen

Jedes Element in `left` oder `right` akzeptiert `text` (Alias `title`), `url` (Alias `path`), `icon`, `ariaLabel`, `description`, `external` und `items`:

- **Standard-Link**: Gib `text` und `url` an (optional ergänzt um `icon` und `external: true`).
- **Reiner Icon-Link**: Lasse `text` weg und gib `icon` sowie `ariaLabel` an (ideal für GitHub-, Discussions-, Discord- oder Live-Editor-Icons in `right`).
- **Markentitel**: Setze `"type": "title"`, um einen hervorgehobenen Marken-Header-Link darzustellen.
- **Verschachteltes Dropdown**: Setze `"type": "dropdown"` mit einem `items`-Array; jeder Untereintrag unterstützt optional eine `description`-Zeile unterhalb der Beschriftung.

## Einheitlicher Top-Header im Default-Template

Im Default-Template führt das Aktivieren von `layout.menubar` deine Links in einem einzigen fixierten Top-Header zusammen, statt zwei Leisten übereinander zu stapeln:

- **Linke Elemente** sitzen direkt hinter deinem Markenlogo und scrollen horizontal samt weich ausgeblendeten Rändern, falls die Links breiter als der Viewport sind.
- **Rechte Elemente** erscheinen sauber vor Suche, Theme-Umschalter und Sponsor-Steuerelement, getrennt durch eine feine vertikale Linie.
- **Mobiles Menü**: Unter `1024px` wandern alle Menüleisten-Links und Dropdowns automatisch in die ausfahrbare Navigationsleiste.

Die Templates Classic und Summer rendern eigenständige Leisten für `position: "top"` und `position: "header"`.

## Platzierung des Utility-Menüs und Styling

Um globale Such- und Theme-Steuerelemente in einer eigenständigen Menüleiste zu platzieren (Classic/Summer), setze `layout.optionsMenu.position` auf `"menubar"`. Menüleisten-Tokens lassen sich per eigenem CSS überschreiben:

```css
:root {
  --menubar-h: 46px;
  --menubar-bg: var(--bg-color);
  --menubar-border: var(--border-color);
  --menubar-text: var(--text-color);
}
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "Layout & UI-Zonen" url:"./layout-ui.md" icon:"layout" description:"Konfiguriere Header, Optionsmenüs, TOC-Dock und Footer." /:::
    :::
    ::: grid
        ::: tile "Site-Banner" url:"./site-banner.md" icon:"megaphone" description:"Füge schließbare Ankündigungen oberhalb der Menüleiste hinzu." /:::
    :::
:::
