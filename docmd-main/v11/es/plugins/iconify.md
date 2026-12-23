---
title: "Plugin Iconify"
description: "Inserta en línea más de 200 000 iconos vectoriales de código abierto de Iconify en tiempo de compilación, con caché local en disco y cero JavaScript en el cliente."
type: plugin
---

::: tag "Opcional" color:"info" /::: `@docmd/plugin-iconify` amplía los iconos integrados de Lucide en `docmd` con más de 200 000 iconos procedentes de más de 100 colecciones de código abierto (Material Design Icons, Carbon, Tabler, Solar, Phosphor, Simple Icons). Los iconos se descargan una sola vez durante la compilación, se guardan en caché en `.docmd/cache/icons/` y se insertan en línea como SVG nítidos sin JavaScript en tiempo de ejecución.

## Configuración rápida

Instálalo desde la CLI (o declara `"iconify": {}` en `docmd.config.json` para que se instale automáticamente al compilar):

```bash
npx @docmd/core add iconify
```

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {
      "enabled": true
    }
  }
}
```

## Referencia de opciones

| Opción | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Activa la resolución bajo demanda y el almacenamiento en caché de SVG de Iconify. |

## Sintaxis de iconos

Antepón `iconify:<coleccion>:<icono>` (o `iconify:<coleccion>-<icono>`) a cualquier nombre de icono dentro de entradas de navegación, banners, contenedores o el contenedor en línea `::: icon`:

```markdown
::: icon iconify:mdi:rocket-launch color:primary /:::
::: callout tip "Verificado" icon:"iconify:solar:shield-check-bold"
La verificación de compilación de extremo a extremo está activa.
:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"iconify:carbon:logo-github" /:::
```

Los nombres de icono estándar sin el prefijo `iconify:` siguen resolviéndose con los iconos Lucide integrados.

## Colecciones de iconos populares

- **Interfaz y uso general**: `lucide`, `tabler`, `ph` (Phosphor), `heroicons`, `solar`, `mdi` (Material Design)
- **Desarrollo y marcas**: `simple-icons`, `logos`, `carbon`, `octicon`, `devicon`

Explora nombres de iconos con buscador en [icon-sets.iconify.design](https://icon-sets.iconify.design/).

## Caché y diagnóstico

Los SVG descargados se guardan en `.docmd/cache/icons/` para que las compilaciones posteriores funcionen sin conexión. Si una descarga de red falla durante una compilación en frío, se inserta un SVG de respaldo seguro para evitar roturas de diseño. Ejecuta `docmd doctor` para comprobar el estado de la caché de iconos.

## Relacionado

::: grids
    ::: grid
        ::: tile "Resumen de iconos" url:"../theming/icons.md" icon:"shapes" description:"Compara los iconos integrados de Lucide, los iconos en línea e Iconify." /:::
    :::
    ::: grid
        ::: tile "Contenedor de iconos" url:"../content/containers/icons.md" icon:"sparkles" description:"Inserta iconos en línea o en bloque con tamaños, colores y enlaces personalizados." /:::
    :::
:::
