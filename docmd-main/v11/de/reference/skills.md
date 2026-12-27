---
title: "Agent-Skills"
description: "Lade offizielle docmd-Agent-Skills und starte Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, Windsurf oder Antigravity mit einem Befehl."
type: guide
---

Installiere offizielle `docmd`-**Agent-Skills** (`SKILL.md`-Anweisungspakete) und starte deinen KI-Coding-Agent mit einem Befehl über `npx docmd-skills` (funktioniert eigenständig, auch bevor `@docmd/core` installiert ist) oder `npx @docmd/core`.

![Illustration zum Workflow mit MCP und Agent-Skills](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## Einen Agent mit einem Befehl starten

Führe `npx docmd-skills` mit dem Flag deines Agents aus, um `docmd`-Skills direkt im Verzeichnis dieses Agents zu installieren und ihn sofort zu starten:

```bash
# docmd-Skills installieren und deinen Coding-Agent starten
npx docmd-skills --claude

# Mit deiner eigenen Startaufgabe starten
npx docmd-skills --claude "Richte docmd-Dokumentation für dieses Repository ein"

# Eine leere Sitzung ohne Start-Prompt öffnen
npx docmd-skills --claude --raw
```

Vordefinierte Agent-Flags (funktionieren sowohl mit `npx docmd-skills` als auch mit `npx @docmd/core`):

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

| Flag | Agent | Zielverzeichnis für Skills | Verhalten |
| :--- | :--- | :--- | :--- |
| `--claude` | Claude Code | `.claude/skills` | Installiert Skills und startet `claude` |
| `--codex` | OpenAI Codex CLI | `.agents/skills` | Installiert Skills und startet `codex` |
| `--gemini` | Gemini CLI | `.gemini/skills` | Installiert Skills und startet `gemini` |
| `--opencode` | OpenCode | `.agents/skills` | Installiert Skills und startet `opencode` |
| `--copilot` | GitHub Copilot | `.github/skills` | Installiert Skills und startet `copilot` |
| `--cursor` | Cursor | `.cursor/skills` | Installiert Skills einsatzbereit für Cursor |
| `--windsurf` | Windsurf | `.windsurf/skills` | Installiert Skills einsatzbereit für Windsurf |
| `--antigravity` | Antigravity | `.agents/skills` | Installiert Skills einsatzbereit für Antigravity |

Übergib `--no-launch` (oder `--install-only`) zusammen mit einem beliebigen Terminal-Agent-Flag, um Skills zu installieren, ohne die CLI zu starten.

## Einen anderen KI-Agent verwenden

Wenn dein Coding-Agent oben nicht aufgeführt ist, folgt `docmd-skills` dem offenen **Agent-Skills**-Standard (`.agents/skills`) und unterstützt jedes beliebige Zielverzeichnis:

```bash
# Vorhandene Agent-Ordner automatisch erkennen oder in .agents/skills installieren
npx docmd-skills

# In ein beliebiges eigenes Agent-Skills-Verzeichnis installieren
npx docmd-skills ./path/to/your-agent/skills

# Global für alle Repositories installieren
npx docmd-skills install --global
```

Du kannst außerdem jede MCP-kompatible IDE über `npx @docmd/core mcp` (`docmd://skills/*`) direkt mit Live-`docmd`-Skills und Dokumentation verbinden.

## Enthaltene Skill-Pakete

| Paket | Flag / Filter | Zweck |
| :--- | :--- | :--- |
| **`docmd-skills`** *(Standard)* | `user` / `site` | Installieren von `docmd`, Erstellen von `docmd.config.json`, Layouts, Containern (`/:::`), Cloud Relay, Workspaces und Deployments |
| **`docmd-writer`** *(Standard)* | `writer` | Struktur von Dokumentationen, klarer Schreibstil, TOC-Hierarchie und KI-lesbare Schreibmuster |
| **`docmd-dev`** | `--dev` / `dev` | Erweitern von `docmd` mit eigenen Plugins (`definePlugin`), Templates (`defineTemplate`) und Engine-Tasks |

## Befehle und Flags

| Befehl | Beschreibung |
| :--- | :--- |
| `npx docmd-skills --<agent> [prompt]` | Skills für diesen Agent installieren und ihn starten (optional mit eigener Startaufgabe) |
| `npx docmd-skills --<agent> --raw` | Skills installieren und eine leere interaktive Sitzung öffnen |
| `npx docmd-skills --<agent> --no-launch` | Skills für diesen Agent installieren, ohne dessen CLI zu starten |
| `npx docmd-skills install [dir]` | Lokale Agent-Verzeichnisse automatisch erkennen oder in `[dir]` installieren |
| `npx docmd-skills install --global` | In globale Agent-Verzeichnisse im Benutzerordner installieren (`~/.claude`, `~/.agents` usw.) |
| `npx docmd-skills install --all` | Alle drei Pakete installieren (`docmd-skills`, `docmd-writer`, `docmd-dev`) |
| `npx docmd-skills status` | Erkannte Agent-Verzeichnisse und installierte Skill-Versionen anzeigen |
| `npx docmd-skills remove [dir]` | Installierte `docmd`-Skill-Verzeichnisse sauber entfernen |

Alle oben genannten Befehle funktionieren auch über `npx @docmd/core skills ...` oder die Kurzform auf oberster Ebene `npx @docmd/core --claude` / `--codex` / `--gemini`.

## Weiterführend

::: grids
    ::: grid
        ::: tile "MCP-Server" url:"./mcp-server.md" icon:"terminal" description:"Agent-Skills mit docmd mcp kombinieren, damit IDEs Live-Dokumentation durchsuchen und prüfen können." /:::
    :::
    ::: grid
        ::: tile "MCP- & Agent-Skills-Blog-Leitfaden" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"Praxis-Workflow zum Verbinden von Cursor und Claude mit deinem Dokumentations-Repository." /:::
    :::
:::
