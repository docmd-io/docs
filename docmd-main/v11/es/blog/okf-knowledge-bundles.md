---
title: "Por qué los agentes de IA necesitan un grafo de conocimiento y no solo un sitemap"
description: "Cómo estructurar conceptos tipados, metadatos descriptivos y enlaces cruzados para que tu paquete Open Knowledge Format (OKF) y llms.txt se complementen entre sí."
layout: article
date: "2026-12-12"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["IA", "OKF"]
cover: "/assets/images/blog/okf-knowledge-bundles.webp"
backLabel: "Volver al blog"
---

[`@docmd/plugin-okf`](../plugins/okf.md) compila un paquete de [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) (OKF) en cada compilación. Mientras [`llms.txt`](../plugins/llms.md) ofrece al modelo de IA una lista plana de páginas, OKF estructura tu sitio como un grafo wiki tipado que los agentes pueden recorrer de forma selectiva.

## Un grafo wiki, no un árbol de carpetas

Los lectores humanos suelen explorar un árbol de documentación de arriba abajo usando la barra lateral. Los agentes de código navegan en horizontal, saltando desde un endpoint de API hacia su modelo de autenticación, los códigos de error y las restricciones de despliegue.

OKF mantiene ese contrato al mínimo:

1. **Un único campo obligatorio**: cada concepto declara un `type` (`api`, `guide`, `reference`, `runbook`, `concept`).
2. **Independencia entre productor y consumidor**: cualquier herramienta de compilación puede emitir OKF, y cualquier agente, buscador o visualizador puede leerlo.
3. **Un formato, no una plataforma**: archivos planos en YAML y Markdown dentro de `site/okf/`, sin ataduras a ningún servicio propietario.

## Anatomía de un paquete generado

::: filetree "site/okf/"
okf/
  **okf.yaml** # Manifiesto de conceptos tipados con etiquetas, rutas y descripciones
  index.md # Catálogo agrupado por tipo de concepto
  concepts/
    api-authentication.md
    multi-project-workspaces.md
  graph/ # Se emite cuando plugins.okf.graph es true
    index.html
    graph.json
  _meta/
    bundle.json
    lint-report.txt
:::

## Asignación de tipos de concepto útiles

`@docmd/plugin-okf` infiere `type` a partir de prefijos de URL (`/api/` -> `api`, `/reference/` -> `reference`, `/guides/` -> `guide`), y puedes sobrescribirlo de forma explícita en el frontmatter:

```yaml
---
type: api
title: "Authentication API"
description: "OAuth 2.0 and JWT token verification flow for the Projects API."
tags: ["auth", "security"]
---
```

Cuando cada página declara un `type` claro y una `description` directa, un agente que inspecciona `okf.yaml` sabe de inmediato qué archivo contiene una especificación de API ejecutable y cuál es un resumen conceptual.

## Los enlaces cruzados construyen el grafo

Las relaciones en `graph.json` nacen directamente de tus enlaces internos en Markdown. Enlaza hacia adelante cuando introduzcas una dependencia (por ejemplo, [MCP y Agent Skills](./mcp-and-agent-skills.md)) y enlaza de vuelta desde guías relacionadas (como [Cómo añadir un asistente de IA](./ai-assistant-setup.md)). Evita enlazar cada sustantivo repetido; las conexiones significativas mantienen el grafo limpio.

## Cuándo usar OKF junto al contexto plano para IA

- **Contexto plano (`llms.txt`)**: ideal cuando un agente necesita todo a la vez en sitios con menos de ~50 páginas.
- **Grafo tipado (`okf/okf.yaml`)**: ideal en sitios más grandes donde cargar todas las páginas desperdicia tokens de la ventana de contexto; el agente lee primero el manifiesto y descarga únicamente los conceptos que necesita.

Para excluir una página individual de OKF manteniéndola en el buscador, añade `okf: false` en el frontmatter. Usa `noindex: true` para excluir una página de todos los consumidores derivados (búsqueda, sitemap, `llms.txt` y OKF).

## Cuatro errores que conviene evitar

### Omitir tipos de concepto explícitos

Si el 80 % de tu manifiesto cae en el valor por defecto `concept`, los agentes no distinguen guías de referencias de API. Añade `type` en el frontmatter de forma coherente en cada sección.

### Dejar páginas huérfanas sin enlaces entrantes

Una página sin enlaces aparece como un nodo aislado en `graph.json`. Referénciala al menos desde una página índice padre o una sección **Relacionado**.

### Escribir descripciones crípticas

Redacta descripciones claras (*"Usuarios activos semanales calculados a partir del flujo de eventos"*) en lugar de siglas internas (*"WAU (ms)"*).

### Ignorar el informe de validación

Revisa `site/okf/_meta/lint-report.txt` después de ejecutar `docmd build` para detectar conceptos sin tipo, enlaces rotos y nodos aislados antes de publicar.

## Lecturas adicionales

- [Referencia del plugin de paquetes OKF](../plugins/okf.md)
- [Referencia del plugin LLMs](../plugins/llms.md)
- [Configuración del asistente de IA con Cloud Relay](./ai-assistant-setup.md)
