---
title: "Template-SDK"
description: "Erstelle eigene docmd-Templates mit defineTemplate(), EJS-Layout-Slots, deskriptorgesteuerter paletteCss und bedingtem TemplateAssetHook."
type: reference
---

Ein `docmd`-Template ist ein npm-Paket, das ein `PluginModule` mit `capabilities: ['template']` exportiert (über `defineTemplate()` aus `@docmd/api`). Templates überschreiben nur die EJS-Layout-Slots, die sie wirklich benötigen, fallen für alle übrigen sauber auf `@docmd/ui` zurück und deklarieren Farbpaletten sowie Schrift-Presets über eine einzige schlanke `paletteCss`-Datei.

## Paketstruktur

::: filetree "Eigenes Template-Paket"
docmd-template-acme/
  **package.json** # ESM-Manifest + "docmd"-Template-Metadaten
  src/
    **index.ts** # defineTemplate()-Deskriptor, templates[], templateAssets[]
  templates/
    layout.ejs # Haupt-HTML-Shell (oder nur bestimmte Partials überschreiben)
    partials/
      footer.ejs # Optionale Slot-Überschreibung
  assets/
    css/
      acme.css # Primäres Stylesheet (Priorität 10)
      acme-palettes.css # Schlanke CSS-Variablen-Überschreibungen für Paletten/Schriften
    js/
      acme.js # Optionales Client-Verhalten
:::

## Paket-Metadaten

Deklariere deinen Template-Schlüssel sowie die unterstützten Paletten und Schrift-Presets in der `package.json`:

```json "package.json"
{
  "name": "docmd-template-acme",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "files": ["dist", "templates", "assets"],
  "docmd": {
    "key": "acme",
    "kind": "template",
    "displayName": "Acme",
    "capabilities": ["template"],
    "palettes": ["default", "ocean", "forest"],
    "fonts": ["default", "editorial", "mono"]
  },
  "devDependencies": {
    "@docmd/api": "^0.11.0"
  }
}
```

## Den Template-Deskriptor exportieren

Deklariere `palettes`, `fonts` und `paletteCss` direkt im Deskriptor, statt `<link>`-Tags in `layout.ejs` fest zu verdrahten. Ergänze `condition`-Prädikate für optionale CSS-/JS-Chunks, damit Seiten nur die Assets ausliefern, die sie tatsächlich nutzen:

```typescript "src/index.ts"
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { defineTemplate } from '@docmd/api';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const pathOf = (rel: string) => path.resolve(__dirname, rel);

export default defineTemplate({
  plugin: {
    name: 'template-acme',
    capabilities: ['template'],
    palettes: ['default', 'ocean', 'forest'],
    fonts: ['default', 'editorial', 'mono'],
    paletteCss: pathOf('../assets/css/acme-palettes.css')
  },
  templates: [
    { type: 'layout', templatePath: pathOf('../templates/layout.ejs') }
  ],
  templateAssets: [
    {
      type: 'css',
      path: pathOf('../assets/css/acme.css'),
      priority: 10,
      position: 'head'
    }
  ]
});
```

## Deskriptorgesteuerte Paletten und Schriften

Wenn `"theme": { "palette": "ocean", "font": "editorial" }` konfiguriert ist, setzt `docmd` automatisch `data-palette="ocean"` und `data-font="editorial"` auf `<html>` und bindet `paletteCss` ein (bleiben beide auf `"default"`, wird `paletteCss` komplett weggelassen):

```css "assets/css/acme-palettes.css"
:root[data-palette="ocean"] {
  --accent-color: #0369a1;
}

:root[data-theme="dark"][data-palette="ocean"] {
  --accent-color: #38bdf8;
}
```

## Überschreibbare Layout-Slots

Jeder der 12 UI-Slots lässt sich einzeln überschreiben; nicht angegebene Slots erben von `@docmd/ui`:
`layout`, `404`, `toc`, `navigation`, `footer`, `menubar`, `options-menu`, `project-switcher`, `version-dropdown`, `language-switcher`, `banner` und `cookie-consent`.

## Lokal testen

Verknüpfe oder referenziere dein lokales Template in der `docmd.config.json` einer Testseite, starte `npx @docmd/core dev` und prüfe das Ergebnis in allen fünf Frontmatter-Layouts (`doc`, `reference`, `article`, `landing`, `blank`) sowie im hellen und dunklen Modus.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Templates-Übersicht" url:"../theming/templates.md" icon:"palette" description:"Entdecke die Templates Default, Classic und Summer sowie die Kaskadenreihenfolge." /:::
    :::
    ::: grid
        ::: tile "Plugin-SDK" url:"./plugins.md" icon:"puzzle" description:"Ergänze eigene Markdown-Container und Build-Hooks parallel zu deinem Template." /:::
    :::
:::
