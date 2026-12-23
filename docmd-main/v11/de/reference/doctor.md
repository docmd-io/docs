---
title: "Doctor & Sicherheits-Audit"
description: "Führe docmd doctor aus, um Konfigurationen, defekte Links, Überschriften-Anker, Engines, Plugins und statische Sicherheit mit lite-audit zu prüfen."
type: reference
---

`docmd doctor` ist ein integrierter, Workspace-bewusster Diagnose- und statischer Sicherheitsprüfer auf Basis von [`lite-audit`](/lite-audit/). Führe ihn lokal oder in deiner CI aus, um defekte Links, ungültige Konfigurationsschlüssel, fehlende Assets, geleakte Zugangsdaten und unsichere HTML-Muster noch vor dem Deployment zu entdecken.

![Illustration zu Doctor-Diagnose und statischem Sicherheits-Scan](/assets/images/docs/doctor-security-audit.webp){.size-large .align-centre}

## Doctor ausführen

```bash
# Vollständige Diagnose für deine Website oder deinen Workspace starten
npx @docmd/core doctor

# Sichere Probleme automatisch beheben, wo unterstützt
npx @docmd/core doctor --fix

# Strukturiertes JSON für CI-Pipelines ausgeben
npx @docmd/core doctor --json
```

Am Ende von `docmd build` wird automatisch eine knappe einzeilige Doctor-Zusammenfassung angehängt, sobald Auffälligkeiten bestehen (laufen alle Prüfungen sauber durch, bleibt sie still).

## Was Doctor prüft

| Kategorie | Durchgeführte Prüfungen |
| :--- | :--- |
| **Konfiguration & Schema** | Validiert `docmd.config.*` gegen `docmd.schema.json`, markiert unbekannte oder veraltete Schlüssel und prüft Root-/Präfix-Regeln in Workspaces. |
| **Links & Überschriften-Anker** | Prüft jeden internen Link, jedes `#heading`-Fragment und jeden Navigationseintrag über einzelne Websites und Multi-Projekt-Workspaces hinweg. |
| **Lokale Assets & Container** | Prüft, ob referenzierte Bilder, `src`-Playground-Skripte, dateibasierte `diff`-Pfade und statische Einträge unter `public/` auf der Festplatte vorhanden sind. |
| **Routen & verwaiste Dateien** | Erkennt doppelte Ausgaberouten und nicht referenzierte Markdown-Dateien. |
| **Engines & Plugins** | Prüft die aktive Ausführungs-Engine (`js`, natives `rust`-Binary oder `python` >= 3.8), Plugin-Deskriptoren sowie Icon- und Modell-Caches. |
| **Sicherheit & Datenschutz (`lite-audit`)** | Scannt nach geleakten Zugangsdaten/API-Schlüsseln, unsicheren Inline-Skripten oder `javascript:`-URLs, Path-Traversal-Versuchen und unerwünschten Telemetrie-Lecks. |

## Einsatz in CI-Pipelines

Übergib `--strict` an `build` oder führe `doctor --json` in GitHub Actions aus, damit Pull Requests bei defekten Links oder Sicherheitsfunden fehlschlagen:

```yaml ".github/workflows/docs.yml"
- name: Build and audit documentation
  run: |
    npx @docmd/core build --strict
    npx @docmd/core doctor
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "lite-audit-Bibliothek" url:"/lite-audit/" icon:"shield-check" description:"Entdecke den eigenständigen statischen Sicherheits- und Datenschutzprüfer hinter docmd doctor." /:::
    :::
    ::: grid
        ::: tile "Sicherheit & HTML-Richtlinie" url:"../configuration/security.md" icon:"lock" description:"HTML-Bereinigung, strenge Link-Prüfungen und security.allowEnv konfigurieren." /:::
    :::
:::
