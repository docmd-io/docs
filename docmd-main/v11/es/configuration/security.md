---
title: "Seguridad y política HTML"
description: "Configura el saneamiento de HTML, comprobaciones estrictas de enlaces, hosts permitidos para iframes y la exposición controlada de variables de entorno en docmd."
type: reference
---

`docmd` aplica un modelo de seguridad multicapa que protege los sitios compilados frente a ataques Cross-Site Scripting (XSS), incrustaciones inseguras, filtración de secretos y URLs de terceros no verificadas. Combina estos controles de configuración con `docmd doctor` (impulsado por `lite-audit`) para auditar cada compilación antes de desplegar.

## Configuración mínima

```json "docmd.config.json"
{
  "security": {
    "html": "allow",
    "strictLinkSanitizing": true,
    "allowedIframeHosts": [
      "youtube.com",
      "vimeo.com",
      "codesandbox.io",
      "stackblitz.com"
    ],
    "allowEnv": ["DOCS_VERSION", "SITE_STAGE"]
  }
}
```

## Referencia de opciones

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `security.html` | `"allow" \| "escape" \| "strip"` | `"allow"` | Controla cómo se tratan los bloques de HTML sin procesar dentro de Markdown (alias heredado: `htmlPolicy`). |
| `security.strictLinkSanitizing` | `boolean` | `true` | Bloquea URLs con esquemas `javascript:`, `vbscript:` y `data:` inseguros en enlaces Markdown y contenedores. |
| `security.allowedIframeHosts` | `string[]` | Hosts integrados de incrustación | Restringe los orígenes permitidos para iframes insertados con `::: embed`. |
| `security.allowEnv` | `string[]` | `[]` | Lista blanca explícita de nombres de variables de entorno accesibles mediante `{{ env.* }}` en Markdown. |

## Política de procesamiento HTML

| Modo | Comportamiento | Uso recomendado |
| :--- | :--- | :--- |
| `"allow"` *(por defecto)* | Renderiza elementos HTML sin procesar como nodos del DOM. | Repositorios de confianza que crean widgets propios o páginas con `layout: blank`. |
| `"escape"` | Convierte las etiquetas HTML sin procesar en entidades seguras (`&lt;div&gt;`). | Repositorios públicos que aceptan pull requests externos. |
| `"strip"` | Elimina por completo las etiquetas HTML sin procesar de la salida compilada. | Entornos estrictos que requieren salida Markdown pura. |

::: callout warning "Usa allow solo en repositorios de confianza" icon:alert-triangle
Cuando `security.html` es `"allow"`, las etiquetas `<script>` dentro de archivos Markdown se ejecutan en el navegador de los lectores. Usa `"escape"` o `"strip"` siempre que colaboradores no confiables puedan enviar contenido.
:::

## Aislamiento de enlaces externos y sandbox de iframes

- **Enlaces externos**: cada enlace `external:` y cada acción externa en contenedores emite automáticamente `target="_blank" rel="noopener noreferrer"`.
- **Incrustaciones en sandbox**: `::: embed` renderiza widgets `<iframe>` mediante `embed-lite` con restricciones de sandbox que impiden el acceso al DOM padre y el secuestro de la navegación superior.
- **Lista blanca de variables de entorno**: solo las variables declaradas explícitamente en `security.allowEnv` (o con el prefijo `DOCMD_VAR_`) pueden interpolarse en páginas Markdown, evitando la filtración accidental de secretos en runners de CI.

## Relacionado

::: grids
    ::: grid
        ::: tile "Doctor y auditoría de seguridad" url:"../reference/doctor.md" icon:"shield-check" description:"Ejecuta auditorías estáticas de seguridad, CSP y enlaces con docmd doctor y lite-audit." /:::
    :::
    ::: grid
        ::: tile "Variables de entorno" url:"../variables/environment-variables.md" icon:"key-round" description:"Inyecta de forma segura variables de CI en compilación mediante DOCMD_VAR_* y security.allowEnv." /:::
    :::
:::
