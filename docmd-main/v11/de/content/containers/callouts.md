---
title: "Callouts"
description: "Hebe wichtige Warnungen, Tipps und Hintergrundinformationen mit semantischen Hinweisblöcken in docmd hervor."
---

Callouts heben Informationen hervor, die sofortige Aufmerksamkeit erfordern. `docmd` bietet fünf semantische Callout-Typen, jeweils mit eigenem Styling, farblichem Akzent und passendem Icon.

## Container-Syntax

```markdown
# Standard-Callout-Container
::: callout type ["Überschrift"] [icon:icon_name] # Öffnendes Container-Tag
Inhalt mit voller Markdown-Unterstützung, Codeblöcken und Buttons...
::: # Explizites schließendes Tag

# Migrations-Alias (VitePress / Docusaurus)
::: type ["Überschrift"] [icon:icon_name]
Inhalt...
::: /type
```

## Funktionen & unterstützte Attribute

| Parameter / Eigenschaft | Typ | Beschreibung |
| :--- | :--- | :--- |
| **Typ-Variante** | `info` \| `tip` \| `warning` \| `danger` \| `success` | Semantische Bedeutung, die Hintergrundakzent, Rahmenfarbe und Standard-Icon bestimmt. |
| **Überschrift** | `"String"` \| `title:"..."` | Optionale Kopfzeilen-Beschriftung (2. Positionsparameter oder `title:"..."`). Überschreibt den semantischen Standardtitel. |
| **Icon** | `icon:NAME` | Optional. Überschreibt das Standard-Icon der Variante mit einem beliebigen [Lucide](external:https://lucide.dev/icons)-Icon. |
| **Migrations-Aliase** | `::: tip`, `::: warning`, `::: danger`, `::: info`, `::: note`, `::: caution` | Werden direkt von Haus aus für VitePress- und Docusaurus-Kompatibilität unterstützt. |
| **Schließende Tags** | `:::`, `::: /tip`, `:::` | Unterstützt explizite benannte End-Tags oder das allgemeine `:::`-Ende. |

::: callout info "Migrationsfreundliche Aliase" icon:info
Beim Umstieg von VitePress oder Docusaurus funktionieren deren native Container-Aliase direkt ohne Anpassung:
- `:::tip`, `:::warning`, `:::danger`, `:::info` (VitePress)
- `:::note`, `:::caution` (Docusaurus)

Diese Aliase werden identisch zu nativen `docmd`-Callouts gerendert. Auch die Schreibweise ohne Leerzeichen wie `:::callout` wird unterstützt.
:::


### Unterstützte Callout-Typen

| Typ | Visuelle Bedeutung |
| :--- | :--- |
| `info` | Kontextueller Hintergrund oder hilfreiche, unkritische Hinweise. |
| `tip` | Abkürzungen für bessere Performance oder Best Practices. |
| `warning` | Mögliche Probleme oder veraltete Funktionen, auf die man achten sollte. |
| `danger` | Risiko von Datenverlust, Breaking Changes oder kritischen Fehlern. |
| `success` | Bestätigung einer erfolgreichen Konfiguration oder eines erfolgreichen Build-Schritts. |

## Anwendungsbeispiele

### Einfacher Callout

Ein minimaler Callout ohne expliziten Titel nutzt den Typnamen als Überschrift:

```markdown
::: callout info
Ältere Konfigurationsschemas werden weiterhin unterstützt, aber nicht mehr empfohlen.
:::
```

::: callout info
Ältere Konfigurationsschemas werden weiterhin unterstützt, aber nicht mehr empfohlen.
:::

### Eigener Titel & eigenes Icon

Überschreibe das Standard-Label und das Icon mit einem eigenen Titel und einem beliebigen Lucide-Icon-Namen:

```markdown
::: callout warning title:"Hinweis auf Breaking Change" icon:alert-triangle
Das interne WebSocket-RPC-System ist offiziell veraltet.
:::
```

::: callout warning "Hinweis auf Breaking Change" icon:alert-triangle
Das interne WebSocket-RPC-System ist offiziell veraltet.
:::

### Inline-Code und Links

Halte Callouts leicht erfassbar, indem du Inline-Code und direkte Querverweise statt langer mehrzeiliger Codeblöcke nutzt:

```markdown
::: callout tip title:"Vorherige Builds behalten" icon:terminal
Übergib `--preserve` an `npx @docmd/core dev --preserve`, um bestehende Ausgabedateien während der lokalen Entwicklung zu erhalten. Alle verfügbaren Flags findest du in der [CLI-Referenz](../../reference/cli-commands.md).
::: /callout
```

::: callout tip title:"Vorherige Builds behalten" icon:terminal
Übergib `--preserve` an `npx @docmd/core dev --preserve`, um bestehende Ausgabedateien während der lokalen Entwicklung zu erhalten. Alle verfügbaren Flags findest du in der [CLI-Referenz](../../reference/cli-commands.md).
::: /callout
