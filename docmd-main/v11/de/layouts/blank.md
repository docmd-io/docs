---
title: "Leere Seiten (No-Style)"
description: "Erstelle eigene HTML- und CSS-Seiten ohne Standard-Oberfläche mit layout: blank, selektiv zuschaltbaren Komponenten und data-i18n-Textersetzung."
type: guide
---

Mit `layout: blank` (Aliase: `raw`, `none`, `no-style` oder das ältere `noStyle: true`) entfernst du die gesamte Standard-Oberfläche von `docmd` (Sidebar, Header, Footer und Template-CSS). `docmd` kompiliert weiterhin Markdown, führt Plugins aus, fügt SEO-Meta-Tags ein und erzeugt ein sauberes HTML-Dokument, in dem du 100 % Kontrolle über Markup und Styling hast.

## Grundlegende Verwendung

```markdown
---
title: "Eigenes Showcase"
layout: blank
---

<main style="max-width: 960px; margin: 4rem auto; font-family: system-ui;">
  <h1>Erstellt mit docmd</h1>
  <p>Kein Template-CSS, volle Kontrolle über das Markup.</p>
</main>
```

## Komponenten selektiv zuschalten

Du kannst auf einer leeren Seite starten und über `components:` im Frontmatter einzelne Kern-Bausteine von `docmd` gezielt wieder aktivieren:

| Komponente | Standard | Beschreibung |
| :--- | :---: | :--- |
| `meta` | `true` | Fügt `<title>`, SEO-Meta-Tags sowie OpenGraph-/Twitter-Cards ein. |
| `favicon` | `true` | Fügt den Favicon-Link der Website ein. |
| `css` | `false` | Lädt `docmd-main.css` (erforderlich für integrierte Grid- oder Container-Stile). |
| `theme` | `false` | Fügt die aktiven Farbpaletten-Variablen und Hell-/Dunkelmodus-Regeln ein. |
| `highlight` | `false` | Lädt Stylesheets für die Syntaxhervorhebung in Codeblöcken. |
| `menubar` | `false` | Rendert die konfigurierte obere Menüleiste. |
| `sidebar` | `false` | Rendert die Navigations-Sidebar der Dokumentation. |
| `footer` | `false` | Rendert den konfigurierten Website-Footer. |
| `scripts` | `false` | Lädt Skripte für interaktive Container und die Client-Runtime. |
| `spa` | `false` | Aktiviert die SPA-Navigation (erfordert `scripts: true`). |

```yaml
---
title: "Modulare Landingpage"
layout: blank
components:
  meta: true
  favicon: true
  css: true
  theme: true
  menubar: true
  scripts: true
---
```

## Textersetzung (i18n) für eigenes HTML

Wenn [Lokalisierung](../configuration/localisation/index.md) mit `stringMode: true` konfiguriert ist, kann `docmd` eigenes HTML auf `layout: blank`-Seiten über `data-i18n`-Attribute und JSON-Wörterbücher in `assets/i18n/<locale>.json` übersetzen.

### Einrichtung

1. Erstelle pro Sprache ein flaches JSON-Wörterbuch in `assets/i18n/`:

```json "assets/i18n/en.json"
{
  "hero.title": "Markdown to Production Docs",
  "hero.subtitle": "One source, one command.",
  "cta.start": "Get Started"
}
```

2. Füge `data-i18n`-Attribute an deine HTML-Elemente an:

```html
<h1 data-i18n="hero.title">Markdown to Production Docs</h1>
<p data-i18n="hero.subtitle">One source, one command.</p>
<input data-i18n-placeholder="search.hint" placeholder="Search...">
<p data-i18n-html="hero.note">Static HTML. <br>Fast SPA navigation.</p>
```

- **`data-i18n="key"`**: ersetzt `textContent`
- **`data-i18n-{attr}="key"`**: übersetzt Attribute wie `placeholder`, `title` oder `aria-label`
- **`data-i18n-html="key"`**: ersetzt das innere HTML

### Build-Zeit vs. direkter Wechsel im Browser

- **Zur Build-Zeit (`i18n.stringMode: true`)**: löst alle `data-i18n`-Attribute bereits beim Kompilieren in statische `/{locale}/`-HTML-Dateien für Suchmaschinen auf.
- **Direkt im Browser (`i18n.inPlace: true`)**: lädt `docmd-i18n-strings.js`, um Texte über `window.DOCMD_I18N_STRINGS.switchLocale("de")` dynamisch ohne URL-Wechsel auszutauschen; danach wird das DOM-Event `docmd:i18n-applied` ausgelöst.

::: callout info "Abwärtskompatibilität" icon:info
Bestehende Seiten mit `noStyle: true` werden direkt auf `layout: blank` abgebildet und funktionieren ohne Anpassungen weiter.
:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "Lokalisierung einrichten" url:"../configuration/localisation/index.md" icon:"languages" description:"Mehrsprachiges Routing, Fallbacks und den String-Modus konfigurieren." /:::
    :::
    ::: grid
        ::: tile "Landingpage-Layout" url:"./landing.md" icon:"layout-dashboard" description:"Template-Header und Footer auf einer Seite in voller Breite behalten." /:::
    :::
:::
