---
title: "Sicherheit & HTML-Richtlinie"
description: "Konfiguriere HTML-Bereinigung, strikte Link-Prüfungen, erlaubte iframe-Hosts und explizite Freigaben von Umgebungsvariablen in docmd."
type: reference
---

`docmd` setzt ein mehrstufiges Sicherheitsmodell durch, das kompilierte Websites vor Cross-Site Scripting (XSS), unsicheren Einbettungen, geleakten Secrets und ungeprüften Drittanbieter-URLs schützt. Kombiniere diese Konfigurationsregeln mit `docmd doctor` (angetrieben von `lite-audit`), um jeden Build vor dem Deployment zu prüfen.

## Minimale Konfiguration

```json "docmd.config.json"
{
  "security": {
    "html": "allow",
    "strictLinkSanitizing": true,
    "allowedIframeHosts": [
      "youtube.com",
      "vimeo.com",
      "codesandbox.io",
      "stackblitz.com"
    ],
    "allowEnv": ["DOCS_VERSION", "SITE_STAGE"]
  }
}
```

## Optionsreferenz

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `security.html` | `"allow" \| "escape" \| "strip"` | `"allow"` | Steuert den Umgang mit rohen HTML-Blöcken in Markdown (älterer Alias: `htmlPolicy`). |
| `security.strictLinkSanitizing` | `boolean` | `true` | Blockiert `javascript:`-, `vbscript:`- und unsichere `data:`-URLs in Markdown-Links und Containern. |
| `security.allowedIframeHosts` | `string[]` | Integrierte Embed-Hosts | Beschränkt die zulässigen iframe-Embed-Origins für `::: embed`. |
| `security.allowEnv` | `string[]` | `[]` | Explizite Allowlist von Umgebungsvariablen, die über `{{ env.* }}` in Markdown ausgelesen werden dürfen. |

## Richtlinie zur HTML-Verarbeitung

| Modus | Verhalten | Empfohlener Einsatz |
| :--- | :--- | :--- |
| `"allow"` *(Standard)* | Rendert rohe HTML-Elemente als DOM-Knoten. | Vertrauenswürdige Repositories mit eigenen Widgets oder `layout: blank`-Seiten. |
| `"escape"` | Wandelt rohe HTML-Tags in sichere Entities um (`&lt;div&gt;`). | Öffentliche Repositories, die externe Pull Requests annehmen. |
| `"strip"` | Entfernt rohe HTML-Tags vollständig aus der kompilierten Ausgabe. | Strenge Umgebungen, die reine Markdown-Ausgabe verlangen. |

::: callout warning "allow nur in vertrauenswürdigen Repositories verwenden" icon:alert-triangle
Wenn `security.html` auf `"allow"` steht, werden `<script>`-Tags in Markdown-Dateien im Browser der Lesenden ausgeführt. Verwende `"escape"` oder `"strip"`, sobald nicht vertrauenswürdige Mitwirkende Inhalte einreichen können.
:::

## Isolation externer Links und iframe-Sandboxing

- **Externe Links**: Jeder `external:`-Link und jede externe Container-Aktion erhält automatisch `target="_blank" rel="noopener noreferrer"`.
- **Sandboxed Embeds**: `::: embed` rendert `<iframe>`-Widgets über `embed-lite` mit Sandbox-Beschränkungen, die den Zugriff auf das übergeordnete DOM und Top-Level-Navigation-Hijacking verhindern.
- **Allowlist für Umgebungsvariablen**: Nur Variablen, die explizit in `security.allowEnv` aufgeführt sind (oder mit `DOCMD_VAR_` beginnen), können in Markdown-Seiten interpoliert werden. So werden versehentliche Secret-Leaks aus CI-Runnern verhindert.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Doctor & Sicherheits-Audit" url:"../reference/doctor.md" icon:"shield-check" description:"Führe statische Sicherheits-, CSP- und Link-Audits mit docmd doctor und lite-audit aus." /:::
    :::
    ::: grid
        ::: tile "Umgebungsvariablen" url:"../variables/environment-variables.md" icon:"key-round" description:"Füge Build-Time-CI-Variablen sicher über DOCMD_VAR_* und security.allowEnv ein." /:::
    :::
:::
