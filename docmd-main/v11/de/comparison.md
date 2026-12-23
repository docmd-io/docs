---
title: "Framework-Vergleich"
description: "Vergleiche docmd v0.11 mit Docusaurus, VitePress, MkDocs Material, Astro Starlight und Mintlify bei Runtime-Größe, Build-Tempo, Offline-Suche und KI-Unterstützung."
type: reference
---

`docmd` ist ein Open-Source-Compiler (MIT) für Markdown-Dokumentation, der reines statisches HTML, CSS und ~9 KB gzipped Vanilla-JavaScript erzeugt, ohne React, Vue oder eine Frontend-SPA-Runtime zu bündeln. Eine Website mit 112 Seiten erstellt `docmd` v0.11 im Kalt-Build in unter einer Sekunde und führt inkrementelle Rebuilds dank `.docmd/`-Cache in Millisekunden aus. Dieses Faktenblatt vergleicht `docmd` mit Docusaurus, VitePress, MkDocs Material, Astro Starlight und Mintlify, damit du das passende Werkzeug für dein Repository wählst.

## Architektur und Runtime-Fußabdruck

Im Gegensatz zu React- oder Vue-hydrierten Dokumentations-Tools liefert `docmd` vorgerendertes HTML mit schlankem Progressive Enhancement (SPA-Übergänge, Tastaturkürzel und Lazy-Loading für die Suche).

| Kennzahl | docmd v0.11 | VitePress | MkDocs Material | Astro Starlight | Docusaurus |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Runtime** | Node.js 20+ (optionale Rust-/Python-Engines) | Node.js + Vite + Vue | Python + pip | Node.js + Astro | Node.js + React + Webpack |
| **Zero-Config-Start** | `npx @docmd/core dev` | Erfordert Scaffold | Erfordert `mkdocs.yml` | Erfordert Scaffold | Erfordert Scaffold |
| **Client-JS-Strategie** | Vanilla-JS, Lazy-Suche & Mermaid | Vue-SPA-Hydration | Vanilla-JS | Islands (standardmäßig 0 JS) | Vollständige React-SPA-Hydration |
| **Inkrementeller Build-Cache** | Integriert (`.docmd/`) | Vite-Cache | Plugin | Astro-Cache | Webpack-Cache |

## Matrix der integrierten Funktionen

| Funktion | docmd | Docusaurus | VitePress | MkDocs Material | Starlight | Mintlify |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Offline-Stichwortsuche** | Integriert | Plugin / Algolia | Integriert | Integriert | Pagefind | Gehostet |
| **Offline-Semantik-Vektorsuche** | Integriert (Opt-in) | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | Gehostet |
| **KI-Ausgaben (`llms.txt`, OKF, MCP)** | Integriert | Plugins | Plugins | Plugins | Plugins | Teilweise |
| **Integrierter KI-Assistent (BYOK / Cloud)** | Integriert (Opt-in) | Drittanbieter | Drittanbieter | Drittanbieter | Drittanbieter | Gehostet (kostenpflichtig) |
| **Multi-Projekt-Workspaces** | Integriert | Plugin | ::: icon x color:danger /::: | Plugin | ::: icon x color:danger /::: | Gehostet |
| **Versionierung + i18n mit sauberem Fallback** | Integriert | Integriert (404 bei fehlender Sprache) | Teilweise (404 bei fehlender Sprache) | Extern (`mike`) | i18n integriert (keine Versionierung) | Gehostet |
| **OpenAPI-Renderer + Try-It-Konsole** | Integriert | Plugin | Plugin | Plugin | Plugin | Integriert |
| **Integrierter Blog & RSS-2.0-Feed** | Integriert | Integriert | Eigenbau | Integriert (Insiders) | Plugin | Eigenbau |
| **Statischer Sicherheits- & Link-Auditor (`doctor`)** | Integriert (`lite-audit`) | Nur defekte Links | Nur defekte Links | Strict-Modus | Nur defekte Links | Gehostet |
| **Selbst hostbares Open Source (MIT)** | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | Proprietär |

## Wann du docmd wählen solltest

Wähle `docmd`, wenn du Folgendes möchtest:

- **Ein Compiler für menschliche und KI-Ausgaben**: HTML-Docs, Offline-Suche, `llms.txt`, OKF-Konzeptgraphen, Agent Skills und ein lokaler MCP-Server aus einem einzigen Markdown-Ordner.
- **Keine Wartung von Frontend-Frameworks**: Keine React-, Vue- oder Bundler-Upgrades nötig, um technische Dokumentation aktuell zu halten.
- **Multi-Projekt-Workspaces mit Versionen und i18n**: Führe mehrere Repositories oder Bibliotheken in einem einzigen `site/`-Build mit automatischen Default-Locale-Fallbacks zusammen.
- **Selbst gehostete Kontrolle mit optionaler BYOK-KI**: Deploye statisches HTML überall und ergänze Cloud Relay oder selbst gehostete KI, ohne dich an bezahlte Hosting-Stufen zu binden.

Wähle einen Framework-basierten Generator (wie Docusaurus, VitePress oder Starlight), wenn deine Dokumentationsseiten intensiv komplexe, zustandsbehaftete React-, Vue- oder Svelte-Anwendungskomponenten aus deiner Haupt-Codebasis einbetten.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Migrations-Leitfaden" url:"./migration/index.md" icon:"arrow-right-left" description:"Wechsle mit einem einzigen CLI-Befehl von Docusaurus, MkDocs, VitePress, Starlight und 16 weiteren Tools." /:::
    :::
    ::: grid
        ::: tile "Von Docusaurus migrieren" url:"./blog/migrating-from-docusaurus.md" icon:"newspaper" description:"Schritt-für-Schritt-Anleitung für den Umzug einer produktiven Docusaurus-Site zu docmd." /:::
    :::
    ::: grid
        ::: tile "Release Notes (v0.11.0)" url:"./release-notes/0-11-0.md" icon:"package-check" description:"Sieh dir gemessene Verbesserungen bei Build-Tempo und Payload in v0.11 an." /:::
    :::
:::
