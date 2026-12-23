---
title: "Imágenes y contenido visual"
description: "Incrusta imágenes con clases integradas de tamaño, alineación y elevación, figuras HTML5, galerías responsivas y zoom lightbox."
type: reference
---

Usa la sintaxis estándar de imágenes de Markdown para incrustar contenido visual. Guarda tus imágenes en `assets/images/` (o `public/`) para que las rutas se mantengan consistentes entre versiones y espacios de trabajo.

```markdown
![Diagrama de arquitectura](/assets/images/architecture.png "Título opcional al pasar el cursor")
```

![Ilustración de espacio de trabajo multiproyecto](/assets/images/blog/multi-repo-workspaces.webp){.size-medium .align-centre}

En la plantilla Default, las imágenes Markdown se renderizan sin borde, con una sombra de elevación suave (`--image-shadow`) y esquinas redondeadas (`--image-border-radius: 12px`).

## Clases de tamaño

Añade clases de atributo dentro de `{ }` justo después de la imagen para controlar su ancho máximo:

| Clase | Ancho máximo | Uso habitual |
| :--- | :--- | :--- |
| `.size-small` | `300px` | Logotipos, insignias y capturas móviles estrechas |
| `.size-medium` | `500px` | Salidas de terminal y paneles concretos de interfaz |
| `.size-large` | `800px` | Diagramas amplios de arquitectura |

```markdown
![Vista previa de icono pequeño](/assets/icon.png){.size-small}
![Captura de terminal](/assets/terminal.webp){.size-medium}
![Resumen de arquitectura](/assets/diagram.webp){.size-large}
```

## Utilidades de alineación y marco

Combina clases de alineación y enmarcado dentro del mismo bloque de atributos:

| Clase | Efecto |
| :--- | :--- |
| `.align-centre` / `.align-center` | Centra la imagen horizontalmente como elemento de bloque |
| `.align-left` / `.float-left` | Flota la imagen a la izquierda para que el texto fluya a su lado |
| `.align-right` / `.float-right` | Flota la imagen a la derecha para que el texto fluya a su lado |
| `.no-shadow` | Elimina la elevación predeterminada `--image-shadow` (útil para logotipos transparentes o ilustraciones planas) |
| `.with-border` | Añade un borde nítido de 1px usando `--image-border-color` |
| `.with-shadow` | Aplica explícitamente la sombra elevada en las plantillas Classic y Summer |

```markdown
![Diagrama transparente centrado](/assets/diagram.svg){.align-centre .no-shadow}
![Captura enmarcada](/assets/dashboard.webp){.size-large .with-border}
```

## Propiedades personalizadas de CSS

Personaliza los tokens de imagen en las plantillas Default, Classic y Summer desde tu hoja de estilos personalizada:

| Variable | Propósito |
| :--- | :--- |
| `--image-shadow` | Sombra de elevación predeterminada para imágenes del contenido |
| `--image-border-radius` | Radio de esquina (`12px` por defecto en la plantilla Default) |
| `--image-border-color` | Color de borde usado por `.with-border` |
| `--image-caption-text` | Color de texto para pies de foto `<figcaption>` |
| `--lightbox-bg` / `--lightbox-text` | Colores de fondo y pie de foto dentro del modal de zoom |

## Pies de figura HTML5

Usa `<figure>` y `<figcaption>` cuando una imagen necesite un pie de foto visible debajo:

```html
<figure>
  <img src="/assets/diagram.png" alt="Topología de despliegue multirregión">
  <figcaption>Figura 1: Topología CDN estática multirregión.</figcaption>
</figure>
```

## Galerías de imágenes responsivas

Envuelve varios elementos `<figure>` dentro de `<div class="image-gallery">` para mostrar una cuadrícula responsiva. Las imágenes dentro de `.image-gallery` obtienen zoom lightbox automáticamente:

```html
<div class="image-gallery">
  <figure>
    <img src="/assets/analytics.webp" alt="Panel de analíticas">
    <figcaption>Analíticas unificadas del proyecto</figcaption>
  </figure>
  <figure>
    <img src="/assets/settings.webp" alt="Configuración del espacio de trabajo">
    <figcaption>Configuración de proveedores BYOK</figcaption>
  </figure>
</div>
```

## Zoom en superposición lightbox

Añade `.lightbox` a cualquier imagen Markdown para habilitar la vista modal con zoom al hacer clic. El script de lightbox se carga de forma condicional solo en las páginas que usan `.lightbox` o `.image-gallery`.

```markdown
![Esquema de arquitectura del sistema](/assets/schematic.webp){.lightbox}
```

Al hacer clic en una imagen con lightbox, se abre centrada en un modal de alta resolución respaldado por la [API del navegador y eventos](../../api/browser.md). Pulsa `Escape`, haz clic en el fondo o pulsa el botón de cierre para salir.

::: callout tip "Texto alternativo para accesibilidad e IA" icon:sparkles
Escribe textos `alt` descriptivos en cada imagen. Los lectores de pantalla los anuncian y `llms.txt` los conserva para que los agentes de IA comprendan qué muestran las capturas y diagramas.
:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Gestión de recursos" url:"../../theming/assets-management.md" icon:"folder" description:"Organiza imágenes entre assets/, public/ y raíces compartidas del espacio de trabajo." /:::
    :::
    ::: grid
        ::: tile "Fuentes y marca" url:"../../theming/fonts-branding.md" icon:"palette" description:"Personaliza variables CSS de imágenes, colores y tipografía." /:::
    :::
:::
