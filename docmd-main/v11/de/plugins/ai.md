---
title: "KI-Assistent-Plugin"
description: "Konfiguriere den optionalen RAG-Dokumentationsassistenten über Top-Level-cloud (Cloud Relay) oder selbst gehostete BYOK-Endpunkte inklusive Thinking-Modus-Steuerung."
type: plugin
---

::: tag "Integriert (Opt-in)" color:"info" /::: `@docmd/plugin-ai` (angetrieben von [`docmd-assistant`](/assistant/) und [`aiplug`](/aiplug/)) erweitert deine Dokumentation um einen faktenbasierten Retrieval-Augmented-Generation-Chat-Assistenten (RAG). Solange das Plugin nicht über Top-Level-`cloud` oder `plugins.ai` konfiguriert ist, erzeugt es keinerlei Client-Assets.

## Schnelleinrichtung

### Statische Websites über Cloud Relay (Empfohlen)

Konfiguriere auf oberster Ebene `cloud` in `docmd.config.json` mit deiner Projekt-ID aus [cloud.docmd.io](https://cloud.docmd.io):

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

Im [Cloud-Relay-Leitfaden](../configuration/cloud.md) erfährst du, wie du ein Projekt anlegst, erlaubte Origins einschränkst und verschlüsselte BYOK-Schlüssel speicherst.

### Selbst gehosteter Server (BYOK-Umgebungsvariablen)

Wenn du mit `docmd serve` oder Node.js/Docker hostest, gib deinen Anbieter und dein Modell unter `plugins.ai` an und übergib deinen API-Schlüssel über Server-Umgebungsvariablen (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` oder `AI_API_KEY`):

```json "docmd.config.json"
{
  "plugins": {
    "ai": {
      "assistant": true,
      "provider": "openai",
      "model": "gpt-4o-mini",
      "thinking": false
    }
  }
}
```

## Optionsreferenz

Alle unten aufgeführten Optionen funktionieren sowohl unter `cloud.assistant` (als Objekt übergeben) als auch unter `plugins.ai`:

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `enabled` / `assistant` | `boolean` | `false` | Aktiviert den Client und die Oberfläche des KI-Assistenten. |
| `projectId` | `string` | `""` | Cloud-Relay-Projekt-ID (vorzugsweise Top-Level-`cloud.projectId` verwenden). |
| `endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | Chat-API-URL (wird automatisch gesetzt, wenn `projectId` vorhanden ist). |
| `thinking` | `boolean \| string` | `false` | Steuert Reasoning-/Thinking-Tokens (`false`, `true`, `"none"`, `"minimal"`, `"low"`, `"medium"`, `"high"`; Alias: `reasoning`). Standardmäßig deaktiviert für schnelle Antworten. |
| `provider` | `string` | `"openai"` | Selbst gehostete `aiplug`-Anbieter-ID (`openai`, `anthropic`, `gemini`, `groq`, `deepseek`, `ollama` usw.). |
| `model` | `string` | Anbieter-Standard | Kennung des Zielmodells. |
| `position` | `string` | `"bottom-center"` | Position des schwebenden Auslösers in Templates ohne TOC-Dock (`"bottom-center"`, `"bottom-right"`, `"bottom-left"`). |
| `greeting` | `string` | Standard-Begrüßung | Erste Willkommenszeile im Chat-Popover. |
| `placeholder` | `string` | Standard-Platzhalter | Platzhaltertext im Eingabefeld. |
| `suggestions` | `string[]` | `[]` | Vorschlags-Chips für Einstiegsfragen vor der ersten Nachricht. |
| `systemPrompt` | `string` | Integrierter Prompt | Eigene Anweisungen, die an den faktenbasierten System-Prompt angehängt werden. |
| `contextLimit` | `number` | `5` | Maximale Anzahl an Suchabschnitten pro Anfrage. |
| `captcha` | `boolean` | `true` | Aktiviert einen schlanken Proof-of-Work-Bot-Schutz vor dem Absenden von Anfragen. |
| `rateLimit` | `object` | `{ maxRequests: 10, windowMs: 60000 }` | Sliding-Window-Ratenlimit pro Client. |
| `fetchExternalUrls` | `boolean` | `false` | Erlaubt das Abrufen externer HTTP/HTTPS-Dokumentationslinks (Alias: `allowExternalUrls`; wird bei Cloud Relay durch die Projektrichtlinie gesteuert). |
| `messageActions` | `boolean` | `false` | Zeigt Kopieren-/Wiederholen-Aktionen an den Antworten des Assistenten an. |

## Retrieval-Pipeline und Verlaufskomprimierung

1. **Gezielte Suche**: Führt eine einzelne `search_documentation`-Abfrage gegen deinen lokalen Suchindex aus.
2. **Maßgeblicher Seitenabruf**: Liest die höchstbewertete Seite per `read_documentation_page` und prüft, ob Links existieren, bevor URLs zitiert werden.
3. **Komprimierung im Hintergrund**: Gespräche mit mehr als sechs Runden fassen frühere Nachrichten zu kompakten Faktenzusammenfassungen zusammen, damit Anfragen schnell und innerhalb der Payload-Grenzen bleiben.

## Sicherheit und Trennung von Zugangsdaten

Anbieter-API-Schlüssel werden niemals in statisches HTML oder Client-JavaScript-Bundles eingebettet. Zugangsdaten liegen ausschließlich verschlüsselt in Cloud Relay oder in serverseitigen Umgebungsvariablen deiner selbst gehosteten Runtime.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Cloud-Relay-Konfiguration" url:"../configuration/cloud.md" icon:"cloud" description:"Statische Websites ganz ohne eigene Backend-Infrastruktur anbinden." /:::
    :::
    ::: grid
        ::: tile "docmd-assistant-Bibliothek" url:"/assistant/" icon:"bot" description:"Eigenständige Assistenten-Runtime, Tool-Protokoll und Anbieter-Adapter." /:::
    :::
    ::: grid
        ::: tile "aiplug-Bibliothek" url:"/aiplug/" icon:"plug" description:"Alle über 434 offiziellen von docmd unterstützten KI-Anbieter durchsuchen." /:::
    :::
:::
