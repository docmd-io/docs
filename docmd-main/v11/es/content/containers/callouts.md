---
title: "Avisos (Callouts)"
description: "Destaca advertencias críticas, consejos prácticos e información de contexto con bloques visuales semánticos en docmd."
---

Los avisos (callouts) aíslan información que requiere la atención inmediata del lector. `docmd` ofrece cinco tipos semánticos de aviso, cada uno con estilo, color de fondo e iconografía propios.

## Sintaxis del contenedor

```markdown
# Contenedor estándar de aviso
::: callout type ["Título de cabecera"] [icon:icon_name] # Apertura del contenedor
Contenido del cuerpo compatible con Markdown completo, bloques de código y botones...
::: # Etiqueta de cierre explícita

# Alias de migración (VitePress / Docusaurus)
::: type ["Título de cabecera"] [icon:icon_name]
Contenido del cuerpo...
::: /type
```

## Funciones y atributos admitidos

| Parámetro / propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| **Variante de tipo** | `info` \| `tip` \| `warning` \| `danger` \| `success` | Intención semántica que define los colores de fondo, el borde y el icono predeterminado. |
| **Título de cabecera** | `"String"` \| `title:"..."` | Etiqueta opcional de cabecera (segundo parámetro posicional o `title:"..."`). Sobrescribe el título semántico predeterminado. |
| **Iconografía** | `icon:NAME` | Opcional. Reemplaza el icono predeterminado de la variante por cualquier icono [Lucide](external:https://lucide.dev/icons). |
| **Alias de migración** | `::: tip`, `::: warning`, `::: danger`, `::: info`, `::: note`, `::: caution` | Compatibles directamente de serie para facilitar migraciones desde VitePress y Docusaurus. |
| **Etiquetas de cierre** | `:::`, `::: /tip`, `:::` | Admite etiquetas de cierre explícitas con nombre o el cierre genérico `:::`. |

::: callout info "Alias compatibles con migraciones" icon:info
Al migrar desde VitePress o Docusaurus, los alias nativos funcionan sin cambios:
- `:::tip`, `:::warning`, `:::danger`, `:::info` (VitePress)
- `:::note`, `:::caution` (Docusaurus)

Estos alias se renderizan de forma idéntica a los avisos nativos de `docmd`. También se admite la sintaxis sin espacio como `:::callout`.
:::


### Tipos de aviso admitidos

| Tipo | Intención visual |
| :--- | :--- |
| `info` | Contexto adicional o información útil no crítica. |
| `tip` | Atajos de rendimiento o buenas prácticas. |
| `warning` | Posibles problemas o funciones obsoletas a vigilar. |
| `danger` | Riesgo de pérdida de datos, cambios incompatibles o fallos críticos. |
| `success` | Confirmación de una configuración o paso de compilación correcto. |

## Ejemplos de uso

### Aviso básico

Un aviso mínimo sin título explícito utiliza la clave del tipo como etiqueta de cabecera:

```markdown
::: callout info
Los esquemas de configuración heredados siguen siendo compatibles, pero ya no se recomiendan.
:::
```

::: callout info
Los esquemas de configuración heredados siguen siendo compatibles, pero ya no se recomiendan.
:::

### Título e icono personalizados

Sobrescribe la etiqueta y el icono predeterminados con un título propio y cualquier nombre de icono Lucide:

```markdown
::: callout warning title:"Aviso de cambio incompatible" icon:alert-triangle
El sistema interno de RPC por WebSocket ha quedado oficialmente obsoleto.
:::
```

::: callout warning "Aviso de cambio incompatible" icon:alert-triangle
El sistema interno de RPC por WebSocket ha quedado oficialmente obsoleto.
:::

### Código en línea y enlaces

Mantén los avisos fáciles de escanear usando código en línea y referencias cruzadas directas en lugar de bloques largos de código:

```markdown
::: callout tip title:"Conservar compilaciones anteriores" icon:terminal
Pasa `--preserve` a `npx @docmd/core dev --preserve` para mantener intactos los archivos de salida existentes durante el desarrollo local. Consulta la [Referencia de la CLI](../../reference/cli-commands.md) para ver todas las banderas disponibles.
::: /callout
```

::: callout tip title:"Conservar compilaciones anteriores" icon:terminal
Pasa `--preserve` a `npx @docmd/core dev --preserve` para mantener intactos los archivos de salida existentes durante el desarrollo local. Consulta la [Referencia de la CLI](../../reference/cli-commands.md) para ver todas las banderas disponibles.
::: /callout
