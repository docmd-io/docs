---
title: "MCP-Server"
description: "Stelle deine Markdown-Dokumentation über das Model Context Protocol mit npx @docmd/core mcp für Cursor, Claude Desktop, Claude Code, Windsurf und Copilot bereit."
---

Führe `npx @docmd/core mcp` in einem beliebigen `docmd`-Projekt aus, um deine Markdown-Dokumentation über `stdio` JSON-RPC 2.0 direkt für Cursor, Claude Desktop, Claude Code, Windsurf und andere MCP-kompatible Coding-Agents bereitzustellen. Agents können lokal und ohne zusätzliches Server-Setup die Dokumentation durchsuchen, Dateien auflisten, rohes Markdown lesen, defekte Links prüfen und gebündelten `llms-full.txt`-Kontext abrufen. Deployte Websites können dieselben Tools über [`docmd serve`](../deployment/docmd-serve#mcp-over-http) auch per HTTP bereitstellen.

## Start & Konfiguration

```bash
docmd mcp
```

### Integration in Claude Desktop

Füge folgenden Eintrag in deine `claude_desktop_config.json` ein:

```json "claude_desktop_config.json"
{
  "mcpServers": {
    "docmd": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your/docs/project"
    }
  }
}
```

### Cursor- & IDE-Einstellungen

Konfiguriere den Eintrag in den MCP-Einstellungen deines Editors:

```json "mcp_settings.json"
{
  "command": "npx @docmd/core mcp",
  "transport": "stdio"
}
```

## Verfügbare Tool-Handler

Der MCP-Server stellt folgende zentrale Tool-Handler bereit:

| Tool | Technischer Zweck |
| :--- | :--- |
| **`search_docs`** | Führt Volltext-Suchanfragen über alle Markdown-Quelldateien aus. Liefert Dateipfade und passende Zeilennummern zurück. Beachtet `config.exclude`: Ausgeschlossene Dateien tauchen nie in den Ergebnissen auf. |
| **`list_docs`** | Listet relative Markdown-Dateipfade im Workspace auf (optional eingegrenzt auf Unterverzeichnisse). Beachtet `config.exclude`. |
| **`read_doc`** | Liest den rohen Markdown-Quellinhalt für angegebene Dateipfade. Der Zugriff ist streng auf das Projektverzeichnis begrenzt. |
| **`get_config`** | Zeigt die aufgelösten Konfigurationsparameter (`docmd.config.json`) an. Sensible Schlüssel (API-Tokens, geheime IDs) werden automatisch geschwärzt. |
| **`validate_docs`** | Führt Link-Validierungen über alle Markdown-Quellen aus. Liefert Berichte zu defekten Links samt Fundstellen. Beachtet `config.exclude`. |
| **`get_llms_context`** | Ruft den gebündelten `llms-full.txt`-Kontext ab, optimiert für die Übergabe an LLM-Prompts. |

## MCP über HTTP

[`docmd serve`](../deployment/docmd-serve#mcp-over-http) kann diese Tools unter `POST /mcp` auf dem Produktionsserver bereitstellen. Standardmäßig ist diese Funktion ausgeschaltet:

```json "docmd.config.json"
{
  "serve": {
    "mcp": { "enabled": true, "origins": [] }
  }
}
```

Über HTTP arbeiten die Tools ausschließlich lesend: `get_llms_context` liefert die `llms-full.txt` der ausgelieferten Website zurück, statt sie neu zu bauen. Anfragen mit einem `Origin`-Header müssen zu `serve.mcp.origins` passen; Anfragen ohne `Origin`-Header (MCP-Clients außerhalb des Browsers) werden akzeptiert. Der Endpunkt ist zustandslos: eine JSON-Antwort pro Anfrage, ohne Sessions.

```bash
claude mcp add --transport http docmd https://docs.example.com/mcp
```

## Details zur Protokollkonformität

`docmd` unterstützt die reguläre MCP-Spezifikation:

* **Transportmechanismus**: `stdio` (JSON-RPC-2.0-Nachrichten über Standard-I/O); zustandsloses HTTP unter `docmd serve`.
* **Protokollierung**: Diagnosemeldungen werden separat über `stderr` ausgegeben.
* **Lebenszyklus**: `initialize` : `notifications/initialized` : Tool-Aufrufe.
* **Fähigkeiten**: Stellt `tools`, `resources` und `prompts` bereit.

## Sicherheitskontrollen

* **Lokale Prozess-Sandbox**: `docmd mcp` läuft ausschließlich als Kindprozess, ohne externe Netzwerkports zu öffnen. Über HTTP ist der Endpunkt Opt-in, schreibgeschützt und hat keine eigene Authentifizierung: Schütze ihn mit deinem Reverse Proxy, wenn deine Dokumentation privat ist.
* **Pfadgrenzen-Prüfung**: Datei-Ein-/Ausgabe bleibt auf das Projektverzeichnis beschränkt, und `read_doc` liefert nur Markdown innerhalb des Quellordners zurück.
* **Durchsetzung von `config.exclude`**: `search_docs`, `list_docs` und `validate_docs` beachten die `config.exclude`-Glob-Muster deiner Konfiguration. Dateien und Verzeichnisse, die vom Website-Build ausgeschlossen sind, fehlen ebenso in den MCP-Ergebnissen. So sehen KI-Agents nur Dokumentation, die bewusst veröffentlicht wird.

::: callout tip "Wann MCP und wann llms.txt nutzen?" icon:zap
Nutze **MCP**, wenn KI-Agents beim Programmieren interaktiv Dateien durchsuchen oder Links prüfen sollen. Nutze **`llms-full.txt`**, wenn du den gesamten Website-Kontext in einem einzigen Prompt mitgeben möchtest.
:::
