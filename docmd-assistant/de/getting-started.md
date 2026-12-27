---
title: "Erste Schritte"
description: "Installiere docmd-assistant, wähle Direktmodus (aiplug 0.3.2) oder Cloud Relay, konfiguriere thinking und starte deinen ersten Streaming-Durchlauf."
---

Installiere `docmd-assistant` und starte in unter zwei Minuten deinen ersten dokumentationsgestützten KI-Dialog per direkter Anbieter-API oder Cloud Relay.

## Systemvoraussetzungen

::: callout info "Voraussetzungen"
- **Node.js 20.0.0+**
- Moderne Browser (Chrome, Firefox, Safari, Edge) für den Cloud-Relay-Einsatz im Client
- Lauffähig unter macOS, Linux und Windows
:::

## Installation

::: tabs
::: tab "npm" icon:package
```bash
npm install docmd-assistant
```
::: /tab

::: tab "pnpm" icon:zap
```bash
pnpm add docmd-assistant
```
::: /tab

::: tab "yarn" icon:box
```bash
yarn add docmd-assistant
```
::: /tab
::: /tabs

## Engine initialisieren

::: steps

### Schritt 1: Engine-Instanz erstellen

```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: 'Du bist ein technischer Dokumentationsassistent.'
});
```

### Schritt 2: Nachricht senden oder streamen

```typescript
const response = await assistant.sendMessageStream(
  'Wie konfiguriere ich die Suche?',
  {
    onStatus: (status) => console.log(`[status] ${status.text}`),
    onChunk: (delta) => process.stdout.write(delta),
    onFinish: (final) => console.log('\nVerbrauchte Tokens:', final.usage?.totalTokens)
  }
);
```

### Schritt 3: Antwort und Usage prüfen

`aiplug@0.3.2` bewahrt abschließende OpenAI-Streaming-Usage-Frames (`choices: []`), sodass `response.usage` vollständig verfügbar bleibt:

```typescript
console.log('Antwort:', response.message);
console.log('Verlaufslänge:', response.history.length);
console.log('Usage:', response.usage);
```

:::

## Verbindungsmodi

::: grids
    ::: grid
        ::: tile "Direktmodus (aiplug 0.3.2)" icon:"zap" badge:"Server / Lokal"
        Übergib `apiKey` (oder lokal `provider: 'ollama'`) für direkten Zugriff auf 434+ Anbieter inklusive OpenAI, Anthropic, Gemini, CoreWeave Serverless Inference (`coreweave`), Groq und DeepSeek.
        :::
    :::
    ::: grid
        ::: tile "Cloud-Relay-Modus" icon:"cloud" badge:"Statische Sites"
        Übergib `relayUrl` (`https://api.docmd.io/v1/ai/chat`) und deine `projectId` von [cloud.docmd.io](https://cloud.docmd.io), damit verschlüsselte API-Schlüssel niemals im Browser erscheinen.
        :::
    :::
:::

### CoreWeave Serverless Inference

Ab `v0.1.26` (`aiplug@0.3.2`) ist CoreWeave Serverless Inference direkt über `provider: 'coreweave'` nutzbar (die Aliase `wandb` und `weights-and-biases` bleiben voll abwärtskompatibel):

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'coreweave',
  model: 'meta-llama/Llama-3.3-70B-Instruct',
  apiKey: process.env.COREWEAVE_API_KEY
});
```

## Nächste Schritte

::: grids
    ::: grid
        ::: tile "Engine-Architektur" url:"./how-it-works.md" icon:"cpu" cta:"Weiterlesen"
        Multi-Turn-Tool-Schleife, Event-Bus und Relay-Protokoll.
        :::
    :::
    ::: grid
        ::: tile "Konfiguration" url:"./configuration.md" icon:"settings" cta:"Optionen prüfen"
        `thinking`-Steuerung, `fetchExternalUrls` und Lifecycle-Hooks.
        :::
    :::
    ::: grid
        ::: tile "Werkzeug-System" url:"./tools.md" icon:"wrench" cta:"Tools einrichten"
        Standard-Tools, SSRF-Schutz und eigene Tool-Handler.
        :::
    :::
:::
