---
title: "Editor en vivo"
description: "Ejecuta el renovado estudio Markdown en navegador @docmd/live en local, compila paquetes estáticos independientes o incrusta la compilación en vivo en aplicaciones web."
type: reference
---

`@docmd/live` ejecuta el analizador Markdown de `docmd` y el renderizador de Default UI v2 íntegramente dentro del navegador sin ningún servidor backend. Úsalo en local para redactar en panel dividido, despliega un estudio estático independiente (como [live.docmd.io](https://live.docmd.io)) o incrusta `docmd.compile()` en vistas previas de tu CMS.

::: button "Abrir live.docmd.io" url:"external:https://live.docmd.io" icon:"external-link" /:::

## Ejecución en local

```bash
# Instala @docmd/live automáticamente bajo demanda y abre el estudio de panel dividido
npx @docmd/core live

# Compila un paquete estático independiente del editor en vivo sin iniciar un servidor
npx @docmd/core live --build-only
```

`@docmd/live` está desacoplado de `@docmd/core` y se instala bajo demanda para que las compilaciones de sitios estáticos se mantengan ligeras.

## Funcionalidades del estudio

- **Vista previa de Default UI v2**: selector en vivo de 7 paletas (`default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`) y resaltado de sintaxis en el editor sincronizado entre modo claro y oscuro.
- **Encuadre de ventana gráfica**: alterna con un clic entre anchos de vista previa **Fluido**, **Tableta** y **Móvil**.
- **Plantillas interactivas v0.11**: ejemplos iniciales integrados que abarcan contenedores (`diff`, `colors`, `tabs`, `code-group`, `filetree`, `param`, `tile`), diseños de referencia de API y diagramas Mermaid con `securityLevel: 'strict'`.
- **Restablecimiento instantáneo**: restaura el Markdown inicial predeterminado en cualquier momento.

## Incrustar en aplicaciones web

Carga la hoja de estilos y el paquete de navegador mediante CDN o archivos estáticos propios, y renderiza el Markdown dentro de un `<iframe srcdoc>` aislado utilizando `docmd.compile()`:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
<script>
  async function renderPreview(markdown) {
    const html = await docmd.compile(markdown, {
      title: "Vista previa en vivo",
      theme: { appearance: "light", palette: "indigo" }
    });
    document.getElementById("preview-frame").srcdoc = html;
  }
</script>
```

## Relacionado

::: grids
    ::: grid
        ::: tile "API de navegador y eventos" url:"../api/browser.md" icon:"globe" description:"Referencia completa de docmd.compile(), el modal universal y los eventos del cliente." /:::
    :::
    ::: grid
        ::: tile "API de compilación y espacios de trabajo" url:"../api/build.md" icon:"code-2" description:"Invoca buildLive() de forma programática desde pipelines de Node.js." /:::
    :::
:::
