---
title: "Gestión de recursos"
description: "Gestiona CSS, JavaScript, fuentes e imágenes estáticas en docmd mediante assets/, public/ y directorios de recursos compartidos en espacios de trabajo multiproyecto."
---

`docmd` emplea una arquitectura de «espejo y mapeo» para los recursos estáticos. Esto asegura que las rutas locales durante el desarrollo coincidan exactamente con la salida compilada en producción.

## Estructura de directorios

Por defecto, `docmd` procesa el directorio `assets/` situado en la raíz de tu proyecto:

```bash
my-docs/
  ├── assets/          # Recursos fuente (imágenes, fuentes, CSS, JS)
  │   ├── css/
  │   ├── js/
  │   └── images/
  ├── docs/            # Archivos de contenido Markdown
  ├── docmd.config.json
  └── site/            # Salida compilada de producción (espejada automáticamente)
```

## Espejado automático de recursos

Al ejecutar `npx @docmd/core build` o `npx @docmd/core dev`:

1. **Lógica de espejado**: todo el contenido de `assets/` se copia de forma recursiva a `site/assets/`.
2. **Estabilidad de compilación**: la copia de recursos utiliza un motor asíncrono reforzado con reintentos exponenciales para evitar errores de bloqueo del sistema de archivos en macOS y discos SSD.
3. **Referencias de rutas**: referencia los recursos en archivos Markdown y de configuración mediante rutas **relativas a la raíz**:
    ```markdown
    ![Diagrama de arquitectura](/assets/images/architecture.png)
    ```

## Integración de CSS y JS personalizados

Enlaza hojas de estilo o scripts personalizados en todas las páginas desde la configuración del tema en `docmd.config.json`:

```json "docmd.config.json"
{
  "theme": {
    "customCss": ["/assets/css/branding.css"],
    "customJs": ["/assets/js/analytics.js"]
  }
}
```

::: callout tip "Organización de recursos para indexadores de IA" icon:lightbulb
* **Subdirectorios estructurados**: mantén `/css`, `/js` e `/images` separados. Una estructura ordenada permite que los agentes de IA localicen al instante los recursos de estilo relevantes.
* **Nombres de archivo descriptivos**: llamar a una imagen `authentication-flow-diagram.png` aporta mucho más contexto a los indexadores de búsqueda y a los rastreadores de `llms.txt` que un nombre genérico como `image1.png`.
:::

## Recursos públicos y estáticos en la raíz

Para archivos estáticos que deben residir directamente en la raíz del sitio web en lugar de bajo `/assets/` (como `robots.txt`, `CNAME`, `funding.json`, favicons o manifiestos de dominio), `docmd` incluye un sistema nativo de **recursos públicos raíz**.

### Detección automática sin configuración

Solo tienes que crear un directorio `public/` en la raíz del proyecto (o dentro de tu carpeta de contenido `docs/`):

```bash
my-docs/
  ├── public/                  # Recursos estáticos en la raíz (sin configuración)
  │   ├── CNAME                # -> https://example.com/CNAME
  │   ├── robots.txt           # -> https://example.com/robots.txt
  │   ├── funding.json         # -> https://example.com/funding.json
  │   ├── .well-known/
  │   │   └── funding.json     # -> https://example.com/.well-known/funding.json
  │   └── work/
  │       └── fund.json        # -> https://example.com/work/fund.json
  ├── assets/                  # Recursos web (espejados a /assets/)
  ├── docs/                    # Documentación en Markdown
  ├── docmd.config.json
  └── site/                    # Salida compilada
```

Todos los archivos y subdirectorios anidados dentro de `public/` se copian automáticamente a la raíz de salida (`site/`), manteniendo intacta toda la jerarquía de carpetas.

### Rutas estáticas personalizadas

Puedes elegir qué archivos o directorios se copian a la raíz mediante la propiedad `static` en `docmd.config.json`:

```json "docmd.config.json"
{
  "static": ["work", "funding.json", "CNAME"]
}
```

* **Conserva la jerarquía de directorios**: especificar un directorio como `"work"` lo mantiene íntegro en `site/work/...` (por ejemplo, `work/fund.json` se sirve en `https://example.com/work/fund.json`).
* **Una o varias entradas**: acepta una cadena o un array de cadenas que representen directorios o archivos individuales.
* **Compilación tolerante a fallos**: si una ruta configurada no existe en disco, `docmd` registra una advertencia (`[static] Configured path "..." does not exist, skipping.`) y finaliza la compilación sin interrumpirse.
* **Desactivación**: para deshabilitar por completo la copia de recursos estáticos a la raíz, define `"static": false`.

### Actualizaciones en vivo en el servidor de desarrollo

Durante el desarrollo local con `docmd dev`, el servidor vigila automáticamente `public/` y cualquier directorio estático configurado. Cualquier archivo añadido, modificado o eliminado activa de inmediato una recompilación y actualiza tu navegador.
