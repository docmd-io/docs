---
title: "Diff-Viewer"
description: "Stellen Sie interaktive Unified- und Split-Diffs aus Inline-Codeblöcken oder Projektdateien in docmd dar."
---

Der `diff`-Container berechnet zur Build-Zeit einen deterministischen zeilenweisen Diff mit Zeilennummern, `+`/`-`-Zählern und einem interaktiven **Unified / Split**-Umschalter.

## Container-Syntax

### Inline-Codeblöcke

Platzieren Sie zwei Codeblöcke innerhalb von `::: diff` (erster Block = **Vorher**, zweiter Block = **Nachher**):

````markdown
::: diff title="docmd.config.json" [view:split]
```json [Vorher]
{ "theme": { "name": "sky" } }
```
```json [Nachher]
{ "template": "default", "theme": { "palette": "ocean" } }
```
:::
````

### Dateibasierter Diff

Vergleichen Sie zwei Dateien innerhalb des Projektverzeichnisses mit `before` und `after` (oder `from` und `to`):

```markdown
::: diff before="./examples/v10.config.json" after="./examples/v11.config.json" title="Konfigurations-Migration" /:::
```

## Funktionen & Attribute

| Attribut | Beschreibung |
| :--- | :--- |
| `title:"..."` | Optionaler Titel in der Kopfleiste des Diff-Viewers. |
| `before` / `after` | Relative Dateipfade innerhalb des Projekt-Roots (Aliase: `from` / `to`). |
| `view:unified` \| `view:split` | Legt den Startmodus fest (Standard: `unified`). |

## Live-Beispiel

::: diff title="docmd.config.json"
```json [v0.10]
{
  "title": "Meine Doku",
  "theme": {
    "name": "sky",
    "defaultMode": "light"
  }
}
```
```json [v0.11]
{
  "title": "Meine Doku",
  "template": "default",
  "theme": {
    "palette": "ocean",
    "appearance": "light"
  }
}
```
:::

::: callout info "Projekt-Root-Sicherheit" icon:shield-check
Dateibasierte Diffs validieren `before`- und `after`-Pfade strikt über `realpathSync` gegen das Projektverzeichnis und blockieren sensible Dateien (`.env`, private Schlüssel, `.git`, `package.json`, `docmd.config.*`).
:::
