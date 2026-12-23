---
title: "Cómo añadir un asistente de IA sin backend a tu documentación estática con Cloud Relay"
description: "Conecta documentación estática en GitHub Pages, Cloudflare o Netlify a un asistente de IA fundamentado con tu propia clave API en cinco minutos usando la configuración cloud de nivel raíz."
layout: article
date: "2026-12-22"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["IA", "Cloud Relay"]
cover: "/assets/images/blog/ai-assistant-setup.webp"
backLabel: "Volver al blog"
---

Los alojamientos estáticos como GitHub Pages, Cloudflare Pages y Netlify son económicos, fiables y rápidos, pero añadir un chat de IA suele obligarte a montar pasarelas API, rotar secretos y mantener servidores proxy. **Cloud Relay** elimina esa capa de backend: tu sitio en Markdown sigue siendo 100 % estático mientras tu propia clave cifrada de proveedor de IA responde preguntas fundamentadas a través de un relé restringido a tu origen.

## Por qué importa la configuración `cloud` en el nivel raíz

En `docmd` v0.11, `@docmd/plugin-ai` es opcional para que los sitios de documentación estándar no carguen ni un byte de scripts ni CSS de IA. Cuando quieras activar el asistente, declara un único bloque `cloud` en la raíz de `docmd.config.json`:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "Pregunta cualquier cosa sobre nuestro SDK, CLI o despliegue.",
      "suggestions": [
        "¿Cómo configuro espacios de trabajo multiproyecto?",
        "¿Cómo funciona la búsqueda semántica sin conexión?"
      ]
    }
  }
}
```

## Cómo conectar tu propia clave de proveedor (BYOK)

::: steps
1. Inicia sesión en [cloud.docmd.io](https://cloud.docmd.io) y crea un proyecto para tu sitio de documentación.
2. Abre la pestaña **Configuration** del proyecto, añade tu dominio de producción (por ejemplo, `docs.acme.dev`) y mantén activadas las pruebas en localhost solo mientras iteras en local.
3. Elige cualquier proveedor oficial compatible con `aiplug` (OpenAI, Anthropic, Google Gemini, Groq, DeepSeek u OpenRouter), selecciona un modelo rápido, pega tu clave de API y haz clic en **Test connection**.
4. Copia el `projectId` generado desde el panel **Integration** en tu `docmd.config.json` y ejecuta `npx @docmd/core build`.
:::

Tu clave de proveedor se guarda cifrada en reposo dentro de Cloud Relay y nunca aparece en el HTML compilado ni en el JavaScript del cliente.

## Ajuste de la latencia de respuesta con controles de razonamiento

Los modelos de razonamiento emplean segundos adicionales generando tokens ocultos antes de mostrar la primera palabra, lo que se siente lento dentro de un panel rápido de consulta de documentación. `docmd` establece `thinking: false` por defecto para que las respuestas empiecen a transmitirse de inmediato.

Si tu documentación abarca demostraciones matemáticas densas o depuración de arquitectura compleja donde el razonamiento profundo prima sobre la velocidad, actívalo de forma explícita:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": "low"
    }
  }
}
```

## Análisis de las preguntas reales de tus lectores

Una vez desplegado, abre la pestaña **Analytics** en Cloud Relay para consultar el total de preguntas, la latencia media y las páginas de documentación sobre las que más se pregunta. Las páginas que disparan una y otra vez preguntas parecidas son la señal más clara de que un encabezado, un ejemplo o un mensaje de error en tu documentación necesita mayor claridad.

## Lecturas adicionales

- [Configuración de Cloud Relay](../configuration/cloud.md)
- [Referencia del plugin de asistente de IA](../plugins/ai.md)
- [Directorio de proveedores de aiplug](/aiplug/)
