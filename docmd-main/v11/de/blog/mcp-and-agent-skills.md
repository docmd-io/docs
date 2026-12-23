---
title: "Deine Docs mit MCP und Agent Skills in Cursor und Claude einbinden"
description: "Kombiniere docmd mcp und docmd skills, damit Coding-Agenten Live-Dokumentation durchsuchen, Links prüfen und exaktes v0.11-Markdown ohne Halluzinationen schreiben."
layout: article
date: "2026-12-18"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["KI", "MCP", "Skills"]
cover: "/assets/images/blog/mcp-and-agent-skills.webp"
backLabel: "Zurück zum Blog"
---

KI-Coding-Agenten stolpern bei Dokumentations-Repositories aus zwei ganz konkreten Gründen: Sie raten veraltete Konfigurationssyntax aus ihrem Trainingsgedächtnis und durchsuchen Dutzende Markdown-Dateien blind per grep, ohne Routen oder Navigation zu verstehen. Die Kombination aus **`docmd skills`** und **`docmd mcp`** löst beide Probleme lokal und ganz ohne externe Dienste.

## Schritt 1: Versionsgenaue Agent Skills installieren

Führe `docmd skills install` in deinem Repository aus, um kuratierte `SKILL.md`-Anweisungspakete direkt im Skills-Verzeichnis deines Agenten abzulegen (`.cursor/skills`, `.claude/skills`, `.agents/skills`, `.github/skills`, `.gemini/skills` oder `.windsurf/skills`):

```bash
# Basis-Paket für das Erstellen von Dokumentationsseiten installieren
npx @docmd/core skills install

# Oder alle Pakete für Site-Authoring, technisches Schreiben sowie Plugin-/Template-Entwicklung zusammen installieren
npx @docmd/core skills install --all
```

Nach jedem Upgrade von `@docmd/core` führst du `npx @docmd/core skills update` aus, damit die Anweisungen für deinen Agenten immer exakt zum installierten Konfigurationsschema, zur Container-Syntax (`/:::`) und zu den CLI-Flags passen.

## Schritt 2: Den lokalen stdio-MCP-Server verbinden

Während Agent Skills deinem Assistenten beibringen, *wie* `docmd` funktioniert, stattet der integrierte Model-Context-Protocol-Server (`docmd mcp`) deine IDE mit Live-Werkzeugen zum Lesen und Validieren deines tatsächlichen Dokumentations-Workspaces aus.

Füge `docmd` zu den MCP-Einstellungen von Cursor, Claude Desktop oder Windsurf hinzu:

```json "mcp.json"
{
  "mcpServers": {
    "docmd": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your-docs-repo"
    }
  }
}
```

Dein Assistent kann nun den Suchindex deines Workspaces abfragen, Navigationsbäume prüfen, gezielt Seiten samt Frontmatter lesen und defekte Links validieren, bevor Änderungen committet werden.

## Was sich im Schreiballtag verändert

Wenn beides verbunden ist:

- Ein Prompt wie *„Erstelle eine neue API-Endpunkt-Seite im Reference-Layout mit einem POST-Badge“* erzeugt schon im ersten Durchlauf gültige `docmd.config.json`, `navigation.json` und kanonische `/:::`-Container-Syntax.
- Ein Prompt wie *„Prüfe, ob nach dem Umbenennen dieses Abschnitts interne Links kaputtgegangen sind“* führt eine strukturierte Validierung direkt über deinen Workspace-Graphen aus statt fragiler Regex-Suchen.
- Alles läuft lokal über stdio, ohne dass irgendetwas im Netzwerk freigegeben wird.

## Weiterführend

- [Agent-Skills-Referenz](../reference/skills.md)
- [MCP-Server-Referenz](../reference/mcp-server.md)
- [Doctor & Sicherheits-Audit](../reference/doctor.md)
