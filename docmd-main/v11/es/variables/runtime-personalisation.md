---
title: Entorno de ejecución del cliente y personalización
description: Usa el SDK cliente docmd-runtime.js y window.docmd para habilitar sesiones de usuario en vivo, bloques de código interactivos y personalización dinámica sin recargar la página.
---

`docmd` incluye un ligero script de ejecución en el cliente sin interfaz, `docmd-runtime.js`, empaquetado automáticamente en todas las plantillas de diseño (incluyendo la plantilla predeterminada y temas personalizados como `summer`).

El runtime expone la API de navegador `window.docmd`, permitiéndote actualizar variables de forma dinámica según la autenticación del usuario, el entorno seleccionado o formularios de entrada sin recargar la página.

## Marcar variables como dinámicas

En tu `docmd.config.json`, declara qué claves de variable son dinámicas:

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

Cuando `docmd` compila tus páginas, cualquier variable marcada como dinámica (o con prefijo `user.`) se envuelve en un marcador reactivo:

```html
<span data-docmd-var="user.apiKey" class="docmd-var">pk_test_sample</span>
```

## API de JavaScript en el navegador

El entorno de ejecución del cliente ofrece una API limpia y directa:

::: grids
    ::: grid
        ::: card "Establecer variables" icon:sliders
        `window.docmd.var.set(key, val)`
        Actualiza valores de variables en todo el DOM, nodos de texto y fragmentos de código en tiempo real.
        :::
    :::
    ::: grid
        ::: card "Obtener variables" icon:search
        `window.docmd.var.get(key)`
        Recupera el valor activo de cualquier variable registrada en el entorno de ejecución.
        :::
    :::
::: /grids

::: grids
    ::: grid
        ::: card "Listar variables" icon:list
        `window.docmd.var.list()`
        Devuelve un objeto con todas las variables dinámicas registradas actualmente y sus valores.
        :::
    :::
    ::: grid
        ::: card "Sincronizar DOM" icon:refresh-cw
        `window.docmd.var.sync()`
        Vuelve a explorar y rehidratar HTML inyectado recientemente o componentes cargados de forma dinámica.
        :::
    :::
::: /grids

### Ejemplo de código: actualizar variables

```javascript
// Establecer una sola variable
window.docmd.var.set('user.apiKey', 'sk_live_99882244');

// Establecer varias variables simultáneamente
window.docmd.var.set({
  'user.name': 'Sarah Connor',
  'activeRegion': 'eu-central-1'
});
```

Todos los elementos `<span data-docmd-var="...">` y los tokens en bloques de código se actualizan al instante en el DOM.

## Ejemplo de fragmentos de código interactivos

Uno de los usos más potentes de la personalización en tiempo de ejecución es permitir que tus lectores prueben endpoints de API con sus propias claves:

````markdown
### Autenticación con la API

Ejecuta el siguiente comando en tu terminal:

```bash
curl -X GET https://api.acme.com/v1/profile \
  -H "Authorization: Bearer \{{ user.apiKey || 'YOUR_API_KEY' }}"
```
````

### Demostración interactiva de variables en vivo

Usa el playground siguiente para modificar `user.apiKey` en el entorno del navegador. Al ejecutar el código o cambiar la clave, `docmd-runtime` actualiza de inmediato todas las referencias de la variable en la página:

::: playground title="Probador interactivo de variables" icon:braces live
```js
// Modificar la variable reactiva user.apiKey en el runtime del navegador
const demoKey = "sk_live_" + Math.random().toString(36).substring(2, 10);
docmd.var.set("user.apiKey", demoKey);

console.log("Updated user.apiKey to:", docmd.var.get("user.apiKey"));
return `Active API Key: ${demoKey}`;
```
:::

El bloque de código siguiente se vuelve a renderizar dinámicamente en tiempo real a medida que cambian las variables:

```bash
curl -X GET https://api.acme.com/v1/profile \
  -H "Authorization: Bearer {{ user.apiKey || 'YOUR_API_KEY' }}"
```

::: callout tip "Inmunidad frente a XSS en el DOM" icon:shield-check
El motor `docmd-runtime.js` actualiza los elementos reactivos del DOM estrictamente mediante `.textContent`. Los valores de las variables nunca se interpretan como HTML sin procesar ni como scripts, evitando ataques de inyección basados en DOM incluso cuando los valores provienen de entradas dinámicas del usuario.
:::

## Integración con frameworks

::: tabs
::: tab "JavaScript puro" icon:code
```javascript
// Escuchar el inicio de sesión y actualizar las variables de la documentación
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

## Escuchar cambios en variables

Puedes suscribirte a los cambios emitidos por el bus de eventos del runtime:

```javascript
window.addEventListener('docmd:variable-change', (event) => {
  const { key, value } = event.detail;
  console.log(`Variable ${key} changed to:`, value);
});
```

## Sincronización entre frames (iFrames y portales)

Si tu documentación está incrustada dentro de un iframe de una aplicación, el portal contenedor puede actualizar las variables de la documentación usando `postMessage`:

```javascript
// Desde la ventana de la aplicación padre:
const docIframe = document.getElementById('docs-frame');
docIframe.contentWindow.postMessage({
  type: 'docmd:set-variables',
  variables: {
    'user.name': 'Alex',
    'user.apiKey': 'sk_live_449911'
  }
}, '*');
```

El listener de `docmd-runtime.js` recibe el mensaje y actualiza automáticamente todas las variables de la página.

::: callout tip "Arquitectura universal sin interfaz" icon:cpu
`docmd-runtime.js` no tiene dependencias de interfaz. Opera únicamente sobre marcadores de datos (`data-docmd-var`), lo que lo hace seguro junto a enrutadores SPA complejos, temas claros/oscuros y plugins interactivos sin causar regresiones en el DOM.
:::
