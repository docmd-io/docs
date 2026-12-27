---
title: "Primeros Pasos"
description: "Instala docmd-assistant, elige Modo Directo (aiplug 0.3.2) o Cloud Relay, configura thinking y ejecuta tu primer turno en streaming."
---

Instala `docmd-assistant` y ejecuta tu primera conversación fundamentada en documentación con enrutamiento multi-proveedor o Cloud Relay sin claves en menos de dos minutos.

## Requisitos del Sistema

::: callout info "Requisitos Previos"
- **Node.js 20.0.0+**
- Navegadores modernos (Chrome, Firefox, Safari, Edge) para ejecución con Cloud Relay
- Compatible con macOS, Linux y Windows
:::

## Instalación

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

## Inicializar el Motor

::: steps

### Paso 1: Crear la Instancia del Motor

```typescript
import { DocmdAssistantEngine } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  provider: 'openai',
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  thinking: false,
  systemPrompt: 'Eres una guía experta para este sitio de documentación.'
});
```

### Paso 2: Enviar Mensaje o Transmitir en Streaming

```typescript
const response = await assistant.sendMessageStream(
  '¿Cómo configuro la búsqueda?',
  {
    onStatus: (status) => console.log(`[estado] ${status.text}`),
    onChunk: (delta) => process.stdout.write(delta),
    onFinish: (final) => console.log('\nTokens usados:', final.usage?.totalTokens)
  }
);
```

### Paso 3: Inspeccionar Uso e Historial

Con `aiplug@0.3.2`, los frames finales de uso en streaming de OpenAI (`choices: []`) se conservan antes de emitir `finish`, garantizando métricas exactas en `response.usage`:

```typescript
console.log('Respuesta:', response.message);
console.log('Mensajes en historial:', response.history.length);
console.log('Uso:', response.usage);
```

:::

## Modos de Conexión

::: grids
    ::: grid
        ::: tile "Modo Directo (aiplug 0.3.2)" icon:"zap" badge:"Servidor / Local"
        Pasa `apiKey` (o `provider: 'ollama'` localmente) para conectar directamente con más de 434 proveedores oficiales, incluidos OpenAI, Anthropic, Gemini, CoreWeave Serverless Inference (`coreweave`), Groq y DeepSeek.
        :::
    :::
    ::: grid
        ::: tile "Modo Cloud Relay" icon:"cloud" badge:"Sitios Estáticos"
        Pasa `relayUrl` (`https://api.docmd.io/v1/ai/chat`) y tu `projectId` de [cloud.docmd.io](https://cloud.docmd.io) para mantener las claves BYOK cifradas fuera del navegador.
        :::
    :::
:::

### Ejemplo con CoreWeave Serverless Inference

Desde `v0.1.26` (`aiplug@0.3.2`), CoreWeave Serverless Inference está disponible mediante `provider: 'coreweave'` (manteniendo compatibilidad retroactiva con los alias `wandb` y `weights-and-biases`):

```typescript
const assistant = new DocmdAssistantEngine({
  provider: 'coreweave',
  model: 'meta-llama/Llama-3.3-70B-Instruct',
  apiKey: process.env.COREWEAVE_API_KEY
});
```

## Siguientes Pasos

::: grids
    ::: grid
        ::: tile "Arquitectura del Motor" url:"./how-it-works.md" icon:"cpu" cta:"Leer arquitectura"
        Bucle de herramientas multi-turno, bus de eventos y protocolo Relay.
        :::
    :::
    ::: grid
        ::: tile "Configuración" url:"./configuration.md" icon:"settings" cta:"Ver opciones"
        Control `thinking`, `fetchExternalUrls` y hooks de ciclo de vida.
        :::
    :::
    ::: grid
        ::: tile "Sistema de Herramientas" url:"./tools.md" icon:"wrench" cta:"Configurar herramientas"
        Herramientas estándar, protección SSRF y controladores propios.
        :::
    :::
:::
