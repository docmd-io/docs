---
title: "Icons"
description: "Füge Lucide- und Iconify-SVG-Icons inline oder eigenständig ein, passend zur umgebenden Textgröße mit optionaler Farbe, Größe und Verlinkung."
---

Der `icon`-Container rendert scharfe SVG-Icons direkt in Fließtext, Überschriften, Tabellen, Listen, Callouts und Bannern. Icons übernehmen automatisch die umgebende Textgröße (`1em`) und Farbe, sofern nichts anderes angegeben ist.

## Container-Syntax

```markdown
::: icon <name> [color:WERT] [size:WERT] [url:[external:]adresse] [title:"Label"] [stroke:ZAHL] /:::
```

Steht der Container in einer eigenen Zeile, ist das schließende `:::` optional. Inline innerhalb eines Satzes oder einer Tabellenzelle wird er mit `/:::` (oder `::: /icon`) geschlossen.

## Funktionen & Unterstützte Attribute

| Parameter / Eigenschaft | Typ | Beschreibung |
| :--- | :--- | :--- |
| **Icon-Name** | `name` \| `icon:NAME` | Beliebiger [Lucide](external:https://lucide.dev/icons)-Icon-Name (z. B. `rocket`, `check`, `github`) oder `iconify:prefix:name` bei aktivem `@docmd/plugin-iconify`. |
| **Farbe** | `color:WERT` | Semantisches Preset (`success`, `warning`, `danger`, `error`, `info`, `primary`, `muted`) oder ein sicherer CSS-Farbwert (Hex, `rgb()`, `hsl()`, `oklch()`, `var()`). |
| **Größe** | `size:WERT` | Preset (`xs`, `sm`, `md`, `lg`, `xl`) oder explizite CSS-Größe (`1.2em`, `18px`, `1.5rem`). Standard ist `1em`. |
| **Link-URL** | `url:URL` | Wandelt das Icon in einen Link um. Mit `external:`-Präfix öffnet der Link in einem neuen Tab. |
| **Barrierefreies Label** | `title:"..."` | Fügt `role="img"`, `aria-label` und `title` hinzu. Dekorative Icons ohne `title` erhalten `aria-hidden="true"`. |
| **Strichstärke** | `stroke:ZAHL` | Optionale SVG-Strichstärke für Lucide-Icons (Standard: `2`). |

## Anwendungsbeispiele

### Inline-Icons im Fließtext

```markdown
Build-Status: ::: icon check-circle color:success /::: Erfolgreich, ::: icon alert-triangle color:warning /::: 2 Warnungen, ::: icon x-circle color:danger /::: 0 Fehler.
```

Build-Status: ::: icon check-circle color:success /::: Erfolgreich, ::: icon alert-triangle color:warning /::: 2 Warnungen, ::: icon x-circle color:danger /::: 0 Fehler.

### Status-Icons in Tabellen

```markdown
| Funktion | Status |
| :--- | :---: |
| Statische HTML-Ausgabe | ::: icon check color:success /::: Unterstützt |
| Teilweise Migration | ::: icon alert-triangle color:warning /::: Manuell |
| Framework-Bindung | ::: icon x color:danger /::: Keine |
```

| Funktion | Status |
| :--- | :---: |
| Statische HTML-Ausgabe | ::: icon check color:success /::: Unterstützt |
| Teilweise Migration | ::: icon alert-triangle color:warning /::: Manuell |
| Framework-Bindung | ::: icon x color:danger /::: Keine |

### Größen & Farben

```markdown
::: icon sparkles color:primary size:sm /::: ::: icon sparkles color:#8b5cf6 size:md /::: ::: icon sparkles color:#f59e0b size:lg /::: ::: icon sparkles color:#10b981 size:xl /:::
```

::: icon sparkles color:primary size:sm /::: ::: icon sparkles color:#8b5cf6 size:md /::: ::: icon sparkles color:#f59e0b size:lg /::: ::: icon sparkles color:#10b981 size:xl /:::

### Verlinkte Icons

```markdown
Repository ansehen ::: icon github url:external:https://github.com/docmd-io/docmd title:"docmd auf GitHub" /::: oder Installation lesen ::: icon book-open url:/getting-started/installation title:"Installation" /:::.
```

Repository ansehen ::: icon github url:external:https://github.com/docmd-io/docmd title:"docmd auf GitHub" /::: oder Installation lesen ::: icon book-open url:/getting-started/installation title:"Installation" /:::.
