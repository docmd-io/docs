---
title: "Konfiguration"
description: "Konfiguriere docmd-search über Standardwerte, globale Konfiguration, Projektkonfiguration, CLI-Flags, BYOM-Modelle, CI-Caches und docmd.config.json."
---

`docmd-search` löst Einstellungen in einer vierstufigen Hierarchie auf, bei der spezifischere Ebenen allgemeinere Standardwerte überschreiben.

## Rangfolge der Konfiguration

1. **Standardwerte**: Integrierte `DEFAULT_CONFIG`-Vorgaben.
2. **Globale Konfiguration** (`~/.docmd-search/config.json`): Benutzerweite Modellauswahl aus dem Setup-Assistenten oder `--settings`.
3. **Projektkonfiguration** (`_docmd-search/config.json`): Projektspezifische Überschreibungen im Repository.
4. **CLI-Flags / Programmatische Optionen**: Laufzeit-Überschreibungen per `--model` oder `indexDirectory()`.

## Standard-Konfigurationsschema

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

## Verfügbare Optionen

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | Kuratierte Modell-ID, Legacy-ID, Hugging-Face-ONNX-Repo-ID oder lokaler Modellpfad |
| `chunkSize` | `number` | `256` | Maximale Anzahl Tokens pro Chunk |
| `chunkOverlap` | `number` | `32` | Token-Überlappung zwischen benachbarten Chunks |
| `include` | `string[]` | `["**/*.md", "**/*.txt", "**/*.html"]` | Glob-Muster für zu indizierende Dateien |
| `exclude` | `string[]` | *(siehe Standardschema oben)* | Glob-Muster für ausgeschlossene Dateien und Ordner |
| `outDir` | `string` | `"_docmd-search"` | Zielverzeichnis relativ zum Projektwurzelordner |
| `incremental` | `boolean` | `true` | Überspringt unveränderte Dateien über Git- und `mtime`-Prüfungen |
| `topK` | `number` | `10` | Maximale Anzahl zurückgegebener Treffer pro Suchanfrage |

## Kuratierte Modelle, BYOM und Legacy-Profile

Alle Modelle laufen standardmäßig Int8-quantisiert (`q8`):

| Modell-ID | Größe (`q8`) | Dimensionen | Pooling | Empfohlen für |
| :--- | :---: | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *(Standard)* | `~22 MB` | 384d | `cls` | Schnelle englische technische Dokumentation |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | `cls` | Mehrsprachige Dokumentation (200+ Sprachen, 52 erweitert + Code, 32k Kontext) |

### Eigenes Modell verwenden (BYOM)

`getModelProfile()` unterstützt jede gültige Hugging-Face-ONNX-Repository-ID (`org/model-name`) sowie lokale Pfade (`./`, `../`, `/...`). Die Vektordimensionen werden zur Laufzeit automatisch erkannt, und bei einem Modellwechsel wird der Index automatisch neu aufgebaut.

```bash
docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX
docmd-search ./docs --model Xenova/bge-small-zh-v1.5
docmd-search ./docs --model ./models/custom-embedder
```

### Legacy-Kompatibilität

Bestehende Konfigurationen mit `Xenova/all-MiniLM-L6-v2`, `Xenova/paraphrase-multilingual-MiniLM-L12-v2`, `Xenova/multilingual-e5-small` oder `Xenova/paraphrase-multilingual-mpnet-base-v2` funktionieren über `LEGACY_MODEL_PROFILES` weiterhin ohne Anpassung.

## Integration in docmd

Konfiguriere die semantische Suche in `docmd.config.json` unter `plugins.search`:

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

### Vorab erstellten Index einbinden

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

## Modell-Caching in CI-Pipelines

Speichere `~/.docmd-search/models` gemeinsam mit `.docmd` im CI-Cache, damit nachfolgende Builds vollständig offline ohne Hugging-Face-Netzwerkanfragen laufen:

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
