---
title: "Migrationsleitfaden"
description: "Migriere Dokumentationen von Docusaurus, MkDocs, VitePress, Starlight, Mintlify, GitBook und 14 weiteren Tools mit npx @docmd/core migrate --auto zu docmd."
type: guide
---

Migriere eine bestehende Dokumentationsseite von **Docusaurus, MkDocs, VitePress, Astro Starlight, Mintlify, GitBook, ReadMe, Sphinx, Docsify, Nextra, Hugo, Jekyll oder 8 weiteren Plattformen** mit einem einzigen Befehl zu `docmd`: `npx @docmd/core migrate --auto`. Mit `--dry-run` siehst du alle geplanten Änderungen an Konfiguration, Sidebar und Frontmatter vorab, bevor eine Datei angefasst wird; Admonition-Aliase aus VitePress und Docusaurus (`:::tip`, `:::warning`, `:::note`) funktionieren nativ, ohne dein Markdown umzuschreiben.

![Illustration zur Dokumentations-Migration](/assets/images/docs/migration-overview.webp){.size-large .align-centre}

## Automatischer Migrationsbefehl

Führe `migrate --auto` in deinem bestehenden Dokumentations-Repository aus (nutze zuerst `--dry-run`, um alle geplanten Änderungen ohne Schreibzugriff anzuzeigen):

::: code-group
```bash [Automatische Erkennung]
npx @docmd/core migrate --auto
```
```bash [Vorschau (Dry Run)]
npx @docmd/core migrate --auto --dry-run
```
```bash [Explizite Plattform]
npx @docmd/core migrate --from docusaurus
# oder Kurzform-Flag:
npx @docmd/core migrate --docusaurus
```
```bash [Ältere docmd-Konfiguration aktualisieren]
npx @docmd/core migrate --upgrade
```
:::

## Was automatisch migriert wird

- **Konfiguration**: Extrahiert Website-Titel, Basis-URL, Logo, Favicon, Theme-Darstellung sowie Social- und Repository-Links in `docmd.config.json`.
- **Navigationsbaum**: Konvertiert Plattform-Sidebars (`sidebars.js`, `mkdocs.yml`, `.vitepress/config.ts`, `mint.json`, `SUMMARY.md`, `_sidebar.md`) in `navigation.json`.
- **Markdown und Frontmatter**: Normalisiert Frontmatter-Schlüssel, erhält relative Links und bildet gängige Admonitions (`:::note`, `:::tip`, `:::warning`, `:::danger`, `:::details`) direkt auf native `docmd`-Container ab.
- **Sprachen und Versionen**: Erkennt vorhandene Sprachordner und versionierte Dokumentationsverzeichnisse.

## Unterstützte Plattformen

### React- und MDX-Frameworks

| Plattform | CLI-Flag | Erkannte Quellkonfiguration | Typische manuelle Nacharbeit |
| :--- | :--- | :--- | :--- |
| **Docusaurus** | `--docusaurus` | `docusaurus.config.*`, `sidebars.*` | Native MDX-Tags `<Tabs>` / `<Callout>` funktionieren über `@docmd/plugin-mdx`; eigene React-Widgets ersetzen |
| **Mintlify** | `--mintlify` | `mint.json` / `docs.json` | `<ParamField>` / `<ResponseField>` auf `::: param` und OpenAPI-Specs auf `::: openapi` umstellen |
| **Nextra** | `--nextra` | `theme.config.*`, `_meta.json` | Integrierte `<Callout>`, `<Cards>`, `<Steps>`, `<Tabs>` funktionieren direkt über `@docmd/plugin-mdx` |
| **Fumadocs** | `--fumadocs` | `meta.json`, `source.config.*` | Next.js-App-Router-Layouts durch `layout: doc` / `landing` / `reference` ersetzen |
| **Vocs** | `--vocs` | `vocs.config.*` | Eigene React-Imports und Code-Group-Labels prüfen |
| **GitBook** | `--gitbook` | `SUMMARY.md`, `.gitbook.yaml` | Liquid-Blöcke `{% hint %}` / `{% tabs %}` in `::: callout` und `::: tabs` umwandeln |

### Vue- und Vite-Generatoren

