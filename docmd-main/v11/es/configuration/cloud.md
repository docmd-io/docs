---
title: "Cloud Relay"
description: "Conecta tu sitio de documentación estática a Cloud Relay usando la clave de configuración cloud de nivel raíz con tus propias credenciales de proveedor (BYOK)."
type: guide
---

La configuración `cloud` de nivel raíz conecta tu sitio estático de `docmd` con **[Cloud Relay](https://cloud.docmd.io)** para ofrecer a los lectores un asistente de IA fundamentado sin desplegar ni mantener servidores backend. Tus claves API de proveedor se cifran en Cloud Relay (BYOK), quedan restringidas a los dominios configurados y nunca se exponen en los archivos enviados al cliente.

![Arquitectura del asistente de IA con Cloud Relay](/assets/images/blog/ai-assistant-setup.webp){.size-large .align-centre}

## Configuración mínima

Crea un proyecto en [cloud.docmd.io](https://cloud.docmd.io), añade tu clave de proveedor de IA (OpenAI, Anthropic, Google Gemini, Groq, OpenRouter o cualquier proveedor compatible con `aiplug`) y pega el identificador del proyecto en `docmd.config.json`:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

Cuando se configuran `cloud.projectId` y `cloud.assistant`, `docmd` activa `@docmd/plugin-ai` automáticamente y envía las consultas a `https://api.docmd.io/v1/ai/chat` con contexto fundamentado en el índice de búsqueda de tu sitio.

::: callout tip "Carga opcional de recursos" icon:sparkles
Si `cloud.assistant` es `false` (valor por defecto) y `plugins.ai` no está configurado, `docmd` no emite ningún script ni hoja de estilos del asistente de IA en la compilación.
:::

## Opciones de configuración

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `cloud.projectId` | `string` | `""` | Identificador de proyecto emitido por [cloud.docmd.io](https://cloud.docmd.io) (alias heredado: `siteId`). |
| `cloud.assistant` | `boolean \| object` | `false` | Usa `true` para los valores predeterminados, o pasa un objeto de opciones para personalizar prompts, posición, modo de razonamiento o endpoint. |
| `cloud.assistant.thinking` | `boolean \| string` | `false` | Controla los tokens de razonamiento del modelo. Desactivado (`false`) por defecto para respuestas rápidas; usa `true` o `"low" \| "medium" \| "high"` para activarlo. |
| `cloud.assistant.endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | Sobrescribe la URL del relé cuando enrutas mediante un proxy propio o un servidor autoalojado. |
| `cloud.assistant.greeting` | `string` | Saludo predeterminado | Mensaje inicial que aparece en la tarjeta de chat del asistente. |
| `cloud.assistant.placeholder` | `string` | Texto provisional predeterminado | Texto de marcador de posición del campo de entrada. |
| `cloud.assistant.suggestions` | `string[]` | `[]` | Chips de preguntas sugeridas que se muestran antes del primer mensaje. |
| `cloud.assistant.systemPrompt` | `string` | Prompt fundamentado integrado | Instrucciones personalizadas añadidas al prompt de sistema del asistente. |
| `cloud.assistant.position` | `string` | `"bottom-center"` | Posición del botón flotante cuando no está acoplado en la barra del TOC de la plantilla Default (`"bottom-center"`, `"bottom-right"`, `"bottom-left"`). |

## Personalización del comportamiento del asistente

Pasa un objeto a `cloud.assistant` para personalizar sugerencias, habilitar el modo de razonamiento en modelos compatibles o ajustar límites:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "Pregunta cualquier cosa sobre nuestra API o nuestros SDK.",
      "suggestions": [
        "¿Cómo autentico las solicitudes a la API?",
        "Muestra un ejemplo de verificación de webhooks"
      ]
    }
  }
}
```

## Control de orígenes y analítica

En el portal de Cloud Relay, cada proyecto te permite:

- **Restringir los dominios permitidos**: solo se aceptan solicitudes procedentes de los dominios que hayas registrado (más localhost durante el desarrollo).
- **Inspeccionar analítica unificada**: consulta el total de preguntas, la latencia media, las páginas más consultadas y los registros etiquetados por proyecto hasta en 5 espacios de trabajo gratuitos.
- **Probar conexiones con proveedores**: verifica tu clave API BYOK y el modelo seleccionado directamente desde la pestaña Configuration del proyecto antes de publicar.

## Relacionado

::: grids
    ::: grid
        ::: tile "Plugin de asistente de IA" url:"../plugins/ai.md" icon:"sparkles" description:"Referencia completa de opciones, servidor BYOK autoalojado y pipeline de recuperación." /:::
    :::
    ::: grid
        ::: tile "Librería aiplug" url:"/aiplug/" icon:"plug" description:"Explora los más de 434 proveedores oficiales de IA compatibles con Cloud Relay." /:::
    :::
    ::: grid
        ::: tile "Portal de Cloud Relay" url:"https://cloud.docmd.io" icon:"external-link" description:"Crea un proyecto gratuito, vincula tu clave BYOK y consulta la analítica." /:::
    :::
:::
