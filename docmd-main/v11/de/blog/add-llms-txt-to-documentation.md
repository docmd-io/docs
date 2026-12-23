---
title: "So fügst du llms.txt, OKF-Bundles und einen MCP-Server zu deiner Dokumentation hinzu"
description: "Warum herkömmliche HTML-Dokumentation KI-Assistenten ausbremst und wie docmd automatisch llms.txt, llms-full.txt, Open Knowledge Format-Graphen und einen lokalen MCP-Server erzeugt."
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["KI", "llms.txt", "MCP", "OKF"]
cover: "/assets/images/blog/add-llms-txt-to-documentation.webp"
backLabel: "Zurück zum Blog"
---

Entwicklerinnen und Entwickler entdecken und lernen Tools immer häufiger über Cursor, Claude Code, ChatGPT und Perplexity, noch bevor sie überhaupt auf einen Link in der Seitenleiste klicken. Wenn ein KI-Crawler oder Coding-Agent eine klassische SPA-Dokumentationsseite abruft, stößt er oft auf JavaScript-Shells, Navigations-Boilerplate und zerstückeltes HTML statt auf klaren technischen Text.

Drei offene Formate lösen dieses Problem sauber auf unterschiedlichen Ebenen: **`llms.txt`** für die Auffindbarkeit im Web, **Open Knowledge Format (OKF)** für strukturierte Konzeptgraphen und **MCP (Model Context Protocol)** für Live-Abfragen direkt aus der IDE. `docmd` bringt alle drei von Haus aus mit, ganz ohne zusätzliche Plugins.

## 1. Automatische `llms.txt`, `llms-full.txt` und `llms.json`

Jeder `docmd build` führt `@docmd/plugin-llms` automatisch aus und legt drei maschinenlesbare Dateien im Root deiner Website ab:

- `/llms.txt`: Kompakter Markdown-Index mit allen Seitentiteln, Beschreibungen und kanonischen URLs.
- `/llms-full.txt`: Vollständiger Markdown-Korpus in einer einzigen Datei zum Einfügen oder Streamen in Long-Context-LLMs.
- `/llms.json`: Typisiertes JSON-Manifest für automatisierte Ingestion-Pipelines.

Trage deine kanonische `url` in `docmd.config.json` ein, damit die generierten Links absolut sind:

```json "docmd.config.json"
{
  "title": "My Library Docs",
  "url": "https://docs.example.com"
}
```

`docmd` fügt außerdem automatisch `<link rel="alternate">`-Discovery-Tags in den `<head>`-Bereich jeder Seite ein.

## 2. Open Knowledge Format (`okf/`)-Bundles

`llms-full.txt` funktioniert hervorragend für kleinere Sites, doch mehrversionige oder 500 Seiten starke Dokumentations-Repositories sprengen praktische Prompt-Budgets. `@docmd/plugin-okf` (ebenfalls standardmäßig aktiviert) kompiliert deine Dokumentation in ein strukturiertes `site/okf/`-Wissensbundle mit `okf.yaml`-Metadaten, typisierten Konzeptdateien und expliziten Querverweisen zwischen Seiten, sodass RAG-Pipelines genau die benötigten Konzepte abrufen.

## 3. Lokale Live-Abfragen aus der IDE mit `docmd mcp`

Wenn Mitwirkende oder Nutzerinnen und Nutzer in Cursor, Claude Desktop oder Claude Code arbeiten, können sie deine lokale Dokumentation direkt über `stdio` JSON-RPC 2.0 abfragen, ohne Dateien kopieren zu müssen:

```json "claude_desktop_config.json"
{
  "mcpServers": {
    "my-docs": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your/docs"
    }
  }
}
```

Der integrierte MCP-Server stellt sechs gekapselte Tools bereit (`search_docs`, `list_docs`, `read_doc`, `get_config`, `validate_docs` und `get_llms_context`) und unterdrückt Terminal-Banner auf `stdout`, damit JSON-RPC-Streams sauber geparst werden.

## 4. Dokumentation schreiben, die KI-Agenten präzise abrufen

Die Dateien zu erzeugen ist nur die halbe Miete. Die Textstruktur entscheidet darüber, ob Agenten die richtige Antwort zitieren:

- **Direkt mit der Antwort beginnen:** Setze die konkrete Definition, die Voraussetzung und den wichtigsten Befehl in die ersten beiden Sätze unter jedem Seitentitel oder jeder `H2`-Überschrift.
- **Überschriften klar und beschreibend halten:** Vermeide Code-Fences oder kryptischen Jargon in Überschriften (`H2` und `H3` bilden sowohl das menschliche Inhaltsverzeichnis als auch die RAG-Chunk-Labels).
- **Standardwerte und Einschränkungen explizit nennen:** Gib exakte Defaults (`Node.js 20+`, standardmäßig `false`, `MIT-Lizenz`) statt vager Formulierungen an.
- **Mit Agent Skills kombinieren:** Führe `npx @docmd/core skills install` aus, um versionsgenaue `SKILL.md`-Anweisungen direkt in deinem IDE-Ordner abzulegen.

## Weiterführende Referenzen

- [LLM-Context-Plugin (`llms.txt`)](../plugins/llms.md)
- [OKF-Bundle-Plugin](../plugins/okf.md)
- [MCP-Server-Referenz](../reference/mcp-server.md)
- [Agent Skills](../reference/skills.md)
