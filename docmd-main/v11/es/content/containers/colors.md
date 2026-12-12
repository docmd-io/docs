---
title: "Bloques de Color"
description: "Muestra paletas de sistemas de diseño, tokens de marca y fichas de color copiables en cuadrícula o píldoras compactas en docmd."
---

El contenedor `color` / `colors` renderiza tarjetas interactivas y píldoras compactas de color para sistemas de diseño, guías de marca y tokens de tema. Calcula automáticamente el contraste WCAG para etiquetas legibles, muestra valores RGB para códigos hexadecimales y copia el color al portapapeles con un clic.

## Sintaxis del Contenedor

### Cuadrícula de Paleta Estándar

```markdown
::: colors
#0369a1 "Ocean Primary" "Enlaces principales y anillos de foco"
#0d9488 "Teal Accent" "Indicadores de éxito"
#6366f1 "Indigo Accent" "Controles interactivos"
#f8fafc "Light Surface" "Lienzo claro por defecto"
:::
```

### Tira de Píldoras Compactas

Agrega `compact` para mostrar píldoras horizontales ideales para referencias rápidas de tokens:

```markdown
::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
:::
```

### Bloque en Una Sola Línea

```markdown
::: color #0369a1 "Ocean Primary" "Acento de marca" /:::
```

## Opciones y Sintaxis

| Opción / Campo | Obligatorio | Descripción |
| :--- | :---: | :--- |
| `::: colors` / `::: color` | Sí | Abre un bloque de color de una o varias líneas (`swatch` / `swatches` funcionan como alias). |
| `compact` | No | Renderiza píldoras horizontales en lugar de tarjetas verticales. |
| Valor de color (1.º token) | Sí | Color CSS validado: `#hex` (3, 4, 6 u 8 dígitos), `rgb()`, `rgba()`, `hsl()`, `hsla()`, `oklch()` u `oklab()`. |
| `"Etiqueta"` (entre comillas) | No | Nombre legible del token (por defecto el código en mayúsculas). |
| `"Nota"` (2.ª cadena) | No | Descripción breve de uso visible en modo tarjeta. |

## Ejemplos en Vivo

### Tarjetas de Paleta (Haz Clic para Copiar)

::: colors
#0369a1 "Ocean Primary" "Enlaces y acentos principales"
#0d9488 "Teal Accent" "Estados positivos y destacados"
#6366f1 "Indigo Accent" "Controles interactivos"
#0f172a "Slate Dark" "Tinta de encabezados"
#f8fafc "Light Surface" "Superficie clara suave"
:::

### Diseño Compacto en Píldoras

::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
#8b5cf6 "Violet"
:::

### Declaración en Una Sola Línea

::: color #0369a1 "Ocean Primary" "Acento por defecto de docmd" /:::

### Espacios de Color CSS Modernos (`rgb`, `hsl`, `oklch`)

::: colors
rgb(14, 165, 233) "RGB Sky" "Sintaxis clásica sRGB"
hsl(160, 84%, 39%) "HSL Emerald" "Tono, saturación y luminosidad"
oklch(0.62 0.21 259) "OKLCH Cobalt" "Gama perceptualmente uniforme"
:::
