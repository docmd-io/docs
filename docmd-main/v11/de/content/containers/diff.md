---
title: "Diff-Viewer"
description: "Interaktive zeilenweise Diffs in Unified- und Split-Ansicht aus Inline-Codeblöcken oder Projektdateien."
---

Der `diff`-Container berechnet deterministische Zeilen-Diffs zur Build-Zeit und stellt Hinzufügungen, Löschungen, Zeilennummern sowie einen interaktiven **Unified / Split**-Umschalter dar.

## Optionen & Attribute

| Attribut | Standard | Beschreibung |
| :--- | :--- | :--- |
| `title:"..."` | Optional | Überschrift in der Kopfzeile des Diff-Viewers. |
| `view:unified` \| `view:split` | `unified` | Startansicht; Leser können jederzeit umschalten. |
| `before` / `after` | Keine | Relative Dateipfade innerhalb des Projekts (Aliase `from` / `to`). |
| ```` ```lang [Label] ```` | `Before` / `After` | Benutzerdefinierte Spaltentitel im Split-Modus. |

## Live-Beispiele

### Unified-Ansicht (Standard)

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

### Nebeneinander-Ansicht (`view:split`)

::: diff title="Navigation Handler" view:split
```ts [Vorher]
export function navigate(url: string) {
  window.location.href = url;
}
```
```ts [Nachher]
export async function navigate(url: string) {
  if (isSameProject(url)) return swapDom(url);
  window.location.assign(url);
}
```
:::

### Dateibasierter Live-Diff (`before` & `after`)

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "Sicherheitsbegrenzung auf das Projektverzeichnis" icon:shield-check
Dateibasierte Diffs prüfen Pfade mit `realpathSync` strikt innerhalb des Projektwurzelverzeichnisses und blockieren sensible Dateien (`.env`, private Schlüssel, `.git`, `package.json`, `docmd.config.*`).
:::
