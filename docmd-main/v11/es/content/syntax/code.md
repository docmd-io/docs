---
title: "Bloques de código y resaltado"
description: "Renderiza bloques de código con resaltado de sintaxis, títulos de archivo, claridad de líneas y botones de copia en un clic mediante lite-hl."
type: reference
---

`docmd` resalta los bloques de código en tiempo de compilación con `lite-hl`, sin necesidad de JavaScript en el cliente para colorear la sintaxis. Las páginas que no contienen bloques de código omiten automáticamente la carga de hojas de estilo de resaltado.

## Resaltado de sintaxis

Añade un identificador de lenguaje inmediatamente después de las tres comillas invertidas de apertura:

````markdown
```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```
````

```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```

Especifica siempre una etiqueta de lenguaje explícita en lugar de dejar bloques sin etiquetar para que tanto `lite-hl` como `llms.txt` analicen los fragmentos con precisión.

## Títulos en bloques de código

Añade un nombre de archivo entre comillas dobles después del identificador de lenguaje para mostrar una barra de título encima del bloque:

````markdown
```json "docmd.config.json"
{
  "title": "My Documentation",
  "src": "docs"
}
```
````

```json "docmd.config.json"
{
  "title": "My Documentation",
  "src": "docs"
}
```

## Lenguajes compatibles

`lite-hl` admite de serie los lenguajes más habituales de programación, web, shell y datos:

- **Programación**: `javascript`, `typescript`, `python`, `rust`, `go`, `ruby`, `csharp`, `c`, `cpp`, `java`, `php`, `swift`, `kotlin`
- **Web y marcado**: `html`, `css`, `scss`, `xml`, `markdown`, `jsx`, `tsx`
- **Datos y shell**: `json`, `jsonc`, `yaml`, `toml`, `bash`, `sh`, `powershell`, `dockerfile`, `sql`, `graphql`, `diff`
- **Diagramas y especificaciones**: `mermaid`, `openapi`

## Botones de copia y temas de resaltado

Los botones de copia están activados por defecto (`copyCode: true` o `layout.copyCode: true`). Puedes desactivar el resaltado de sintaxis de forma global con `theme.codeHighlight: false` en `docmd.config.json`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Grupos de código" url:"../containers/code-group.md" icon:"folder-code" description:"Crea pestañas de código sincronizadas para varios lenguajes y gestores de paquetes." /:::
    :::
    ::: grid
        ::: tile "Visor de diferencias" url:"../containers/diff.md" icon:"git-compare" description:"Muestra diferencias unificadas o en paralelo desde bloques en línea o archivos." /:::
    :::
    ::: grid
        ::: tile "Entorno interactivo" url:"../containers/playground.md" icon:"play" description:"Convierte fragmentos JS, HTML y CSS en entornos ejecutables en vivo." /:::
    :::
:::
