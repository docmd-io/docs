---
title: "docmd-search"
description: "Offline-Engine für hybride BM25- und semantische Vektorsuche in Dokumentationen. Lokale ONNX-Embeddings, lokaler Modell-Cache ohne Netzwerkzugriff und Browser-Client unter 3 KB."
---

`docmd-search` ist eine Offline-Suchmaschine mit hybrider BM25- und semantischer Vektorsuche für Dokumentationen und statische Websites. Vektor-Embeddings werden zur Build-Zeit lokal per ONNX Runtime mit Int8-Quantisierung erzeugt, während der Browser-Client im Millisekundenbereich ohne externe API-Aufrufe, ohne Telemetrie und ohne clientseitige Modellgewichte sucht.

::: callout tip "Zero-Config CLI"
Führe `npx docmd-search ./docs` in einem beliebigen Ordner mit Markdown-, HTML- oder Textdateien aus. Es sind weder Cloud-Konten noch API-Schlüssel oder manuelle Konfigurationsdateien nötig.
:::

## Einsatzmöglichkeiten

`docmd-search` läuft sowohl als eigenständiges Kommandozeilen-Tool als auch als Plugin für [docmd](https://docmd.io)-Dokumentationsseiten.

::: grids
    ::: grid
        ::: tile "Eigenständige CLI" url:"./cli.md" icon:"terminal" badge:"CLI" cta:"CLI entdecken"
        Starte `npx docmd-search ./docs`, um einen beliebigen Ordner zu indizieren und direkt im Terminal zu suchen, oder ergänze `--ui` für eine lokale Browser-Vorschau.
        :::
    :::
    ::: grid
        ::: tile "docmd-Plugin" url:"./configuration.md#docmd-integration" icon:"puzzle" badge:"Plugin" cta:"Plugin einrichten"
        Setze `"semantic": true` in `docmd.config.json`, um Offline-Vektorindizes automatisch bei jedem Site-Build zu erstellen.
        :::
    :::
:::

## Kuratierte Modelle und BYOM

`docmd-search` (`v0.2.1`) liefert zwei kuratierte Int8-quantisierte (`q8`) ONNX-Standardmodelle aus und akzeptiert jedes benutzerdefinierte Hugging-Face-ONNX-Repository sowie lokale Modellverzeichnisse:

| Option | Modell-ID | Größe (`q8`) | Dimensionen | Empfohlen für |
| :--- | :--- | :---: | :---: | :--- |
| **Englisch (Standard)** | `Snowflake/snowflake-arctic-embed-xs` | `~22 MB` | 384d | Schnelle englische technische Dokumentation |
| **Mehrsprachig + Code** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | Mehrsprachige Dokumentation (200+ Sprachen, 52 erweitert + Code, 32k Kontext) |
| **Eigenes Modell (BYOM)** | Beliebige Hugging-Face-ONNX-Repo-ID oder lokaler Pfad | Variabel | Automatisch erkannt | Regionale oder domänenspezifische Modelle (`--model` oder `plugins.search.model`) |

Ältere `Xenova/*`-Modelle (`Xenova/all-MiniLM-L6-v2`, `Xenova/paraphrase-multilingual-MiniLM-L12-v2`, `Xenova/multilingual-e5-small`, `Xenova/paraphrase-multilingual-mpnet-base-v2`) bleiben vollständig abwärtskompatibel.

## Zentrale Funktionen

::: grids
    ::: grid
        ::: tile "Lokaler Cache ohne Netzwerk" icon:"wifi-off" badge:"Offline"
        Zwischengespeicherte ONNX-Gewichte unter `~/.docmd-search/models/` werden direkt mit `local_files_only: true` geladen. Das ermöglicht Air-Gap-Builds und schnelle CI-Läufe ohne Hugging-Face-Anfragen.
        :::
    :::
    ::: grid
        ::: tile "Progressives Batch-Laden" icon:"zap" badge:"Schnell"
        Die Suche ist sofort nach dem Laden von Batch `000` einsatzbereit. Inkrementelle Builds kombinieren Git-Status (`-z`) und `mtime`-Prüfungen, um unveränderte Dateien zu überspringen.
        :::
    :::
    ::: grid
        ::: tile "Browser-Client unter 3 KB" icon:"package" badge:"Schlank"
        Die Browser-Laufzeit ist unter **3 KB gezippt** und nutzt eine allokationsfreie Suchschleife für BM25 und Int8-Kosinusähnlichkeit ohne WASM oder neuronale Gewichte.
        :::
    :::
    ::: grid
        ::: tile "Atomare, fortsetzbare Builds" icon:"refresh-cw" badge:"Zuverlässig"
        `manifest.json` wird atomar geschrieben und unterbrochene Indizierungsläufe setzen am letzten abgeschlossenen Batch fort.
        :::
    :::
:::

## Schnellstart

::: tabs
::: tab "Eigenständige CLI" icon:terminal
```bash
# Beliebigen Ordner indizieren und interaktive Terminalsuche starten
npx docmd-search ./docs

# Mit dem mehrsprachigen + Code-Standardmodell indizieren
npx docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX

# Eigenes Hugging-Face-ONNX-Modell verwenden (BYOM)
npx docmd-search ./docs --model Xenova/bge-small-zh-v1.5

# Lokale Browser-Vorschau starten
npx docmd-search ./docs --ui
```
::: /tab

::: tab "docmd-Plugin" icon:puzzle
```bash
npm install docmd-search
```

Aktiviere die semantische Suche in `docmd.config.json`:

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

## Dokumentationsseiten

::: grids
    ::: grid
        ::: tile "Erste Schritte" url:"./getting-started.md" icon:"rocket" cta:"Loslegen"
        Installation, Modellauswahl und erster Offline-Index.
        :::
    :::
    ::: grid
        ::: tile "Konfiguration" url:"./configuration.md" icon:"settings" cta:"Optionen ansehen"
        Vierstufige Konfiguration, BYOM-Modelle, CI-Caching und `docmd.config.json`.
        :::
    :::
    ::: grid
        ::: tile "Funktionsweise" url:"./how-it-works.md" icon:"cpu" cta:"Architektur lesen"
        Engine-Routing, Chunking, Int8-Quantisierung und hybrides Scoring.
        :::
    :::
    ::: grid
        ::: tile "CLI, API & Browser-Client" url:"./api.md" icon:"braces" cta:"API prüfen"
        Referenzen für [CLI](cli), [Programmierbare API](api) und [Browser-Client](browser-client).
        :::
    :::
:::
