---
title: "Konfiguration"
description: "Konfiguriere docmd mit docmd.config.json, JSONC oder typisiertem TypeScript defineConfig für Templates, Navigation, Lokalisierung, Versionierung, Workspaces, Blog und Cloud Relay."
---

Konfiguriere eine `docmd`-Site über `docmd.config.json`, `docmd.config.jsonc` (mit Kommentaren und abschließenden Kommas) oder eine typisierte Datei `docmd.config.ts` / `docmd.config.js`. Jede Einstellung ist optional: Lasse beliebige Schlüssel weg, um die Zero-Config-Standards von `docmd` zu übernehmen, und deklariere nur das, was dein Projekt gezielt anpasst (Branding, Templates, Paletten, Navigation, `blog`, `cloud`, `i18n`, `versions`, `workspace` und `plugins`).

![Illustration des Konfigurations-Manifests](/assets/images/docs/configuration-overview.webp){.size-large .align-centre}

## Formate für das Konfigurationsschema

`docmd` unterstützt `docmd.config.jsonc` und `docmd.config.json`. Beide Formate erlauben einzeilige Kommentare (`//`), mehrzeilige Kommentare (`/* */`) und abschließende Kommas:

```jsonc "docmd.config.jsonc"
{
  "$schema": "./node_modules/@docmd/core/schema/docmd.schema.json",

  // Site branding and canonical address
  "title": "My Technical Docs",
  "url": "https://docs.example.com",

  /* Source and build output directories */
  "src": "docs",
  "out": "site",
  "base": "/",
}
```

Für dynamische Setups mit Umgebungsvariablen oder programmatischer Logik unterstützen `docmd.config.ts` und `docmd.config.js` vollständige TypeScript-Autovervollständigung und Tippfehlerprüfung über `defineConfig`, `DocmdConfig` und `UserConfig` (exportiert aus `@docmd/core` und `@docmd/api`).

Um die folgenden Beispiele mit Autovervollständigung und Typprüfung zu nutzen, installiere `@docmd/core` in deinem Projekt mit `npm install -D @docmd/core`. Wenn du `docmd` ohne lokale Installation ausführst, verwende das JSON- oder JSONC-Beispiel oben.

::: code-group
```typescript [TypeScript]
import { defineConfig } from '@docmd/core';

export default defineConfig({
  title: process.env.DOCS_TITLE || 'My Technical Docs',
  src: 'docs',
  out: 'site',
  template: 'default',
  theme: {
    palette: 'indigo',
    appearance: 'system'
  }
});
```
```javascript [JavaScript]
/** @type {import('@docmd/core').UserConfig} */
const config = {
  title: process.env.DOCS_TITLE || 'My Technical Docs',
  src: 'docs',
  out: 'site'
};

module.exports = config;
```
:::

## Grundeinstellungen

