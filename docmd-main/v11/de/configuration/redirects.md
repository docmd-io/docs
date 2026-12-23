---
title: "Weiterleitungen & 404-Seiten"
description: "Konfiguriere statische HTML-Weiterleitungen, Redirect-Regeln und individuell gestaltete 404-Fehlerseiten in docmd.config.json ganz ohne Backend-Server."
---

Statische Hosting-Umgebungen verfügen über keine dynamischen serverseitigen Routing-Engines (wie Nginx-Rewrite-Regeln). `docmd` erzeugt stattdessen native HTML-Mechanismen, um URL-Weiterleitungen und eigene Fehlerseiten automatisch abzubilden.

## Serverlose HTML-Weiterleitungen

Leite Zugriffe von alten URLs auf neue Zielseiten weiter, indem du Pfadzuordnungen im `redirects`-Objekt angibst:

```json "docmd.config.json"
{
  "redirects": {
    "/setup": "/getting-started/installation", 
    "/v1/api": "/api-reference"                  
  }
}
```

### Technischer Weiterleitungsmechanismus

Für jede konfigurierte Weiterleitung erzeugt der Compiler eine `index.html`-Datei an der alten Route mit einem `<meta http-equiv="refresh">`-HTML-Tag:

1. **Sofortige Weiterleitung**: Besuchende werden unmittelbar beim Aufruf auf die neue Zielroute weitergeleitet.
2. **Erhalt der SEO-Relevanz**: Suchmaschinen erkennen die Meta-Refresh-Weiterleitung und bewahren Link-Equity sowie Indexierungsautorität.
3. **Analytics-Tracking**: Clientseitige Analytics-Skripte können eingehende Seitenaufrufe noch vor der Weiterleitung erfassen.

## Individuell gestaltete 404-Fehlerseiten

Wenn Besuchende eine nicht existierende URL aufrufen, liefern statische Hosting-Plattformen die Datei `404.html` im Root aus. `docmd` erstellt standardmäßig eine eigene `404.html`-Seite, die das Branding, die Seitenleisten-Navigation und die SPA-Runtime deiner Website übernimmt.

### Inhalte der 404-Fehlerseite anpassen

Passe Titel und Fehlertext deiner 404-Seite in `docmd.config.json` an:

```json "docmd.config.json"
{
  "notFound": {
    "title": "404: Page Not Found",
    "content": "We couldn't locate the requested page. Use the sidebar navigation to return to active documentation."
  }
}
```

::: callout tip "Fehlerseiten lokal testen" icon:lightbulb
Der lokale `docmd`-Entwicklungsserver liefert bei fehlenden Dateirouten automatisch deine angepasste 404-Seite aus.
:::
