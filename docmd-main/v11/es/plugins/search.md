---
title: "Plugin de búsqueda"
description: "Búsqueda sin conexión por palabras clave con MiniSearch por defecto, más búsqueda semántica vectorial Int8 opcional impulsada por docmd-search."
type: plugin
---

::: tag "Integrado" color:"success" /::: `@docmd/plugin-search` compila un índice comprimido de palabras clave sin conexión (`search-index.json`) usando [MiniSearch](https://github.com/lucaong/minisearch) sin infraestructura de backend, y ofrece búsqueda semántica vectorial Int8 opcional sin conexión impulsada por [`docmd-search`](/search/).

![Ilustración de búsqueda sin conexión por palabras clave y vectores semánticos](/assets/images/blog/semantic-search.webp){.size-large .align-centre}

## Configuración rápida

La búsqueda por palabras clave se ejecuta automáticamente en todos los sitios. Para activar también la búsqueda semántica vectorial local, establece `semantic: true` en `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "Snowflake/snowflake-arctic-embed-xs"
    }
  }
}
```

Cuando `semantic: true` está activado, `docmd` instala automáticamente `docmd-search` y sus dependencias peer de ONNX si faltan, y recurre de forma transparente a la búsqueda por palabras clave si un entorno no puede cargar embeddings vectoriales.

## Referencia de opciones

| Opción | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Activa o desactiva la generación del índice de búsqueda. |
| `semantic` | `boolean` | `false` | Activa la indexación semántica vectorial Int8 sin conexión mediante `docmd-search`. |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | ID de modelo seleccionado en Hugging Face o repositorio/ruta local personalizada (BYOM). |
| `include` / `exclude` | `string[]` | Todas las páginas | Filtros glob que restringen qué páginas se indexan. |
| `chunkSize` | `number` | `512` | Longitud máxima de fragmento en tokens para la indexación semántica. |
| `chunkOverlap` | `number` | `64` | Solapamiento de tokens entre fragmentos semánticos adyacentes. |

## Comportamiento de la búsqueda por palabras clave

- **Carga diferida en el cliente**: el entorno minificado de MiniSearch (`~17.9 KB` sin comprimir) y `search-index.json` se cargan solo cuando quien lee abre el cuadro de búsqueda (<kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd>).
- **Anclas profundas de encabezados**: los títulos tienen mayor prioridad, seguidos de los encabezados `H2`/`H3` y el texto del cuerpo, con tolerancia a errores tipográficos y salto directo a cada sección.
- **Cero telemetría**: todas las consultas de búsqueda se ejecutan localmente en el navegador.

## Modelos semánticos recomendados y BYOM

`docmd-search@0.2.1` incluye dos modelos cuantizados `q8` optimizados para alojamiento estático y entornos CI, manteniendo compatibilidad total con los modelos heredados `Xenova/*`:

| ID de modelo | Tamaño (`q8`) | Dimensiones | Ideal para |
| :--- | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *(por defecto)* | ~22 MB | 384d | Documentación técnica rápida en inglés |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | ~93 MB | 384d | Sitios multiidioma (más de 200 idiomas y código, contexto de 32k) |

### Usa tu propio modelo (BYOM)

Pasa cualquier ID de repositorio ONNX de Hugging Face (`org/model-name`) o una ruta de directorio local (`./models/my-embedder`) en `plugins.search.model`. Las dimensiones de salida se detectan automáticamente durante la compilación.

## Caché local prioritaria en CI

Los modelos de embeddings se descargan una vez en `~/.docmd-search/models` y se cargan sin peticiones de red en las compilaciones siguientes. Los índices semánticos incrementales se almacenan en caché dentro de `.docmd/`. Guarda ambas rutas en caché en GitHub Actions para mantener rápidas las compilaciones de CI:

```yaml
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-cache-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-cache-${{ runner.os }}-
```

## Excluir páginas

Añade `noindex: true` al frontmatter YAML de cualquier página para omitirla tanto del índice por palabras clave como del índice semántico.

## Relacionado

::: grids
    ::: grid
        ::: tile "Biblioteca docmd-search" url:"/search/" icon:"search" description:"API completa, comparativas de cuantización y guía para modelos personalizados." /:::
    :::
    ::: grid
        ::: tile "Despliegue con GitHub Action" url:"../deployment/github-action.md" icon:"upload-cloud" description:"Configura la caché de CI para compilaciones incrementales y modelos semánticos." /:::
    :::
:::
