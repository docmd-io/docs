---
title: "Tooltips"
description: "Stelle Inline-Tooltips beim Hovern und anklickbare Begriffserklärungen in Markdown mit den Containern ::: tip und ::: tooltip in docmd dar."
---

Der Container `::: tip` (auch unter `::: tooltip` erreichbar) rendert interaktive Hover-Tooltips und Begriffserklärungen direkt im Fließtext oder rund um Blockelemente.

## Container-Syntax

```markdown
# Inline-Tooltip
::: tip "Tooltip-Erklärung beim Hovern" [term:"Angezeigter Begriff"] [url:"target_url"] ::: /tip

# Block-Tooltip
::: tip "Tooltip-Erklärung beim Hovern" [url:"target_url"]
Inhalt innerhalb des Tooltip-Container-Blocks...
::: /tip
```

## Funktionen & unterstützte Attribute

| Parameter / Attribut | Typ | Beschreibung |
| :--- | :--- | :--- |
| **Tooltip-Erklärung** | `"String"` | Haupttext im schwebenden Hover-Popover (1. Positionsargument oder `text:"..."`). |
| **Angezeigter Begriff** | `term:"String"` | Text, der im Fließtext erscheint. Fehlt die Angabe, wird standardmäßig die Tooltip-Erklärung angezeigt. |
| **Ziel-Link-URL** | `url:URL` | Macht den Tooltip-Eintrag zu einem anklickbaren Link. Unterstützt `external:https://...` für neue Tabs. |
| **Aliase** | `::: tip`, `::: tooltip` | Beide Container-Namen verhalten sich im Inline- und Blockmodus identisch. |

## Anwendungsbeispiele

### Inline-Begriffs-Tooltip

Zeige kurze Hover-Erklärungen für Fachbegriffe oder besondere Funktionen direkt im Text:

```markdown
docmd setzt auf ein ::: tip "Keine Build-Konfiguration erforderlich" term:"Zero-Config" ::: /tip-Design.
```

docmd setzt auf ein ::: tip "Keine Build-Konfiguration erforderlich" term:"Zero-Config" ::: /tip-Design.

### Tooltip mit Ziel-Link

Füge `url:` hinzu, damit der angezeigte Begriff anklickbar ist und gleichzeitig beim Hovern eine Vorschau anzeigt:

```markdown
Erfahre mehr über die ::: tip "Statische Build-Engine ohne Konfigurationsaufwand" term:"docmd-Architektur" url:"external:https://github.com/docmd-io/docmd" ::: /tip in unserem Repository.
```

Erfahre mehr über die ::: tip "Statische Build-Engine ohne Konfigurationsaufwand" term:"docmd-Architektur" url:"external:https://github.com/docmd-io/docmd" ::: /tip in unserem Repository.

### Block-Tooltip-Wrapper

Umschließe mehrzeiligen Text oder Überschriften mit einem Block-Tooltip:

```markdown
::: tip "Interaktive Diagramm-Hülle"
Fahre mit der Maus über diesen Block, um die Kontext-Erklärung anzuzeigen.
::: /tip
```

::: tip "Interaktive Diagramm-Hülle"
Fahre mit der Maus über diesen Block, um die Kontext-Erklärung anzuzeigen.
::: /tip
