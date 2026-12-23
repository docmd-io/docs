---
title: "So erstellst du in unter zwei Minuten eine Dokumentationsseite aus Markdown"
description: "Verwandle jeden Ordner mit Markdown-Dateien (.md) mit einem einzigen Befehl (npx @docmd/core dev) in eine statische HTML-Dokumentationswebsite mit Offline-Suche, Dark Mode und llms.txt."
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Erste Schritte", "Markdown", "Statische Website"]
cover: "/assets/images/blog/create-documentation-from-markdown.webp"
backLabel: "Zurück zum Blog"
---

Wenn du bereits eine `README.md` oder einen Ordner voller `.md`-Dateien hast und eine durchsuchbare Dokumentationswebsite brauchst, musst du weder React lernen noch Webpack konfigurieren oder ein komplexes Theme pflegen. Mit installiertem Node.js 20+ kompiliert ein einziger Aufruf von `npx @docmd/core dev` in deinem Repository deine Markdown-Dateien sofort in eine lokale Dokumentationsseite mit Seitenleisten-Navigation, Dark Mode, Syntax-Highlighting und Offline-Volltextsuche.

## 1. Vorhandene Markdown-Dateien ohne Konfiguration in der Vorschau ansehen

Öffne ein Terminal in einem beliebigen Repository mit Markdown-Dateien (`docs/`, `content/` oder sogar `.md`-Dateien im Root) und führe aus:

```bash
npx @docmd/core dev
```

`docmd` durchsucht deinen Markdown-Ordner, liest Seitentitel aus dem Frontmatter oder aus `# H1`-Überschriften aus, baut eine verschachtelte Seitenleiste aus deiner Ordnerstruktur auf, indexiert jede Seite mit MiniSearch und öffnet `http://127.0.0.1:3000`. Jede Änderung an einer `.md`-Datei aktualisiert die Vorschau live.

## 2. Einen sauberen `docs/`-Ordner strukturieren

Du kannst dauerhaft ohne Konfiguration arbeiten oder ein Starter-Layout samt `docmd.config.json` anlegen, sobald du eigenes Branding oder eine feste Reihenfolge in der Seitenleiste möchtest:

```bash
npx @docmd/core init
```

Eine wartbare Starter-Struktur für Dokumentation braucht nur vier Dateien:

::: filetree "Starter-Docs-Repository"
my-project/
  docs/
    index.md # Überblick und Installation mit einem Befehl
    quick-start.md # Erstes funktionierendes Beispiel
    configuration.md # Optionen und Umgebungsvariablen
    troubleshooting.md # Häufige Fehler und Lösungen
  **docmd.config.json**
:::

Verwende kleingeschriebene Dateinamen mit Bindestrichen (`quick-start.md`), damit URLs gut lesbar bleiben (`/quick-start/`), und füge oben in jeder Seite einen kurzen `title` und eine `description` im YAML-Frontmatter hinzu:

````markdown "docs/quick-start.md"
---
title: "Quick Start"
description: "Install my-tool and run your first command in 60 seconds."
---

Install the package with npm and run the CLI:

```bash
npm install my-tool
npx my-tool start
```
````

## 3. Strukturierte UI-Blöcke ohne HTML hinzufügen

Standard-Markdown deckt Überschriften, Listen, Tabellen und Codeblöcke ab. Wenn eine Seite Hinweise, Paketmanager-Tabs oder Schritt-für-Schritt-Abläufe braucht, nutzt du die integrierten Container von `docmd` direkt in deinen `.md`-Dateien:

````markdown
::: callout tip "Node.js version"
This package requires Node.js 20 or newer.
::: /callout

::: code-group
```bash [npm]
npm install my-tool
```
```bash [pnpm]
pnpm add my-tool
```
:::
````

## 4. Statisches HTML erstellen und auf defekte Links prüfen

Wenn du bereit für die Veröffentlichung bist, kompiliere die Produktionsseite und starte die integrierte Diagnoseprüfung:

```bash
npx @docmd/core build
npx @docmd/core doctor
```

`docmd build` schreibt reines statisches HTML, CSS, minimales Vanilla-JS (~9 KB gzipped), einen Offline-Suchindex (`search-index.json`), `sitemap.xml`, `llms.txt` sowie ein Open Knowledge Format-Bundle (`okf/`) nach `./site/`. `docmd doctor` prüft vor dem Deployment auf defekte interne Links, fehlende Bilder, ungültige Konfigurationsschlüssel und statische Sicherheitsprobleme.

## 5. Überall deployen, wo statische Dateien ausgeliefert werden

Da `./site/` reine statische Dateien ohne Server-Runtime enthält, kannst du das Verzeichnis kostenlos auf GitHub Pages, Cloudflare Pages, Netlify oder Vercel deployen oder direkt hinter NGINX, Caddy oder Docker ausliefern:

- **Cloudflare Pages / Netlify / Vercel**: Setze den Build-Befehl auf `npx @docmd/core build` und das Ausgabeverzeichnis auf `site`.
- **GitHub Pages**: Nutze die offizielle [GitHub Action](../deployment/github-action.md), um bei jedem Push auf `main` automatisch zu veröffentlichen.

## Nächste Schritte

- Folge der vollständigen [Schnellstart-Anleitung](../getting-started/quick-start.md) und den [Zero-Config-Standards](../configuration/zero-config.md).
- Passe Farben und Typografie unter [Darstellung & Branding](../theming/index.md) an.
- Mache deine neuen Docs mit dem [MCP-Server](../reference/mcp-server.md) direkt in Cursor oder Claude Code verfügbar.
