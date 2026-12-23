---
title: "Bloques de color"
description: "Muestra paletas de sistemas de diseño, tokens de marca y muestras de color con copia en un clic en cuadrícula o píldoras compactas."
type: container
---

Los contenedores `colors` y `color` renderizan tarjetas de paleta interactivas y píldoras compactas para documentar sistemas de diseño y temas. Cada bloque calcula la luminancia relativa WCAG para asegurar un contraste legible, muestra valores RGB para códigos hexadecimales y copia el valor de color original al hacer clic.

## Vista previa en vivo

::: colors
#0369a1 "Ocean Primary" "Enlaces principales y acentos"
#0d9488 "Teal Accent" "Destacados y estados positivos"
#6366f1 "Indigo Accent" "Controles interactivos"
#0f172a "Slate Dark" "Color principal de encabezados"
#f8fafc "Light Surface" "Superficie suave de lienzo"
:::

## Sintaxis

### Cuadrícula de paleta estándar

```markdown
::: colors
#0369a1 "Ocean Primary" "Enlaces principales y anillos de foco"
#0d9488 "Teal Accent" "Indicadores de éxito"
#6366f1 "Indigo Accent" "Controles interactivos"
#f8fafc "Light Surface" "Lienzo predeterminado de página"
:::
```

### Tira de píldoras compactas

Añade `compact` para mostrar píldoras de tokens en línea horizontal:

```markdown
::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
:::
```

### Bloque de color en una sola línea

```markdown
::: color #0369a1 "Ocean Primary" "Acento de marca" /:::
```

## Opciones y atributos

| Campo | Obligatorio | Descripción |
| :--- | :---: | :--- |
| `::: colors` / `::: color` | Sí | Abre un bloque de colores multilínea o de una línea (`swatches` y `swatch` son alias admitidos). |
| `compact` | No | Renderiza píldoras compactas horizontales en lugar de tarjetas completas. |
| Valor de color (primer token) | Sí | Color CSS válido: `#hex` (3, 4, 6 u 8 dígitos), `rgb()`, `rgba()`, `hsl()`, `hsla()`, `oklch()` u `oklab()`. |
| `"Etiqueta"` | No | Nombre legible del token (por defecto usa el valor del color en mayúsculas). |
| `"Nota"` | No | Descripción opcional de uso que aparece debajo de los valores en el diseño de tarjetas. |

## Ejemplos

### Diseño de píldoras compactas

::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
#8b5cf6 "Violet"
:::

### Declaración en una línea

::: color #0369a1 "Ocean Primary" "Acento predeterminado de docmd" /:::

### Espacios de color CSS modernos

::: colors
rgb(14, 165, 233) "RGB Sky" "Sintaxis clásica de canales sRGB"
hsl(160, 84%, 39%) "HSL Emerald" "Tono, saturación y luminosidad"
oklch(0.62 0.21 259) "OKLCH Cobalt" "Gama perceptualmente uniforme"
:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Fuentes y marca" url:"../../theming/fonts-branding.md" icon:"palette" description:"Configura colores de paleta personalizados y ajustes de tipografía." /:::
    :::
    ::: grid
        ::: tile "Descripción general de plantillas" url:"../../theming/templates.md" icon:"layout-template" description:"Explora las paletas integradas en Default, Classic y Summer." /:::
    :::
:::
