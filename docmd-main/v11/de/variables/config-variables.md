---
title: Konfigurations- & eigene Variablen
description: Wie du eigene Variablen in docmd.config.json definierst, externe Variablendateien lädst und Variablen in Konfigurationsstrings sowie Dokumentationsinhalten interpolierst.
---

Du kannst eigene Variablen direkt in `docmd.config.json` definieren, aus externen JSON-Dateien oder JavaScript-Modulen laden und überall in deiner Dokumentation verwenden.

## Variablen in der Konfiguration definieren

Ergänze einen `variables`-Block in deiner `docmd.config.json`:

```json
{
  "title": "Acme Cloud Docs",
  "variables": {
    "companyName": "Acme Technologies",
    "supportEmail": "support@acme.com",
    "cloud": {
      "apiEndpoint": "https://api.acme.cloud/v2",
      "region": "eu-west-1",
      "maxInstances": 50
    }
  }
}
```

### Zugriff in Markdown

Auf verschachtelte Objekte greifst du über die gewohnte Punktnotation zu:

````markdown
Für Anfragen an unser Operations-Team schreibe an [\{{ supportEmail }}](mailto:\{{ supportEmail }}).

Alle Anfragen sollten an unseren Produktions-Endpunkt gesendet werden:
```bash
curl -X GET \{{ cloud.apiEndpoint }}/status \
  -H "X-Region: \{{ cloud.region }}"
```
````

Beim Build wird das direkt aufgelöst zu:

```bash
curl -X GET https://api.acme.cloud/v2/status \
  -H "X-Region: eu-west-1"
```

### Zugriff auf Konfigurationsvariablen in Client-JavaScript & Playgrounds

Alle in `docmd.config.json` deklarierten Benutzervariablen werden automatisch in die Client-Runtime (`window.__DOCMD_VARIABLES__`) serialisiert und lassen sich in Browser-Skripten, eigenen Tools und interaktiven Playgrounds über `window.docmd.var.get()` abrufen:

```javascript
// Variablen aus docmd.config.json abfragen
const endpoint = window.docmd?.var?.get("cloud.apiEndpoint");
const region = window.docmd?.var?.get("cloud.region");
console.log(`Connecting to ${endpoint} in ${region}`);
```

::: callout tip "1:1-Namenszuordnung" icon:check-circle
Variablenschlüssel entsprechen exakt ihren Namen in Markdown. Wenn du in Markdown `{{ cloud.apiEndpoint }}` schreibst, nutze in JavaScript `window.docmd.var.get("cloud.apiEndpoint")`. Stelle eigenen Variablen niemals `docmd.` voran.
:::

## Variablen in Konfigurationsfeldern nutzen

`docmd` führt **vor** dem Rendern von Seiten-Layouts, Footer-Elementen und Bannern einen einheitlichen Variablen-Registrierungslauf aus.

Daher kannst du sowohl integrierte Variablen (wie `\{{ docmd.buildYear }}` oder `\{{ docmd.version }}`) als auch deine eigenen Variablen direkt in Konfigurationsfeldern verwenden:

```json
{
  "title": "Acme Docs",
  "variables": {
    "companyName": "Acme Cloud Systems"
  },
  "footer": {
    "copyright": "Copyright © \{{ docmd.buildYear }} \{{ companyName }}. Alle Rechte vorbehalten."
  },
  "layout": {
    "banners": {
      "top": {
        "content": "**docmd v\{{ docmd.version }} ist live!** - \{{ title }} läuft in Region \{{ env.DEPLOY_REGION || 'global' }}."
      }
    }
  }
}
```

::: callout tip "Der einheitliche Auflösungszyklus" icon:refresh-cw
1. **Registrierung**: Beim Start von `docmd build` registriert die `VariableRegistry` alle integrierten Variablen (`docmd.buildYear`, `docmd.version` usw.), Umgebungsvariablen sowie deine benutzerdefinierten `variables` aus der Konfiguration.
2. **Konfigurations-Interpolation**: `docmd` durchläuft `docmd.config.json` rekursiv (z. B. `footer.copyright`, `layout.banners`, `title`) und ersetzt alle `{{ variable }}`-Tokens.
3. **Markdown-Rendering**: Die Markdown-Prozessoren verwenden exakt dieselben registrierten Variablen beim Rendern der Seiteninhalte.
4. **Ergebnis**: Website-Footer, Banner und Markdown-Seiten zeigen stets dieselben aufgelösten Werte ganz ohne manuelle Doppelpflege.
:::

## Externe Variablendateien

Für größere Projekte oder gemeinsam genutzte Team-Daten kannst du `"variables"` auf eine externe JSON- oder JavaScript-Datei verweisen lassen:

::: tabs
::: tab "Externe JSON-Datei" icon:file-json
Verweise `variables` auf eine JSON-Datei in deinem Projekt:

```json
{
  "variables": "./data/variables.json"
}
```

Dabei enthält `./data/variables.json`:

```json
{
  "auth": {
    "oauthUrl": "https://auth.acme.com/oauth2/token",
    "clientId": "acme-portal-production"
  },
  "limits": {
    "rateLimitPerMin": 1200
  }
}
```
::: /tab

::: tab "Dynamisches JavaScript-Modul" icon:file-code
Verweise `variables` auf eine JavaScript-Datei, um Werte dynamisch zu berechnen:

```json
{
  "variables": "./data/variables.js"
}
```

Dabei exportiert `./data/variables.js` ein Objekt oder eine Funktion:

```javascript
module.exports = {
  dynamicTimestamp: new Date().toLocaleDateString('de-DE'),
  sdkVersion: require('./package.json').version,
  activeServices: ['auth', 'billing', 'analytics']
};
```
::: /tab
::: /tabs

::: card "Best Practice: Eine einzige Quelle der Wahrheit" icon:check-circle
Mit einem externen JavaScript-Modul kannst du Versionsnummern direkt aus deiner `package.json` importieren oder interne Build-Artefakte auslesen, sodass deine Dokumentation immer synchron zu deinen Software-Releases bleibt.
:::
