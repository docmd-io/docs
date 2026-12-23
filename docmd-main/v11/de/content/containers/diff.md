---
title: "Diff-Ansicht"
description: "Stelle einheitliche und zweispaltige Zeilen-Diffs aus Inline-Codeblöcken oder Projektdateien mit interaktivem Ansichtswechsel dar."
type: container
---

Der Container `diff` berechnet zur Build-Zeit einen deterministischen zeilenweisen Diff und zeigt die Anzahl hinzugefügter und entfernter Zeilen, Zeilennummern sowie einen clientseitigen Umschalter zwischen **Unified** und **Split** an.

## Live-Vorschau

::: diff title="docmd.config.json"
```json [v0.10]
{
  "title": "My Docs",
  "theme": {
    "name": "sky",
    "defaultMode": "light"
  }
}
```
```json [v0.11]
{
  "title": "My Docs",
  "template": "default",
  "theme": {
    "palette": "indigo",
    "appearance": "system"
  }
}
```
:::

## Syntax

### Inline-Codeblöcke

Platziere zwei Codeblöcke innerhalb von `::: diff` (der erste steht für **Vorher**, der zweite für **Nachher**):

````markdown
::: diff title="docmd.config.json" view:unified
```json [Vorher]
{ "theme": { "name": "sky" } }
```
```json [Nachher]
{ "template": "default", "theme": { "palette": "indigo" } }
```
:::
````

### Dateibasierter Diff

Vergleiche zwei Dateien innerhalb deines Projektverzeichnisses mit `before` und `after` (Aliase `from` und `to`) und dem kanonischen selbstschließenden `/:::`:

```markdown
::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="Theme-Konfigurationsmigration" /:::
```

## Optionen und Attribute

| Attribut | Standard | Beschreibung |
| :--- | :--- | :--- |
| `title:"..."` | Optional | Überschrift in der oberen Leiste (ein positionaler Text in Anführungszeichen wird ebenfalls unterstützt). |
| `view:unified` \| `view:split` | `unified` | Legt den anfänglichen Ansichtsmodus fest; Lesende können interaktiv umschalten. |
| `before` / `after` | Keine | Relative Pfade innerhalb des Projektstammverzeichnisses für dateibasierte Diffs (Aliase `from` / `to`). |
| `beforeLabel` / `afterLabel` | `Before` / `After` | Benutzerdefinierte Bereichsbeschriftungen (alternativ `[Label]` an Inline-Codeblöcken angeben). |

## Beispiele

### Zweispaltige Split-Ansicht

::: diff title="Navigations-Handler" view:split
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

### Dateibasierter Diff

Dieser Diff liest zur Build-Zeit zwei echte JSON-Dateien direkt aus dem Repository ein:

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "Sicherheitsbegrenzung auf das Projektverzeichnis" icon:shield-check
Dateibasierte Diffs lösen Symlinks mit `realpathSync` relativ zum Projektstammverzeichnis auf und blockieren sensible Dateien (`.env`, private Schlüssel, `.git`, `package.json` und `docmd.config.*`).
:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "Code-Gruppen" url:"./code-group.md" icon:"folder-code" description:"Zeige synchronisierte mehrsprachige Codeblöcke in Tabs an." /:::
    :::
    ::: grid
        ::: tile "Codeblöcke" url:"../syntax/code.md" icon:"code" description:"Standard-Syntax-Highlighting und Titel für Codeblöcke." /:::
    :::
:::
