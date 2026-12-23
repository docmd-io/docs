---
title: "CLI-Befehle"
description: "Vollständige Referenz aller 14 docmd-CLI-Befehle, globaler Optionen, Build-Cache-Flags, Diagnose-Tools und der Verwaltung von Agent-Skills."
type: reference
---

Führe `docmd` über `npx @docmd/core <command>` aus (oder direkt über `docmd <command>`, wenn es lokal oder global installiert ist). Alle 14 Befehle teilen sich einen einheitlichen Satz globaler Flags und erkennen `docmd.config.jsonc`, `docmd.config.json`, `docmd.config.ts` oder `docmd.config.js` automatisch.

## Befehlsübersicht

| Befehl | Zweck |
| :--- | :--- |
| `init` | Neues v0.11-Dokumentationsprojekt anlegen |
| `dev` | Lokalen Entwicklungsserver mit Hot-Reload starten |
| `build` | Statische Produktionsausgabe nach `./site/` kompilieren |
| `serve` | Einmalig bauen und per Produktions-HTTP-Server (+ optional `/mcp` & Actions) ausliefern |
| `live` | Browser-Live-Editor-Studio starten oder exportieren |
| `doctor` | Konfigurationen, Links, Engines, Plugins und statische Sicherheit (`lite-audit`) prüfen |
| `skills` | KI-Agent-Skills (`@docmd/skills`) installieren, aktualisieren, prüfen oder entfernen |
| `validate` | Markdown-Dateien, relative Links und `src`-Referenzen validieren |
| `migrate` | Von 20 Plattformen migrieren oder ältere Konfigurationen aktualisieren (`--upgrade`) |
| `deploy` | Hosting-Konfigurationen erzeugen (Cloudflare, GitHub Pages, Vercel, Netlify, Docker, NGINX, Caddy) |
| `add` / `remove` | Offizielle `@docmd/plugin-*`- und `@docmd/template-*`-Pakete installieren oder entfernen |
| `mcp` | Lokalen stdio-Server für das Model Context Protocol (MCP) starten |
| `stop` | Laufende Hintergrundprozesse von `docmd dev` oder `docmd serve` beenden |

## Globale Optionen

| Flag | Beschreibung |
| :--- | :--- |
| `-c, --config <path>` | Pfad zur Konfigurationsdatei (wird automatisch erkannt, wenn weggelassen) |
| `--cwd <dir>` | Befehl in einem bestimmten Arbeitsverzeichnis ausführen |
| `--strict` | Warnungen und Validierungsprobleme als Abbruchfehler behandeln |
| `-V, --verbose` | Ausführliche Diagnosemeldungen zu Build, Engine und Installer ausgeben |
| `--json` | Maschinenlesbare JSON-Ausgabe erzeugen (`doctor`, `validate`) |
| `-v, --version` | Aktive Version von `@docmd/core` ausgeben |
| `-h, --help` | Befehls-Hilfe anzeigen |

## Projekt initialisieren

```bash
npx @docmd/core init [-y | --yes] [--force]
```

Erstellt `docmd.config.json` (mit `$schema`, `template`, `theme` und Top-Level-`cloud`), `docs/index.md`, `.gitignore` und Skripte in `package.json`. Übergib `-y`, um alle Standardwerte ohne Rückfrage zu übernehmen, oder `--force`, um vorhandene Dateien zu überschreiben.

## Entwicklungsserver

```bash
npx @docmd/core dev [-p, --port 3000] [--host 127.0.0.1] [--no-open] [--strict]
```

Baut deine Website (oder deinen Workspace), überwacht Dateien für inkrementelle Rebuilds, öffnet eine Browser-Vorschau und weicht automatisch auf den nächsten freien Port aus, falls `3000` belegt ist.

## Produktions-Build

```bash
npx @docmd/core build [--offline] [--no-cache] [--force] [--strict]
```

Kompiliert optimiertes HTML, CSS, JS, Suchindizes, `llms.txt`, `sitemap.xml`, RSS-Feeds und OKF-Bundles nach `./site/`. Nutzt automatisch das inkrementelle `.docmd/`-Caching; übergib `--no-cache` oder `--force` für einen sauberen Komplett-Build, oder `--offline`, um lokale Mermaid-/Assets ohne externe CDN-Abrufe zu bündeln.

## Produktionsserver

