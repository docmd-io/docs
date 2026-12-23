---
title: "GitHub Action"
description: "Baue und veröffentliche docmd-Dokumentationen auf GitHub Pages mit der offiziellen GitHub Action docmd-io/deploy."
---

Die GitHub Action `docmd-io/deploy` kompiliert deine Dokumentationsseite und stellt den Pfad zum erzeugten Build-Artefakt für nachfolgende Deployment-Schritte bereit.

::: button "Auf dem GitHub Marketplace ansehen" external:https://github.com/marketplace/actions/build-and-deploy-documentation-with-docmd icon:github
::: button "Quellcode" external:https://github.com/docmd-io/deploy icon:code

::: callout tip "Startest du ein neues Projekt?" icon:rocket
Nutze das [Starter-Template](./starter-template) für neue Repositories. Die eigenständige GitHub Action ist dafür gedacht, die docmd-Kompilierung in **bestehende** Repositories zu integrieren.
:::

## Workflow-Konfiguration

Füge die Action in `.github/workflows/docs.yml` hinzu:

```yaml ".github/workflows/docs.yml"
name: Deploy Docs

on:
  push:
    branches: [main]

permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  docs:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deploy.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/cache@v4
        with:
          path: |
            .docmd
            ~/.docmd-search/models
          key: docmd-cache-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
          restore-keys: |
            docmd-cache-${{ runner.os }}-

      - uses: docmd-io/deploy@v1
        id: build

      - uses: actions/upload-pages-artifact@v3
        with:
          path: ${{ steps.build.outputs.site-dir }}

      - uses: actions/deploy-pages@v4
        id: deploy
```

## Wiederverwendbarer Workflow

Für eine Einrichtung ohne Boilerplate kannst du direkt auf den bereitgestellten wiederverwendbaren Workflow verweisen:

```yaml ".github/workflows/docs.yml"
on:
  push:
    branches: [main]

jobs:
  docs:
    uses: docmd-io/deploy/.github/workflows/deploy.yml@v1
```

## Ein- und Ausgaben der Action

### Eingaben (Inputs)

| Parameter | Typ | Standard | Technische Beschreibung |
| :--- | :--- | :--- | :--- |
| `node` | `string` | `"20"` | Zielversion der Node.js-Runtime für die Build-Ausführung. |

### Ausgaben (Outputs)

| Parameter | Technische Beschreibung |
| :--- | :--- |
| `site-dir` | Relativer Pfad zum kompilierten Ausgabeverzeichnis der statischen Website (z. B. `site/`). |

## Schritte bei der Build-Ausführung

Die Action führt intern folgenden Ablauf aus:

1. **Umgebung einrichten**: Konfiguriert die angegebene Node.js-Version.
2. **Automatische Konfigurationserkennung**: Durchsucht bis zu zwei Verzeichnisebenen nach `docmd.config.json`, `docmd.config.js` oder `docmd.config.ts`.
3. **Automatische Initialisierung**: Wird keine Konfiguration gefunden, startet sie automatisch `npx @docmd/core init`.
4. **Abhängigkeiten auflösen**: Führt `npm ci` aus, falls eine `package.json` vorhanden ist; installiert ansonsten direkt `@docmd/core`.
5. **Statische Website bauen**: Führt `npx @docmd/core build` aus und erfasst den Pfad des Ausgabeverzeichnisses.

## Einrichtung von GitHub Pages im Repository

Konfiguriere GitHub Pages für das Deployment über **GitHub Actions**:

1. Öffne dein Repository auf GitHub.
2. Gehe zu **Settings : Pages**.
3. Wähle unter **Build and deployment : Source** die Option **GitHub Actions**.

## Unterpfade & eigene Domains

### Deployment unter einem Unterpfad

GitHub Pages liefert Projekt-Websites unter einem Unterpfad aus (`https://<username>.github.io/<repository>/`). Gib deine vollständige Website-URL in `docmd.config.json` an:

```json "docmd.config.json"
{
  "url": "https://username.github.io/my-repo"
}
```

docmd extrahiert das Pfadpräfix `/my-repo/` automatisch und wendet es auf interne Asset-Verweise und Navigationslinks an.

### Eigene Domains

So richtest du eine eigene Domain ein:

1. Lege eine `CNAME`-Datei mit deinem Hostnamen (z. B. `docs.example.com`) im Verzeichnis `docs/` ab.
2. Aktualisiere die Eigenschaft `url` in `docmd.config.json` passend zu deiner Domain.
3. Konfiguriere die benutzerdefinierte Domain unter **Settings : Pages : Custom domain**.

::: callout tip "Versionen von Actions fixieren" icon:shield-check
Fixiere Workflow-Schritte in Produktionsumgebungen auf explizite Versions-Tags (z. B. `uses: docmd-io/deploy@v1.0.0`), um unerwartete Breaking Changes zu vermeiden.
:::
