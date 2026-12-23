---
title: "Playground-Plugin"
description: "Konfiguriere die integrierte interaktive Sandbox @docmd/plugin-playground, sicheres Laden externer Skripte und bedingtes Asset-Laden."
type: plugin
---

::: tag "Integriert" color:"success" /::: `@docmd/plugin-playground` verwandelt `::: playground`-Container sowie `playground`-/`live`-Codeblöcke in bearbeitbare, direkt im Browser ausführbare JavaScript-, HTML- und CSS-Sandboxes. Client-Assets werden bedingt nur auf Seiten geladen, die tatsächlich einen Playground-Block enthalten.

::: callout tip "Suchst du nach Syntax und Live-Demos?" icon:play
Auf der Seite [Playground-Container](../content/containers/playground.md) findest du die vollständige Schreibweise, Attribute (`live`, `readonly`, `nocode`, `view`, `src`), Tastenkürzel und interaktive Beispiele.
:::

## Schnelleinrichtung

Das Plugin ist integriert und automatisch aktiviert. Standardwerte überschreiben oder das Plugin global deaktivieren kannst du in `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "playground": {
      "enabled": true
    }
  }
}
```

## Skript-Einbindung zur Build-Zeit und Sicherheit

Wenn ein Playground-Block `src="./path/to/file.js"` verwendet, löst `@docmd/plugin-playground` die Quelldatei bereits zur Build-Zeit auf und bettet sie ein:

- **Begrenzung auf das Projektverzeichnis**: Pfade werden relativ zur aktuellen Markdown-Datei (oder zum Workspace-Stammverzeichnis) aufgelöst und gegen Directory Traversal außerhalb des Projektverzeichnisses abgesichert.
- **Fehlertoleranz bei fehlenden Dateien**: Wurde eine referenzierte Datei verschoben oder gelöscht, zeigt der Playground einen Inline-Warnhinweis an, ohne den Build abzubrechen.
- **Isolierte Ausführung**: HTML-/CSS-Vorschauen laufen in isolierten Sandbox-Iframes, während JavaScript-Runner Ausgaben von `console.log`, `console.info`, `console.warn` und `console.error` in der integrierten Konsole erfassen.

## Integration in die Client-Runtime

In JavaScript-Playgrounds können Snippets Build-Zeit-Variablen auslesen sowie reaktive Variablen über `window.docmd.var.get()` und `window.docmd.var.set()` lesen und schreiben.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Playground-Container" url:"../content/containers/playground.md" icon:"play" description:"Vollständige Syntax, Live-JS-/HTML-Demos, src-Einbindung und Tastenkürzel." /:::
    :::
    ::: grid
        ::: tile "Client-Runtime-Variablen" url:"../variables/runtime-personalisation.md" icon:"braces" description:"Reaktive docmd.var-Werte direkt in Live-Playgrounds nutzen." /:::
    :::
:::
