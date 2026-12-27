---
title: "Erste Schritte"
description: "Installiere docmd-search, wähle ein kuratiertes oder eigenes ONNX-Embedding-Modell und indiziere deine Dokumentation vollständig offline."
---

Installiere `docmd-search`, wähle ein Int8-quantisiertes Embedding-Modell und erstelle in weniger als einer Minute einen hybriden Offline-Suchindex ohne API-Schlüssel oder Cloud-Dienste.

## Systemvoraussetzungen

::: callout info "Voraussetzungen"
- **Node.js 20.0.0+**
- Etwa 50 MB Speicherplatz für das englische Standardmodell (`Snowflake/snowflake-arctic-embed-xs`, `~22 MB` Download) oder ca. 150 MB für das mehrsprachige Modell (`~93 MB` Download)
- Lauffähig unter macOS, Linux und Windows
:::

## Installation

::: tabs
::: tab "Projektabhängigkeit" icon:package
```bash
npm install -D docmd-search @huggingface/transformers onnxruntime-node
```

Füge Skripte zu `package.json` hinzu:

```json "package.json"
{
  "scripts": {
    "search:index": "docmd-search ./docs",
    "search:ui": "docmd-search ./docs --ui"
  }
}
```
::: /tab

::: tab "Globale Installation" icon:globe
```bash
npm install -g docmd-search
npm install -g @huggingface/transformers onnxruntime-node
```
::: /tab

::: tab "Ausführung per npx" icon:zap
```bash
npx docmd-search ./docs
```

Stelle sicher, dass `@huggingface/transformers` und `onnxruntime-node` im Projekt oder global aufgelöst werden können.
::: /tab
::: /tabs

## Erster Durchlauf

Starte `docmd-search` für einen Ordner mit Markdown-, HTML- oder Textdateien:

```bash
docmd-search ./docs
```

### Auswahl des Embedding-Modells

Beim ersten Start bietet der interaktive Assistent die zwei kuratierten `q8`-ONNX-Modelle oder die Eingabe einer benutzerdefinierten Hugging-Face-Repo-ID bzw. eines lokalen Pfads an:

| Modell | Modell-ID | Dimensionen | Größe (`q8`) | Empfohlen für |
| :--- | :--- | :---: | :---: | :--- |
| **Arctic Embed XS (Standard)** | `Snowflake/snowflake-arctic-embed-xs` | 384d | `~22 MB` | Schnelle englische technische Dokumentation |
| **Granite 97M Multilingual R2** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | 384d | `~93 MB` | Mehrsprachige Dokumentation (200+ Sprachen, 52 erweitert + Code, 32k Kontext) |
| **Eigenes Modell (BYOM)** | Beliebige Hugging-Face-ONNX-ID oder lokaler Pfad | Automatisch | Variabel | Sprach- oder domänenspezifische Modelle (z. B. `Xenova/bge-small-zh-v1.5`) |

::: callout warning "Mehrsprachige Inhalte"
Für deutsch-, spanisch- oder chinesischsprachige Dokumentationen solltest du `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` oder ein sprachspezifisches BYOM-Modell auswählen. Arctic Embed XS ist gezielt auf englische Inhalte optimiert.
:::

### Lokaler Modell-Cache ohne Netzwerkzugriff

Modelle werden einmalig unter `~/.docmd-search/models/` gespeichert und projektübergreifend wiederverwendet. Ab `v0.2.1` prüft `docmd-search` zuerst den lokalen Cache und lädt vorhandene Gewichte mit `local_files_only: true` ganz ohne Netzwerkanfragen. Bei unvollständigem Cache erfolgt automatisch ein Fallback auf den Download.

Die globale Auswahl wird in `~/.docmd-search/config.json` gesichert.

::: callout tip "Modell später wechseln"
Rufe jederzeit `docmd-search --settings` auf oder überschreibe das Modell einmalig per `--model <id>`. Bei einem Modellwechsel indiziert `docmd-search` automatisch sauber neu.
:::

## Schritte der Indizierung

1. **Crawling**: Durchsucht Zielordner parallel anhand der `include`- und `exclude`-Regeln.
2. **Chunking**: Zerlegt Dokumente entlang von Markdown-Überschriften (Standard: 256 Tokens pro Chunk, 32 Tokens Überlappung).
3. **Embedding**: Berechnet Vektoren lokal mit `q8` ONNX Runtime.
4. **Quantisierung**: Komprimiert Float32-Vektoren auf signierte Int8-Werte (75 % weniger Speicher).
5. **Kompression**: Aktiviert bei großen Korpora automatisch ternäre oder Produkt-Kompression.
6. **Speichern**: Schreibt Batch-Dateien und ein atomares `manifest.json` nach `_docmd-search/`.

## Interaktive Suche & Browser-Vorschau

Nach dem Indizieren startet direkt die Terminalsuche. Für eine lokale Browser-Oberfläche nutze:

```bash
docmd-search ./docs --ui
```

Mit `DOCMD_NO_OPEN=1` bleibt die Vorschau im Headless- oder CI-Betrieb ohne automatisches Browserfenster.

## Nächste Schritte

::: grids
    ::: grid
        ::: tile "Konfiguration" url:"./configuration.md" icon:"settings" cta:"Konfigurieren"
        Chunk-Größen, BYOM-Modelle, CI-Cache und `docmd.config.json`.
        :::
    :::
    ::: grid
        ::: tile "CLI-Referenz" url:"./cli.md" icon:"terminal" cta:"Flags ansehen"
        Alle Optionen, Umgebungsvariablen und Exit-Codes im Überblick.
        :::
    :::
    ::: grid
        ::: tile "Programmierbare API" url:"./api.md" icon:"braces" cta:"Node.js-API nutzen"
        Indizierung und Manifest-I/O direkt in Build-Skripten steuern.
        :::
    :::
:::
