---
title: "Primeros Pasos"
description: "Instala docmd-search, elige un modelo de embeddings ONNX integrado o personalizado e indexa tu documentación completamente offline."
---

Instala `docmd-search`, selecciona un modelo de embeddings cuantizado en Int8 y genera un índice de búsqueda híbrida offline en menos de un minuto sin claves API ni servicios en la nube.

## Requisitos del Sistema

::: callout info "Requisitos Previos"
- **Node.js 20.0.0+**
- ~50 MB de disco para el modelo predeterminado en inglés (`Snowflake/snowflake-arctic-embed-xs`, descarga de `~22 MB`) o ~150 MB para el modelo multilingüe (`~93 MB`)
- Compatible con macOS, Linux y Windows
:::

## Instalación

::: tabs
::: tab "Dependencia de Proyecto" icon:package
```bash
npm install -D docmd-search @huggingface/transformers onnxruntime-node
```

Añade scripts en `package.json`:

```json "package.json"
{
  "scripts": {
    "search:index": "docmd-search ./docs",
    "search:ui": "docmd-search ./docs --ui"
  }
}
```
::: /tab

::: tab "Instalación Global" icon:globe
```bash
npm install -g docmd-search
npm install -g @huggingface/transformers onnxruntime-node
```
::: /tab

::: tab "Ejecución con npx" icon:zap
```bash
npx docmd-search ./docs
```

Asegúrate de que `@huggingface/transformers` y `onnxruntime-node` estén disponibles en tu entorno local o global de Node.js.
::: /tab
::: /tabs

## Primera Ejecución

Ejecuta `docmd-search` sobre cualquier carpeta con archivos Markdown, HTML o texto:

```bash
docmd-search ./docs
```

### Selección del Modelo de Embeddings

En el primer uso, el asistente interactivo permite elegir entre los dos modelos ONNX `q8` integrados o introducir un ID de repositorio de Hugging Face o ruta local:

| Modelo | ID de Modelo | Dimensiones | Tamaño (`q8`) | Recomendado Para |
| :--- | :--- | :---: | :---: | :--- |
| **Arctic Embed XS (Predeterminado)** | `Snowflake/snowflake-arctic-embed-xs` | 384d | `~22 MB` | Documentación técnica rápida en inglés |
| **Granite 97M Multilingual R2** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | 384d | `~93 MB` | Documentación multilingüe (200+ idiomas, 52 mejorados + código, contexto 32k) |
| **Modelo Propio (BYOM)** | Repo ONNX de Hugging Face o ruta local | Automático | Variable | Modelos regionales o de dominio específico (ej. `Xenova/bge-small-zh-v1.5`) |

::: callout warning "Documentación Multilingüe"
Si tu documentación está en español, alemán o chino, elige `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` o un modelo BYOM específico del idioma. Arctic Embed XS está optimizado únicamente para inglés.
:::

### Caché Local sin Conexión

El modelo se descarga una sola vez en `~/.docmd-search/models/` y se comparte entre proyectos. Desde `v0.2.1`, `docmd-search` verifica primero el disco y carga los pesos con `local_files_only: true` sin hacer peticiones de red, recurriendo automáticamente a la descarga solo si faltan archivos.

Tu preferencia global se guarda en `~/.docmd-search/config.json`.

::: callout tip "Cambiar de Modelo"
Ejecuta `docmd-search --settings` en cualquier momento o pasa `--model <id>` para una sola ejecución. Al cambiar de modelo, `docmd-search` reindexa automáticamente tus documentos.
:::

## Fases de Indexación

1. **Rastreo**: Descubre archivos `.md`, `.txt` y `.html` en paralelo respetando reglas de exclusión.
2. **Fragmentación**: Divide por encabezados Markdown (por defecto 256 tokens por fragmento y 32 de solapamiento).
3. **Embedding**: Calcula vectores localmente mediante ONNX Runtime en `q8`.
4. **Cuantización**: Convierte Float32 a enteros Int8 (reduciendo la memoria en un 75 %).
5. **Compresión**: Aplica compresión ternaria o de producto en corpus grandes.
6. **Guardado**: Escribe lotes `.json`/`.bin` y un `manifest.json` atómico en `_docmd-search/`.

## Búsqueda Interactiva y Vista Previa Web

Tras completar la indexación se abre la búsqueda interactiva en terminal. Para abrir la interfaz web local:

```bash
docmd-search ./docs --ui
```

Define `DOCMD_NO_OPEN=1` en entornos CI o sin interfaz gráfica para evitar la apertura automática del navegador.

## Siguientes Pasos

::: grids
    ::: grid
        ::: tile "Configuración" url:"./configuration.md" icon:"settings" cta:"Configurar"
        Ajusta tamaños de fragmento, modelos BYOM, caché CI y `docmd.config.json`.
        :::
    :::
    ::: grid
        ::: tile "Referencia CLI" url:"./cli.md" icon:"terminal" cta:"Ver opciones"
        Listado completo de flags, variables de entorno y códigos de salida.
        :::
    :::
    ::: grid
        ::: tile "API Programable" url:"./api.md" icon:"braces" cta:"Usar en Node.js"
        Integra indexación y lectura de manifiestos directamente en scripts de compilación.
        :::
    :::
:::
