---
title: "Plugin de contexto LLM"
description: "Genera automáticamente llms.txt, llms-full.txt y llms.json en cada compilación de docmd para que ChatGPT, Claude, Cursor y Perplexity consuman documentación Markdown limpia."
---

`docmd` genera automáticamente `/llms.txt`, `/llms-full.txt` y `/llms.json` en la raíz del directorio compilado `site/` en cada compilación mediante `@docmd/plugin-llms` (**activado por defecto**, sin configuración previa). Define la clave de nivel superior [`url`](../configuration/index.md) en `docmd.config.json` para que se emitan URLs absolutas canónicas destinadas a buscadores de IA, Cursor, Claude y ChatGPT.

## Archivos generados

Durante la compilación del sitio se crean tres archivos en la raíz de salida:

* `llms.txt`: resumen estructurado que enumera títulos de páginas, descripciones y URLs canónicas.
* `llms-full.txt`: contexto completo de la documentación con el contenido Markdown sin procesar añadido a cada entrada.
* `llms.json`: manifiesto JSON legible por máquina con metadatos tipados (título, URL, descripción y prioridad).

Las etiquetas `<link>` de descubrimiento se inyectan automáticamente en el `<head>` de cada página.

## Opciones de configuración

Configura los parámetros de contexto LLM en `docmd.config.json`:

| Opción | Tipo | Valor por defecto | Descripción técnica |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Activa o desactiva la generación de archivos de contexto LLM. |
| `fullContext` | `boolean` | `true` | Genera `llms-full.txt` con el cuerpo Markdown completo. |
| `maxTokenLimit` | `number` | `null` | Límite opcional de caracteres o tokens para los paquetes de contexto generados. |
| `i18n` | `boolean` | `false` | Escribe archivos por idioma (`llms.<locale>.txt`) junto con el conjunto predeterminado. |

### Ejemplo de configuración global

```json "docmd.config.json"
{
  "url": "https://docs.docmd.io",
  "plugins": {
    "llms": {
      "fullContext": true,
      "i18n": false
    }
  }
}
```

## Comportamiento del idioma predeterminado

Por defecto, el plugin genera archivos sin sufijo (`llms.txt`, `llms-full.txt`, `llms.json`) para el **idioma predeterminado**. Esto garantiza la compatibilidad con herramientas de IA que esperan los nombres estándar en la raíz.

En sitios de un solo idioma se produce un único conjunto de archivos en la raíz. En sitios multiidioma, el contenido del idioma predeterminado se sirve en las rutas raíz sin sufijo.

## Paquetes de contexto multiidioma

Para generar archivos de contexto dedicados a los idiomas secundarios, establece `i18n: true`:

```json "docmd.config.json"
{
  "plugins": {
    "llms": {
      "i18n": true
    }
  }
}
```

Cuando se activa, la salida de compilación incluye:

```text
site/llms.txt  # Idioma predeterminado (sin sufijo)
site/llms-full.txt  # Idioma predeterminado (sin sufijo)
site/llms.json  # Idioma predeterminado (sin sufijo)
site/llms.de.txt  # Idioma alemán (con sufijo)
site/llms-full.de.txt  # Idioma alemán (con sufijo)
site/llms.zh.txt  # Idioma chino (con sufijo)
site/llms-full.zh.txt  # Idioma chino (con sufijo)
```

El idioma predeterminado mantiene las rutas sin sufijo para que las integraciones externas sigan funcionando sin interrupciones.

## Seguridad y saneamiento

Todas las cadenas controladas por el usuario (títulos y descripciones) pasan por un saneamiento estricto antes de escribirse en el paquete:

* **Integridad de enlaces**: los caracteres de control de Markdown (`` ` ``, `[`, `]`, saltos de línea) en los títulos de página se escapan para evitar sintaxis `[title]\(target-path\)` rota.
* **Defensa frente a inyección en CSV y hojas de cálculo**: las cadenas que comienzan por `=`, `+`, `-` o `@` reciben una comilla simple (`'`) al inicio para neutralizar la ejecución de fórmulas en celdas.

## Excluir páginas de contenido

Para excluir notas internas, borradores o documentos confidenciales de los archivos de contexto de IA, establece `llms: false` en el [frontmatter de la página](../content/frontmatter.md):

```yaml
---
title: "Lista interna de verificación de lanzamiento"
llms: false # Excluye la página de llms.txt y llms-full.txt
---
```

Las páginas excluidas siguen siendo visibles en la salida HTML estándar y en la búsqueda local del sitio.

::: callout tip "Grafos de conocimiento estructurados" icon:cpu
Si necesitas paquetes de contexto de IA profundamente estructurados (incluyendo grafos de conceptos tipados y visualizaciones de nodos), combina este plugin con el [Plugin de paquete OKF](./okf.md).
:::
