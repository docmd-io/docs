---
title: "Enlaces y referencias"
description: "Escribe enlaces Markdown relativos con normalización automática de URL, anclajes de sección, apertura en nueva pestaña con external: y enlaces sin procesar con raw:."
type: reference
---

`docmd` normaliza automáticamente los enlaces internos de Markdown en tiempo de compilación. Enlaza directamente a tus archivos fuente `.md` usando rutas relativas para que los enlaces funcionen tanto en tu editor como en el sitio compilado.

## Reglas de normalización de URL

El compilador reescribe los destinos relativos en texto Markdown, botones, etiquetas y `navigation.json` en rutas de directorio canónicas:

| Ruta de entrada | URL compilada | Regla |
| :--- | :--- | :--- |
| `overview.md` | `overview/` | Elimina `.md` y añade `/` |
| `overview` | `overview/` | Añade `/` final |
| `overview/` | `overview/` | Conserva la ruta canónica de directorio |
| `release-1.0.md` | `release-1.0/` | Conserva los puntos dentro del nombre de archivo |
| `localisation/index.md` | `localisation/` | Elimina `index` para resolver la raíz de la carpeta |
| `../index.md` | `../` | Resuelve la raíz del directorio padre |
| `overview.md#settings` | `overview/#settings` | Conserva los fragmentos hash |
| `api.md?tab=curl` | `api/?tab=curl` | Conserva los parámetros de consulta |
| `https://example.com` | `https://example.com` | Deja intactas las URL externas |

## Enlaces internos a documentos

Escribe rutas relativas del sistema de archivos desde el archivo actual:

| Destino | Ejemplo de sintaxis |
| :--- | :--- |
| Página hermana | `[Bloques de código](./code.md)` |
| Página en subdirectorio | `[Referencia de API](../../layouts/reference.md)` |
| Índice de directorio | `[Localización](../../configuration/localisation/index.md)` |
| Directorio padre | `[Frontmatter](../frontmatter.md)` |
| Página con cadena de consulta | `[Instalación](../../getting-started/installation.md?tab=pnpm)` |

## Enlaces a anclajes de sección

Apunta a encabezados específicos de la misma página o de otra página mediante fragmentos `#`:

```markdown
[Ir a protocolos](#protocolos-y-rutas-de-recursos)
[Opciones CLI](../../reference/cli-commands.md#global-options)
```

::: callout tip "IDs de encabezados anidados frente a estilo GitHub" icon:hash
Por defecto (`markdown.headingIds: "nested"`), los anclajes de encabezados incorporan sus encabezados padre para evitar colisiones (por ejemplo, `#setup-configuration`). Establece `"markdown": { "headingIds": "github" }` en `docmd.config.json`, o `headingIds: github` en el frontmatter, para obtener slugs planos compatibles con GitHub.
:::

## Enlaces externos en nueva pestaña

Antepón `external:` a cualquier URL para renderizar `target="_blank" rel="noopener noreferrer"`. El prefijo `external:` se elimina del atributo `href` final:

```markdown
[Repositorio en GitHub](external:https://github.com/docmd-io/docmd)
[Abrir guía en nueva pestaña](external:../../configuration/index.md)
```

## Enlaces directos a recursos sin procesar

Antepón `raw:` a un destino para omitir la normalización de URL cuando enlaces directamente a un archivo fuente o manifiesto descargable:

```markdown
[Descargar esquema](raw:schema/docmd.schema.json)
```

## Enlaces en contenedores y navegación

Los contenedores en línea (`::: button`, `::: tag`, `::: icon`) aceptan las mismas rutas relativas y los prefijos `external:` y `raw:`:

```markdown
::: button "Inicio rápido" url:"../../getting-started/quick-start.md" icon:"rocket" /:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"github" /:::
::: tag "v0.11.0" url:"../../release-notes/0-11-0.md" color:"success" /:::
```

En `navigation.json`, establece `"external": true` en las entradas que deban abrirse en una pestaña nueva:

```json "navigation.json"
[
  { "title": "Configuration", "path": "/configuration/" },
  { "title": "GitHub", "path": "https://github.com/docmd-io/docmd", "external": true }
]
```

## Protocolos y rutas de recursos

Los protocolos estándar y las rutas estáticas desde la raíz pasan sin modificaciones:

- **Enlaces HTTPS**: `[Página principal de docmd](https://docmd.io)` se abre en la pestaña actual a menos que lleve el prefijo `external:`.
- **Enlaces de correo**: `[Soporte](mailto:help@docmd.io)` abre el cliente de correo del lector.
- **Recursos estáticos**: `[Descargar archivo](/assets/release.zip)` omite la reescritura de rutas Markdown.

::: callout tip "Texto de anclaje descriptivo" icon:sparkles
Usa textos de enlace descriptivos (`[Configurar caché PWA](../../plugins/pwa.md)`) en lugar de etiquetas genéricas (`haz clic aquí`). Los enlaces descriptivos mejoran la navegación con lectores de pantalla y aportan relaciones claras para agentes de IA en `llms.txt` y los paquetes OKF.
:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Contenedor de botones" url:"../containers/buttons.md" icon:"mouse-pointer-click" description:"Convierte enlaces internos y externos en botones de acción destacados." /:::
    :::
    ::: grid
        ::: tile "Doctor y validación de enlaces" url:"../../reference/doctor.md" icon:"shield-check" description:"Detecta enlaces internos rotos y referencias a recursos inválidas antes de desplegar." /:::
    :::
:::
