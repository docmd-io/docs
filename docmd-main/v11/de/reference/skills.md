---
title: "Agent-Skills"
description: "Installiere und synchronisiere offizielle docmd-Agent-Skills für Cursor, Claude Code, GitHub Copilot, Antigravity und Windsurf mit docmd skills."
type: reference
---

`docmd skills` (angetrieben von `@docmd/skills`) installiert kuratierte, versionsgenaue **Agent-Skills** (`SKILL.md`-Anweisungspakete) direkt in deinem Repository oder Benutzerverzeichnis, damit Coding-Agents präzise `docmd`-v0.11-Konfigurationen, Container, Plugins und Templates schreiben, ohne veraltete Syntax zu halluzinieren.

![Illustration zum Workflow mit MCP und Agent-Skills](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## Schnellinstallation

```bash
# Erkennt deinen IDE-Skills-Ordner automatisch und installiert das Kernpaket für Website-Autoren
npx @docmd/core skills install

# Global für alle deine Projekte installieren
npx @docmd/core skills install --global

# Alle Pakete installieren (Website-Erstellung, technisches Schreiben und Framework-Entwicklung)
npx @docmd/core skills install --all
```

Der eigenständige Befehl `npx docmd-skills` (`v2.0.0+`) delegiert mit identischen Unterbefehlen und Flags direkt an `@docmd/skills`.

## Enthaltene Skill-Pakete

| Paket | Flag / Filter | Zweck |
| :--- | :--- | :--- |
| **`docmd-skills`** *(Standard)* | `user` / `site` | Erstellen von `docmd.config.json`, Layouts, Containern (`/:::`), Cloud Relay, Workspaces und Deployments |
| **`docmd-writer`** | `writer` | Struktur technischer Dokumentationen, klarer redaktioneller Stil, TOC-Hierarchie und KI-lesbare Schreibmuster |
| **`docmd-dev`** | `--dev` / `dev` | Erweitern von `docmd` mit eigenen Plugins (`definePlugin`), Templates (`defineTemplate`) und Engine-Tasks |

## Automatisch erkannte Agent-Verzeichnisse

Wenn du `--target` weglässt, erkennt `docmd skills install` vorhandene Agent-Ordner automatisch:

- `.agents/skills`
- `.claude/skills`
- `.cursor/skills`
- `.github/skills`
- `.gemini/skills`
- `.windsurf/skills`

Mit `--target <path>` (Aliase: `-t`, `--dir`) kannst du das Zielverzeichnis explizit überschreiben.

## Unterbefehle und Flags

| Befehl | Beschreibung |
| :--- | :--- |
| `docmd skills install [dir]` | Ausgewählte Skill-Pakete im erkannten oder angegebenen Verzeichnis installieren |
| `docmd skills update` / `sync` | Installierte Skills an deine aktive `@docmd/core`-Version anpassen |
| `docmd skills status` | Anzeigen, welche Skill-Pakete und Versionen aktuell installiert sind |
| `docmd skills remove` / `uninstall` | Installierte `docmd`-Skill-Verzeichnisse sauber entfernen |

## Weiterführend

::: grids
    ::: grid
        ::: tile "MCP-Server" url:"./mcp-server.md" icon:"terminal" description:"Agent-Skills mit docmd mcp kombinieren, damit IDEs Live-Dokumentation durchsuchen und prüfen können." /:::
    :::
    ::: grid
        ::: tile "MCP- & Agent-Skills-Blog-Leitfaden" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"Praxis-Workflow zum Verbinden von Cursor und Claude mit deinem Dokumentations-Repository." /:::
    :::
:::