Diese Eigenschaften auf oberster Ebene steuern Basispfade und globale Compiler-Optionen:

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `title` | `String` | `"Documentation"` | Offizieller Titel der Website, angezeigt in Navigationsköpfen und Browser-Tabs. |
| `template` | `String` | `"default"` | Aktives Layout-Template (`"default"`, `"classic"`, `"summer"` oder ein beliebiges `@docmd/template-*`-Paket). |
| `url` | `String` | `""` | Kanonische Website-URL. Wichtig für Suchmaschinenoptimierung, Sitemap-Generierung und OpenGraph-Metadaten. |
| `src` | `String` | `"docs"` | Relatives Verzeichnis mit den Markdown-Quelldateien (`.md`). |
| `out` | `String` | `"site"` | Relativer Pfad, in den der Compiler das fertige statische Bundle schreibt. |
| `base` | `String` | `"/"` | Root-URL-Präfix (z. B. `/docs/`, wenn die Website in einem Unterordner gehostet wird). |
| `exclude` | `String[]` | `[]` | Glob-Muster im Gitignore-Stil für Dateien und Verzeichnisse, die von Build, MCP-Tools und Link-Validierung ausgeschlossen werden. Z. B. `["archive/**", "drafts/*.md"]`. |
| `tmp` | `String` | `null` | Temporäres Build-Cache-Verzeichnis. Nutzt standardmäßig einen isolierten System-Temp-Ordner. |
| `engine` | `String` | `"js"` | Ausführungs-Engine: `"js"` (Standard), `"rust"` oder `"python"`. Siehe [Engines](../engines/index.md). |
| `cloud` | `Object` | `{ projectId: "", assistant: false }` | Einheitliche Cloud-Relay-Verbindung (`projectId`, `assistant`). Siehe [Cloud Relay](./cloud.md). |
| `blog` | `Object` | `{ enabled: true, path: "/blog", rss: true }` | Globale Einstellungen für Blog, Artikelleiste und RSS-2.0-Feed. Siehe [Artikel & Blog](../layouts/article.md). |
| `versions` | `Object` | `false` | Routing und Umschalter für mehrversionige Dokumentation. Siehe [Versionierung](./versioning.md). |
| `i18n` | `Object` | `false` | Mehrsprachiges Routing und UI-Strings. Siehe [Lokalisierung](./localisation/index.md). |
| `workspace` | `Object` | `undefined` | Multi-Projekt-Workspace-Manifest und Umschalter. Siehe [Workspaces](./workspaces.md). |
| `redirects` | `Object` | `{}` | Statische HTML-Weiterleitungen (`{ "/old": "/new" }`). Siehe [Weiterleitungen](./redirects.md). |
| `cookie` | `Boolean \| Object` | `null` | Optionales Cookie-Einwilligungsbanner. Siehe [Cookie-Einwilligung](./cookie-consent.md). |
| `plugins` | `Object` | `{}` | Konfiguration für Core- und optionale Plugins. Siehe [Plugins](../plugins/index.md). |
| `static` | `String \| String[] \| Boolean` | `undefined` | Statische Root-Assets, die unverändert direkt in den Ausgabe-Root kopiert werden. Erkennt standardmäßig automatisch den Ordner `public/`. Mit `false` deaktivierbar. |
| `serve` | `Object` | `{ "host": "127.0.0.1", "port": 3000 }` | Host- und Port-Konfiguration für den Produktionsserver-Befehl `docmd serve`. |

::: callout info title:"Abwärtskompatibilität" icon:history
`docmd` bewahrt 100 % Abwärtskompatibilität für ältere Konfigurationsdateien:
- Frühere Root-Schlüssel (`siteTitle`, `siteUrl`, `srcDir`, `outputDir`) werden reibungslos auf die modernen Schlüssel (`title`, `url`, `src`, `out`) abgebildet.
- `customJs` und `customCss` werden auf `theme.customJs` und `theme.customCss` abgebildet.
- `htmlPolicy` wird auf `security.html` abgebildet.
- `focusMode` und `print` auf Root-Ebene werden auf `layout.focusMode` und `layout.print` abgebildet.
:::

## Branding & Identität

Konfiguriere Markenlogos, Browser-Favicons sowie eigene Stylesheets oder Client-Skripte:

```json "docmd.config.json"
{
  "logo": {
    "light": "assets/images/logo-dark.png",
    "dark": "assets/images/logo-light.png",
    "href": "/",
    "alt": "Company Logo",
    "height": "32px"
  },
  "favicon": "assets/favicon.ico",
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "default",
    "appearance": "system",
    "customCss": [
      "/assets/css/branding.css"
    ],
    "customJs": [
      "/assets/js/feedback.js"
    ]
  }
}
```

## UI-Layout und Verhalten

Konfiguriere Header, Seitenleisten, Suchplatzierung, Theme-Umschalter und Lesewerkzeuge:

