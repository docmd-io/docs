---
title: "Such-Plugin"
description: "Offline-Stichwortsuche mit MiniSearch als Standard plus optionale lokale semantische Int8-Vektorsuche mit docmd-search."
type: plugin
---

::: tag "Integriert" color:"success" /::: `@docmd/plugin-search` kompiliert mit [MiniSearch](https://github.com/lucaong/minisearch) einen komprimierten Offline-Stichwortindex (`search-index.json`) ganz ohne Backend-Infrastruktur und unterstützt optional eine lokale semantische Int8-Vektorsuche auf Basis von [`docmd-search`](/search/).

![Illustration zur Offline-Stichwort- und semantischen Vektorsuche](/assets/images/blog/semantic-search.webp){.size-large .align-centre}

## Schnelleinrichtung

Die Stichwortsuche läuft automatisch auf jeder Website. Wenn du zusätzlich die lokale semantische Vektorsuche aktivieren möchtest, setze `semantic: true` in `docmd.config.json`:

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

Sobald `semantic: true` aktiviert ist, installiert `docmd` fehlende Pakete wie `docmd-search` und seine ONNX-Peer-Abhängigkeiten automatisch und fällt sauber auf die Stichwortsuche zurück, falls eine Umgebung keine Vektor-Embeddings laden kann.

## Optionsreferenz

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Aktiviert oder deaktiviert die Erstellung des Suchindexes. |
| `semantic` | `boolean` | `false` | Aktiviert die semantische Offline-Int8-Vektorindexierung über `docmd-search`. |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | Kuratierte Hugging-Face-Modell-ID oder eigenes BYOM-Repository bzw. lokaler Pfad. |
| `include` / `exclude` | `string[]` | Alle Seiten | Glob-Filter zur Eingrenzung der indexierten Seiten. |
| `chunkSize` | `number` | `512` | Maximale Token-Länge pro Abschnitt bei der semantischen Indexierung. |
| `chunkOverlap` | `number` | `64` | Token-Überlappung zwischen benachbarten semantischen Abschnitten. |

## Verhalten der Stichwortsuche

- **Verzögertes Laden im Client**: Die minimierte MiniSearch-Runtime (`~17,9 KB` unkomprimiert) und `search-index.json` werden erst geladen, wenn ein Leser den Suchdialog öffnet (<kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd>).
- **Direkte Abschnittsanker**: Seitentitel ranken am höchsten, gefolgt von `H2`/`H3`-Überschriften und Fließtext, inklusive Tippfehler-Toleranz und direktem Sprung zum jeweiligen Abschnitt.
- **Keine Telemetrie**: Alle Suchanfragen werden vollständig lokal im Browser ausgeführt.

## Kuratierte semantische Modelle und BYOM

`docmd-search@0.2.1` bringt zwei kuratierte `q8`-quantisierte Modelle mit, die für statisches Hosting und CI-Runner optimiert sind, und bleibt gleichzeitig vollständig abwärtskompatibel zu älteren `Xenova/*`-Modellen:

| Modell-ID | Größe (`q8`) | Dimensionen | Ideal für |
| :--- | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *(Standard)* | ~22 MB | 384d | Schnelle englischsprachige technische Dokumentation |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | ~93 MB | 384d | Mehrsprachige Websites (über 200 Sprachen & Code, 32k Kontext) |

### Eigenes Modell nutzen (BYOM)

Übergib eine beliebige Hugging-Face-ONNX-Repository-ID (`org/model-name`) oder einen lokalen Ordnerpfad (`./models/my-embedder`) an `plugins.search.model`. Die Ausgabe-Dimensionen werden zur Build-Zeit automatisch erkannt.

## Lokales Caching in CI-Pipelines

Embedding-Modelle werden einmalig nach `~/.docmd-search/models` heruntergeladen und bei Folge-Builds ohne Netzwerkanfragen geladen. Inkrementelle semantische Indizes landen im Cache unter `.docmd/`. Cache beide Pfade in GitHub Actions, damit CI-Builds schnell bleiben:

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

## Seiten ausschließen

Füge `noindex: true` im YAML-Frontmatter einer beliebigen Seite hinzu, um sie sowohl aus dem Stichwort- als auch aus dem semantischen Suchindex auszuschließen.

## Weiterführend

::: grids
    ::: grid
        ::: tile "docmd-search-Bibliothek" url:"/search/" icon:"search" description:"Vollständige API, Quantisierungs-Benchmarks und Anleitung für eigene Modelle." /:::
    :::
    ::: grid
        ::: tile "GitHub-Action-Deployment" url:"../deployment/github-action.md" icon:"upload-cloud" description:"CI-Caching für inkrementelle Builds und semantische Modelle konfigurieren." /:::
    :::
:::