| Plattform | CLI-Flag | Erkannte Quellkonfiguration | Typische manuelle Nacharbeit |
| :--- | :--- | :--- | :--- |
| **VitePress** | `--vitepress` | `.vitepress/config.*` | Admonitions (`::: tip`, `::: details`) funktionieren nativ; eigene Vue-`<script setup>`-Blöcke ersetzen |
| **VuePress** | `--vuepress` | `.vuepress/config.*` | Ältere Vue-Komponenten durch native Container oder `::: playground` ersetzen |
| **Rspress** | `--rspress` | `rspress.config.*`, `_meta.json` | Eigene MDX-Komponenten und Code-Group-Syntax prüfen |
| **Docus** | `--docus` | `app.config.*`, `content/` | Nuxt-MDC-Blöcke `::alert` in `::: callout` umwandeln |

### Astro-, Go-, Ruby- und Rust-Generatoren

| Plattform | CLI-Flag | Erkannte Quellkonfiguration | Typische manuelle Nacharbeit |
| :--- | :--- | :--- | :--- |
| **Astro Starlight** | `--starlight` | `astro.config.*` | Admonitions (`:::note`, `:::caution`) funktionieren nativ; `<Aside>` / `<CardGrid>` ersetzen oder über `@docmd/plugin-mdx` abbilden |
| **Hugo** | `--hugo` | `hugo.toml` / `config.yaml` | Go-Shortcodes (`{{< notice >}}`) in `::: callout` oder `::: tabs` umwandeln |
| **Jekyll** | `--jekyll` | `_config.yml` | Liquid-Tags `{% include %}` durch Standard-Markdown oder Variablen ersetzen |
| **mdBook** | `--mdbook` | `book.toml`, `src/SUMMARY.md` | `{{#include ...}}`-Direktiven prüfen (nutze `::: playground src="..."` oder `::: diff before="..."`) |
| **Docsify** | `--docsify` | `index.html`, `_sidebar.md` | Clientseitige Runtime-Script-Tags entfernen; Routen werden zu statischem HTML kompiliert |

### Python-, API- und Wiki-Plattformen

| Plattform | CLI-Flag | Erkannte Quellkonfiguration | Typische manuelle Nacharbeit |
| :--- | :--- | :--- | :--- |
| **MkDocs** | `--mkdocs` | `mkdocs.yml` | Python-Markdown-Blöcke `!!! note` und `=== "Tab"` in `::: callout` und `::: tabs` umwandeln |
| **ReadMe** | `--readme` | OpenAPI- + Markdown-Exporte | `::: openapi` mit `layout: reference` für interaktive API-Konsolen kombinieren |
| **Fern** | `--fern` | `docs.yml` | OpenAPI-Spezifikationen mit `::: openapi`- und `::: param`-Containern verbinden |
| **Redocly** | `--redocly` | `redocly.yaml`, `sidebars.yaml` | Spezifikationen direkt über `::: openapi ./spec.yaml /:::` einbetten |
| **GitHub Wiki** | `--github-wiki` | `_Sidebar.md`, `Home.md` | `[[Wiki Links]]` in reguläre relative Markdown-Links umbenennen |

## Nach der Migration prüfen und testen

Führe direkt nach der Migration einen lokalen Build und einen Health-Check aus, um defekte Links, nicht migrierte Shortcodes oder fehlende Assets frühzeitig zu finden:

```bash
npx @docmd/core dev
npx @docmd/core build && npx @docmd/core doctor
```

::: callout tip "Upgrade von älteren docmd-Versionen" icon:sparkles
Führe `npx @docmd/core migrate --upgrade` in einem bestehenden `docmd`-Projekt aus, um veraltete Schlüssel (`siteTitle`, `theme.name`, `noStyle`, `projects`) automatisch auf das aktuelle v0.11-Schema umzuschreiben.
:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "Migration von Docusaurus (Blog)" url:"../blog/migrating-from-docusaurus.md" icon:"newspaper" description:"Vollständige Schritt-für-Schritt-Anleitung für den Umzug einer Produktiv-Docusaurus-Site zu docmd in unter 10 Minuten." /:::
    :::
    ::: grid
        ::: tile "Doctor & Sicherheits-Audit" url:"../reference/doctor.md" icon:"shield-check" description:"Defekte Links, Konfigurationsschlüssel und Ausgabe-Qualität nach der Migration prüfen." /:::
    :::
    ::: grid
        ::: tile "MDX-Komponenten" url:"../content/mdx.md" icon:"component" description:"Bestehende <Callout>-, <Card>-, <Tabs>- und <Steps>-JSX-Tags weiterverwenden." /:::
    :::
:::
