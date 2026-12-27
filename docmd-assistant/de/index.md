---
title: "docmd-assistant"
description: "Headless-RAG-KI-Assistenten-Engine mit aiplug 0.3.2, anbieterübergreifender Thinking-Steuerung, erweiterbaren Tools, SSRF-Schutz und Cloud Relay."
---

`docmd-assistant` ist eine UI-unabhängige Headless-RAG-Assistenten-Engine für Dokumentationsseiten, Webanwendungen und Entwicklerplattformen. Angetrieben von der `aiplug@0.3.2`-Multi-Provider-Laufzeit (434+ offizielle Cloud- und lokale Anbieter wie OpenAI, Anthropic, Gemini, CoreWeave Serverless Inference, Groq, DeepSeek und Ollama) verwaltet sie Gesprächsverläufe, Streaming-Tool-Aufrufe, Thinking-Steuerung und sichere Relay-Routen ohne Bindung an ein bestimmtes Frontend-Framework.

::: callout info "Reine Headless-Engine"
`docmd-assistant` enthält keine UI-Komponenten und keine Framework-Abhängigkeiten. Sie übernimmt Gesprächslogik, Token-Streaming, Tool-Ausführung und Sicherheitsprüfungen, während die Oberfläche frei wählbar bleibt.
:::

## Zentrale Funktionen

::: grids
    ::: grid
        ::: tile "434+ offizielle Anbieter (aiplug 0.3.2)" icon:"cpu" badge:"Multi-Provider"
        Direkte Anbindung an OpenAI, Anthropic, Google Gemini, CoreWeave Serverless Inference (`coreweave`), Groq, DeepSeek, MiniMax, Bedrock und Ollama mit vollständiger OpenAI-Streaming-Usage-Erfassung und mehrzeiligem SSE-Parsing.
        :::
    :::
    ::: grid
        ::: tile "Anbieterübergreifende Thinking-Steuerung" icon:"brain" badge:"Schneller Standard"
        Steuere Reasoning-Aufwand einheitlich über `thinking: false | true | 'none' | 'minimal' | 'low' | 'medium' | 'high'`. Standardmäßig `false` für schnelle Dokumentationsantworten.
        :::
    :::
    ::: grid
        ::: tile "Gehärtete Tool-Ausführung" icon:"shield-check" badge:"Sicher"
        Standard-Tools erzwingen Same-Origin-Navigation, verhindern protokollrelative (`//host`) Bypässe, blockieren Loopback-/RFC1918-/Metadata-SSRF-Ziele und entfernen Bearer-Tokens aus geloggten URLs.
        :::
    :::
    ::: grid
        ::: tile "Direkt- & Cloud-Relay-Modus" icon:"cloud" badge:"Flexibel"
        Läuft im **Direktmodus** mit serverseitigen oder lokalen Schlüsseln oder im **Cloud-Relay-Modus** (`cloud.docmd.io`), sodass verschlüsselte BYOK-Schlüssel niemals im Browser landen.
        :::
    :::
:::

## Schnellstart

::: tabs
::: tab "Direktmodus (aiplug)" icon:zap
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: 'Du bist ein technischer Dokumentationsassistent.'
});

const res = await assistant.sendMessage('Wie konfiguriere ich die semantische Suche?');
console.log(res.message);
```
::: /tab

::: tab "Cloud-Relay-Modus" icon:cloud
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  relayUrl: 'https://api.docmd.io/v1/ai/chat',
  projectId: 'docmd_your_project_id',
  thinking: false
});

const res = await assistant.sendMessage('Welcher Standardport wird verwendet?');
console.log(res.message);
```
::: /tab

::: tab "docmd-Konfiguration" icon:puzzle
Aktiviere den integrierten Assistenten in `docmd.config.json`:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false
    }
  }
}
```
::: /tab
::: /tabs

## Dokumentationsseiten

::: grids
    ::: grid
        ::: tile "Erste Schritte" url:"./getting-started.md" icon:"rocket" cta:"Loslegen"
        Installation, Direkt- oder Cloud-Relay-Modus und erstes Streaming.
        :::
    :::
    ::: grid
        ::: tile "Engine-Architektur" url:"./how-it-works.md" icon:"cpu" cta:"Architektur lesen"
        Multi-Turn-Tool-Schleife, Event-Bus, Relay-Payloads und Rollback-Schutz.
        :::
    :::
    ::: grid
        ::: tile "Konfiguration" url:"./configuration.md" icon:"settings" cta:"Optionen ansehen"
        Vollständiges `AssistantOptions`-Schema, `thinking`, `fetchExternalUrls` und Lifecycle-Hooks.
        :::
    :::
    ::: grid
        ::: tile "Werkzeug-System & API" url:"./tools.md" icon:"wrench" cta:"Tools bauen"
        Standard-Dokumentations-Tools, SSRF-Schutz und [Programmierbare API](api).
        :::
    :::
:::