```json "docmd.config.json"
{
  "layout": {
    "spa": true,
    "header": {
      "enabled": true
    },
    "sidebar": {
      "collapsible": true,
      "defaultCollapsed": false
    },
    "optionsMenu": {
      "position": "header",
      "components": {
        "search": true,
        "themeSwitch": true
      }
    },
    "focusMode": false,
    "print": false,
    "copyCode": true,
    "pageNavigation": true,
    "copyWidgets": {
      "enabled": true,
      "raw": true,
      "context": true
    }
  }
}
```

Im Leitfaden [Layout & UI-Zonen](./layout-ui.md) findest du umfassende visuelle Anpassungsmöglichkeiten.

## Inhalts- & Sicherheitsrichtlinien

Steuere genau, wie `docmd` Markdown parst und HTML-Sicherheit durchsetzt:

```json "docmd.config.json"
{
  "minify": true,
  "autoTitleFromH1": true,
  "markdown": {
    "headingIds": "nested",
    "breaks": true,
    "linkify": true,
    "typographer": true,
    "linkifyDefaultScheme": "https"
  },
  "security": {
    "html": "allow"
  }
}
```

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `minify` | `Boolean` | `true` | Minifiziert kompilierte HTML-, CSS- und JS-Assets für maximale Ladegeschwindigkeit. |
| `autoTitleFromH1` | `Boolean` | `true` | Verwendet die erste `# H1`-Überschrift des Dokuments als Titel, wenn `title` im Frontmatter fehlt. |
| `markdown.headingIds` | `String` | `"nested"` | Strategie zur Erzeugung von Überschriften-Anker-IDs: `"nested"` (Standard mit kontextueller Hierarchie) oder `"github"` (flache GitHub-kompatible Slug-IDs mit Erhalt von Doppelstrichen bei Satzzeichen). Auch pro Seite über Frontmatter überschreibbar. |
| `markdown.breaks` | `Boolean` | `true` | Wandelt weiche Zeilenumbrüche in Zeilenumbrüche um. Auf `false` setzen, wenn Text manuell bei 80 Spalten umbrochen wird. |
| `markdown.linkify` | `Boolean` | `true` | Wandelt URL-Text und nackte Domains automatisch in klickbare Links um. Mit `false` wird Autolinking deaktiviert. |
| `markdown.typographer` | `Boolean` | `true` | Aktiviert sprachneutrale Ersetzung typografischer Anführungszeichen, Gedankenstriche und Symbole. Auf `false` setzen, um Zeichen unverändert zu lassen. |
| `markdown.linkifyDefaultScheme` | `String` | `"https"` | URL-Schema, das nackten Domain-Autolinks vorangestellt wird (z. B. `github.com` → `https://github.com`). Verwende `"http"` nur in internen oder älteren Umgebungen ohne HTTPS. |
| `security.html` | `String` | `"allow"` | HTML-Bereinigungsmodus: `"allow"`, `"escape"` oder `"strip"`. Siehe [Sicherheits-Leitfaden](./security.md). |
| `layout.copyCode` | `Boolean` | `true` | Zeigt eine Schaltfläche „Code kopieren“ an Codeblöcken mit Syntax-Highlighting an. |
| `layout.pageNavigation` | `Boolean` | `true` | Zeigt Navigationslinks für „Vorherige“ und „Nächste“ Seite am Ende von Artikeln an. |
| `layout.focusMode` | `Boolean` | `false` | Aktiviert den ablenkungsfreien Lesemodus mit Tastaturkürzel (`Alt+F`). |
| `layout.print` | `Boolean` | `false` | Aktiviert eine Drucken-Schaltfläche in der Artikel-Aktionsleiste und der Fokus-Toolbar. |

::: callout info "Git-Integration ersetzt editLink" icon:git-branch
Die eigenständige `editLink`-Konfiguration wurde in das native [Git-Plugin](../plugins/git.md) integriert. Es zeigt Bearbeitungslinks, Commit-Zeitstempel und Mitwirkenden-Metadaten an.
:::
