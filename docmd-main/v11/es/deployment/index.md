---
title: "Despliegue"
description: "Despliega documentación estática generada por docmd con plantillas sin configuración, servidores web autoalojados, Docker o plataformas en la nube."
---

docmd compila sitios de documentación estática en directorios de salida independientes (por defecto: `site/`) que no requieren ningún entorno de ejecución en el servidor.

![Ilustración del canal de despliegue de sitios estáticos](/assets/images/docs/deployment-pipeline.webp){.size-large .align-centre}

```bash
npx @docmd/core build
```

## Elección del método de despliegue

Elige un patrón de despliegue según las necesidades de tu infraestructura:

| Estrategia | Caso de uso principal | Destino objetivo |
| :--- | :--- | :--- |
| **[Plantilla de inicio](./starter-template)** | Creación rápida de repositorios nuevos con GitHub Actions preconfigurado. | GitHub Pages |
| **[GitHub Action](./github-action)** | Integración CI/CD automatizada para repositorios de código existentes. | GitHub Pages / CI personalizado |
| **[Herramienta CLI de despliegue](./deployer)** | Generación automática de configuraciones de servidor y archivos de contenedor. | Docker, NGINX, Caddy, Vercel, Netlify |

## Plantilla de inicio

Es la vía más rápida para proyectos de documentación independientes. Clona el repositorio de plantilla oficial que incluye un `docmd.config.json` por defecto, páginas de ejemplo y un flujo de GitHub Actions preconfigurado para desplegar automáticamente en cada push.

::: button "Guía de plantilla de inicio" ./starter-template /:::

## GitHub Action

La GitHub Action `docmd-io/deploy` compila tu documentación y expone la ruta del directorio de salida para pasos posteriores de publicación. Úsala para integrar docmd en pipelines de CI/CD existentes sin modificar la estructura de archivos del proyecto.

: [Guía de GitHub Action](./github-action)

## Herramienta de despliegue

El comando `deploy` analiza tu configuración `docmd.config.json` y genera archivos listos para producción adaptados a los ajustes de tu proyecto, preferencias de enrutamiento SPA y directorios de recursos:

```bash
# Infraestructura autoalojada
npx @docmd/core deploy --docker          # Dockerfile multietapa + .dockerignore
npx @docmd/core deploy --nginx           # Configuración de NGINX para producción
npx @docmd/core deploy --caddy           # Caddyfile con HTTPS automático

# Plataformas en la nube y sin servidor
npx @docmd/core deploy --github-pages    # Flujo de trabajo de GitHub Actions
npx @docmd/core deploy --vercel          # Configuración vercel.json
npx @docmd/core deploy --netlify         # Configuración netlify.toml
```

: [Referencia de la CLI de despliegue](./deployer)

## Plataformas de alojamiento compatibles

* **[Imagen Docker](./docker)**: Imagen oficial multiarquitectura para entornos en contenedores.
* **[NGINX](./nginx)**: Configuración de proxy inverso autoalojado.
* **[Caddy](./caddy)**: Servidor web autoalojado con gestión automática de certificados TLS.
* **[Vercel](./vercel)**: Configuración de despliegue en la nube con optimización de recursos estáticos.
* **[Netlify](./netlify)**: Despliegue continuo respaldado por Git.
* **[Cloudflare Pages](./cloudflare-pages)**: Alojamiento estático nativo en el borde con CI/CD integrado.
* **[Firebase Hosting](./firebase)**: Despliegue en la CDN de Google con integración de GitHub Actions.

## Lista de verificación para producción

1. **URL canónica del sitio**: Define `url` en `docmd.config.json` para generar etiquetas canónicas precisas, URLs de Open Graph y entradas de mapa del sitio.
2. **Redirecciones de rutas**: Conserva las rutas heredadas durante migraciones usando la configuración `redirects`.
3. **Integración de analíticas**: Activa el complemento `analytics` para medir visitas y métricas de búsqueda.
4. **Archivos de contexto para IA**: Activa el complemento `llms` para emitir archivos `llms.txt` y `llms-full.txt` legibles por máquinas.

::: callout tip "Páginas 404 personalizadas" icon:info
docmd compila una página `404.html` independiente en la raíz de salida del sitio. La mayoría de los alojamientos estáticos sirven este archivo automáticamente ante rutas no encontradas.
:::
