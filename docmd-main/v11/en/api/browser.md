---
title: "Browser & Events API"
description: "Client-side reference for docmd.compile(), live WebSocket RPC, the universal modal dialogue API, reactive variables, and SPA lifecycle events."
type: reference
---

`docmd` exposes four browser-side capabilities: the isomorphic **`docmd.compile()`** engine (`@docmd/live`), the **`window.docmd`** client runtime and live-server RPC bridge, the **universal `<dialog>` modal API**, and **DOM lifecycle events** for SPA-safe custom scripts.

## Isomorphic browser compilation

Load the browser bundle via CDN or self-hosted static files to compile Markdown into complete HTML documents inside the browser:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

Call `docmd.compile(markdown, config)` and mount the returned HTML string inside an `<iframe srcdoc>` for isolated styling:

```javascript
const html = await docmd.compile(editor.value, {
  title: 'Live Preview',
  theme: { appearance: 'light', palette: 'indigo' }
});
previewFrame.srcdoc = html;
```

## Live server RPC and hot-reload state

During `docmd dev` (and under `docmd serve` when `serve.actions.enabled: true`), `window.docmd` exposes WebSocket RPC helpers for interactive plugins:

- **`docmd.call(action, payload)`**: invokes a server-side action handler and returns a `Promise` with its response.
- **`docmd.send(name, data)`**: sends a fire-and-forget event to the server.
- **`docmd.on(name, callback)`**: subscribes to server-pushed events and returns an unsubscribe function.
- **`docmd.isLive()` / `docmd.ping(timeoutMs)`**: checks active live-server connectivity.
- **`docmd.scheduleReload(key, data)` / `docmd.afterReload(key, cb)`**: preserves transient UI state across hot reloads.

```javascript
const threads = await window.docmd.call('threads:get-threads', { file: 'docs/index.md' });
const unsubscribe = window.docmd.on('threads:updated', (data) => renderThreads(data));
```

## Universal modal dialogue API

All official templates include a top-layer accessible modal built on native HTML `<dialog>` (`window.docmd.modal`):

- **`window.docmd.modal.open({ content, icon?, title?, type? })`**: opens a dialogue containing a DOM node or HTML string (`type`: `'table' | 'image' | 'generic'`).
- **`window.docmd.modal.close()`**: closes the active dialogue and restores focus to the trigger element.
- **`window.docmd.modal.isOpen()`**: returns `true` while the dialogue is open.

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

## Client DOM lifecycle events

Because `docmd` swaps page content via SPA routing without full reloads, custom scripts should subscribe to `document` lifecycle events instead of relying solely on `DOMContentLoaded`:

| Event | Detail payload | Fired when |
| :--- | :--- | :--- |
| `docmd:page-mounted` | `{ url }` | Immediately after SPA navigation mounts a new page into the DOM. |
| `docmd:var-changed` | `{ key, value }` | A reactive client variable updates via `window.docmd.var.set()`. |
| `docmd:cookie-consent` | `{ accepted }` | A reader accepts or declines the cookie consent dialogue. |
| `docmd:i18n-applied` | `{ locale, strings }` | String-mode `data-i18n` translation finishes applying on a blank page. |

```javascript
document.addEventListener('docmd:page-mounted', (event) => {
  initCustomWidgets(event.detail.url);
});
```

Write event listeners to be idempotent so repeated SPA transitions never attach duplicate handlers.

## Related

::: grids
    ::: grid
        ::: tile "Client Runtime Variables" url:"../variables/runtime-personalisation.md" icon:"braces" description:"Use window.docmd.var.get() and set() for reactive personalisation." /:::
    :::
    ::: grid
        ::: tile "Live Editor" url:"../reference/live-api.md" icon:"play" description:"Launch or export the standalone @docmd/live browser studio." /:::
    :::
:::
