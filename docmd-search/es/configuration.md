---
title: "Configuración"
description: "Configura docmd-search mediante valores predeterminados, configuración global, configuración de proyecto, CLI, modelos BYOM, caché CI y docmd.config.json."
---

`docmd-search` resuelve su configuración en cuatro niveles, donde las opciones más específicas tienen prioridad sobre las generales.

## Orden de Prioridad

1. **Valores Predeterminados**: Esquema integrado `DEFAULT_CONFIG`.
2. **Configuración Global** (`~/.docmd-search/config.json`): Preferencia de modelo guardada por el asistente o `--settings`.
3. **Configuración de Proyecto** (`_docmd-search/config.json`): Ajustes específicos dentro del repositorio.
4. **Flags CLI / Opciones Programáticas**: Sobrescrituras en tiempo de ejecución mediante `--model` o `indexDirectory()`.

## Esquema Predeterminado

```json
{
  "model": "Snowflake/snowflake-arctic-embed-xs",
  "chunkSize": 256,
  "chunkOverlap": 32,
  "include": ["**/*.md", "**/*.txt", "**/*.html"],
  "exclude": [
    "**/node_modules/**",
    "**/dist/**",
    "**/build/**",
    "**/site/**",
    "**/.git/**",
    "**/_docmd-search/**",
    "**/.cache/**",
    "**/.next/**",
    "**/.nuxt/**",
    "**/coverage/**",
    "**/.svn/**",
    "**/.hg/**",
    "**/vendor/**"
  ],
  "outDir": "_docmd-search",
  "incremental": true,
  "topK": 10
}
```

## Opciones Disponibles

| Opción | Tipo | Predeterminado | Descripción |
| :--- | :--- | :--- | :--- |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | ID de modelo integrado, heredado, repo ONNX de Hugging Face o ruta local |
| `chunkSize` | `number` | `256` | Máximo de tokens por fragmento |
| `chunkOverlap` | `number` | `32` | Solapamiento de tokens entre fragmentos contiguos |
| `include` | `string[]` | `["**/*.md", "**/*.txt", "**/*.html"]` | Patrones glob de archivos a indexar |
| `exclude` | `string[]` | *(ver esquema superior)* | Patrones glob excluidos |
| `outDir` | `string` | `"_docmd-search"` | Carpeta de salida relativa a la raíz del proyecto |
| `incremental` | `boolean` | `true` | Omite archivos sin cambios mediante Git y `mtime` |
| `topK` | `number` | `10` | Número máximo de resultados por consulta |

## Modelos Integrados, BYOM y Compatibilidad

Todos los modelos se cargan cuantizados en Int8 (`q8`) por defecto:

| ID de Modelo | Tamaño (`q8`) | Dimensiones | Pooling | Uso Recomendado |
| :--- | :---: | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *(Predeterminado)* | `~22 MB` | 384d | `cls` | Documentación técnica rápida en inglés |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | `cls` | Documentación multilingüe (200+ idiomas, 52 mejorados + código, contexto 32k) |

### Modelo Propio (BYOM)

`getModelProfile()` acepta cualquier repositorio ONNX válido de Hugging Face (`org/model-name`) o ruta local (`./`, `../`, `/...`). Las dimensiones de salida se detectan automáticamente en tiempo de ejecución y cualquier cambio de modelo dispara una reindexación limpia.

```bash
docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX
docmd-search ./docs --model Xenova/bge-small-zh-v1.5
docmd-search ./docs --model ./models/custom-embedder
```

### Compatibilidad con Modelos Anteriores

Las configuraciones existentes con `Xenova/all-MiniLM-L6-v2`, `Xenova/paraphrase-multilingual-MiniLM-L12-v2`, `Xenova/multilingual-e5-small` o `Xenova/paraphrase-multilingual-mpnet-base-v2` siguen funcionando sin cambios gracias a `LEGACY_MODEL_PROFILES`.

## Integración con docmd

Configura la búsqueda semántica en `docmd.config.json` dentro de `plugins.search`:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "onnx-community/granite-embedding-97m-multilingual-r2-ONNX",
      "chunkSize": 512,
      "chunkOverlap": 64
    }
  }
}
```

### Servir un Índice Precompilado

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "indexDir": "_docmd-search"
    }
  }
}
```

## Caché de Modelos en CI

Guarda `~/.docmd-search/models` junto con `.docmd` en GitHub Actions para compilar sin descargar ni verificar modelos contra Hugging Face:

```yaml ".github/workflows/deploy.yml"
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-search-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-search-${{ runner.os }}-
```