```bash
npx @docmd/core serve [-p, --port 3000] [--host 127.0.0.1]
```

Baut einmalig für die Produktion und liefert statische Dateien samt `/healthz`, optionalen WebSocket-Plugin-Aktionen (`threads`) und optionalen HTTP-MCP-Endpunkten aus. Siehe [Produktionsserver](../deployment/docmd-serve.md).

## Live-Editor

```bash
npx @docmd/core live [--build-only]
```

Installiert `@docmd/live` bei Bedarf automatisch und startet den Browser-Live-Editor mit geteilter Ansicht. Übergib `--build-only`, um ein eigenständiges statisches Live-Editor-Bundle fürs Hosting zu erzeugen. Siehe [Live-Editor](./live-api.md).

## Doctor und Sicherheits-Audit

```bash
npx @docmd/core doctor [--fix] [--json]
```

Führt Workspace-bewusste Prüfungen für Konfigurationsschemas, interne Links, Überschriften-Anker, lokale Assets, Engines, Plugins sowie integrierte statische Sicherheits- und Datenschutzprüfungen über `lite-audit` durch. Siehe [Doctor & Sicherheits-Audit](./doctor.md).

## Agent-Skills

```bash
npx @docmd/core skills [install | update | status | remove] [--global] [--dev] [--all] [--target <dir>]
```

Installiert oder synchronisiert `@docmd/skills` (`docmd-skills`, `docmd-writer`, `docmd-dev`) in `.agents/skills`, `.cursor/skills`, `.claude/skills`, `.github/skills`, `.gemini/skills` oder `.windsurf/skills`. Siehe [Agent-Skills](./skills.md).

## Inhalte validieren

```bash
npx @docmd/core validate [--strict] [--json]
```

Prüft Markdown-Frontmatter, relative Links, Überschriften-Anker und `src`-Dateireferenzen in Containern, ohne einen vollständigen Website-Build auszuführen.

## Migrieren und aktualisieren

```bash
npx @docmd/core migrate [--auto | --from <platform> | --upgrade] [--dry-run]
```

Migriert Dokumentationen von 20 Plattformen (`--docusaurus`, `--mkdocs`, `--vitepress`, `--starlight`, `--mintlify`, `--gitbook`, `--nextra`, `--fumadocs` und 12 weiteren) oder aktualisiert ältere `docmd`-Konfigurationen (`--upgrade`). Siehe [Migrationsleitfaden](../migration/index.md).

## Deployment-Konfigurationen erzeugen

```bash
npx @docmd/core deploy [--cloudflare | --github-pages | --vercel | --netlify | --docker | --nginx | --caddy] [--force]
```

Erzeugt einsatzbereite Deployment-Manifeste, CI-Workflows (inklusive `.docmd`- und Semantik-Modell-Caches) und Edge-Weiterleitungen. Siehe [Deployer](../deployment/deployer.md).

## Plugins und Templates verwalten

```bash
npx @docmd/core add <name>
npx @docmd/core remove <name>
```

Installiert oder entfernt offizielle `@docmd/plugin-*`- und `@docmd/template-*`-Pakete und aktualisiert `docmd.config.json` automatisch.

## MCP-Server

```bash
npx @docmd/core mcp
```

Startet einen lokalen Model-Context-Protocol-Server über stdio, sodass IDEs und KI-Assistenten deine Dokumentation direkt durchsuchen, lesen und validieren können. Siehe [MCP-Server](./mcp-server.md).

## Hintergrundserver stoppen

```bash
npx @docmd/core stop [-p, --port <number>] [--force]
```

Beendet noch laufende `docmd dev`- oder `docmd serve`-Prozesse sauber.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Doctor & Sicherheits-Audit" url:"./doctor.md" icon:"shield-check" description:"Ausführlicher Leitfaden zu docmd-doctor-Prüfungen und lite-audit-Sicherheitsregeln." /:::
    :::
    ::: grid
        ::: tile "Agent-Skills" url:"./skills.md" icon:"bot" description:"Offizielle docmd-Skills für Cursor, Claude, Copilot und Antigravity installieren." /:::
    :::
    ::: grid
        ::: tile "Build- & Workspace-API" url:"../api/build.md" icon:"code-2" description:"docmd-Builds programmatisch aus Node.js-Skripten heraus starten." /:::
    :::
:::
