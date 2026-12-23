---
title: "Despliegue en Cloudflare Pages y Workers"
description: "Despliega sitios estáticos de documentación de docmd en Cloudflare Pages o Workers Static Assets con wrangler.jsonc, _headers y _redirects generados automáticamente."
type: guide
---

Despliega `docmd` en la red global de Cloudflare mediante `docmd deploy --cloudflare` (que genera `wrangler.jsonc`, `_headers` y `_redirects` a partir de tu `config.redirects`) o con la integración Git de Cloudflare Pages.

## Configuración automática con la CLI

Genera los archivos de configuración de Cloudflare listos para desplegar con un solo comando:

```bash
npx @docmd/core deploy --cloudflare
```

Esto crea:

- **`wrangler.jsonc`**: Enlace de recursos estáticos apuntando a `./site/` con enrutamiento limpio por directorios.
- **`public/_headers`**: Encabezados de control de caché y seguridad base copiados a la raíz del sitio.
- **`public/_redirects`**: Reglas de redirección en el borde exportadas automáticamente desde `redirects` en `docmd.config.json`.

Despliega directamente desde tu terminal con Wrangler:

```bash
npx @docmd/core build && npx wrangler deploy
```

## Configuración Git en Cloudflare Pages

1. Abre **Workers & Pages -> Create -> Pages** en el panel de Cloudflare y conecta tu repositorio.
2. Configura los ajustes de compilación:

| Ajuste | Valor |
| :--- | :--- |
| **Framework preset** | `None` |
| **Build command** | `npx @docmd/core build` |
| **Build output directory** | `site` |

3. Define `"url"` en `docmd.config.json` para que coincida con tu dominio personalizado (`https://docs.example.com`).

## Relacionado

::: grids
    ::: grid
        ::: tile "CLI de despliegue" url:"./deployer.md" icon:"upload-cloud" description:"Genera configuraciones para GitHub Pages, Cloudflare, Vercel, Netlify, Docker, NGINX y Caddy." /:::
    :::
    ::: grid
        ::: tile "Redirecciones" url:"../configuration/redirects.md" icon:"arrow-right-left" description:"Configura redirecciones estáticas exportadas al archivo _redirects de Cloudflare." /:::
    :::
:::
