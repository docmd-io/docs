---
title: "Schnellstart"
description: "Erstelle in unter einer Minute aus einem beliebigen Ordner mit Markdown-Dateien eine statische Dokumentations-Website per npx @docmd/core dev, ganz ohne Konfiguration."
keywords: ["dokumentation aus markdown erstellen", "schnellstart", "zero-config docs", "docmd cli"]
type: guide
---

Um jeden beliebigen Ordner mit Markdown-Dateien (`.md`) in eine interaktive Dokumentations-Website mit Suche, Dark Mode und Seitenleisten-Navigation zu verwandeln, führe einfach `npx @docmd/core dev` unter Node.js 20+ aus. Es sind weder Konfigurationsdateien noch React-Setup oder Bundler-Boilerplate nötig; mit `npx @docmd/core build` kompilierst du statisches HTML nach `site/`, direkt einsatzbereit für GitHub Pages, Cloudflare Pages, Netlify, Vercel oder jeden anderen statischen Hoster.

## Zero-Config-Vorschau starten

Starte den Entwicklungsserver in einem Verzeichnis mit `.md`-Dateien:

::: code-group
```bash [npm]
npx @docmd/core dev
```
```bash [pnpm]
pnpm dlx @docmd/core dev
```
```bash [yarn]
yarn dlx @docmd/core dev
```
```bash [Bun]
bunx @docmd/core dev
```
:::

Deine Website öffnet sich unter `http://127.0.0.1:3000`. Ist Port `3000` bereits belegt, weicht `docmd` automatisch auf den nächsten freien Port aus. Mit `--no-open` verhinderst du das automatische Öffnen eines Browser-Tabs.

Im Zero-Config-Modus erledigt `docmd` diese Grundlagen automatisch:

- **Quellverzeichnis**: durchsucht `docs/`, `src/docs/`, `documentation/`, `content/` oder `.md`-Dateien im Projektstamm
- **Seitenleisten-Navigation**: baut anhand deiner Ordnerhierarchie einen verschachtelten Navigationsbaum
- **Seitentitel**: liest `title` aus dem YAML-Frontmatter oder nutzt die erste `H1`-Überschrift als Fallback
- **Suchindex**: erstellt einen Offline-MiniSearch-Index für alle Seiten
- **Inkrementeller Cache**: speichert den Build-Zustand in `.docmd/` für blitzschnelle Rebuilds beim Speichern

## Ein konfiguriertes Projekt anlegen

Um einen Starter-Ordner `docs/`, eine `.gitignore` und eine typisierte `docmd.config.json` (inklusive `$schema`, `template`, `theme` und `cloud`) zu erzeugen, führe `init` aus:

::: code-group
```bash [npm]
npx @docmd/core init
```
```bash [pnpm]
pnpm dlx @docmd/core init
```
```bash [yarn]
yarn dlx @docmd/core init
```
```bash [Bun]
bunx @docmd/core init
```
:::

Übergib `-y`, um alle Standardwerte ohne interaktive Rückfragen zu übernehmen, oder `--force`, um ein bestehendes Grundgerüst zu überschreiben.

## Für die Produktion bauen und prüfen

Kompiliere dein Markdown in eine statische Website unter `./site/` und führe anschließend `doctor` aus, um Links, Konfiguration und statische Sicherheits-Header zu überprüfen:

::: code-group
```bash [npm]
npx @docmd/core build && npx @docmd/core doctor
```
```bash [pnpm]
pnpm dlx @docmd/core build && pnpm dlx @docmd/core doctor
```
```bash [yarn]
yarn dlx @docmd/core build && yarn dlx @docmd/core doctor
```
```bash [Bun]
bunx @docmd/core build && bunx @docmd/core doctor
```
:::

Veröffentliche `./site/` auf GitHub Pages, Cloudflare Pages, Vercel, Netlify oder einem beliebigen statischen Dateiserver.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Installation" url:"./installation.md" icon:"download" description:"Installiere docmd lokal, global, per Docker oder direkt im Browser." /:::
    :::
    ::: grid
        ::: tile "Projektstruktur" url:"./project-structure.md" icon:"folder-tree" description:"Erfahre, wie Ordner und Dateien in saubere URLs abgebildet werden." /:::
    :::
    ::: grid
        ::: tile "Konfigurationsübersicht" url:"../configuration/index.md" icon:"settings" description:"Passe Templates, Navigation, Plugins und Cloud Relay an." /:::
    :::
:::
