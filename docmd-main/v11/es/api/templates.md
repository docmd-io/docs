---
title: "SDK de plantillas"
description: "Crea plantillas personalizadas de docmd con defineTemplate(), slots de diseño EJS, paletteCss definido por descriptor y TemplateAssetHook condicional."
type: reference
---

Una plantilla de `docmd` es un paquete npm que exporta un `PluginModule` con `capabilities: ['template']` (usando `defineTemplate()` de `@docmd/api`). Las plantillas sobrescriben solo los slots de diseño EJS que necesitan, heredando el resto de `@docmd/ui`, y declaran paletas de color y perfiles tipográficos en un único archivo ligero `paletteCss`.

## Estructura del paquete

::: filetree "Paquete de plantilla personalizada"
docmd-template-acme/
  **package.json** # Manifiesto ESM + metadatos de plantilla "docmd"
  src/
    **index.ts** # Descriptor defineTemplate(), templates[], templateAssets[]
  templates/
    layout.ejs # Estructura HTML principal (o sobrescribe solo parciales concretos)
    partials/
      footer.ejs # Sobrescritura opcional de slot
  assets/
    css/
      acme.css # Hoja de estilos principal (prioridad 10)
      acme-palettes.css # Sobrescrituras ligeras de variables CSS para paletas y fuentes
    js/
      acme.js # Comportamiento opcional en cliente
:::

## Metadatos del paquete

Declara la clave de tu plantilla, las paletas compatibles y los perfiles tipográficos admitidos en `package.json`:

```json "package.json"
{
  "name": "docmd-template-acme",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "files": ["dist", "templates", "assets"],
  "docmd": {
    "key": "acme",
    "kind": "template",
    "displayName": "Acme",
    "capabilities": ["template"],
    "palettes": ["default", "ocean", "forest"],
    "fonts": ["default", "editorial", "mono"]
  },
  "devDependencies": {
    "@docmd/api": "^0.11.0"
  }
}
```

## Exportación del descriptor de plantilla

Declara `palettes`, `fonts` y `paletteCss` en el descriptor en lugar de escribir etiquetas `<link>` fijas en `layout.ejs`. Añade predicados `condition` a bloques opcionales de CSS/JS para que cada página cargue únicamente los recursos que usa:

```typescript "src/index.ts"
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { defineTemplate } from '@docmd/api';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const pathOf = (rel: string) => path.resolve(__dirname, rel);

export default defineTemplate({
  plugin: {
    name: 'template-acme',
    capabilities: ['template'],
    palettes: ['default', 'ocean', 'forest'],
    fonts: ['default', 'editorial', 'mono'],
    paletteCss: pathOf('../assets/css/acme-palettes.css')
  },
  templates: [
    { type: 'layout', templatePath: pathOf('../templates/layout.ejs') }
  ],
  templateAssets: [
    {
      type: 'css',
      path: pathOf('../assets/css/acme.css'),
      priority: 10,
      position: 'head'
    }
  ]
});
```

## Paletas y tipografías definidas por descriptor

Cuando un usuario configura `"theme": { "palette": "ocean", "font": "editorial" }`, `docmd` aplica `data-palette="ocean"` y `data-font="editorial"` en `<html>` e inyecta `paletteCss` automáticamente (omitiendo `paletteCss` por completo si ambos quedan en `"default"`):

```css "assets/css/acme-palettes.css"
:root[data-palette="ocean"] {
  --accent-color: #0369a1;
}

:root[data-theme="dark"][data-palette="ocean"] {
  --accent-color: #38bdf8;
}
```

## Slots de diseño sobrescribibles

Cualquiera de los 12 slots de interfaz puede sobrescribirse de forma individual; los que se omitan heredan de `@docmd/ui`:
`layout`, `404`, `toc`, `navigation`, `footer`, `menubar`, `options-menu`, `project-switcher`, `version-dropdown`, `language-switcher`, `banner` y `cookie-consent`.

## Pruebas locales

Vincula o referencia tu plantilla local en el archivo `docmd.config.json` de un sitio de prueba, ejecuta `npx @docmd/core dev` y verifica los cinco diseños de frontmatter (`doc`, `reference`, `article`, `landing`, `blank`) tanto en modo claro como oscuro.

## Relacionado

::: grids
    ::: grid
        ::: tile "Resumen de plantillas" url:"../theming/templates.md" icon:"palette" description:"Explora las plantillas Default, Classic y Summer y el orden de cascada." /:::
    :::
    ::: grid
        ::: tile "SDK de plugins" url:"./plugins.md" icon:"puzzle" description:"Añade contenedores Markdown personalizados y hooks de compilación junto a tu plantilla." /:::
    :::
:::
