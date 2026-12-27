---
title: "Konfiguration"
description: "Vollständige AssistantOptions-Referenz für docmd-assistant: Anbieter, anbieterübergreifende thinking-Steuerung, Cloud Relay, externe URL-Sicherheit und Lifecycle-Hooks."
---

`docmd-assistant` wird über das `AssistantOptions`-Objekt konfiguriert und lässt sich jederzeit per `updateOptions()` oder pro Anfrage dynamisch anpassen.

## Parameterübersicht

| Feld | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `provider` | `string` | Dynamisch | Zielanbieter in `aiplug@0.3.2` (z. B. `'openai'`, `'anthropic'`, `'gemini'`, `'coreweave'`, `'deepseek'`, `'groq'`, `'minimax'`, `'ollama'`) |
| `model` | `string` | Dynamisch | Modell-ID (z. B. `'gpt-4o-mini'`, `'claude-3-5-haiku-20241022'`) |
| `apiKey` | `string` | `undefined` | API-Schlüssel für den Direktmodus über `aiplug` |
| `baseURL` | `string` | `undefined` | Eigene OpenAI-kompatible Gateway-URL |
| `relayUrl` | `string` | `undefined` | Cloud-Relay-Endpunkt für schlüssellose Browser-Anfragen |
| `endpoint` | `string` | `'https://api.docmd.io/v1/ai/chat'` | Alias für `relayUrl` |
| `projectId` | `string` | `undefined` | Projekt-ID für Cloud Relay |
| `systemPrompt` | `string` | Standard-Prompt | Systemanweisungen für Stil, Suche und Zitate |
| `history` | `ChatMessage[]` | `[]` | Vorbelegter Gesprächsverlauf |
| `tools` | `AssistantTool[]` | `[]` | Bei der Initialisierung registrierte Tools |
| `temperature` | `number` | Anbieter-Standard | Sampling-Temperatur (`0.0` bis `1.0`) |
| `maxTokens` | `number` | Anbieter-Standard | Maximale Antwortlänge in Tokens |
| `thinking` | `boolean \| string` | `false` | Anbieterübergreifende Thinking-Steuerung (`false`, `true`, `'none'`, `'minimal'`, `'low'`, `'medium'`, `'high'`) |
| `reasoning` | `boolean \| string` | `false` | Alias für `thinking` |
| `headers` | `Record<string, string>` | `{}` | Zusätzliche HTTP-Header für Relay-Anfragen |
| `contextWindow` | `number` | `0` (unbegrenzt) | Maximale Zeichenzahl abgerufener Kontexte pro Runde |
| `fetchExternalUrls` | `boolean` | `false` | Erlaubt `read_documentation_page` das Abrufen öffentlicher externer HTTP/HTTPS-URLs (mit aktivem SSRF-Schutz) |
| `formatToolResult` | `function` | `undefined` | Formatiert oder kürzt Tool-Ergebnisse vor dem Kontext-Eintrag |
| `compactHistory` | `function` | `undefined` | Komprimiert ältere Gesprächsrunden vor dem Versand |
| `transformContext` | `function` | `undefined` | Transformiert den gesammelten Kontext vor dem Prompt-Aufbau |
| `onPayload` | `function` | `undefined` | Inspiziert oder modifiziert das ausgehende Relay-Payload |

## Anbieterübergreifende Thinking-Steuerung

Seit `v0.1.25` leitet `docmd-assistant` die Option `thinking` (sowie den Alias `reasoning`) direkt an `aiplug` und Cloud Relay weiter. Standardmäßig ist `thinking: false`, sodass Antworten schnell ohne versteckte Reasoning-Tokens erscheinen.

`aiplug@0.3.2` übersetzt explizite Werte sicher in das jeweilige Anbieterformat für OpenAI (`reasoning_effort`), Anthropic (`thinking`), Google Gemini 2.5+ (`generationConfig.thinkingConfig`), DashScope/Qwen3 (`enable_thinking`), Ollama (`think`), MiniMax (`thinking`) und AWS Bedrock Converse.

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'o3-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: 'medium'
});
```

## Externe URLs (`fetchExternalUrls`)

Standardmäßig (`false`) liest `read_documentation_page` ausschließlich Same-Origin-Seiten. Mit `fetchExternalUrls: true` sind öffentliche HTTP/HTTPS-URLs zulässig, während Loopback-, RFC1918-, CGNAT-, Cloud-Metadata-Adressen (`169.254.169.254`) und protokollrelative Bypässe (`//host`) weiterhin blockiert bleiben.

## Integration in `docmd.config.json`

::: tabs
::: tab "Cloud Relay (Empfohlen)" icon:cloud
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

::: tab "Self-Hosted BYOK" icon:server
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
::: /tab
::: /tabs
