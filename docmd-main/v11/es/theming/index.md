---
title: "Apariencia y marca"
description: "Personaliza plantillas, paletas de color, modo claro y oscuro, tipografía, iconos, recursos estáticos y CSS o JS personalizados en docmd."
type: concept
---

`docmd` separa las **Plantillas** estructurales (estructura de diseño, elementos de navegación y tokens CSS) de la **Apariencia** de cada sitio (paletas, modo claro/oscuro por defecto, fuentes, logotipos, iconos y personalizaciones). Cambia la identidad visual desde `docmd.config.json` sin editar plantillas HTML.

![Ilustración de las capas de apariencia y marca](/assets/images/docs/appearance-overview.webp){.size-large .align-centre}

## Explora las guías de apariencia

::: grids
    ::: grid
        ::: tile "Plantillas" url:"./templates.md" icon:"layout-template" description:"Alterna entre las plantillas Default, Classic y Summer o inspecciona las paletas de color en vivo." /:::
    :::
    ::: grid
        ::: tile "Apariencia clara y oscura" url:"./light-dark-mode.md" icon:"sun-moon" description:"Configura la apariencia predeterminada, la detección de preferencias del sistema y los tokens de paleta." /:::
    :::
    ::: grid
        ::: tile "Fuentes y marca" url:"./fonts-branding.md" icon:"type" description:"Configura logotipos, preajustes tipográficos, Google Fonts y paletas de acento personalizadas." /:::
    :::
    ::: grid
        ::: tile "CSS y JS personalizados" url:"./custom-css-js.md" icon:"paintbrush" description:"Sobrescribe propiedades personalizadas CSS o inyecta hojas de estilo y scripts del cliente." /:::
    :::
    ::: grid
        ::: tile "Iconos" url:"./icons.md" icon:"sparkles" description:"Usa iconos Lucide integrados en la navegación, contenedores y texto en línea." /:::
    :::
    ::: grid
        ::: tile "Recursos y favicons" url:"./assets-management.md" icon:"image" description:"Sirve archivos estáticos, recursos compartidos de espacios de trabajo, favicons y metadatos sociales." /:::
    :::
:::

## Configuración mínima de apariencia

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "indigo",
    "font": "default"
  },
  "logo": {
    "light": "/assets/images/logo-light.png",
    "dark": "/assets/images/logo-dark.png",
    "alt": "Mi documentación"
  }
}
```
