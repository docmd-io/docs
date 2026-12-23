---
title: "Mitwirken & Lokales Setup"
description: "Richte die lokale Entwicklung für docmd und den docs.docmd.io-Workspace ein, führe Qualitätsprüfungen aus und synchronisiere Übersetzungen."
type: guide
---

Richte einen lokalen Klon von `docmd` oder `docmd-io/docs` ein, um Framework-Funktionen, Templates, Plugins oder Dokumentations-Updates beizutragen.

## Voraussetzungen

- **Node.js**: v20 oder neuer (v22 LTS empfohlen)
- **pnpm**: v10 oder neuer

## Die Dokumentationsseite entwickeln

```bash
git clone https://github.com/docmd-io/docs.git
cd docs
pnpm install
npx @docmd/core dev
```

Dein lokaler Workspace öffnet sich unter `http://127.0.0.1:3000`. Übergib `--no-open` (oder setze `DOCMD_NO_OPEN=true`) in Headless- oder Remote-Umgebungen.

## Das docmd-Monorepo entwickeln

```bash
git clone https://github.com/docmd-io/docmd.git
cd docmd
pnpm install
pnpm build
pnpm prep
```

`pnpm prep` führt das vollständige Release-Gate aus: ESLint (ohne Warnungen), statische Sicherheitsprüfungen mit `lite-audit`, CVE-Checks, alle Unit- und Integrationstests sowie die Consumer-Tarball-Verifizierung.

## Verifizierung und Übersetzungs-Workflow

1. Aktualisiere die kanonischen englischen Quelldateien in `docmd-main/v11/en/` in britischem Englisch.
2. Führe `npx @docmd/core build && npx @docmd/core doctor` aus, um sicherzustellen, dass es keine defekten Links oder Audit-Meldungen gibt.
3. Übertrage strukturelle und textliche Änderungen auf `de/`, `es/` und `zh/`, während Frontmatter-Schlüssel, Container-Marker und Code-Snippet-Titel unverändert bleiben.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Contributing-Guide auf GitHub" url:"external:https://github.com/docmd-io/docmd?tab=contributing-ov-file" icon:"github" description:"Lies PR-Richtlinien, Commit-Konventionen und Release-Prozesse." /:::
    :::
    ::: grid
        ::: tile "Plugin-SDK" url:"./plugins.md" icon:"puzzle" description:"Entwickle und teste eigene docmd-Plugins lokal." /:::
    :::
:::
