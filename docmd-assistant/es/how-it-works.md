---
title: "Arquitectura del Motor"
description: "Desglose técnico de docmd-assistant: bucle multi-turno de herramientas, conservación de uso en streaming de aiplug 0.3.2, Cloud Relay, bus de eventos y seguridad."
---

`docmd-assistant` separa el estado conversacional, la construcción del prompt de sistema, el transporte multi-proveedor, la ejecución de herramientas y la sanitización de seguridad del renderizado visual.

## Flujo de un Turno Conversacional

::: steps

### Paso 1: Ingesta del Mensaje

El mensaje del usuario se añade al historial interno y se emite `'message'`. Si el turno falla por un error de red o proveedor, el mensaje pendiente se revierte atómicamente.

### Paso 2: Ensamblaje de Contexto y Hooks

Se combinan el prompt del sistema, el historial (compactable con `compactHistory`), los esquemas de herramientas y el ajuste `thinking` (`false` por defecto).

### Paso 3: Enrutamiento de Transporte

- **Modo Directo (`aiplug@0.3.2`)**: Conecta mediante `createLLMAdapter()` a más de 434 proveedores oficiales (incluido CoreWeave Serverless Inference `coreweave`), conserva frames finales de uso en streaming de OpenAI y reensambla eventos SSE multilínea con límite de seguridad de 1 MiB.
- **Modo Cloud Relay**: Envía `projectId`, `thinking`, contexto de página (`pageUrl`, `pageTitle`) e historial al endpoint Relay.

### Paso 4: Bucle Autónomo Multi-Turno de Herramientas

Si el modelo solicita herramientas (`search_documentation`, `read_documentation_page`, etc.), el motor ejecuta hasta 6 turnos encadenados emitiendo `'tool_call'`, `'tool_result'` y deltas `onChunk(delta, { replace, turn, isFinal })`.

### Paso 5: Sanitización y Emisión

La respuesta Markdown se sanitiza (conservando bloques de código de cuatro acentos graves y ocultando tokens Bearer en URLs), se guarda en el historial y se emite mediante `'message'`.

:::

## Bus de Eventos

| Evento | Disparador | Datos |
| :--- | :--- | :--- |
| `'message'` | Mensaje de usuario o asistente añadido al historial | `ChatMessage` |
| `'chunk'` | Delta recibido en streaming | `{ delta, meta }` |
| `'status'` | Cambio de estado (`Thinking...`, búsqueda) | `StreamStatus` |
| `'tool_call'` | Inicio de ejecución de una herramienta | `{ name, args, callId? }` |
| `'tool_result'` | Resultado devuelto por una herramienta | `{ name, args, result, callId? }` |
| `'error'` | Error de proveedor, Relay o herramienta | Objeto de error |
| `'clear'` | Historial reiniciado | `null` |

## Límites de Seguridad

- **Aislamiento de credenciales**: Las claves API nunca se exponen en sitios estáticos con Cloud Relay y los tokens en URLs se redactan automáticamente.
- **Protección Same-Origin y SSRF**: `resolveSafeSameOriginUrl()` valida navegaciones, las URLs protocol-relative (`//host`) se resuelven contra `window.location.origin` antes de invocar `customReader`, e `isPrivateOrMetadataHost()` bloquea redes internas y metadatos cloud.
