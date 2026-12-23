---
title: "Umgebungsvariablen"
description: Wie du CI/CD- und System-Umgebungsvariablen sicher über security.allowEnv, env.* und DOCMD_VAR_* in docmd-Dokumentation und -Konfiguration einbindest.
---

Binde CI/CD- und Build-Zeit-Umgebungsvariablen sicher in deine Markdown-Inhalte und Konfigurationsstrings ein. Um das versehentliche Veröffentlichen von Geheimnissen zu verhindern, gibt `docmd` nur Variablen mit dem Präfix `DOCMD_VAR_` oder explizit über `security.allowEnv` freigegebene Variablen weiter.

## Freigegebene Umgebungsvariablen nutzen

Deklariere erlaubte Umgebungsvariablen in `docmd.config.json` unter `security.allowEnv` und greife anschließend über das Präfix `env.` darauf zu:

```json "docmd.config.json"
{
  "security": {
    "allowEnv": ["ENVIRONMENT", "GITHUB_RUN_ID", "GITHUB_REF_NAME"]
  }
}
```

```markdown
Deployt in der Infrastruktur-Umgebung: **\{{ env.ENVIRONMENT || 'development' }}**.
Build-ID: `\{{ env.GITHUB_RUN_ID || 'local' }}`
Branch: `\{{ env.GITHUB_REF_NAME || 'main' }}`
```

### Fallback-Werte

In der lokalen Entwicklung sind nicht immer alle Umgebungsvariablen gesetzt. Gib deshalb immer einen sinnvollen Fallback mit `||` an:

```markdown
Verbinde dich mit unserem Staging-Gateway:
`\{{ env.STAGING_GATEWAY_URL || "https://sandbox.gateway.io" }}`
```

## Automatische Hochstufung ohne Präfix

Wenn du in Markdown-Dokumenten nicht jedes Mal `env.` voranstellen möchtest, wird jede Umgebungsvariable mit dem Präfix `DOCMD_VAR_` automatisch auf die oberste Ebene hochgestuft:

```bash
# In deiner CI/CD-Pipeline oder .env:
export DOCMD_VAR_API_HOST="https://api.production.internal"
export DOCMD_VAR_RELEASE_CHANNEL="beta"
```

In deinen Markdown-Dokumenten:

```markdown
Unser Server-Endpunkt lautet `\{{ API_HOST }}`.
Aktueller Release-Kanal: **\{{ RELEASE_CHANNEL }}**.
```

::: callout info "Doppelte Zugriffssyntax" icon:layers
Beide Variablen lassen sich weiterhin auch über ihren vollständigen Namen (`\{{ DOCMD_VAR_API_HOST }}`) ansprechen.
:::

::: callout warning "Sensible Zugangsdaten & private Geheimnisse" icon:shield-alert
Gib niemals private API-Schlüssel oder Datenbank-Zugangsdaten über Build-Zeit-Variablen weiter! Alles, was während `docmd build` aufgelöst wird, landet im statischen HTML und ist für jeden sichtbar, der den Seitenquelltext inspiziert. Für private benutzerbezogene Zugangsdaten nutze die Client-Runtime-Personalisierung (`window.docmd.var.set`).
:::

## Integration in CI/CD-Pipelines

Mit diesen Schritten schleust du dynamische Build-Metadaten in deine Dokumentations-Pipeline ein:

::: steps
::: step "Pipeline-Umgebungsvariablen deklarieren" icon:settings
Konfiguriere deine Deployment-Pipeline so, dass sie die gewünschten Umgebungsvariablen exportiert. Eigene Variablen kannst du für den direkten Zugriff auf Top-Level-Ebene mit `DOCMD_VAR_` versehen.
:::

::: step "Compiler ausführen" icon:terminal
Starte `docmd build`. Der Compiler liest automatisch `process.env` aus und registriert alle zulässigen Variablen.
:::

::: step "Kompilierte Artefakte deployen" icon:cloud
Das Ausgabeverzeichnis enthält statisches HTML, in das alle Umgebungsvariablen bereits fest eingebacken sind.
:::
::: /steps

### Pipeline-Beispiele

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
