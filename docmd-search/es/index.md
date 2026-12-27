---
title: "docmd-search"
description: "Motor offline de búsqueda híbrida BM25 y vectorial semántica para documentación. Embeddings ONNX locales, caché de modelos sin red y cliente de navegador menor de 3 KB."
---

`docmd-search` es un motor offline de búsqueda híbrida BM25 y vectorial semántica para documentación y sitios estáticos. Los embeddings vectoriales se generan localmente durante la compilación mediante ONNX Runtime con cuantización Int8, mientras que el cliente del navegador evalúa consultas en menos de un milisegundo sin llamadas a API externas, sin telemetría y sin pesos neuronales en el cliente.

::: callout tip "CLI sin configuración"
Ejecuta `npx docmd-search ./docs` en cualquier carpeta con archivos Markdown, HTML o texto. Funciona de inmediato sin cuentas en la nube, claves API ni configuración manual.
:::

## Modos de Uso

`docmd-search` funciona como herramienta independiente de línea de comandos o como plugin para sitios de documentación creados con [docmd](https://docmd.io).

::: grids
    ::: grid
        ::: tile "CLI Independiente" url:"./cli.md" icon:"terminal" badge:"CLI" cta:"Explorar CLI"
        Ejecuta `npx docmd-search ./docs` para indexar cualquier carpeta y buscar desde la terminal, o añade `--ui` para abrir una vista previa local en el navegador.
        :::
    :::
    ::: grid
        ::: tile "Plugin para docmd" url:"./configuration.md#integracion-con-docmd" icon:"puzzle" badge:"Plugin" cta:"Configurar plugin"
        Activa `"semantic": true` en `docmd.config.json` para compilar índices vectoriales offline automáticamente en cada compilación del sitio.
        :::
    :::
:::

## Modelos Integrados y BYOM

`docmd-search` (`v0.2.1`) incluye dos modelos ONNX cuantizados en Int8 (`q8`) y acepta cualquier repositorio ONNX de Hugging Face o directorio local personalizado:

| Opción | ID de Modelo | Tamaño (`q8`) | Dimensiones | Recomendado Para |
| :--- | :--- | :---: | :---: | :--- |
| **Inglés (Predeterminado)** | `Snowflake/snowflake-arctic-embed-xs` | `~22 MB` | 384d | Documentación técnica rápida en inglés |
| **Multilingüe + Código** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | Documentación multilingüe (200+ idiomas, 52 mejorados + código, contexto 32k) |
| **Modelo Propio (BYOM)** | Cualquier repo ONNX de Hugging Face o ruta local | Personalizado | Detección automática | Modelos regionales o de dominio específico (`--model` o `plugins.search.model`) |

Los modelos anteriores `Xenova/*` (`Xenova/all-MiniLM-L6-v2`, `Xenova/paraphrase-multilingual-MiniLM-L12-v2`, `Xenova/multilingual-e5-small`, `Xenova/paraphrase-multilingual-mpnet-base-v2`) siguen siendo totalmente compatibles.

## Características Principales

::: grids
    ::: grid
        ::: tile "Caché Local sin Red" icon:"wifi-off" badge:"Offline"
        Los pesos ONNX almacenados en `~/.docmd-search/models/` se cargan directamente con `local_files_only: true`, habilitando compilaciones sin conexión y cachés rápidas en CI sin consultas a Hugging Face.
        :::
    :::
    ::: grid
        ::: tile "Carga Progresiva por Lotes" icon:"zap" badge:"Rápido"
        La búsqueda queda lista en cuanto carga el lote `000`. La indexación incremental combina Git (`-z`) y `mtime` para omitir archivos sin cambios.
        :::
    :::
    ::: grid
        ::: tile "Cliente de Navegador <3 KB" icon:"package" badge:"Ligero"
        El cliente pesa menos de **3 KB comprimido con gzip** y ejecuta un bucle sin asignaciones para BM25 y similitud coseno Int8, sin WASM ni modelos en el navegador.
        :::
    :::
    ::: grid
        ::: tile "Compilaciones Atómicas Reanudables" icon:"refresh-cw" badge:"Fiable"
        `manifest.json` se escribe de forma atómica y las indexaciones interrumpidas se reanudan desde el último lote completado.
        :::
    :::
:::

## Inicio Rápido

::: tabs
::: tab "CLI Independiente" icon:terminal
```bash
# Indexar una carpeta y abrir búsqueda interactiva en terminal
npx docmd-search ./docs

# Indexar con el modelo multilingüe + código integrado
npx docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX

# Usar un modelo ONNX propio de Hugging Face (BYOM)
npx docmd-search ./docs --model Xenova/bge-small-zh-v1.5

# Abrir vista previa local en el navegador
npx docmd-search ./docs --ui
```
::: /tab

::: tab "Plugin para docmd" icon:puzzle
```bash
npm install docmd-search
```

Habilita la búsqueda semántica en `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "onnx-community/granite-embedding-97m-multilingual-r2-ONNX"
    }
  }
}
```
::: /tab
::: /tabs

## Páginas de Documentación

::: grids
    ::: grid
        ::: tile "Primeros Pasos" url:"./getting-started.md" icon:"rocket" cta:"Empezar"
        Instalación, selección de modelo y creación del primer índice offline.
        :::
    :::
    ::: grid
        ::: tile "Configuración" url:"./configuration.md" icon:"settings" cta:"Ver opciones"
        Jerarquía de configuración, modelos BYOM, caché en CI y `docmd.config.json`.
        :::
    :::
    ::: grid
        ::: tile "Cómo Funciona" url:"./how-it-works.md" icon:"cpu" cta:"Ver arquitectura"
        Enrutamiento de motores, fragmentación, cuantización Int8 y puntuación híbrida.
        :::
    :::
    ::: grid
        ::: tile "CLI, API y Cliente Web" url:"./api.md" icon:"braces" cta:"Consultar API"
        Guías de referencia para [CLI](cli), [API Programable](api) y [Cliente del Navegador](browser-client).
        :::
    :::
:::
