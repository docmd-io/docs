---
title: "Execution Engines"
description: "Vergleiche die drei isolierten Execution Engines von docmd (JavaScript, Rust und Python), konfiguriere die Engine-Auswahl und verstehe den automatischen Fallback."
type: engine
---

`docmd` trennt die Markdown-Orchestrierung von rechenintensiven I/O-Operationen, Git-Verlaufsabfragen und Vektorberechnungen über einen isolierten **Execution-Engine**-Vertrag. Wähle frei zwischen drei offiziellen Engines (`js`, `rust` und `python`), ohne Änderungen an deinen Markdown-Dateien oder Plugins vornehmen zu müssen.

![Illustration der Architektur der Execution Engines](/assets/images/docs/engines-architecture.webp){.size-large .align-centre}

## Verfügbare Engines

| Engine | Konfigurationswert | Paket | Laufzeitanforderung | Ideal für |
| :--- | :--- | :--- | :--- | :--- |
| **[JavaScript](./js.md)** *(Standard)* | `"js"` | `@docmd/engine-js` | Node.js 20+ (integriert) | Jedes Projekt standardmäßig; keine nativen Binaries oder Zusatzabhängigkeiten |
| **[Rust](./rust.md)** | `"rust"` | `@docmd/engine-rust` | Vorkompiliertes NAPI-RS-Plattform-Binary | Große Monorepo-Workspaces, schnelles paralleles Datei-I/O und semantische Vektorberechnungen |
| **[Python](./python.md)** | `"python"` | `@docmd/engine-python` | Python 3.8+ | Python-orientierte Teams und CI-Runner mit Python-Tooling |

## Eine Engine aktivieren

Setze `engine` auf oberster Ebene in `docmd.config.json` (Standard ist `"js"`, wenn die Angabe fehlt):

```json "docmd.config.json"
{
  "engine": "rust"
}
```

Wenn du `"rust"` oder `"python"` konfigurierst, installiert `docmd` das Engine-Paket bei Bedarf automatisch nach und fällt transparent auf `"js"` zurück, falls auf dem Zielsystem kein natives Binary oder keine passende Python-Runtime verfügbar ist.

## Gemeinsamer Sandbox-Aufgabenvertrag

Alle drei Engines implementieren exakt dieselbe freigegebene Liste von 12 Worker-Aufgaben:

- **Dateisystem**: `file:discover`, `file:read`, `file:readBatch`, `file:write`, `file:exists`
- **Git-Metadaten**: `git:log`, `git:status`
- **Suche und Vektoren**: `search:index`, `search:chunk`, `search:chunkBatch`, `search:quantize`, `search:cosine`

Da jede Engine derselben typisierten Schnittstelle folgt, verändert ein Wechsel der Engine niemals das erzeugte HTML, die URLs oder das Verhalten von Plugins.

## Engine-Diagnose

Führe `docmd doctor` aus, um vor dem Deployment zu prüfen, ob dein konfiguriertes Engine-Binary oder dein Python-Interpreter sauber aufgelöst wird und alle Prüfungen besteht.

## Engines im Detail

::: grids
    ::: grid
        ::: tile "JavaScript-Engine" url:"./js.md" icon:"cpu" badge:"Standard" description:"Abhängigkeitsfreie Node.js-Engine, die in jeder docmd-Installation enthalten ist." /:::
    :::
    ::: grid
        ::: tile "Rust-Engine" url:"./rust.md" icon:"zap" description:"Nativer NAPI-RS-Beschleuniger mit plattformspezifischen Binaries ohne postinstall." /:::
    :::
    ::: grid
        ::: tile "Python-Engine" url:"./python.md" icon:"terminal" description:"Persistenter Python-3.8+-Stdio-JSON-RPC-Worker mit automatischem Idle-Shutdown." /:::
    :::
:::
