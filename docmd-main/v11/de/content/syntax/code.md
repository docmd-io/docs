---
title: "Codeblöcke & Syntax-Highlighting"
description: "Stelle Codeblöcke mit Syntax-Highlighting, Dateititeln, klarer Lesbarkeit und Kopier-Buttons über lite-hl dar."
type: reference
---

`docmd` hebt Codeblöcke bereits zur Build-Zeit mithilfe von `lite-hl` hervor, ganz ohne JavaScript zur Laufzeit. Seiten ohne Codeblöcke überspringen automatisch das Laden der Highlight-Stylesheets.

## Syntax-Highlighting

Gib direkt nach den drei öffnenden Backticks eine Sprachkennung an:

````markdown
```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```
````

```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```

Gib nach Möglichkeit immer eine explizite Sprachkennung an statt Codeblöcke unmarkiert zu lassen, damit sowohl `lite-hl` als auch `llms.txt` die Beispiele sauber tokenisieren können.

## Titel für Codeblöcke

Füge nach der Sprachkennung einen Dateinamen in doppelten Anführungszeichen hinzu, um eine Titelzeile über dem Block anzuzeigen:

````markdown
```json "docmd.config.json"
{
  "title": "Meine Dokumentation",
  "src": "docs"
}
```
````

```json "docmd.config.json"
{
  "title": "Meine Dokumentation",
  "src": "docs"
}
```

## Unterstützte Sprachen

`lite-hl` unterstützt gängige Programmier-, Web-, Shell- und Datensprachen von Haus aus:

- **Programmierung**: `javascript`, `typescript`, `python`, `rust`, `go`, `ruby`, `csharp`, `c`, `cpp`, `java`, `php`, `swift`, `kotlin`
- **Web und Markup**: `html`, `css`, `scss`, `xml`, `markdown`, `jsx`, `tsx`
- **Daten und Shell**: `json`, `jsonc`, `yaml`, `toml`, `bash`, `sh`, `powershell`, `dockerfile`, `sql`, `graphql`, `diff`
- **Diagramme und Spezifikationen**: `mermaid`, `openapi`

## Kopier-Buttons und Highlight-Themes

Kopier-Buttons sind standardmäßig aktiv (`copyCode: true` oder `layout.copyCode: true`). Mit `theme.codeHighlight: false` in `docmd.config.json` kannst du das Syntax-Highlighting global deaktivieren.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Code-Gruppen" url:"../containers/code-group.md" icon:"folder-code" description:"Erstelle synchronisierte Code-Tabs für mehrere Sprachen und Paketmanager." /:::
    :::
    ::: grid
        ::: tile "Diff-Ansicht" url:"../containers/diff.md" icon:"git-compare" description:"Zeige einheitliche oder zweispaltige Inline- und Datei-Diffs an." /:::
    :::
    ::: grid
        ::: tile "Interaktiver Playground" url:"../containers/playground.md" icon:"play" description:"Verwandle JS-, HTML- und CSS-Snippets in ausführbare Live-Sandboxes." /:::
    :::
:::
