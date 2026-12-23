---
title: "Cómo publicar búsqueda vectorial multilingüe sin conexión en GitHub Pages"
description: "Combina la búsqueda por palabras clave de MiniSearch con modelos compactos de embeddings ONNX q8 (Arctic-XS de 22 MB y Granite Multilingual de 93 MB) y caché sin red en CI."
layout: article
date: "2026-12-20"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["Búsqueda", "Rendimiento"]
cover: "/assets/images/blog/semantic-search.webp"
backLabel: "Volver al blog"
---

La búsqueda por palabras clave brilla cuando el lector ya conoce el nombre exacto de la bandera o función que busca. En cambio, falla cuando alguien escribe *"cómo evito que los rastreadores indexen páginas en borrador"* mientras tu documentación llama a esa función `noindex` y `aiBots`. La búsqueda vectorial sin conexión cierra esa brecha de vocabulario sin depender de Algolia, bases de datos vectoriales alojadas ni facturas por llamadas a API en tiempo de ejecución.

## Cómo elegir entre los dos modelos recomendados

`docmd-search@0.2.1` simplifica la elección de embeddings a dos modelos modernos ONNX cuantizados a `q8`, dimensionados especialmente para runners estáticos de CI:

| ID del modelo | Tamaño | Idiomas | Mejor ajuste |
| :--- | :---: | :--- | :--- |
| `Snowflake/snowflake-arctic-embed-xs` | ~22 MB | Inglés | Documentación técnica en inglés y compilaciones rápidas en GitHub Actions |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | ~93 MB | Más de 200 idiomas y código | Espacios de trabajo multilingües (`en`, `de`, `es`, `zh`, `ja`) |

Habilita la búsqueda semántica en `docmd.config.json`:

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

Si trabajas con terminología muy especializada o un modelo regional concreto, pasa cualquier ID de repositorio ONNX de Hugging Face (`org/model-name`) o una ruta local (`./models/custom-embedder`) directamente en `model`. Las dimensiones de salida se detectan automáticamente al compilar.

## Cómo evitar descargas repetidas del modelo en CI

El error más común con los modelos de embeddings en tiempo de compilación es volver a descargar los pesos en cada pull request. `docmd` lo evita en dos capas:

1. **Carga local primero y sin red**: una vez descargado en `~/.docmd-search/models`, `docmd-search` comprueba primero los archivos locales y los carga sin hacer peticiones HTTP a Hugging Face (~108 ms de carga en caliente para Arctic-XS).
2. **Caché incremental de índices**: los embeddings de fragmentos y las huellas de cada página se guardan en `.docmd/`, por lo que editar un archivo Markdown solo recalcula los vectores de esa página modificada.

Guarda ambos directorios en caché dentro de `.github/workflows/docs.yml`:

```yaml ".github/workflows/docs.yml"
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-search-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-search-${{ runner.os }}-
```

Con ambas cachés activas, las compilaciones semánticas en GitHub Actions resultan casi tan rápidas como las búsquedas por palabras clave, manteniendo tu salida desplegada 100 % estática.

## Lecturas adicionales

- [Referencia del plugin de búsqueda](../plugins/search.md)
- [Documentación de la librería docmd-search](/search/)
- [Despliegue con GitHub Action](../deployment/github-action.md)
