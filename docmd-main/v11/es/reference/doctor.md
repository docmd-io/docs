---
title: "Doctor y auditoría de seguridad"
description: "Ejecuta docmd doctor para inspeccionar configuraciones, enlaces rotos, anclas de encabezados, motores, plugins y seguridad estática con lite-audit."
type: reference
---

`docmd doctor` es un auditor integrado de diagnósticos y seguridad estática consciente de espacios de trabajo, impulsado por [`lite-audit`](/lite-audit/). Ejecútalo en local o en CI para detectar enlaces rotos, claves de configuración inválidas, recursos faltantes, filtraciones de secretos y patrones HTML inseguros antes de desplegar.

![Ilustración de diagnósticos de doctor y análisis de seguridad estática](/assets/images/docs/doctor-security-audit.webp){.size-large .align-centre}

## Ejecutar doctor

```bash
# Ejecuta diagnósticos completos en tu sitio o espacio de trabajo
npx @docmd/core doctor

# Corrige automáticamente problemas seguros cuando sea posible
npx @docmd/core doctor --fix

# Emite JSON estructurado para pipelines de CI
npx @docmd/core doctor --json
```

Cuando `docmd build` termina, añade automáticamente un breve resumen de una línea de doctor si existen alertas (permaneciendo en silencio cuando todas las comprobaciones pasan limpiamente).

## Qué inspecciona doctor

| Categoría | Comprobaciones realizadas |
| :--- | :--- |
| **Configuración y esquema** | Valida `docmd.config.*` frente a `docmd.schema.json`, señala claves desconocidas u obsoletas y verifica reglas de raíz y prefijos en espacios de trabajo. |
| **Enlaces y anclas de encabezados** | Comprueba todos los enlaces internos, fragmentos `#heading` y entradas de navegación en sitios individuales y espacios de trabajo multiproyecto. |
| **Recursos locales y contenedores** | Verifica que existan en disco las imágenes referenciadas, scripts `src` de playground, rutas de archivos en `diff` y recursos estáticos en `public/`. |
| **Rutas y archivos huérfanos** | Detecta rutas de salida duplicadas y archivos Markdown sin referenciar. |
| **Motores y plugins** | Verifica el motor de ejecución activo (`js`, binario nativo `rust` o `python` >= 3.8), los descriptores de plugins y las cachés de iconos y modelos. |
| **Seguridad y privacidad (`lite-audit`)** | Analiza posibles credenciales o claves API filtradas, scripts en línea inseguros o URLs `javascript:`, intentos de recorrido de directorios y fugas no deseadas de telemetría. |

## Ejecución en pipelines de CI

Pasa `--strict` a `build` o ejecuta `doctor --json` en GitHub Actions para hacer fallar las pull requests cuando aparezcan enlaces rotos o hallazgos de seguridad:

```yaml ".github/workflows/docs.yml"
- name: Build and audit documentation
  run: |
    npx @docmd/core build --strict
    npx @docmd/core doctor
```

## Relacionado

::: grids
    ::: grid
        ::: tile "Biblioteca lite-audit" url:"/lite-audit/" icon:"shield-check" description:"Explora el auditor independiente de seguridad estática y privacidad que impulsa docmd doctor." /:::
    :::
    ::: grid
        ::: tile "Seguridad y política HTML" url:"../configuration/security.md" icon:"lock" description:"Configura el saneamiento de HTML, comprobaciones estrictas de enlaces y security.allowEnv." /:::
    :::
:::
