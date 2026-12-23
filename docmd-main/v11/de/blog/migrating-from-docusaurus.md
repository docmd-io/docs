---
title: "Eine Docusaurus-Site in unter 10 Minuten zu docmd migrieren"
description: "Schritt-für-Schritt-Anleitung zur Konvertierung eines bestehenden Docusaurus-Repositories mit docmd migrate --docusaurus, inklusive Admonitions, MDX und Link-Prüfung mit docmd doctor."
layout: article
date: "2026-12-08"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Migration", "Docusaurus"]
cover: "/assets/images/blog/migrating-from-docusaurus.webp"
backLabel: "Zurück zum Blog"
---

Docusaurus ist ein leistungsfähiges React-basiertes Dokumentations-Framework, doch viele Engineering-Teams verbringen mehr Zeit damit, Webpack, React und Hunderte Megabyte an `node_modules` aktuell zu halten, als tatsächlich Dokumentation zu schreiben. Der Umzug eines Markdown-lastigen Docusaurus-Repositories zu `docmd` gelingt mit einem einzigen CLI-Befehl und erhält deine Texte, Admonitions und gängigen JSX-Tags.

## Schritt 1: Die Migration im Trockenlauf prüfen

Sieh dir in deinem bestehenden Docusaurus-Repository an, was `docmd migrate` erzeugen wird, ohne irgendeine Datei zu verändern:

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

Wenn der Plan passt, starte die Konvertierung:

```bash
npx @docmd/core migrate --docusaurus
```

`docmd` liest `docusaurus.config.*` und `sidebars.*` ein, um eine saubere `docmd.config.json` und `navigation.json` zu generieren, übernimmt deine `docs/`-Hierarchie und lässt deine vorhandenen Docusaurus-Dateien unangetastet, bis du die neue Seite geprüft hast.

## Schritt 2: Was ganz ohne Umschreiben von Markdown funktioniert

Zwei integrierte Kompatibilitätsschichten ersparen fast das gesamte manuelle Suchen und Ersetzen:

- **Admonition-Aliase**: Docusaurus-Blöcke (`:::note`, `:::tip`, `:::info`, `:::caution`, `:::danger`) werden ohne jede Änderung nativ zu `docmd`-Callouts kompiliert.
- **Integrierte MDX-Mappings (`@docmd/plugin-mdx`)**: Standardkomponenten wie `<Tabs>`, `<Tab>`, `<Callout>`, `<Card>`, `<Cards>` und `<Steps>` werden zur Build-Zeit über `lite-mdx` kompiliert, ganz ohne clientseitiges React-Bundle.

Für Docusaurus-`<Tabs>`, die lediglich Codeblöcke umschließen, lohnt sich langfristig der Umstieg auf `::: code-group`, da dies eine seitenübergreifend synchronisierte Tab-Auswahl mit saubererem Markdown bietet.

## Schritt 3: Vorschau starten und vor dem Umstieg prüfen

Starte den lokalen Vorschau-Server und führe einen strikten Build samt Workspace-Audit aus:

```bash
npx @docmd/core dev
npx @docmd/core build --strict && npx @docmd/core doctor
```

`docmd doctor` meldet alle verbliebenen Docusaurus-spezifischen React-Imports, defekte relative Links oder fehlende statische Bilder, damit du sie in wenigen Minuten beheben kannst.

## Schritt 4: Alte Abhängigkeiten entfernen und deployen

Sobald `docmd doctor` null Probleme meldet, entfernst du `@docusaurus/*`, `react` und `react-dom` aus der `package.json` (während `@docmd/core` in den `devDependencies` bleibt), erzeugst einen Deployment-Workflow mit `npx @docmd/core deploy --github-pages` (oder `--cloudflare`, `--vercel`, `--netlify`) und pushst deine Änderungen.

## Weiterführend

- [Migrations-Leitfaden (Alle 20 Plattformen)](../migration/index.md)
- [Referenz zu MDX-Komponenten](../content/mdx.md)
- [Vergleichs-Faktenblatt](../comparison.md)
