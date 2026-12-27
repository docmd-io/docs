---
title: "Sistema de Herramientas"
description: "Crea herramientas personalizadas y usa las herramientas estándar endurecidas de docmd-assistant con protección same-origin y SSRF."
---

`docmd-assistant` ofrece un sistema extensible de herramientas para buscar documentación, leer páginas completas, navegar rutas same-origin, copiar fragmentos de código o ejecutar acciones propias de tu aplicación.

## Definir una Herramienta Personalizada

```typescript
import type { AssistantTool } from 'docmd-assistant';

const statusTool: AssistantTool = {
  name: 'get_service_status',
  description: 'Obtiene el estado de salud actual de una región API.',
  parameters: {
    type: 'object',
    properties: {
      region: { type: 'string', enum: ['eu-west', 'us-east', 'ap-south'] }
    },
    required: ['region']
  },
  execute: async ({ region }) => {
    const res = await fetch(`/api/status/${encodeURIComponent(region)}`);
    return await res.json();
  }
};
```

## Herramientas Estándar de Documentación

`createStandardTools(customSearch?, customReader?)` incluye cuatro herramientas preconfiguradas:

| Herramienta | Parámetros | Descripción |
| :--- | :--- | :--- |
| `search_documentation` | `{ query, version?, project? }` | Consulta el índice de búsqueda (con filtros opcionales de versión/proyecto) o recorre encabezados del DOM |
| `read_documentation_page` | `{ path }` | Extrae Markdown estructurado de páginas same-origin o URLs públicas externas habilitadas |
| `navigate_to_page` | `{ path }` | Navega a rutas same-origin validadas o desplaza suavemente a `#anchor` |
| `copy_code_snippet` | `{ code }` | Copia código directamente al portapapeles |

## Guardias de Seguridad Integradas

- **Navegación Same-Origin (`resolveSafeSameOriginUrl`)**: Permite solo rutas HTTP(S) del mismo origen y anclas `#anchor`, bloqueando `javascript:`, `data:`, `vbscript:`, `//evil.com` y redirecciones externas.
- **Defensa ante URLs protocol-relative (`//host`)**: Desde `v0.1.23`, `read_documentation_page` resuelve toda ruta frente a `window.location.origin` antes de delegar en `customReader`.
- **Filtro SSRF (`isPrivateOrMetadataHost`)**: Incluso con `fetchExternalUrls: true`, bloquea `localhost`, rangos RFC1918, CGNAT, link-local, IPv6 ULA y endpoints de metadatos en la nube (`169.254.169.254`, `metadata.google.internal`).
