---
title: "Engine-Architektur"
description: "Technischer Überblick über docmd-assistant: Multi-Turn-Tool-Schleife, aiplug 0.3.2 Streaming-Usage, Cloud-Relay-Payloads, Event-Bus und Sicherheitsgrenzen."
---

`docmd-assistant` trennt Gesprächszustand, System-Prompt-Aufbau, Multi-Provider-Transport, Tool-Orchestrierung und Sicherheitsbereinigung vollständig von der Benutzeroberfläche.

## Ablauf einer Gesprächsrunde

::: steps

### Schritt 1: Benutzernachricht aufnehmen

Die Eingabe wird im Verlauf gespeichert und über `'message'` ausgelöst. Schlägt die Runde fehl, rollt die Engine die ausstehende Nachricht atomar zurück.

### Schritt 2: Kontext und Hooks vorbereiten

System-Prompt, Verlauf (optional komprimiert über `compactHistory`), Tool-Schemas und `thinking` (`false` als Standard) werden gebündelt.

### Schritt 3: Transport-Routing

- **Direktmodus (`aiplug@0.3.2`)**: Nutzt `createLLMAdapter()` für 434+ offizielle Anbieter inklusive CoreWeave Serverless Inference (`coreweave`), bewahrt abschließende OpenAI-Streaming-Usage-Frames und setzt mehrzeilige SSE-`data:`-Blöcke sicher zusammen (1-MiB-Limit).
- **Cloud-Relay-Modus**: Sendet `projectId`, `thinking`, Seitenkontext (`pageUrl`, `pageTitle`) und Verlauf per POST an den Relay-Endpunkt.

### Schritt 4: Autonome Multi-Turn-Tool-Schleife

Bei Tool-Aufrufen (z. B. `search_documentation` und `read_documentation_page`) führt die Engine bis zu 6 Runden aus, meldet `'tool_call'` und `'tool_result'` und aktualisiert das Streaming über `onChunk(delta, { replace, turn, isFinal })`.

### Schritt 5: Bereinigung und Ausgabe

Markdown-Antworten werden bereinigt (mit Erhalt von Vier-Backtick-Codeblöcken und Token-Schwärzung in URLs), im Verlauf gespeichert und über `'message'` ausgegeben.

:::

## Event-Bus

| Event | Auslöser | Nutzdaten |
| :--- | :--- | :--- |
| `'message'` | Benutzer- oder Assistentennachricht hinzugefügt | `ChatMessage` |
| `'chunk'` | Streaming-Delta empfangen | `{ delta, meta }` |
| `'status'` | Statuswechsel (z. B. `Thinking...`) | `StreamStatus` |
| `'tool_call'` | Tool-Ausführung gestartet | `{ name, args, callId? }` |
| `'tool_result'` | Tool-Ergebnis vorliegend | `{ name, args, result, callId? }` |
| `'error'` | Provider-, Relay- oder Tool-Fehler | Fehlerobjekt |
| `'clear'` | Verlauf gelöscht | `null` |

## Sicherheitsgrenzen

- **Schlüsselisolation**: Im Cloud-Relay-Modus landen niemals API-Schlüssel im HTML- oder JS-Bundle; Bearer-Tokens und API-Key-Parameter werden aus geloggten URLs entfernt.
- **Same-Origin- und SSRF-Schutz**: `resolveSafeSameOriginUrl()` prüft Navigationsziele, protokollrelative URLs (`//host`) werden vor `customReader` gegen `window.location.origin` aufgelöst, und `isPrivateOrMetadataHost()` blockiert interne Netzwerke sowie Cloud-Metadata-Endpunkte.
