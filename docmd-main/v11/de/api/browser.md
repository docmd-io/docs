---
title: "Browser- & Events-API"
description: "Clientseitige Referenz für docmd.compile(), Live-WebSocket-RPC, die universelle Modal-Dialog-API, reaktive Variablen und SPA-Lebenszyklus-Events."
type: reference
---

`docmd` stellt vier browserseitige Funktionen bereit: die isomorphe **`docmd.compile()`**-Engine (`@docmd/live`), die **`window.docmd`**-Client-Runtime samt Live-Server-RPC-Bridge, die **universelle `<dialog>`-Modal-API** sowie **DOM-Lebenszyklus-Events** für SPA-sichere eigene Skripte.

## Isomorphe Kompilierung im Browser

Lade das Browser-Bundle über ein CDN oder selbst gehostete statische Dateien, um Markdown direkt im Browser in vollständige HTML-Dokumente zu kompilieren:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

Rufe `docmd.compile(markdown, config)` auf und binde den zurückgegebenen HTML-String für isoliertes Styling in ein `<iframe srcdoc>` ein:

```javascript
const html = await docmd.compile(editor.value, {
  title: 'Live Preview',
  theme: { appearance: 'light', palette: 'indigo' }
});
previewFrame.srcdoc = html;
```

## Live-Server-RPC und Hot-Reload-Status

Während `docmd dev` (und unter `docmd serve`, wenn `serve.actions.enabled: true` gesetzt ist) stellt `window.docmd` WebSocket-RPC-Hilfsfunktionen für interaktive Plugins bereit:

- **`docmd.call(action, payload)`**: Ruft einen serverseitigen Action-Handler auf und gibt ein `Promise` mit der Antwort zurück.
- **`docmd.send(name, data)`**: Sendet ein Fire-and-Forget-Event an den Server.
- **`docmd.on(name, callback)`**: Abonniert vom Server gesendete Events und gibt eine Unsubscribe-Funktion zurück.
- **`docmd.isLive()` / `docmd.ping(timeoutMs)`**: Prüft die aktive Verbindung zum Live-Server.
- **`docmd.scheduleReload(key, data)` / `docmd.afterReload(key, cb)`**: Bewahrt temporären UI-Status über Hot Reloads hinweg.

```javascript
const threads = await window.docmd.call('threads:get-threads', { file: 'docs/index.md' });
const unsubscribe = window.docmd.on('threads:updated', (data) => renderThreads(data));
```

## Universelle Modal-Dialog-API

Alle offiziellen Templates enthalten ein barrierefreies Top-Layer-Modal auf Basis des nativen HTML-Elements `<dialog>` (`window.docmd.modal`):

- **`window.docmd.modal.open({ content, icon?, title?, type? })`**: Öffnet einen Dialog mit einem DOM-Knoten oder HTML-String (`type`: `'table' | 'image' | 'generic'`).
- **`window.docmd.modal.close()`**: Schließt den aktiven Dialog und setzt den Fokus auf das auslösende Element zurück.
- **`window.docmd.modal.isOpen()`**: Gibt `true` zurück, solange der Dialog geöffnet ist.

```javascript
const panel = document.createElement('div');
panel.textContent = 'Custom inspector content';

window.docmd.modal.open({
  content: panel,
  icon: 'code',
  title: 'Inspector',
  type: 'generic'
});
```

## Clientseitige DOM-Lebenszyklus-Events

Da `docmd` Seiteninhalte per SPA-Routing ohne kompletten Seiten-Reload austauscht, sollten eigene Skripte `document`-Lebenszyklus-Events abonnieren, statt sich allein auf `DOMContentLoaded` zu verlassen:

| Event | Detail-Payload | Ausgelöst, wenn |
| :--- | :--- | :--- |
| `docmd:page-mounted` | `{ url }` | Unmittelbar nachdem die SPA-Navigation eine neue Seite in das DOM eingebunden hat. |
| `docmd:var-changed` | `{ key, value }` | Eine reaktive Client-Variable über `window.docmd.var.set()` aktualisiert wird. |
| `docmd:cookie-consent` | `{ accepted }` | Eine Leserin oder ein Leser den Cookie-Einwilligungsdialog akzeptiert oder ablehnt. |
| `docmd:i18n-applied` | `{ locale, strings }` | Die `data-i18n`-Übersetzung im String-Modus auf einer Blank-Seite abgeschlossen wurde. |

```javascript
document.addEventListener('docmd:page-mounted', (event) => {
  initCustomWidgets(event.detail.url);
});
```

Schreibe Event-Listener idempotent, damit wiederholte SPA-Übergänge keine doppelten Handler registrieren.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Client-Runtime-Variablen" url:"../variables/runtime-personalisation.md" icon:"braces" description:"Nutze window.docmd.var.get() und set() für reaktive Personalisierung." /:::
    :::
    ::: grid
        ::: tile "Live-Editor" url:"../reference/live-api.md" icon:"play" description:"Starte oder exportiere das eigenständige @docmd/live-Browser-Studio." /:::
    :::
:::
