---
title: Client-Runtime & Personalisierung
description: Nutze das clientseitige SDK docmd-runtime.js und window.docmd für Live-Benutzersitzungen, interaktive Codeblöcke und dynamische Personalisierung ohne Neuladen der Seite.
---

`docmd` enthält das leichtgewichtige, headless Client-Runtime-Skript `docmd-runtime.js`, das automatisch in jedem Layout-Template gebündelt ist (einschließlich des Default-Templates und weiterer Themes wie `summer`).

Die Runtime stellt die Browser-API `window.docmd` bereit, mit der du Variablen anhand von Benutzer-Authentifizierung, gewählten Umgebungen oder Formulareingaben dynamisch aktualisieren kannst, ohne die Seite neu zu laden.

## Variablen als dynamisch markieren

Deklariere in deiner `docmd.config.json`, welche Variablenschlüssel dynamisch sind:

```json
{
  "variables": {
    "dynamic": [
      "user.name",
      "user.apiKey",
      "selectedProject",
      "activeRegion"
    ]
  }
}
```

Beim Kompilieren verpackt `docmd` jede als dynamisch markierte (oder mit `user.` beginnende) Variable in einen reaktiven Marker:

```html
<span data-docmd-var="user.apiKey" class="docmd-var">pk_test_sample</span>
```

## Browser-JavaScript-API

Die Client-Runtime bietet eine klare, ergonomische API:

::: grids
    ::: grid
        ::: card "Variablen setzen" icon:sliders
        `window.docmd.var.set(key, val)`
        Aktualisiert Variablenwerte im DOM, in Textknoten und in Code-Snippets in Echtzeit.
        :::
    :::
    ::: grid
        ::: card "Variablen abrufen" icon:search
        `window.docmd.var.get(key)`
        Liest den aktuellen Wert einer beliebigen registrierten Runtime-Variable aus.
        :::
    :::
::: /grids

::: grids
    ::: grid
        ::: card "Variablen auflisten" icon:list
        `window.docmd.var.list()`
        Gibt ein Objekt mit allen aktuell registrierten dynamischen Variablen und ihren Werten zurück.
        :::
    :::
    ::: grid
        ::: card "DOM synchronisieren" icon:refresh-cw
        `window.docmd.var.sync()`
        Durchsucht neu eingefügtes HTML oder dynamisch geladene Komponenten erneut und aktualisiert deren Marker.
        :::
    :::
::: /grids

### Code-Beispiel: Variablen aktualisieren

```javascript
// Eine einzelne Variable setzen
window.docmd.var.set('user.apiKey', 'sk_live_99882244');

// Mehrere Variablen gleichzeitig setzen
window.docmd.var.set({
  'user.name': 'Sarah Connor',
  'activeRegion': 'eu-central-1'
});
```

Alle `<span data-docmd-var="...">`-Elemente und Tokens in Codeblöcken aktualisieren sich sofort im DOM.

## Beispiel: Interaktive Code-Snippets

Eine der stärksten Anwendungen der Runtime-Personalisierung besteht darin, Leser API-Endpunkte direkt mit ihren eigenen Schlüsseln testen zu lassen:

````markdown
### Bei der API authentifizieren

Führe folgenden Befehl in deinem Terminal aus:

```bash
curl -X GET https://api.acme.com/v1/profile \
  -H "Authorization: Bearer \{{ user.apiKey || 'YOUR_API_KEY' }}"
```
````

### Interaktive Live-Demo für Variablen

Nutze den Playground unten, um `user.apiKey` in der Browser-Runtime zu verändern. Sobald du den Code ausführst oder den Schlüssel anpasst, aktualisiert `docmd-runtime` sofort alle Variablen-Referenzen auf der gesamten Seite:

::: playground title="Interaktiver Variablen-Tester" icon:braces live
```js
// Reaktive Variable user.apiKey in der Browser-Runtime ändern
const demoKey = "sk_live_" + Math.random().toString(36).substring(2, 10);
docmd.var.set("user.apiKey", demoKey);

console.log("user.apiKey aktualisiert auf:", docmd.var.get("user.apiKey"));
return `Aktiver API-Schlüssel: ${demoKey}`;
```
:::

Der Codeblock darunter wird in Echtzeit neu gerendert, sobald sich die Variablen ändern:

```bash
curl -X GET https://api.acme.com/v1/profile \
  -H "Authorization: Bearer {{ user.apiKey || 'YOUR_API_KEY' }}"
```

::: callout tip "Schutz vor DOM-XSS" icon:shield-check
Die `docmd-runtime.js`-Engine aktualisiert reaktive DOM-Elemente strikt über `.textContent`. Variablenwerte werden niemals als Roh-HTML oder Skript interpretiert, sodass DOM-basierte Injection-Angriffe auch bei dynamischen Benutzereingaben ausgeschlossen sind.
:::

## Framework-Integration

::: tabs
::: tab "Vanilla JavaScript" icon:code
```javascript
// Auf Benutzer-Login reagieren und Dokumentationsvariablen aktualisieren
function onUserLogin(session) {
  window.docmd.var.set({
    'user.name': session.fullName,
    'user.apiKey': session.activeToken,
    'user.orgId': session.organisationId
  });
}
```
::: /tab

::: tab "React / Next.js" icon:atom
```tsx
import { useEffect } from 'react';

export function DocsPersonaliser({ user }: { user: any }) {
  useEffect(() => {
    if (typeof window !== 'undefined' && (window as any).docmd) {
      (window as any).docmd.var.set({
        'user.name': user.name,
        'user.apiKey': user.apiKey
      });
    }
  }, [user]);

  return null;
}
```
::: /tab

::: tab "Vue / Nuxt" icon:feather
```vue
<script setup>
import { watchEffect } from 'vue';

const props = defineProps(['currentUser']);

watchEffect(() => {
  if (typeof window !== 'undefined' && window.docmd) {
    window.docmd.var.set({
      'user.name': props.currentUser?.name,
      'user.apiKey': props.currentUser?.token
    });
  }
});
</script>
```
::: /tab
::: /tabs

## Auf Variablenänderungen reagieren

Du kannst auf Änderungen lauschen, die über den Event-Bus der Runtime ausgelöst werden:

```javascript
window.addEventListener('docmd:variable-change', (event) => {
  const { key, value } = event.detail;
  console.log(`Variable ${key} changed to:`, value);
});
```

## Frame-übergreifende Synchronisierung (iFrames & Portale)

Wenn deine Dokumentation in einem iFrame innerhalb einer Anwendung eingebettet ist, kann das übergeordnete Portal Dokumentationsvariablen per `postMessage` aktualisieren:

```javascript
// Aus dem übergeordneten Anwendungsfenster:
const docIframe = document.getElementById('docs-frame');
docIframe.contentWindow.postMessage({
  type: 'docmd:set-variables',
  variables: {
    'user.name': 'Alex',
    'user.apiKey': 'sk_live_449911'
  }
}, '*');
```

Der Listener von `docmd-runtime.js` empfängt die Nachricht und aktualisiert alle Variablen auf der Seite automatisch.

::: callout tip "Universelle Headless-Architektur" icon:cpu
`docmd-runtime.js` hat keinerlei UI-Abhängigkeiten. Es arbeitet ausschließlich mit Datenmarkern (`data-docmd-var`) und lässt sich daher gefahrlos zusammen mit komplexen SPA-Routern, Hell-/Dunkel-Themes und interaktiven Plugins einsetzen, ohne DOM-Regressionen auszulösen.
:::
