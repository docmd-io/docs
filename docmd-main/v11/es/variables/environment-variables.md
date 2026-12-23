---
title: "Variables de entorno"
description: Cómo pasar variables de entorno de CI/CD y del sistema a la documentación y configuración de docmd usando security.allowEnv, env.* y el patrón DOCMD_VAR_*.
---

Inyecta variables de entorno de CI/CD y de tiempo de compilación de forma segura en tu contenido Markdown y cadenas de configuración. Para evitar filtraciones accidentales de secretos, `docmd` expone únicamente las variables con prefijo `DOCMD_VAR_` o las incluidas explícitamente en `security.allowEnv`.

## Acceder a variables de entorno autorizadas

Declara las variables de entorno permitidas en `docmd.config.json` bajo `security.allowEnv` y luego léelas con el prefijo `env.`:

```json "docmd.config.json"
{
  "security": {
    "allowEnv": ["ENVIRONMENT", "GITHUB_RUN_ID", "GITHUB_REF_NAME"]
  }
}
```

```markdown
Desplegado en el entorno de infraestructura: **\{{ env.ENVIRONMENT || 'development' }}**.
ID de compilación: `\{{ env.GITHUB_RUN_ID || 'local' }}`
Rama: `\{{ env.GITHUB_REF_NAME || 'main' }}`
```

### Valores de respaldo

Es posible que las variables de entorno no siempre estén definidas al desarrollar en local. Especifica siempre un valor de respaldo sensato con `||`:

```markdown
Conéctate a nuestra pasarela de pruebas:
`\{{ env.STAGING_GATEWAY_URL || "https://sandbox.gateway.io" }}`
```

## Promoción sin prefijo

Para evitar anteponer `env.` en los documentos Markdown, cualquier variable de entorno con el prefijo `DOCMD_VAR_` se promueve automáticamente al nivel superior:

```bash
# En tu pipeline de CI/CD o archivo .env:
export DOCMD_VAR_API_HOST="https://api.production.internal"
export DOCMD_VAR_RELEASE_CHANNEL="beta"
```

En tus documentos Markdown:

```markdown
El endpoint de nuestro servidor es `\{{ API_HOST }}`.
Canal de lanzamiento actual: **\{{ RELEASE_CHANNEL }}**.
```

::: callout info "Sintaxis de acceso dual" icon:layers
Ambas variables también pueden seguir referenciándose mediante su nombre completo (`\{{ DOCMD_VAR_API_HOST }}`).
:::

::: callout warning "Credenciales confidenciales y secretos privados" icon:shield-alert
Nunca expongas claves secretas de API ni credenciales de bases de datos mediante variables de compilación. Todo lo que se resuelve durante `docmd build` se compila en HTML estático y es visible para cualquier persona que inspeccione el código fuente de la página web. Para credenciales privadas por usuario, utiliza la personalización en el entorno de ejecución del cliente (`window.docmd.var.set`).
:::

## Integración en pipelines de CI/CD

Sigue estos pasos para pasar metadatos dinámicos de compilación a tu pipeline de documentación:

::: steps
::: step "Declara las variables de entorno del pipeline" icon:settings
Configura tu pipeline de despliegue para exportar variables de entorno. Puedes anteponer `DOCMD_VAR_` a tus variables personalizadas para acceder a ellas en el nivel superior.
:::

::: step "Ejecuta el compilador" icon:terminal
Ejecuta `docmd build`. El compilador lee automáticamente `process.env` y registra todas las variables disponibles.
:::

::: step "Despliega los artefactos compilados" icon:cloud
El directorio de salida contiene HTML estático con todas las variables de entorno ya resueltas.
:::
::: /steps

### Ejemplos de pipelines

::: tabs
::: tab "GitHub Actions" icon:github
```yaml
name: Deploy Documentation

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Build Documentation
        run: npx @docmd/core build
        env:
          DOCMD_VAR_DEPLOYED_AT: ${{ github.event.head_commit.timestamp }}
          DOCMD_VAR_BUILD_ID: ${{ github.run_id }}
          DOCMD_VAR_COMMIT_SHA: ${{ github.sha }}
          ENVIRONMENT: production
```
::: /tab

::: tab "GitLab CI" icon:gitlab
```yaml
deploy_docs:
  image: node:22
  stage: deploy
  script:
    - npx @docmd/core build
  variables:
    DOCMD_VAR_DEPLOYED_AT: $CI_PIPELINE_CREATED_AT
    DOCMD_VAR_BUILD_ID: $CI_PIPELINE_ID
    ENVIRONMENT: production
  artifacts:
    paths:
      - site/
```
::: /tab
::: /tabs
