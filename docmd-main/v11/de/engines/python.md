---
title: "Python-Engine"
description: "Führe docmd-Worker-Aufgaben über einen persistenten Python-3.8+-JSON-RPC-Worker mit @docmd/engine-python aus."
type: engine
---

`@docmd/engine-python` führt die isolierten Worker-Aufgaben von `docmd` über einen persistenten Python-3-Worker (`>= 3.8`) per Stdio-JSON-RPC (`python/runner.py --listen`) aus. Der Prozess bleibt über gebündelte Build-Operationen hinweg aktiv, beendet sich nach 30 Sekunden Leerlauf automatisch und fällt auf `@docmd/engine-js` zurück, falls kein Python 3.8+ installiert ist.

## Engine aktivieren

Setze `"engine": "python"` in `docmd.config.json`:

```json "docmd.config.json"
{
  "engine": "python"
}
```

## Unterstützte Plattformen und Laufzeit

- **Voraussetzung**: Python 3.8 oder neuer unter macOS, Linux oder Windows.
- **Suchreihenfolge für den Interpreter**:
  1. Umgebungsvariable `DOCMD_PYTHON` (expliziter Pfad zum Binary, praktisch in virtuellen Umgebungen oder Conda)
  2. `python3` im `PATH`
  3. `python` im `PATH`
- **Automatischer Fallback**: Wird kein kompatibler Python-3.8+-Interpreter gefunden, wechselt `docmd` nahtlos auf `@docmd/engine-js`.

```bash
DOCMD_PYTHON=/opt/venv/bin/python3 npx @docmd/core build
```

## Stärken und Abwägungen

- **Persistenter JSON-RPC-Worker**: Vermeidet das wiederholte Starten von Python pro Datei, indem ein einzelner Stdio-Worker während des Builds offen bleibt, mit einem Einmal-Fallback, falls der Stream geschlossen wird.
- **Volle Aufgabenparität**: Unterstützt exakt dieselben 12 freigegebenen Aufgaben (`file:*`, `git:*`, `search:*`) wie die JavaScript- und Rust-Engine.
- **Abwägung**: Die JSON-Serialisierung über Stdio verursacht bei vielen kleinen Einzelaufrufen mehr IPC-Overhead als das prozessinterne `"js"` oder natives `"rust"`. Am besten geeignet für Python-zentrierte CI-Umgebungen oder Teams, die `docmd` zusammen mit Python-Toolchains erweitern.

## Plugin- und API-Integration

Plugins rufen Aufgaben transparent über `ctx.runWorkerTask(...)` auf. Führe `docmd doctor` aus, um zu bestätigen, dass `DOCMD_PYTHON` bzw. `python3` erkannt wird und mindestens Version `3.8` erfüllt.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Engines-Übersicht" url:"./index.md" icon:"cpu" description:"Vergleiche die Execution Engines für JavaScript, Rust und Python." /:::
    :::
    ::: grid
        ::: tile "JavaScript-Engine" url:"./js.md" icon:"cpu" description:"Standardmäßige, abhängigkeitsfreie Node.js-Engine." /:::
    :::
:::
