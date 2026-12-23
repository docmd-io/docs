---
title: "MDX-Komponenten"
description: "Verwende JSX-Tags, integrierte Komponenten-Zuordnungen, Attribute und isolierte JavaScript-Ausdrücke in .md- und .mdx-Dateien mit lite-mdx."
type: reference
---

`@docmd/plugin-mdx` (angetrieben von `lite-mdx`) kompiliert JSX-Komponenten und Inline-Ausdrücke zur Build-Zeit in natives HTML und `docmd`-Container, ganz ohne clientseitige React-Runtime. Es werden sowohl `.md`- als auch `.mdx`-Dateien unterstützt, und du kannst JSX-Tags frei mit `::: container`-Blöcken auf derselben Seite kombinieren.

## MDX aktivieren

`@docmd/plugin-mdx` ist in `@docmd/core` enthalten und läuft automatisch. Um eigene JSX-Komponenten oder gemeinsame Ausdrucksvariablen (`scope`) zu registrieren, konfiguriere `plugins.mdx` in `docmd.config.ts` oder `docmd.config.js` (oder aktiviere es explizit in `docmd.config.json`):

```json "docmd.config.json"
{
  "plugins": {
    "mdx": {}
  }
}
```

## Integrierte Komponenten-Zuordnungen

Zehn häufig genutzte Dokumentationskomponenten werden direkt auf native `docmd`-Container abgebildet: `Callout`, `Card`, `Cards`, `Grid`, `Badge`, `Tag`, `Steps`, `Step`, `Tabs` und `Tab`.

### Callouts

```jsx
<Callout type="tip" title="Kein Laufzeit-Overhead">
  Normales Markdown wie **fett**, `Code` und Listen wird innerhalb von JSX-Blöcken wie gewohnt gerendert.
</Callout>
```

| Prop | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `type` | `string` | `"info"` | Visueller Stil: `info`, `tip`, `warning` oder `danger`. |
| `title` | `string` | `undefined` | Überschrift am oberen Rand des Callouts. |
| `icon` | `string` | `undefined` | Optionale Lucide- oder Iconify-Icon-Kennung. |

### Karten und Raster

```jsx
<Cards cols={2}>
  <Card title="Schnellstart" href="/getting-started/quick-start" icon="rocket">
    Erstelle deine erste Dokumentationsseite in unter einer Minute.
  </Card>
  <Card title="CLI-Referenz" href="/reference/cli-commands" icon="terminal">
    Alle 14 CLI-Befehle, Flags und Diagnoseprüfungen.
  </Card>
</Cards>
```

### Badges und Tags

```jsx
<Badge text="v0.11.0" type="info" />
<Tag text="Stabil" type="success" />
```

### Tabs und Punkt-Notation

Sowohl verschachtelte Tags (`<Tabs>` + `<Tab>`) als auch die Punkt-Notation (`<Tabs.Tab>`) werden unterstützt:

```jsx
<Tabs>
  <Tabs.Tab label="pnpm">
    ```bash
    pnpm add -D @docmd/core
    ```
  </Tabs.Tab>
  <Tabs.Tab label="npm">
    ```bash
    npm install -D @docmd/core
    ```
  </Tabs.Tab>
</Tabs>
```

### Schritte

```jsx
<Steps>
  <Step title="Projekt initialisieren">
    Führe `npx @docmd/core init` in deinem Repository aus.
  </Step>
  <Step title="Statische Website bauen">
    Führe `npx @docmd/core build` aus, um `./site/` zu erzeugen.
  </Step>
</Steps>
```

## JSX-Attribute und Ausdrücke

`lite-mdx` unterstützt String-Attribute, numerische und boolesche Ausdrücke in geschweiften Klammern (`cols={3}`), boolesche Kurzformen (`interactive`), Objekt- und Array-Literale (`config={{ theme: "dark" }}`), Spread-Attribute (`{...props}`) sowie JSX-Kommentare (`{/* versteckter Hinweis */}`).

Interpoliere Frontmatter, Website-Konfiguration oder isolierte Ausdrücke innerhalb von `{ }`:

```mdx
---
title: "SDK-Referenz"
version: "0.11.0"
---

Dokumentation für **{config.title}** (Release `{frontmatter.version}`).
Copyright © {new Date().getFullYear()} docmd.io.
```

::: callout info "Isolierte Auswertung und Code-Trennung" icon:shield
Ausdrücke werden zur Build-Zeit in einer eingeschränkten Sandbox ausgewertet und haben ausschließlich Zugriff auf `frontmatter`, `config`, deinen eigenen `scope` sowie sichere Standardfunktionen. JSX in Codeblöcken und Inline-Backticks bleibt unverändert erhalten und wird niemals ausgeführt.
:::

## Eigene Komponenten und Scope

Registriere eigene Render-Funktionen und gemeinsame Scope-Variablen in `docmd.config.ts` oder `docmd.config.mjs`:

```js "docmd.config.mjs"
export default {
  plugins: {
    mdx: {
      components: {
        Highlight: (props, children) =>
          `<div class="highlight" data-tone="${props.tone || 'info'}">${children || ''}</div>`
      },
      scope: {
        productName: 'docmd'
      }
    }
  }
};
```

Eigene Komponenten überschreiben integrierte Zuordnungen, wenn sie denselben Namen tragen.

## Native Container im Vergleich zu MDX

| Funktion | Native Container (`:::`) | MDX-Komponenten (`<Tag>`) |
| :--- | :--- | :--- |
| Schreibstil | Reines Markdown | JSX / React-ähnlich |
| Variablen-Interpolation | `{{ variable }}` | `{frontmatter.key}` / `{expr}` |
| Migrationskomfort | Sehr sauberer Klartext | Direkt kompatibel mit Docusaurus / Nextra |
| Clientseitige JS-Runtime | Keine | Keine (wird zur Build-Zeit kompiliert) |

## Weiterführend

::: grids
    ::: grid
        ::: tile "Container-Übersicht" url:"./containers/index.md" icon:"blocks" description:"Entdecke native Markdown-Container, die ganz ohne JSX auskommen." /:::
    :::
    ::: grid
        ::: tile "lite-mdx-Bibliothek" url:"/lite-mdx/" icon:"package" description:"Lies die Dokumentation zum eigenständigen lite-mdx-Parser und -Compiler." /:::
    :::
:::
