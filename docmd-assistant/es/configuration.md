---
title: "Configuración"
description: "Referencia completa de AssistantOptions para docmd-assistant: proveedores, control multi-proveedor de thinking, Cloud Relay, seguridad de URLs externas y hooks."
---

`docmd-assistant` se configura mediante el objeto `AssistantOptions` al instanciar `DocmdAssistantEngine`, y cualquier opción puede actualizarse dinámicamente con `updateOptions()` o por turno.

## Detalle de Parámetros

| Campo | Tipo | Predeterminado | Descripción |
| :--- | :--- | :--- | :--- |
| `provider` | `string` | Dinámico | ID de proveedor de `aiplug@0.3.2` (`'openai'`, `'anthropic'`, `'gemini'`, `'coreweave'`, `'deepseek'`, `'groq'`, `'minimax'`, `'ollama'`) |
| `model` | `string` | Dinámico | Identificador del modelo (ej. `'gpt-4o-mini'`, `'claude-3-5-haiku-20241022'`) |
| `apiKey` | `string` | `undefined` | Clave API para Modo Directo con `aiplug` |
| `baseURL` | `string` | `undefined` | URL base personalizada compatible con OpenAI |
| `relayUrl` | `string` | `undefined` | Endpoint Cloud Relay para sitios estáticos sin claves en cliente |
| `endpoint` | `string` | `'https://api.docmd.io/v1/ai/chat'` | Alias de `relayUrl` |
| `projectId` | `string` | `undefined` | Identificador de proyecto enviado a Cloud Relay |
| `systemPrompt` | `string` | Prompt integrado | Instrucciones base de identidad, búsqueda y citación |
| `history` | `ChatMessage[]` | `[]` | Historial inicial de conversación |
| `tools` | `AssistantTool[]` | `[]` | Herramientas registradas al iniciar |
| `temperature` | `number` | Predeterminado del proveedor | Temperatura de muestreo (`0.0` a `1.0`) |
| `maxTokens` | `number` | Predeterminado del proveedor | Máximo de tokens generados por turno |
| `thinking` | `boolean \| string` | `false` | Control multi-proveedor de razonamiento (`false`, `true`, `'none'`, `'minimal'`, `'low'`, `'medium'`, `'high'`) |
| `reasoning` | `boolean \| string` | `false` | Alias de `thinking` |
| `headers` | `Record<string, string>` | `{}` | Cabeceras HTTP personalizadas para solicitudes Relay |
| `contextWindow` | `number` | `0` (sin límite) | Máximo de caracteres de contexto documental por turno |
| `fetchExternalUrls` | `boolean` | `false` | Permite a `read_documentation_page` leer URLs HTTP/HTTPS públicas externas (con protección SSRF activa) |
| `formatToolResult` | `function` | `undefined` | Formatea o resume salidas de herramientas antes de inyectarlas |
| `compactHistory` | `function` | `undefined` | Compacta turnos anteriores antes de enviar la solicitud |
| `transformContext` | `function` | `undefined` | Transforma el contexto ensamblado antes del prompt final |
| `onPayload` | `function` | `undefined` | Inspecciona o modifica el payload saliente del Relay |

## Control Multi-Proveedor de `thinking`

Desde `v0.1.25`, `docmd-assistant` reenvía `thinking` (y su alias `reasoning`) tanto a `aiplug` como a Cloud Relay, desactivado por defecto (`false`) para mantener respuestas ágiles en consultas de documentación.

`aiplug@0.3.2` traduce de forma segura los valores explícitos al formato nativo de OpenAI (`reasoning_effort`), Anthropic (`thinking`), Google Gemini 2.5+ (`generationConfig.thinkingConfig`), DashScope/Qwen3 (`enable_thinking`), Ollama (`think`), MiniMax (`thinking`) y AWS Bedrock Converse.

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'o3-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: 'medium'
});
```

## Lectura de URLs Externas (`fetchExternalUrls`)

Desactivada por defecto (`false`). Incluso al activar `fetchExternalUrls: true`, se bloquean redes privadas RFC1918, loopback, CGNAT, link-local, metadatos en la nube (`169.254.169.254`) y rutas protocol-relative (`//host`).

## Integración en `docmd.config.json`

::: tabs
::: tab "Cloud Relay (Recomendado)" icon:cloud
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

::: tab "Servidor BYOK Propio" icon:server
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
