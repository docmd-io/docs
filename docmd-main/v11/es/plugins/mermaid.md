---
title: "Plugin Mermaid"
description: "Configura temas globales de diagramas Mermaid, carga condicional ESM y paquetes IIFE sin conexión mediante @docmd/plugin-mermaid."
type: plugin
---

::: tag "Integrado" color:"success" /::: `@docmd/plugin-mermaid` compila tanto contenedores `::: mermaid` como bloques de código cercados `mermaid` estándar en diagramas SVG interactivos con cambio automático entre tema claro y oscuro.

::: callout tip "¿Buscas la sintaxis de diagramas y ejemplos?" icon:git-branch
Consulta la página del [Contenedor de diagramas Mermaid](../content/containers/mermaid.md) para ver la sintaxis de contenedores, bloques cercados GFM y ejemplos en vivo de diagramas de flujo y secuencia.
:::

## Configuración rápida

Mermaid viene incluido y activado por defecto. Configura los valores globales en `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "mermaid": {
      "theme": "default",
      "darkTheme": "dark",
      "zoom": true
    }
  }
}
```

## Referencia de opciones

| Opción | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Activa o desactiva el procesamiento de Mermaid a nivel global. |
| `theme` | `string` | `"default"` | Tema de Mermaid en modo claro (`default`, `neutral`, `forest`, `base`). |
| `darkTheme` | `string` | `"dark"` | Tema de Mermaid en modo oscuro aplicado automáticamente cuando `data-theme="dark"`. |
| `zoom` | `boolean` | `true` | Activa los controles interactivos de desplazamiento y zoom por defecto. |

## Fragmentación condicional y modo sin conexión

- **Cero sobrecarga en páginas sin diagramas**: los scripts de ejecución de Mermaid solo se inyectan en las páginas que contienen al menos un diagrama.
- **Carga ESM dividida en fragmentos**: las compilaciones de producción cargan fragmentos ESM modulares de Mermaid bajo demanda.
- **Compilaciones sin conexión (`--offline`)**: al compilar con `docmd build --offline`, `@docmd/plugin-mermaid` empaqueta un script IIFE local autocontenido para que los diagramas se rendericen sin acceso a la red.

## Relacionado

::: grids
    ::: grid
        ::: tile "Contenedor de diagramas Mermaid" url:"../content/containers/mermaid.md" icon:"git-branch" description:"Atributos de contenedor, respaldo de bloques de código GFM y ejemplos en vivo." /:::
    :::
    ::: grid
        ::: tile "Banderas de compilación CLI" url:"../reference/cli-commands.md" icon:"terminal" description:"Descubre las compilaciones --offline y el empaquetado de recursos." /:::
    :::
:::
