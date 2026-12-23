---
title: "Deployment"
description: "Veröffentliche mit docmd erzeugte statische Dokumentationen über Zero-Config-Templates, selbstgehostete Webserver, Docker oder Cloud-Plattformen."
---

docmd kompiliert statische Dokumentations-Websites in eigenständige Ausgabeverzeichnisse (Standard: `site/`), die keinerlei serverseitige Laufzeitumgebung benötigen.

![Illustration der Deployment-Pipeline für statische Websites](/assets/images/docs/deployment-pipeline.webp){.size-large .align-centre}

```bash
npx @docmd/core build
```

## Die passende Deployment-Methode wählen

Wähle das Deployment-Muster entsprechend deiner Infrastruktur:

| Strategie | Hauptanwendungsfall | Zielplattform |
| :--- | :--- | :--- |
| **[Starter-Template](./starter-template)** | Schnelles Anlegen neuer Repositories mit vorkonfigurierten GitHub Actions. | GitHub Pages |
| **[GitHub Action](./github-action)** | Automatisierte CI/CD-Integration für bestehende Quellcode-Repositories. | GitHub Pages / eigene CI |
| **[Deployer-CLI-Tool](./deployer)** | Automatische Erzeugung von Server-Konfigurationen und Container-Dateien. | Docker, NGINX, Caddy, Vercel, Netlify |

## Starter-Template

Der schnellste Weg für eigenständige Dokumentationsprojekte. Klone das offizielle Template-Repository mit einer Standard-`docmd.config.json`, Beispielseiten und einem vorkonfigurierten GitHub-Actions-Workflow für automatische Deployments bei jedem Push.

::: button "Anleitung zum Starter-Template" ./starter-template /:::

## GitHub Action

Die GitHub Action `docmd-io/deploy` kompiliert deine Dokumentation und stellt den Pfad des Ausgabeverzeichnisses für nachgelagerte Deployment-Schritte bereit. Ideal, um docmd in bestehende CI/CD-Pipelines einzubinden, ohne die Projektstruktur umbauen zu müssen.

: [Anleitung zur GitHub Action](./github-action)

## Deployer-Tool

Der Befehl `deploy` liest deine `docmd.config.json` aus und erzeugt produktionsreife Konfigurationsdateien passend zu deinen Projekteinstellungen, SPA-Routing-Optionen und Asset-Verzeichnissen:

```bash
# Selbstgehostete Infrastruktur
npx @docmd/core deploy --docker          # Multi-Stage-Dockerfile + .dockerignore
npx @docmd/core deploy --nginx           # Produktionsreife NGINX-Konfiguration
npx @docmd/core deploy --caddy           # Caddyfile mit automatischem HTTPS

# Cloud- & Serverless-Plattformen
npx @docmd/core deploy --github-pages    # GitHub-Actions-Workflow
npx @docmd/core deploy --vercel          # vercel.json-Konfiguration
npx @docmd/core deploy --netlify         # netlify.toml-Konfiguration
```

: [Deployer-CLI-Referenz](./deployer)

## Unterstützte Hosting-Plattformen

* **[Docker-Image](./docker)**: Offizielles Multi-Architektur-Image für containerisierte Umgebungen.
* **[NGINX](./nginx)**: Selbstgehostete Reverse-Proxy-Konfiguration.
* **[Caddy](./caddy)**: Selbstgehosteter Webserver mit automatischer TLS-Zertifikatsverwaltung.
* **[Vercel](./vercel)**: Cloud-Deployment-Konfiguration mit Optimierung statischer Assets.
* **[Netlify](./netlify)**: Git-gestütztes Continuous Deployment.
* **[Cloudflare Pages](./cloudflare-pages)**: Edge-natives Hosting für statische Websites mit integriertem CI/CD.
* **[Firebase Hosting](./firebase)**: Google-CDN-Deployment mit GitHub-Actions-Integration.

## Checkliste für den Produktivbetrieb

1. **Kanonische Website-URL**: Gib `url` in `docmd.config.json` an, damit korrekte Canonical-Tags, OpenGraph-URLs und Sitemap-Einträge erzeugt werden.
2. **Pfad-Weiterleitungen**: Erhalte ältere URL-Pfade bei Migrationen über die Konfiguration `redirects`.
3. **Analytics-Integration**: Aktiviere das Plugin `analytics`, um Besucherzahlen und Suchmetriken auszuwerten.
4. **KI-Kontextdateien**: Aktiviere das Plugin `llms`, um maschinenlesbare Dateien `llms.txt` und `llms-full.txt` auszugeben.

::: callout tip "Eigene 404-Seiten" icon:info
docmd kompiliert eine eigenständige `404.html` direkt in das Ausgabeverzeichnis deiner Website. Die meisten statischen Hoster liefern diese Datei bei unbekannten Routen automatisch aus.
:::
