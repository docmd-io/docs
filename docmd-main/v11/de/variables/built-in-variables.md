---
title: "Integrierte Variablen"
description: Vollständige Referenz aller integrierten Zero-Config-Variablen, die docmd automatisch zur Build-Zeit und Laufzeit bereitstellt.
---

`docmd` registriert bei jedem Build automatisch eine umfangreiche Sammlung integrierter Variablen. Sie erfordern keinerlei Konfiguration und lassen sich sofort in Markdown-Inhalten, Template-Bannern, Footer-Copyright-Texten und Meta-Tags nutzen.

## System- & Build-Variablen

| Variable | Alias | Beispielwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `docmd.version` | `DOCMD_VERSION` | `0.11.0` | Die aktuell verwendete `docmd`-Compiler-Version. |
| `docmd.buildYear` | `BUILD_YEAR` | `2026` | Das vierstellige Kalenderjahr, in dem die Dokumentation gebaut wurde. |
| `docmd.buildDate` | `BUILD_DATE` | `2026-10-31` | Das ISO-Kalenderdatum (`YYYY-MM-DD`) des Builds. |
| `docmd.buildTime` | `BUILD_TIME` | `2026-10-31T10:50:00Z` | Der vollständige ISO-8601-UTC-Zeitstempel des Builds. |

::: callout info "Live-Systemvariablen" icon:sparkles
Diese Variablen werden live in diesem Dokumentations-Build gerendert:
- **Compiler-Version:** `v{{ docmd.version }}`
- **Build-Jahr:** `{{ docmd.buildYear }}`
- **Build-Zeitstempel:** `{{ docmd.buildTime }}`
:::

### Dynamisches Copyright-Jahr im Footer

Verwende in `docmd.config.json` `\{{ docmd.buildYear }}`, damit dein Copyright-Jahr bei jedem Deployment automatisch aktuell bleibt:

```json
{
  "footer": {
    "copyright": "Copyright © \{{ docmd.buildYear }} Acme Technologies, Inc. Alle Rechte vorbehalten."
  }
}
```

## Git- & Repository-Metadaten

Innerhalb eines Git-Repositories liest `docmd` die Repository-Metadaten aus und stellt entsprechende Versionskontroll-Variablen bereit:

| Variable | Alias | Beispielwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `docmd.gitCommit` | `git.commit`, `GIT_COMMIT` | `7a9b1c2` | Der 7-stellige Kurz-SHA des aktuellen Git-Commits. |
| `docmd.gitBranch` | `git.branch`, `GIT_BRANCH` | `main` | Der Name des aktuell aktiven Git-Branches. |

### Commit-Informationen in Markdown anzeigen

Verwende die Variablen-Syntax in Markdown, um Commit-Details aus dem Repository einzubinden:

```markdown
> Diese Dokumentation wurde aus Commit `\{{ docmd.gitCommit }}` auf Branch `\{{ docmd.gitBranch }}` am \{{ docmd.buildDate }} erzeugt.
```

::: callout info "Live-Git-Metadaten" icon:git-branch
Diese Dokumentationsseite wurde aus Commit `{{ docmd.gitCommit || 'HEAD' }}` auf Branch `{{ docmd.gitBranch || 'main' }}` am {{ docmd.buildDate }} kompiliert.
:::

## Website- & Seitenkontext-Variablen

`docmd` stellt Kontextvariablen bereit, die die Projektkonfiguration und das aktuell gerenderte Dokument abbilden:

| Variable | Beispielwert | Beschreibung |
| :--- | :--- | :--- |
| `site.title` | `docmd docs` | Der in `docmd.config.json` konfigurierte Website-Titel. |
| `site.base` | `/` | Der konfigurierte Basis-URL-Pfad. |
| `page.title` | `Referenz zu integrierten Variablen` | Der Titel der aktuellen Seite (aus dem Frontmatter oder `# Erste Überschrift`). |
| `page.slug` | `variables/built-in-variables` | Der relative URL-Pfad bzw. Slug der aktuellen Seite ohne Dateiendung. |
| `page.path` | `variables/built-in-variables.md` | Der relative Pfad zur Markdown-Quelldatei der Seite. |

### Dynamischer Seitenkontext in Überschriften

```markdown
# Willkommen bei \{{ site.title }}

Du liest gerade **\{{ page.title }}** (`\{{ page.slug }}`).
```

::: card "Aktueller Seitenkontext" icon:file-text
- **Seitentitel:** {{ page.title }}
- **Seiten-Slug:** `{{ page.slug }}`
- **Dateipfad der Seite:** `{{ page.path }}`
- **Website-Titel:** {{ site.title }}
- **Website-Basis:** `{{ site.base || '/' }}`
:::

::: callout tip "Interpolation in Konfigurationsfeldern" icon:lightbulb
Alle integrierten Variablen stehen auch in Konfigurationsfeldern wie `layout.banners.top.content` und `footer.copyright` zur Verfügung. Sie werden bereits im ersten Kompilierungsdurchlauf vor dem Rendern aufgelöst.
:::
