---
title: "API de navegador y eventos"
description: "Referencia del lado del cliente para docmd.compile(), RPC por WebSocket en vivo, la API de diálogo modal universal, variables reactivas y eventos del ciclo de vida SPA."
type: reference
---

`docmd` ofrece cuatro capacidades en el navegador: el motor isomórfico **`docmd.compile()`** (`@docmd/live`), el runtime de cliente **`window.docmd`** con puente RPC hacia el servidor en vivo, la **API de diálogo modal universal `<dialog>`** y los **eventos del ciclo de vida del DOM** para scripts personalizados compatibles con SPA.

## Compilación isomórfica en el navegador

Carga el paquete de navegador mediante CDN o archivos estáticos autohospedados para compilar Markdown a documentos HTML completos directamente en el navegador:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

Llama a `docmd.compile(markdown, config)` y monta la cadena HTML devuelta dentro de un `<iframe srcdoc>` para mantener estilos aislados:

```javascript
const html = await docmd.compile(editor.value, {
  title: 'Live Preview',
  theme: { appearance: 'light', palette: 'indigo' }
});
previewFrame.srcdoc = html;
```

## RPC del servidor en vivo y estado de recarga en caliente

Durante `docmd dev` (y en `docmd serve` cuando `serve.actions.enabled: true`), `window.docmd` expone helpers de RPC por WebSocket para plugins interactivos:

- **`docmd.call(action, payload)`**: invoca un controlador de acción en el servidor y devuelve una `Promise` con su respuesta.
- **`docmd.send(name, data)`**: envía un evento unidireccional al servidor sin esperar respuesta.
- **`docmd.on(name, callback)`**: se suscribe a eventos enviados por el servidor y devuelve una función para cancelar la suscripción.
- **`docmd.isLive()` / `docmd.ping(timeoutMs)`**: comprueba la conectividad activa con el servidor en vivo.
- **`docmd.scheduleReload(key, data)` / `docmd.afterReload(key, cb)`**: conserva estado temporal de la interfaz entre recargas en caliente.

```javascript
const threads = await window.docmd.call('threads:get-threads', { file: 'docs/index.md' });
const unsubscribe = window.docmd.on('threads:updated', (data) => renderThreads(data));
```

## API de diálogo modal universal

Todas las plantillas oficiales incluyen un modal accesible en la capa superior basado en el elemento HTML nativo `<dialog>` (`window.docmd.modal`):

- **`window.docmd.modal.open({ content, icon?, title?, type? })`**: abre un diálogo con un nodo del DOM o una cadena HTML (`type`: `'table' | 'image' | 'generic'`).
- **`window.docmd.modal.close()`**: cierra el diálogo activo y devuelve el foco al elemento que lo abrió.
- **`window.docmd.modal.isOpen()`**: devuelve `true` mientras el diálogo está abierto.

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

## Eventos del ciclo de vida del DOM en el cliente

Como `docmd` intercambia el contenido de las páginas mediante enrutamiento SPA sin recargas completas, los scripts personalizados deben suscribirse a los eventos del ciclo de vida en `document` en lugar de depender únicamente de `DOMContentLoaded`:

| Evento | Carga útil (`detail`) | Cuándo se dispara |
| :--- | :--- | :--- |
| `docmd:page-mounted` | `{ url }` | Justo después de que la navegación SPA monta una página nueva en el DOM. |
| `docmd:var-changed` | `{ key, value }` | Cuando una variable reactiva de cliente se actualiza mediante `window.docmd.var.set()`. |
| `docmd:cookie-consent` | `{ accepted }` | Cuando un lector acepta o rechaza el diálogo de consentimiento de cookies. |
| `docmd:i18n-applied` | `{ locale, strings }` | Cuando termina de aplicarse la traducción `data-i18n` en modo de cadenas sobre una página en blanco. |

```javascript
document.addEventListener('docmd:page-mounted', (event) => {
  initCustomWidgets(event.detail.url);
});
```

Escribe los listeners de eventos de forma idempotente para que las transiciones SPA repetidas nunca registren controladores duplicados.

## Relacionado

::: grids
    ::: grid
        ::: tile "Variables en tiempo de ejecución" url:"../variables/runtime-personalisation.md" icon:"braces" description:"Usa window.docmd.var.get() y set() para personalización reactiva." /:::
    :::
    ::: grid
        ::: tile "Editor en vivo" url:"../reference/live-api.md" icon:"play" description:"Lanza o exporta el estudio independiente @docmd/live para navegador." /:::
    :::
:::
