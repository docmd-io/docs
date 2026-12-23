---
title: "Rust-Engine"
description: "Beschleunige große docmd-Workspaces und semantische Vektor-Workloads mit @docmd/engine-rust und vorkompilierten NAPI-RS-Binaries je Plattform."
type: engine
---

`@docmd/engine-rust` ist eine in Rust kompilierte native NAPI-RS-Execution-Engine für multithreaded Dateierkennung, gebündelte Festplattenlesezugriffe, Git-Metadatenabfragen und Int8-Quantisierung semantischer Vektoren. Sie liefert vorkompilierte plattformspezifische npm-Pakete über `optionalDependencies` aus, ganz ohne `postinstall`-Skripte und ohne lokale Rust-Toolchain.

## Engine aktivieren

Setze `"engine": "rust"` in `docmd.config.json` (oder installiere `@docmd/engine-rust` direkt):

```json "docmd.config.json"
{
  "engine": "rust"
}
```

Wenn `"engine": "rust"` gesetzt ist, installiert `docmd` bei Bedarf automatisch `@docmd/engine-rust` nach, falls es noch nicht in deinen Projektabhängigkeiten steht.

## Unterstützte Plattformen und plattformspezifische Binaries

npm, pnpm, yarn und Bun laden über `optionalDependencies` ausschließlich das eine native Binary herunter, das zu deinem Betriebssystem und deiner CPU-Architektur passt:

| Plattform-Paket | Zielsystem | Binary |
| :--- | :--- | :--- |
| `@docmd/engine-rust-darwin-arm64` | macOS Apple Silicon | `docmd-engine-darwin-arm64.node` |
| `@docmd/engine-rust-darwin-x64` | macOS Intel | `docmd-engine-darwin-x64.node` |
| `@docmd/engine-rust-linux-x64` | Linux x64 (glibc) | `docmd-engine-linux-x64.node` |
| `@docmd/engine-rust-linux-arm64` | Linux ARM64 (glibc) | `docmd-engine-linux-arm64.node` |
| `@docmd/engine-rust-win32-x64` | Windows x64 | `docmd-engine-win32-x64.node` |

Auf nicht unterstützten Zielsystemen (wie Linux musl oder 32-Bit-Hosts) fällt `@docmd/engine-rust` ohne Build-Fehler auf `@docmd/engine-js` zurück.

## Stärken und Abwägungen

- **Wo sie glänzt**: Große Multi-Projekt-Workspaces (500+ Markdown-Seiten), gebündelte Dateilesezugriffe (`file:readBatch`), rekursive Glob-Erkennung (`file:discover`) sowie Int8-Vektorquantisierung und Kosinus-Ähnlichkeit (`search:quantize`, `search:cosine`).
- **Batching zahlt sich aus**: Jeder Übergang über die Node-zu-Rust-NAPI-Grenze verursacht kleine Serialisierungskosten. `docmd` bündelt Aufgaben (`file:readBatch`, `search:chunkBatch`), sodass der native Durchsatz den Grenz-Overhead deutlich übertrifft; bei sehr kleinen Seiten (< 50 Seiten) sind `"js"` und `"rust"` nahezu gleich schnell.
- **Keine `postinstall`-Skripte**: Sicher in strikten `pnpm`-Builds und CI-Umgebungen mit `--ignore-scripts`.

## Plugin- und API-Integration

Eigene Plugins nutzen automatisch die Rust-beschleunigten Aufgaben, sobald sie `ctx.runWorkerTask(...)` aufrufen. Prüfe jederzeit mit `docmd doctor`, ob das native Binary korrekt aufgelöst wird.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Engines-Übersicht" url:"./index.md" icon:"cpu" description:"Vergleiche alle drei Execution Engines und den gemeinsamen Aufgabenvertrag." /:::
    :::
    ::: grid
        ::: tile "Python-Engine" url:"./python.md" icon:"terminal" description:"Nutze die persistente Python-3.8+-Worker-Engine." /:::
    :::
:::
