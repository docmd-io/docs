---
title: "Icons"
description: "Übersicht über das docmd-Icon-System: integrierte Lucide-SVG-Icons, Inline-Container ::: icon, Sidebar-Navigations-Icons und Iconify-Integration."
type: concept
---

`docmd` bündelt das gesamte **Lucide**-Icon-Set nativ als Inline-SVGs ohne externe Abhängigkeiten und unterstützt über `@docmd/plugin-iconify` mehr als 200.000 weitere Icons. Icons übernehmen automatisch die aktuelle Textfarbe und erfordern keinerlei externe Icon-Fonts.

## Wo du Icons verwenden kannst

| Bereich | Beispiel | Referenz |
| :--- | :--- | :--- |
| **Sidebar-Navigation** | `{ "title": "Search", "path": "/plugins/search", "icon": "search" }` | [Navigation](../configuration/navigation.md) |
| **Obere Menüleiste** | `{ "icon": "github", "url": "...", "ariaLabel": "GitHub" }` | [Menüleiste](../configuration/menubar.md) |
| **Inline- & Block-Markdown** | `::: icon check color:success /:::` | [Icons-Container](../content/containers/icons.md) |
| **Container & Banner** | `::: callout tip "Hinweis" icon:"sparkles"`, `banners.top.icon` | [Container](../content/containers/index.md) |
| **Iconify-Sammlungen** | `iconify:mdi:rocket-launch`, `iconify:solar:sparkles-bold-duotone` | [Iconify-Plugin](../plugins/iconify.md) |

## Integrierte Lucide-Icons

Gib überall dort, wo eine `icon`-Option unterstützt wird, einfach einen beliebigen Icon-Namen in Kebab-Case von [lucide.dev/icons](https://lucide.dev/icons) an:

```json "navigation.json"
[
  { "title": "Erste Schritte", "path": "/getting-started/quick-start", "icon": "rocket" },
  { "title": "API-Referenz", "path": "/api/", "icon": "code-2" }
]
```

## Inline-Icons in Markdown und Bannern

Mit dem selbstschließenden Container `::: icon` bettest du Lucide- oder Iconify-Icons direkt in Sätze, Tabellenzellen, Überschriften oder Website-Banner ein:

```markdown
Build verifiziert ::: icon check-circle color:success /::: ohne Warnungen.
```

Alle Optionen für Größen (`xs` bis `xl`), Farben, Links und Strichstärken findest du unter [Icons-Container](../content/containers/icons.md).

## Erweiterte Iconify-Icon-Sets

Um auf Material Design, Tabler, Phosphor, Solar, Heroicons oder Markenlogos (`simple-icons`) zuzugreifen, aktiviere `@docmd/plugin-iconify` in `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {}
  }
}
```

Stelle danach jedem Icon-Namen `iconify:<collection>:<name>` voran (Icons werden automatisch in `.docmd/cache/icons/` zwischengespeichert).

## Weiterführend

::: grids
    ::: grid
        ::: tile "Icons-Container" url:"../content/containers/icons.md" icon:"sparkles" description:"Vollständige Syntax und Live-Beispiele für Inline- und Block-Icons mit ::: icon." /:::
    :::
    ::: grid
        ::: tile "Iconify-Plugin" url:"../plugins/iconify.md" icon:"shapes" description:"Über 200.000 Iconify-Icons installieren, cachen und stylen." /:::
    :::
:::
