---
title: "Mermaid-Diagramme"
description: "Erstelle Flussdiagramme, Sequenzdiagramme und Architekturkarten mit dem Container ::: mermaid oder mit Standard-GFM-Codeblöcken."
type: container
---

`docmd` rendert Mermaid-Diagramme nativ über das integrierte `@docmd/plugin-mermaid`. Wähle zwischen dem Container `::: mermaid` für eigene Diagrammtitel, Ausrichtung und Zoom-Steuerung oder gewöhnlichen `mermaid`-Codeblöcken für volle GitHub-Markdown-Kompatibilität.

## Live-Vorschau

::: mermaid title:"OAuth2-Token-Ablauf" icon:shield-check align:center zoom:true
sequenceDiagram
    autonumber
    Client->>AuthServer: POST /token
    AuthServer-->>Client: 200 OK (Access Token)
::: /mermaid

## Syntax

### Mermaid-Container

```markdown
::: mermaid title:"Build-Pipeline" icon:"refresh-cw" align:center zoom:true
graph TD
    A[Markdown] --> B[Parser]
    B --> C[Templates]
    C --> D[Statische Website]
::: /mermaid
```

### Standard-Codeblock

Gewöhnliche GFM-Codeblöcke werden identisch mit deinen globalen Standardwerten unter `plugins.mermaid` gerendert und bleiben auf GitHub sowie in IDE-Vorschauen portabel:

````markdown
```mermaid
graph LR
    A[Quelle] --> B[docmd build] --> C[site/]
```
````

## Optionen und Attribute

| Attribut | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `title` | `string` | `""` | Kopfzeilen-Titel über dem Diagramm. |
| `icon` | `string` | `""` | Lucide- oder Iconify-Icon neben dem Titel. |
| `align` | `"left" \| "center" \| "right"` | `"center"` | Horizontale Ausrichtung innerhalb der Inhaltsspalte. |
| `zoom` | `boolean` | `true` | Aktiviert interaktive Steuerelemente zum Verschieben und Zoomen. |
| `download` | `boolean` | `false` | Zeigt einen Download-Button zum Speichern des gerenderten SVGs an. |
| `theme` | `string` | Automatisch | Theme-Überschreibung pro Diagramm (`default`, `dark`, `forest`, `neutral`). |

## Globale Standardwerte

Konfiguriere seitenweite helle/dunkle Mermaid-Themes und das Chunking-Verhalten unter `plugins.mermaid` in `docmd.config.json`. Mermaid-Skripte werden nur auf Seiten geladen, die tatsächlich ein Diagramm enthalten.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Mermaid-Plugin-Referenz" url:"../../plugins/mermaid.md" icon:"git-branch" description:"Globale Plugin-Konfiguration, ESM-Chunking und Offline-Bundle-Optionen." /:::
    :::
    ::: grid
        ::: tile "Interaktiver Playground" url:"./playground.md" icon:"play" description:"Führe interaktive JS-, HTML- und CSS-Beispiele direkt auf der Seite aus." /:::
    :::
:::
