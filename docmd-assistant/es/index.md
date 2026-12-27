---
title: "docmd-assistant"
description: "Motor headless de asistente IA RAG impulsado por aiplug 0.3.2 con control multi-proveedor de thinking, herramientas extensibles, guardias SSRF y soporte Cloud Relay."
---

`docmd-assistant` es un motor headless de asistente IA RAG independiente de la interfaz para sitios de documentación, aplicaciones web y plataformas para desarrolladores. Impulsado por `aiplug@0.3.2` (más de 434 proveedores oficiales en la nube y locales, incluidos OpenAI, Anthropic, Gemini, CoreWeave Serverless Inference, Groq, DeepSeek y Ollama), gestiona historial, llamadas a herramientas en streaming, control de `thinking` y enrutamiento seguro mediante Cloud Relay sin imponer ningún framework visual.

::: callout info "Motor Headless Puro"
`docmd-assistant` no incluye componentes de interfaz ni dependencias de frameworks. Ejecuta turnos conversacionales, streaming, herramientas y guardias de seguridad, dejando el renderizado a tu propia interfaz o a `@docmd/plugin-ai`.
:::

## Características Principales

::: grids
    ::: grid
        ::: tile "434+ Proveedores Oficiales (aiplug 0.3.2)" icon:"cpu" badge:"Multi-Proveedor"
        Conecta directamente con OpenAI, Anthropic, Google Gemini, CoreWeave Serverless Inference (`coreweave`), Groq, DeepSeek, MiniMax, Bedrock y Ollama, conservando los frames de uso en streaming de OpenAI y eventos SSE multilínea.
        :::
    :::
    ::: grid
        ::: tile "Control Multi-Proveedor de Thinking" icon:"brain" badge:"Rápido por Defecto"
        Controla la profundidad de razonamiento de forma uniforme con `thinking: false | true | 'none' | 'minimal' | 'low' | 'medium' | 'high'`. Desactivado por defecto (`false`) para respuestas rápidas.
        :::
    :::
    ::: grid
        ::: tile "Ejecución de Herramientas Endurecida" icon:"shield-check" badge:"Seguro"
        Las herramientas estándar imponen navegación same-origin, bloquean omisiones protocol-relative (`//host`), rechazan hosts SSRF internos/loopback/metadata y ocultan tokens Bearer en URLs registradas.
        :::
    :::
    ::: grid
        ::: tile "Modo Directo y Cloud Relay" icon:"cloud" badge:"Flexible"
        Funciona en **Modo Directo** con claves del servidor o modelos locales, o en **Modo Cloud Relay** (`cloud.docmd.io`) para mantener claves BYOK cifradas fuera del navegador.
        :::
    :::
:::

## Inicio Rápido

::: tabs
::: tab "Modo Directo (aiplug)" icon:zap
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: 'Eres un asistente técnico de documentación.'
});

const res = await assistant.sendMessage('¿Cómo configuro la búsqueda semántica?');
console.log(res.message);
```
::: /tab

::: tab "Modo Cloud Relay" icon:cloud
```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  relayUrl: 'https://api.docmd.io/v1/ai/chat',
  projectId: 'docmd_your_project_id',
  thinking: false
});

const res = await assistant.sendMessage('¿Cuál es el puerto predeterminado?');
console.log(res.message);
```
::: /tab

::: tab "Configuración docmd" icon:puzzle
Activa el asistente integrado en `docmd.config.json`:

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

## Páginas de Documentación

::: grids
    ::: grid
        ::: tile "Primeros Pasos" url:"./getting-started.md" icon:"rocket" cta:"Empezar"
        Instalación, Modo Directo o Cloud Relay y primer turno en streaming.
        :::
    :::
    ::: grid
        ::: tile "Arquitectura del Motor" url:"./how-it-works.md" icon:"cpu" cta:"Ver arquitectura"
        Bucle multi-turno de herramientas, bus de eventos, Relay y reversión atómica.
        :::
    :::
    ::: grid
        ::: tile "Configuración" url:"./configuration.md" icon:"settings" cta:"Ver opciones"
        Esquema completo `AssistantOptions`, `thinking`, `fetchExternalUrls` y hooks.
        :::
    :::
    ::: grid
        ::: tile "Herramientas y API" url:"./tools.md" icon:"wrench" cta:"Crear herramientas"
        Herramientas estándar de documentación, guardias SSRF y [API Programable](api).
        :::
    :::
:::
