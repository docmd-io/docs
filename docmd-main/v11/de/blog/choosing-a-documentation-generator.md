---
title: "Einen Dokumentationsgenerator 2026 auswählen: Statisches HTML vs. React-Frameworks"
description: "Ein technischer Entscheidungsrahmen im Vergleich von docmd, Docusaurus, VitePress, MkDocs Material, Astro Starlight und Mintlify nach Runtime, Suche, Hosting und KI-Unterstützung."
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Architektur", "Vergleich", "Leitfaden"]
cover: "/assets/images/blog/choosing-a-documentation-generator.webp"
backLabel: "Zurück zum Blog"
---

Die Wahl eines Dokumentationsgenerators geht meist auf eine von zwei Arten schief: Entweder wählt man ein schweres Frontend-Framework für eine einfache Markdown-Site, oder man setzt auf eine proprietäre gehostete SaaS-Plattform und stößt an Preisgrenzen, sobald das Projekt Versionierung, mehrere Repositories oder eigene CI-Prüfungen braucht.

Dieser Leitfaden vergleicht die sechs wichtigsten Dokumentationsansätze im Jahr 2026 nach Architektur und konkreten Vor- und Nachteilen, damit du das passende Werkzeug für dein Team findest.

## Drei Architekturkategorien

### 1. Statische Compiler ohne Runtime (`docmd`, MkDocs Material)
Markdown wird direkt in statisches HTML, CSS und kleine Vanilla-JavaScript-Helfer kompiliert. Seiten laden augenblicklich, Builds bleiben auch bei Tausenden von Seiten schnell, und du musst kein Frontend-SPA-Framework pflegen.

- **Wähle `docmd`**, wenn dein Team Node.js 20+ nutzt und integrierte Offline-Stichwort- und Int8-Vektorsuche, `llms.txt`, OKF-Bundles, lokales MCP, Multi-Projekt-Workspaces, integrierten Blog/RSS sowie `docmd doctor`-Sicherheitsprüfungen in einem einzigen MIT-lizenzierten Paket haben möchte.
- **Wähle MkDocs Material**, wenn dein Team ausschließlich auf Python setzt und Dokumentation bereits in `pyproject.toml`-/`pip`-Umgebungen verwaltet.

### 2. Frontend-Framework-Generatoren (Docusaurus, VitePress, Astro Starlight)
Dokumentationsseiten werden über React-, Vue- oder Astro-Island-Pipelines gerendert.

- **Wähle Docusaurus**, wenn deine Dokumentation komplexe, interaktive React-Komponenten direkt aus deiner Produkt-Codebasis importiert.
- **Wähle VitePress**, wenn dein Team ohnehin standardmäßig auf Vue 3 und Vite setzt.
- **Wähle Astro Starlight**, wenn du Astros Multi-Framework-Island-Architektur nutzen und eigene Svelte-, React- oder Solid-Komponenten in Textseiten mischen möchtest.

### 3. Gehostete SaaS-Dokumentationsplattformen (Mintlify, GitBook, ReadMe)
Managed-Cloud-Plattformen tauschen Self-Hosting und Open-Source-Kontrolle gegen gehostete WYSIWYG-Editoren und integrierte Analysen.

- **Wähle eine gehostete Plattform**, wenn nicht-technische Teams einen Cloud-Webeditor ganz ohne Git-Workflow benötigen und dein Budget Platz- oder KI-Nutzungstarife abdeckt.
- **Vermeide Lock-in**, wenn du Air-Gapped-Hosting, volle CI-Kontrolle beim Self-Hosting oder null laufende SaaS-Gebühren für Open-Source-Projekte brauchst.

## Entscheidungs-Checkliste

| Anforderung | Passendste Kategorie | Hinweise |
| :--- | :--- | :--- |
| Vorhandenen Ordner mit `.md`-Dateien per 1 Befehl in Docs verwandeln | `docmd` | `npx @docmd/core dev` braucht keine Konfigurationsdatei |
| Multi-Repo- / Monorepo-Docs + Versionierung + i18n | `docmd` | Nativer Root-`workspace` + automatische Default-Locale-Fallbacks |
| Native KI-Ausgaben (`llms.txt`, OKF, MCP, BYOK-KI-Chat) | `docmd` | Standardmäßig an Bord; kein bezahlter Hosting-Lock-in |
| Umfangreiche eingebettete React-Produktkomponenten | Docusaurus oder Starlight | Direkte Wiederverwendung von JSX/Komponenten |
| Reine Python-CI ohne Node.js-Runtime | MkDocs Material | Natives Python-Ökosystem |
| Browser-Bearbeitung ohne Git für Nicht-Entwickler | Gehostetes SaaS (GitBook / Mintlify) | Verwaltetes Cloud-CMS |

## Den statischen Compiler-Ansatz an deinem Repo testen

Da `docmd` deine vorhandenen Markdown-Dateien in der Vorschau nicht verändert, kannst du es in Sekunden mit deinem aktuellen Repository ausprobieren:

```bash
npx @docmd/core dev
```

Oder teste im Trockenlauf eine automatische Migration von 20 bestehenden Plattformen (darunter Docusaurus, MkDocs, VitePress, Starlight, GitBook und Mintlify):

```bash
npx @docmd/core migrate --auto --dry-run
```

## Weiterführende Ressourcen

- [Vollständiger Funktions- und Architekturvergleich](../comparison.md)
- [Schnellstart-Anleitung](../getting-started/quick-start.md)
- [Multi-Projekt-Workspaces](../configuration/workspaces.md)
