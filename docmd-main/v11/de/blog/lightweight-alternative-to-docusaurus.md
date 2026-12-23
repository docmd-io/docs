---
title: "Eine schlanke Alternative zu Docusaurus ohne React oder Webpack"
description: "Vergleiche Docusaurus und docmd bei Build-Geschwindigkeit, Client-JavaScript-Größe, Wartung von Abhängigkeiten, Suche und KI-Unterstützung und erfahre, wann Docusaurus weiterhin die bessere Wahl ist."
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Vergleich", "Docusaurus", "Performance"]
cover: "/assets/images/blog/lightweight-alternative-to-docusaurus.webp"
backLabel: "Zurück zum Blog"
---

Docusaurus ist eine starke Wahl, wenn deine Dokumentation interaktive React-Anwendungskomponenten direkt aus deinem Produkt einbettet. Für die meisten Bibliotheken, CLIs und Backend-APIs, deren Dokumentation aus Markdown, Tabellen, Codeblöcken und OpenAPI-Spezifikationen besteht, sorgt die Pflege von React, Webpack und Hunderten Megabyte `node_modules` jedoch für laufenden Upgrade-Aufwand und liefert jeder Leserin und jedem Leser ein komplettes SPA-Hydration-Bundle aus.

`docmd` ist ein Open-Source-Compiler (MIT) für statische Markdown-Dokumentation, der genau für diese Lücke entwickelt wurde: reine statische HTML-Ausgabe, ~9 KB gzipped Client-JavaScript, null Frontend-Framework-Runtime sowie integrierte Suche, `llms.txt`, OKF-Bundles und MCP-Unterstützung.

## Architektonische Unterschiede auf einen Blick

| Kriterium | docmd v0.11 | Docusaurus v3 |
| :--- | :--- | :--- |
| **Ausgabemodell** | Statisches HTML + CSS + ~9 KB gzipped Vanilla-JS | Vorgerendertes HTML, hydriert in eine React-SPA |
| **Zero-Config-Start** | `npx @docmd/core dev` auf jedem `.md`-Ordner | Erfordert `create-docusaurus`-Gerüst & Konfiguration |
| **Kalt-Build (112 Seiten Docs)** | Unter einer Sekunde (~0,72 s) | Mehrsekündige Webpack-/Rspack-Kompilierung |
| **Inkrementeller Rebuild** | Millisekunden dank `.docmd/`-Cache | Bundler-HMR / Rebuild |
| **Offline-Volltextsuche** | Integriertes MiniSearch (ohne Backend) | Erfordert Algolia DocSearch oder Drittanbieter-Plugin |
| **Offline-Semantik-Vektorsuche** | Integriert als Opt-in (`docmd-search`, Int8 ONNX) | Nicht integriert |
| **KI-Ausgaben (`llms.txt`, OKF, MCP)** | Standardmäßig integriert | Community-Plugins |
| **Multi-Repo-Workspaces** | Integriertes Root-`workspace`-Manifest | Multi-Instance-Plugin-Verdrahtung |
| **Admonition-Kompatibilität** | Natives `:::tip`, `:::warning`, `:::note`, `:::caution` | Nativ |

## Warum der Verzicht auf React bei statischen Docs in der Praxis zählt

1. **Schnellere CI und einfacher Einstieg für Mitwirkende:** Wer nur einen Tippfehler in einer `.md`-Datei korrigiert, wartet weder auf einen Webpack-Build-Graphen noch kämpft man nach einem Node.js-LTS-Upgrade mit React-Peer-Dependency-Konflikten.
2. **Sofortiges erstes Laden und Offline-Portabilität:** Statische HTML-Seiten funktionieren über langsame Mobilfunknetze, in abgeschotteten Unternehmens-Intranets und sogar über lokale `file://`-URLs ohne Hydration-Verzögerungen.
3. **Berechenbare Suche und KI-Erfassung:** Jede Seite kompiliert sauberes semantisches HTML zusammen mit `search-index.json`, `llms.txt` und `llms-full.txt` im selben Durchlauf, sodass du keine vier separaten Build-Schritte zusammenkleben musst.

## Wann Docusaurus weiterhin die richtige Wahl ist

Prüfe deine Anforderungen ehrlich vor einem Wechsel. Bleibe bei Docusaurus (oder VitePress / Starlight), wenn:

- deine Dokumentationsseiten interaktive, zustandsbehaftete React-Widgets direkt aus deinem Haupt-Frontend-Monorepo importieren.
- du intensiv auf eigenes React-Theme-Swizzling oder tief angepasste MDX-JSX-Bäume jenseits klassischer interaktiver Container setzt.

Wenn 95 % deiner Seiten aus Markdown-Guides, API-Tabellen, OpenAPI-Spezifikationen, Tabs, Hinweisen, Diagrammen und Code-Snippets bestehen, entfernt ein statischer Compiler eine ganze Wartungsschicht, ohne Abstriche bei der Designqualität zu machen.

## Migration ohne Dateiänderungen vorab testen

Du kannst in unter zwei Minuten prüfen, wie dein bestehendes Docusaurus-Repository in `docmd` aussieht, ohne dein ursprüngliches Setup zu überschreiben:

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

`docmd migrate` konvertiert `docusaurus.config.js`, `sidebars.js`, Frontmatter und versionierte Verzeichnisse in `docmd.config.json` und `navigation.json`, während deine vorhandenen `:::note`-, `:::tip`-, `:::warning`- und `:::caution`-Blöcke sofort weiterfunktionieren.

## Weiterführend

- Schritt-für-Schritt-Walkthrough: [Eine Docusaurus-Site in unter 10 Minuten zu docmd migrieren](./migrating-from-docusaurus.md)
- Vollständige Vergleichsmatrix: [Framework-Vergleich](../comparison.md)
- Automatisierte 20-Plattformen-CLI: [Migrations-Leitfaden](../migration/index.md)
