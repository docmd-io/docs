---
title: "Cómo gestionar un portal multiproyecto con espacios de trabajo, versiones e i18n"
description: "Combina proyectos de espacio de trabajo, versionado de lanzamientos, respaldo multiidioma, insignias de etiqueta y demos en vivo ocultas dentro de un solo repositorio docmd."
layout: article
date: "2026-12-10"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["Arquitectura", "Espacios de trabajo", "i18n"]
cover: "/assets/images/blog/multi-repo-workspaces.webp"
backLabel: "Volver al blog"
---

La documentación rara vez se limita a un único producto para siempre. En cuanto publicas una CLI, dos SDK y varias librerías complementarias, los equipos acaban dividiéndose en subdominios desconectados (rompiendo la navegación y la búsqueda) o encadenando reglas de proxy inverso entre cinco pipelines de CI distintos. `docmd` resuelve todo el portal multiproyecto de forma nativa en un solo repositorio y una única compilación de `site/`.

## Estructura del espacio de trabajo raíz

El propio `docs.docmd.io` funciona exactamente con este patrón: un único `docmd.config.json` raíz monta la documentación principal en `/`, las librerías complementarias bajo `/search`, `/assistant`, `/lite-audit` y `/aiplug`, y las demostraciones de plantillas en vivo bajo `/templates/*`:

```json "docmd.config.json"
{
  "template": "default",
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "title": "docmd", "prefix": "/", "src": "docmd-main" },
        { "title": "docmd search", "prefix": "/search", "src": "docmd-search" }
      ],
      "Libraries": [
        { "title": "lite-audit", "prefix": "/lite-audit", "src": "lite-audit" },
        { "title": "aiplug", "prefix": "/aiplug", "src": "aiplug" }
      ],
      "Templates": [
        { "title": "Default", "prefix": "/templates/default", "src": "templates/default" },
        { "title": "Default: Indigo", "prefix": "/templates/default-indigo", "src": "templates/default-indigo", "hidden": true }
      ]
    }
  }
}
```

Tres detalles clave mantienen la experiencia limpia incluso en espacios de trabajo grandes:

- **Selector de proyectos agrupado**: organiza productos relacionados bajo encabezados (`Core`, `Libraries`, `Templates`) en lugar de mostrar una lista plana interminable.
- **Nombres limpios por defecto (`showPath: false`)**: oculta las rutas `/prefix` en el desplegable salvo que actives explícitamente `showPath: true`.
- **Subproyectos ocultos (`hidden: true`)**: permite publicar demos de paletas o entornos de prueba que compilan en `site/` sin recargar el menú selector.

## Capas de versiones e idiomas dentro del proyecto principal

Los subproyectos heredan los valores globales de la raíz (`cloud`, `layout.banners`, carpeta compartida `assets/`) y añaden sus propias secciones `versions` e `i18n` en su `docmd.config.json` local:

```json "docmd-main/docmd.config.json"
{
  "versions": {
    "current": "11",
    "position": "sidebar-top",
    "all": [
      { "id": "11", "dir": "v11", "label": "v0.11.0", "tag": "latest" },
      { "id": "10", "dir": "v10", "label": "v0.10.0" }
    ]
  },
  "i18n": {
    "default": "en",
    "position": "sidebar-top",
    "locales": [
      { "id": "en", "label": "English" },
      { "id": "de", "label": "Deutsch" },
      { "id": "es", "label": "Español" },
      { "id": "zh", "label": "中文" }
    ]
  }
}
```

Cuando un selector de versiones muestra una insignia `tag` junto al selector de idioma en la misma fila de la barra lateral, el selector compacto automático de `docmd` reduce el selector de idioma a su icono de traducción en cuanto falta espacio horizontal, y despliega la lista completa al hacer clic.

## Compilaciones incrementales rápidas con más de 20 proyectos

Con la caché incremental `.docmd/` habilitada por defecto, modificar una guía dentro de `docmd-main` evita recompilar automáticamente las librerías y demos de plantillas que no cambiaron. Ejecuta `npx @docmd/core doctor` tras cualquier reestructuración para verificar todos los enlaces entre proyectos en una sola pasada.

## Lecturas adicionales

- [Espacios de trabajo multiproyecto](../configuration/workspaces.md)
- [Configuración de versionado](../configuration/versioning.md)
- [Configuración de localización](../configuration/localisation/index.md)
