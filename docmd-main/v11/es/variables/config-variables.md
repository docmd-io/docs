---
title: Variables de configuración y personalizadas
description: Cómo definir variables personalizadas en docmd.config.json, cargar archivos externos de variables e interpolar variables dentro de cadenas de configuración y contenido de la documentación.
---

Puedes definir variables personalizadas directamente en `docmd.config.json`, cargarlas desde archivos JSON externos o módulos JavaScript y utilizarlas en toda tu documentación.

## Definir variables en la configuración

Añade un bloque `variables` a tu `docmd.config.json`:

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

### Acceso desde Markdown

Se puede acceder a objetos anidados usando notación de puntos estándar:

````markdown
Para contactar con nuestro equipo de operaciones, escribe a [\{{ supportEmail }}](mailto:\{{ supportEmail }}).

Todas las peticiones deben dirigirse a nuestro endpoint de producción:
```bash
curl -X GET \{{ cloud.apiEndpoint }}/status \
  -H "X-Region: \{{ cloud.region }}"
```
````

Durante la compilación, esto se resuelve directamente en:

```bash
curl -X GET https://api.acme.cloud/v2/status \
  -H "X-Region: eu-west-1"
```

### Acceso a variables de configuración en JavaScript del cliente y playgrounds

Todas las variables de usuario declaradas en `docmd.config.json` se serializan automáticamente en el entorno de ejecución del cliente (`window.__DOCMD_VARIABLES__`), por lo que pueden consultarse desde scripts del navegador, herramientas personalizadas y playgrounds interactivos mediante `window.docmd.var.get()`:

```javascript
// Consultar variables definidas en docmd.config.json
const endpoint = window.docmd?.var?.get("cloud.apiEndpoint");
const region = window.docmd?.var?.get("cloud.region");
console.log(`Connecting to ${endpoint} in ${region}`);
```

::: callout tip "Correspondencia exacta 1:1 de nombres" icon:check-circle
Las claves de variables coinciden exactamente con sus nombres en Markdown. Si escribes `{{ cloud.apiEndpoint }}` en Markdown, usa `window.docmd.var.get("cloud.apiEndpoint")` en JavaScript. No antepongas el prefijo `docmd.` a las variables de usuario.
:::

## Usar variables dentro de campos de configuración

`docmd` ejecuta una pasada unificada de registro de variables **antes** de renderizar los diseños del sitio, el pie de página y los banners.

Esto significa que puedes referenciar variables integradas (como `\{{ docmd.buildYear }}` o `\{{ docmd.version }}`) así como tus propias variables personalizadas directamente dentro de campos de configuración:

```json
{
  "title": "Acme Docs",
  "variables": {
    "companyName": "Acme Cloud Systems"
  },
  "footer": {
    "copyright": "Copyright © \{{ docmd.buildYear }} \{{ companyName }}. Todos los derechos reservados."
  },
  "layout": {
    "banners": {
      "top": {
        "content": "**docmd v\{{ docmd.version }} ya está disponible!** - Ejecutando \{{ title }} en la región \{{ env.DEPLOY_REGION || 'global' }}."
      }
    }
  }
}
```

::: callout tip "El ciclo unificado de resolución" icon:refresh-cw
1. **Registro**: al iniciar `docmd build`, `VariableRegistry` registra todas las variables integradas (`docmd.buildYear`, `docmd.version`, etc.), las variables de entorno y las `variables` definidas por el usuario en la configuración.
2. **Interpolación de configuración**: `docmd` recorre de forma recursiva `docmd.config.json` (como `footer.copyright`, `layout.banners`, `title`) y sustituye cualquier token `{{ variable }}`.
3. **Renderizado de Markdown**: los procesadores de Markdown utilizan las mismas variables registradas para renderizar el contenido de cada página.
4. **Resultado**: tanto el pie de página como las páginas Markdown reflejan exactamente los mismos valores resueltos sin duplicación manual.
:::

## Archivos externos de variables

Para proyectos grandes o datos compartidos por el equipo, puedes apuntar `"variables"` a un archivo JSON o módulo JavaScript externo como se muestra en las pestañas siguientes:

::: tabs
::: tab "Archivo JSON externo" icon:file-json
Apunta `variables` a un archivo JSON dentro de tu proyecto:

```json
{
  "variables": "./data/variables.json"
}
```

Donde `./data/variables.json` contiene:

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

::: tab "Módulo JavaScript dinámico" icon:file-code
Apunta `variables` a un archivo JavaScript para calcular valores de forma dinámica:

```json
{
  "variables": "./data/variables.js"
}
```

Donde `./data/variables.js` exporta un objeto o una función:

```javascript
module.exports = {
  dynamicTimestamp: new Date().toLocaleDateString('es-ES'),
  sdkVersion: require('./package.json').version,
  activeServices: ['auth', 'billing', 'analytics']
};
```
::: /tab
::: /tabs

::: card "Buena práctica: fuente única de verdad" icon:check-circle
Usar un módulo JavaScript externo te permite importar números de versión directamente desde tu `package.json` o consultar artefactos internos de compilación, asegurando que la documentación nunca quede desactualizada respecto a los lanzamientos de software.
:::
