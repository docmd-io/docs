---
title: "Incrustaciones de URL"
description: "Incrusta contenido de YouTube, Vimeo, Figma, CodePen, Gists y redes sociales de forma limpia con el analizador integrado embed-lite."
type: container
---

El contenedor `embed` transforma URL externas compatibles en incrustaciones responsivas y sin latencia gracias a [`embed-lite`](/embed-lite/). Las URL no reconocidas se muestran de forma segura como un botón de enlace con estilo sin interrumpir la compilación.

## Vista previa en vivo

::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::

## Sintaxis

`embed` es un contenedor de una sola línea con cierre automático que usa la sintaxis canónica `/:::`:

```markdown
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: embed url:"https://www.figma.com/file/..." /:::
```

## Opciones y atributos

| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| URL posicional / `url:"..."` | `string` | URL absoluta del recurso multimedia (también se acepta `link:"..."`). |
| Proveedores compatibles | Integrado | Detecta automáticamente YouTube, Vimeo, TikTok, X, Figma, GitHub Gists, CodePen, Spotify y más a través de `embed-lite`. |
| Comportamiento de respaldo | Automático | Las URL no reconocidas se renderizan de forma segura como botones de enlace formateados. |

## Ejemplos

### Botón de enlace de respaldo

```markdown
::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::
```

::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Biblioteca embed-lite" url:"/embed-lite/" icon:"package" description:"Consulta la lista completa de proveedores compatibles y la API de incrustación personalizada." /:::
    :::
    ::: grid
        ::: tile "Seguridad y aislamiento de iframes" url:"../../configuration/security.md" icon:"shield" description:"Restringe los hosts de iframe permitidos con security.allowedIframeHosts." /:::
    :::
:::
