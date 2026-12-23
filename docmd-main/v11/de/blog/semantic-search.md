---
title: "Mehrsprachige Offline-Vektorsuche auf GitHub Pages ausliefern"
description: "Kombiniere MiniSearch-Stichwortsuche mit kompakten q8-ONNX-Embedding-Modellen (Arctic-XS 22 MB und Granite Multilingual 93 MB) und CI-Caching ganz ohne Netzwerklasten."
layout: article
date: "2026-12-20"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Suche", "Performance"]
cover: "/assets/images/blog/semantic-search.webp"
backLabel: "Zurück zum Blog"
---

Die Stichwortsuche glänzt immer dann, wenn Lesende den genauen Flag- oder Funktionsnamen bereits kennen. Sie stößt aber an Grenzen, wenn jemand *„wie verhindere ich, dass Crawler Entwurfsseiten indexieren“* eingibt, während deine Dokumentation dieses Feature `noindex` und `aiBots` nennt. Die Offline-Vektorsuche schließt diese Vokabularlücke ohne Algolia, gehostete Vektordatenbanken oder laufende API-Kosten.

## Zwischen den beiden kuratierten Modellen wählen

`docmd-search@0.2.1` konzentriert die Embedding-Auswahl auf zwei moderne `q8`-quantisierte ONNX-Modelle, die gezielt für statische CI-Runner dimensioniert sind:

| Modell-ID | Größe | Sprachen | Optimal für |
| :--- | :---: | :--- | :--- |
| `Snowflake/snowflake-arctic-embed-xs` | ~22 MB | Englisch | Englische technische Docs und schnelle GitHub-Actions-Builds |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | ~93 MB | 200+ Sprachen & Code | Mehrsprachige Workspaces (`en`, `de`, `es`, `zh`, `ja`) |

Aktiviere die semantische Suche in `docmd.config.json`:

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

Wenn du domänenspezifische Fachbegriffe oder ein eigenes regionales Sprachmodell nutzt, übergib einfach eine beliebige Hugging-Face-ONNX-Repository-ID (`org/model-name`) oder einen lokalen Ordnerpfad (`./models/custom-embedder`) direkt an `model`. Die Ausgabedimensionen werden zur Build-Zeit automatisch erkannt.

## Wiederholte Modell-Downloads in der CI vermeiden

Die häufigste Stolperfalle bei Build-Time-Embedding-Modellen ist das erneute Herunterladen der Gewichte bei jedem Pull Request. `docmd` löst das auf zwei Ebenen:

1. **Lokales Laden ohne Netzwerkzugriff**: Sobald ein Modell in `~/.docmd-search/models` liegt, prüft `docmd-search` zuerst lokale Dateien und lädt sie ohne eine einzige HTTP-Anfrage an Hugging Face (~108 ms Warm-Load bei Arctic-XS).
2. **Inkrementelles Index-Caching**: Chunk-Embeddings und Seiten-Fingerabdrücke bleiben in `.docmd/` erhalten, sodass beim Bearbeiten einer einzelnen Markdown-Seite nur genau diese Seite neu eingebettet wird.

Cache beide Verzeichnisse in `.github/workflows/docs.yml`:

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

Wenn beide Caches warm sind, laufen semantische Builds in GitHub Actions fast genauso schnell wie reine Stichwort-Builds, während die ausgelieferte Website zu 100 % statisch bleibt.

## Weiterführend

- [Referenz zum Search-Plugin](../plugins/search.md)
- [Dokumentation der Bibliothek docmd-search](/search/)
- [Deployment per GitHub Action](../deployment/github-action.md)
