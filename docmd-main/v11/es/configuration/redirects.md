---
title: "Redirecciones y páginas 404"
description: "Configura redirecciones HTML estáticas, reglas de redirección para Netlify y Vercel, y páginas de error 404 personalizadas con tu marca en docmd.config.json sin servidor backend."
---

Los entornos de alojamiento estático carecen de motores dinámicos de enrutamiento en servidor (como las reglas de reescritura de Nginx). `docmd` genera mecanismos nativos en HTML para gestionar redirecciones de URL y páginas de error personalizadas automáticamente.

## Redirecciones HTML sin servidor

Redirige el tráfico de URLs antiguas hacia nuevos destinos declarando correspondencias de rutas en el objeto `redirects`:

```json "docmd.config.json"
{
  "redirects": {
    "/setup": "/getting-started/installation", 
    "/v1/api": "/api-reference"                  
  }
}
```

### Mecanismo técnico de redirección

Al declarar una redirección, el compilador genera un archivo `index.html` en la ruta antigua con una etiqueta HTML `<meta http-equiv="refresh">`:

1. **Redirección instantánea para el usuario**: los lectores pasan inmediatamente a la nueva ruta al acceder.
2. **Conservación del valor SEO**: los motores de búsqueda reconocen la directiva meta refresh y preservan la autoridad e indexación de los enlaces.
3. **Seguimiento analítico**: los scripts de analítica del cliente pueden registrar la visita entrante antes de completar la redirección.

## Páginas de error 404 con tu marca

Cuando un visitante solicita una ruta inexistente, las plataformas de alojamiento estático sirven el documento raíz `404.html`. `docmd` compila por defecto una página `404.html` personalizada que hereda la identidad visual, la barra lateral de navegación y el runtime SPA de tu sitio.

### Personalización del contenido de error 404

Personaliza el título y el mensaje de error de la página 404 en `docmd.config.json`:

```json "docmd.config.json"
{
  "notFound": {
    "title": "404: Página no encontrada",
    "content": "No pudimos encontrar la página solicitada. Usa la barra lateral de navegación para volver a la documentación activa."
  }
}
```

::: callout tip "Prueba las páginas de error en local" icon:lightbulb
El servidor de desarrollo local de `docmd` sirve automáticamente tu página 404 personalizada cuando accedes a una ruta que no existe.
:::
