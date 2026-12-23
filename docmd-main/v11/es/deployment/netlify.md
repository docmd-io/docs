---
title: "Despliegue en Netlify"
description: "Despliega documentación estática de docmd en Netlify con npx @docmd/core deploy --netlify, generación automática de netlify.toml, encabezados y exportación de config.redirects."
---

Genera manifiestos de compilación para Netlify adaptados a la configuración de tu proyecto:

```bash
npx @docmd/core deploy --netlify
```

## Configuración generada

El archivo `netlify.toml` generado configura el entorno de compilación, el directorio de salida y las políticas de encabezados:

* **Comando de compilación**: Ejecuta `npm install @docmd/core && npx @docmd/core build`.
* **Directorio de publicación**: Sincronizado con `config.out` (`site`).
* **Políticas de encabezados**: Aplica caché inmutable para recursos estáticos y reglas sin caché para archivos HTML.
* **Reglas de redirección**: Configura reescrituras `/*` : `/index.html` cuando `layout.spa: true`.

```toml "netlify.toml"
[build]
  command = "npx @docmd/core build"
  publish = "site"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

## Ejecución del despliegue

Conecta tu repositorio Git en Netlify para compilar automáticamente en cada push, o despliega mediante la CLI de Netlify:

```bash
npm install -g netlify-cli
netlify deploy --prod
```

::: callout tip "Regeneración" icon:refresh-cw
Vuelve a ejecutar `npx @docmd/core deploy --netlify --force` cada vez que modifiques `out` o `url` en `docmd.config.json`.
:::
