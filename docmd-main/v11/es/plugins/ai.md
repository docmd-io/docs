---
title: "Plugin Asistente de IA"
description: "Configura el asistente de documentación RAG opcional mediante cloud a nivel superior (Cloud Relay) o endpoints BYOK autoalojados, con controles del modo de razonamiento."
type: plugin
---

::: tag "Incluido (Opcional)" color:"info" /::: `@docmd/plugin-ai` (impulsado por [`docmd-assistant`](/assistant/) y [`aiplug`](/aiplug/)) añade un asistente de chat fundamentado con Generación Aumentada por Recuperación (RAG) a tu documentación. No genera ningún recurso en el cliente a menos que se configure a través de la clave de nivel superior `cloud` o de `plugins.ai`.

## Configuración rápida

### Sitios estáticos con Cloud Relay (Recomendado)

Configura `cloud` en el nivel superior de `docmd.config.json` con tu ID de proyecto de [cloud.docmd.io](https://cloud.docmd.io):

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

Consulta la [guía de Cloud Relay](../configuration/cloud.md) para crear un proyecto, restringir los orígenes permitidos y almacenar claves BYOK cifradas.

### Servidor autoalojado (variables de entorno BYOK)

Cuando alojes el sitio con `docmd serve` o Node.js/Docker, define tu proveedor y modelo en `plugins.ai` y proporciona tu clave de API mediante variables de entorno del servidor (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` o `AI_API_KEY`):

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

## Referencia de opciones

Todas las opciones siguientes funcionan tanto en `cloud.assistant` (cuando se pasa como objeto) como en `plugins.ai`:

| Opción | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `enabled` / `assistant` | `boolean` | `false` | Activa el cliente y la interfaz del asistente de IA. |
| `projectId` | `string` | `""` | ID de proyecto en Cloud Relay (es preferible usar `cloud.projectId` en el nivel superior). |
| `endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | URL de la API de chat (se asigna automáticamente si se indica `projectId`). |
| `thinking` | `boolean \| string` | `false` | Controla los tokens de razonamiento (`false`, `true`, `"none"`, `"minimal"`, `"low"`, `"medium"`, `"high"`; alias `reasoning`). Desactivado por defecto para ofrecer respuestas rápidas. |
| `provider` | `string` | `"openai"` | ID de proveedor de `aiplug` autoalojado (`openai`, `anthropic`, `gemini`, `groq`, `deepseek`, `ollama`, etc.). |
| `model` | `string` | Valor por defecto del proveedor | Identificador del modelo destino. |
| `position` | `string` | `"bottom-center"` | Ubicación del disparador flotante en plantillas sin acople en el TOC (`"bottom-center"`, `"bottom-right"`, `"bottom-left"`). |
| `greeting` | `string` | Saludo predeterminado | Mensaje inicial de bienvenida que aparece en la ventana emergente del chat. |
| `placeholder` | `string` | Marcador predeterminado | Texto de marcador de posición del campo de entrada. |
| `suggestions` | `string[]` | `[]` | Chips de preguntas sugeridas que se muestran antes del primer mensaje. |
| `systemPrompt` | `string` | Prompt integrado | Instrucciones personalizadas añadidas al prompt del sistema fundamentado. |
| `contextLimit` | `number` | `5` | Número máximo de fragmentos de búsqueda suministrados por consulta. |
| `captcha` | `boolean` | `true` | Activa una protección ligera contra bots basada en prueba de trabajo antes de enviar consultas. |
| `rateLimit` | `object` | `{ maxRequests: 10, windowMs: 60000 }` | Límite de peticiones por cliente con ventana deslizante. |
| `fetchExternalUrls` | `boolean` | `false` | Permite consultar enlaces externos HTTP/HTTPS de documentación (alias `allowExternalUrls`; regido por la política del proyecto cuando se usa Cloud Relay). |
| `messageActions` | `boolean` | `false` | Muestra controles de copiar/reintentar en los mensajes del asistente. |

## Flujo de recuperación y compactación del historial

1. **Búsqueda dirigida**: ejecuta una única consulta `search_documentation` contra tu índice de búsqueda local.
2. **Lectura autorizada de páginas**: lee la página mejor posicionada mediante `read_documentation_page` y verifica que los enlaces existan antes de citar URLs.
3. **Compactación en segundo plano**: las conversaciones con más de seis turnos compactan los mensajes anteriores en resúmenes breves de hechos para que las peticiones sigan siendo rápidas y dentro de los límites de tamaño.

## Seguridad y aislamiento de credenciales

Las claves de API de los proveedores nunca se incrustan en el HTML estático ni en los paquetes JavaScript del cliente. Las credenciales residen exclusivamente cifradas en reposo dentro de Cloud Relay o en variables de entorno del servidor en tu entorno autoalojado.

## Relacionado

::: grids
    ::: grid
        ::: tile "Configuración de Cloud Relay" url:"../configuration/cloud.md" icon:"cloud" description:"Conecta sitios estáticos sin infraestructura de backend." /:::
    :::
    ::: grid
        ::: tile "Biblioteca docmd-assistant" url:"/assistant/" icon:"bot" description:"Runtime independiente del asistente, protocolo de herramientas y adaptadores de proveedores." /:::
    :::
    ::: grid
        ::: tile "Biblioteca aiplug" url:"/aiplug/" icon:"plug" description:"Explora los más de 434 proveedores oficiales de IA compatibles con docmd." /:::
    :::
:::
