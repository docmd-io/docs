---
title: "JavaScript-Engine"
description: "Referenz zu @docmd/engine-js, der standardmäßigen, abhängigkeitsfreien Node.js-Execution-Engine von docmd."
type: engine
---

`@docmd/engine-js` ist die standardmäßige Execution Engine, die direkt mit `@docmd/core` ausgeliefert wird. Sie basiert vollständig auf Node.js-Bordmitteln (`fs/promises` und `child_process.execFile`), benötigt keine native Kompilierung und keine zusätzlichen Runtimes und läuft auf jeder Plattform mit Node.js 20 oder neuer identisch.

## Engine aktivieren

Die JavaScript-Engine ist standardmäßig aktiv. Wenn du sie explizit in `docmd.config.json` angeben möchtest:

```json "docmd.config.json"
{
  "engine": "js"
}
```

## Unterstützte Plattformen und Laufzeit

- **Runtime**: Node.js 20+ (macOS, Linux, Windows, Docker, CI-Runner, ARM64, x64, musl, glibc).
- **Keine nativen Binaries**: Wird niemals durch Firmen-Registries, Alpine-Linux-musl-Images oder stark eingeschränkte Sandbox-Container blockiert.
- **Universeller Fallback**: Selbst wenn `"rust"` oder `"python"` konfiguriert ist, dient `@docmd/engine-js` automatisch als Fallback, falls auf einem Host das native Binary oder der Interpreter fehlt.

## Stärken und Abwägungen

- **Vollständige Aufgabenabdeckung**: Implementiert alle 12 isolierten Aufgaben (`file:*`, `git:*`, `search:*`) samt deterministischem inkrementellem Caching über `.docmd/`.
- **Kein Serialisierungs-Overhead**: Läuft direkt im Prozess der Node.js-Event-Loop und vermeidet Marshalling-Kosten zwischen Prozessen bei kleinen bis mittleren Dokumentationsseiten (unter ca. 500 Seiten).
- **Wann ein Wechsel lohnt**: Bei Repositories mit tausenden Seiten oder rechenintensivem semantischem Vektor-Chunking und Quantisierung parallelisiert die [Rust-Engine](./rust.md) Dateizugriffe und Vektorarithmetik über native Threads.

## Plugin- und API-Integration

Plugins starten Aufgaben über `ctx.runWorkerTask(taskType, payload)`, statt direkt auf Engine-Interna zuzugreifen. Sieh dir das [Plugin-SDK](../api/plugins.md) und die [Node- & Runtime-Utilities](../api/node.md) für die programmatische Nutzung von `loadEngine()` und `registerEngine()` an.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Engines-Übersicht" url:"./index.md" icon:"cpu" description:"Vergleiche die JavaScript-, Rust- und Python-Engine direkt miteinander." /:::
    :::
    ::: grid
        ::: tile "Rust-Engine" url:"./rust.md" icon:"zap" description:"Beschleunige große Workspaces mit nativen NAPI-RS-Binaries." /:::
    :::
:::
