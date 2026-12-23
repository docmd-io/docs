---
title: "Servidor de producción (docmd serve)"
description: "Ejecuta docmd como servidor de producción: compila una vez, sirve en un puerto fijo y habilita de forma opcional acciones de complementos y MCP sobre HTTP."
---

`docmd serve` compila tu sitio una sola vez y lo sirve desde un proceso de Node.js. Es el equivalente de producción de `docmd dev`, similar a `preview` en Vite o `start` en Next.js. Úsalo detrás de un proxy inverso, en un contenedor o en cualquier entorno donde un alojamiento estático no sea suficiente, por ejemplo cuando un complemento necesita escribir en el sitio.

Para un sitio puramente estático, `docmd build` junto con cualquier alojamiento estático (NGINX, Caddy, Vercel...) sigue siendo la opción más sencilla.

```bash
npx @docmd/core serve [--host <address>] [--port <number>] [--config <path>]
```

## Diferencias con el servidor de desarrollo

| | `docmd dev` | `docmd serve` |
| :--- | :--- | :--- |
| Compilación | Compilación de desarrollo, se recompila ante cada cambio | Compilación de producción, una vez al iniciar |
| Observador de archivos y recarga en vivo | Sí | No |
| Abre el navegador | Sí | No |
| Puerto en uso | Pasa al siguiente puerto | Sale con código 1 |
| Dirección de enlace por defecto | `127.0.0.1` | `127.0.0.1` |
| Acciones de complementos | Activadas para páginas servidas por el servidor de desarrollo | Desactivadas salvo que `serve.actions` las habilite |
| Endpoint de estado | No | `GET /healthz` |

Al iniciarse, `serve` enlaza primero el puerto, después limpia el directorio de salida y compila en él. Hasta que termina esa compilación, cada solicitud recibe `503 Service Unavailable` con `Retry-After: 1`. Se niega a arrancar si el directorio de salida contiene la raíz del proyecto o el directorio fuente, porque tendría que eliminarlos. Los espacios de trabajo aún no son compatibles.

`SIGTERM` y `SIGINT` realizan un apagado ordenado: las solicitudes abiertas disponen de hasta 4 segundos para finalizar y luego el proceso sale con código 0. `docmd stop` también detiene procesos `serve`.

## Host y puerto

La dirección se resuelve en este orden y gana la primera coincidencia:

1. `--host` y `--port` en la línea de comandos;
2. las variables de entorno `DOCMD_HOST` y `PORT`;
3. `serve.host` y `serve.port` en tu configuración;
4. los valores por defecto, `127.0.0.1` y `3000`.

Para aceptar conexiones desde otras máquinas o desde fuera de un contenedor, enlaza `0.0.0.0`:

```bash
npx @docmd/core serve --host 0.0.0.0 --port 8080
```

## Configuración

Todo el bloque `serve` es opcional. Estos son los valores por defecto:

```json "docmd.config.json"
{
  "serve": {
    "host": "127.0.0.1",
    "port": 3000,
    "actions": { "enabled": false, "origins": [], "identityHeader": null },
    "mcp": { "enabled": false, "origins": [] }
  }
}
```

| Clave | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `host` | `127.0.0.1` | Interfaz de red a enlazar. |
| `port` | `3000` | Puerto de escucha. |
| `actions.enabled` | `false` | Acepta [acciones de complementos](#acciones-de-complementos) por WebSocket en el mismo puerto. Solo el valor `true` las activa. |
| `actions.origins` | `[]` | Orígenes completos autorizados para abrir el socket de acciones, por ejemplo `https://docs.example.com`. Obligatorio cuando las acciones están activadas. |
| `actions.identityHeader` | `null` | Encabezado de solicitud establecido por tu proxy inverso autenticado. Sin él, se rechaza cualquier escritura desde una acción. |
| `mcp.enabled` | `false` | Sirve las [herramientas MCP sobre HTTP](#mcp-sobre-http) en `POST /mcp`. Solo el valor `true` las activa. |
| `mcp.origins` | `[]` | Orígenes completos autorizados para llamar a `/mcp` desde un navegador. |

`build` y `dev` ignoran el bloque `serve`. `serve` lo valida al iniciar y sale con código 1, listando cada problema, si un origen no es un origen completo `http(s)` (no se acepta `*`), si las acciones están activadas sin orígenes, o si `identityHeader` no es un nombre de encabezado válido (o es `cookie`).

El resumen de arranque muestra qué está activo:

```text
Local Access    http://127.0.0.1:3000
Serving from    ./site
Actions         on (origins: https://docs.example.com; writes need x-auth-request-user)
MCP             on at POST /mcp (read-only; no browser origins)
```

## Endpoints

| Ruta | Descripción |
| :--- | :--- |
| `GET`/`HEAD /healthz` | Devuelve `200` con `{"status":"ok","version":"<docmd version>"}` cuando el sitio está compilado; `503` antes. Úsalo para comprobaciones de estado en contenedores y balanceadores de carga. |
| `POST /mcp` | MCP sobre HTTP cuando `serve.mcp.enabled` es `true`. En caso contrario, `/mcp` es una ruta normal de tu sitio. |
| Actualización a WebSocket | Acciones de complementos cuando `serve.actions.enabled` es `true`. En caso contrario, `404`. |
| Todo lo demás | Tu sitio compilado, servido desde el directorio de salida. |

## Acciones de complementos

Los complementos que declaran `requiresLiveServer` y registran `actions` (por ejemplo [Threads](../plugins/threads)) solo funcionan cuando un servidor los aloja. Bajo `dev` siempre es así. Bajo `serve` debes activarlo:

```json "docmd.config.json"
{
  "serve": {
    "actions": {
      "enabled": true,
      "origins": ["https://docs.example.com"],
      "identityHeader": "x-auth-request-user"
    }
  }
}
```

Con las acciones activadas:

* El sitio se compila con los recursos de cliente de los complementos de servidor en vivo y el puente `docmd-api.js`, que se conecta de vuelta por `wss://` cuando la página se sirve sobre HTTPS.
* Toda actualización a WebSocket debe incluir un encabezado `Origin` incluido en `origins`. Cualquier otro origen, o su ausencia, recibe `403`. Indica el origen público que usan tus lectores, no la dirección interna del servidor.
* Las lecturas, tareas en workers y solicitudes de recompilación están abiertas a cualquier conexión aceptada.
* Las escrituras mediante `ctx.writeFile` y `ctx.source` requieren una identidad de confianza: se rechazan salvo que `identityHeader` esté configurado **y** la solicitud de actualización WebSocket incluya ese encabezado con un valor no vacío. El valor llega al complemento en `ctx.caller.identity`.
* Los archivos escritos por una acción se recompilan y se anuncian a todos los clientes con un evento `system:rebuilt`. `serve` nunca recarga la página por ti.

Si un complemento falla en su hook `onServerReady`, `serve` sale con código 1 y no escucha en ningún puerto.

### Identidad detrás de un proxy inverso

docmd no tiene inicio de sesión propio. `identityHeader` indica el nombre de un encabezado que un proxy inverso con autenticación añade a cada solicitud, como `X-Auth-Request-User` de oauth2-proxy.

Usa un encabezado que transporte un identificador de usuario estable, no una dirección de correo electrónico. Los complementos pueden escribir esa identidad en tus archivos: [Threads](../plugins/threads#under-docmd-serve-identity) la escribe en tu Markdown y en un archivo incrustado en cada página, y rechaza escrituras cuya identidad tenga aspecto de dirección de correo.

::: callout warning "Confía solo en un encabezado controlado por tu proxy" icon:shield-alert
docmd no puede saber quién estableció el encabezado. Solo es fiable cuando:

* el proxy lo establece en todas las solicitudes que reenvía y elimina cualquier copia enviada por el cliente;
* los clientes no pueden alcanzar el puerto de `serve` sin pasar por el proxy (enlaza `127.0.0.1` o mantén el puerto en una red privada).

Si falla cualquiera de estas condiciones, cualquiera podrá escribir haciéndose pasar por otra persona. Deja `identityHeader` sin definir y las escrituras permanecerán bloqueadas.
:::

## MCP sobre HTTP

`serve.mcp.enabled: true` expone las herramientas del [servidor MCP](../reference/mcp-server) en `POST /mcp`, para que los agentes de IA puedan buscar y leer la documentación desplegada sin clonar el repositorio en local.

```json "docmd.config.json"
{
  "serve": {
    "mcp": { "enabled": true }
  }
}
```

* **Solo lectura.** Las herramientas son las mismas que en `docmd mcp`, pero nada sobre HTTP escribe en disco: `get_llms_context` devuelve el `llms-full.txt` del sitio servido en lugar de recompilarlo.
* **Misma configuración que el servidor.** Las herramientas leen el archivo con el que arrancó `serve` (incluido `--config`), y `read_doc` solo devuelve Markdown dentro de su directorio fuente, nunca páginas excluidas por `exclude`.
* **Regla de origen.** Una solicitud que lleve encabezado `Origin` (el cual envían todos los navegadores en un `POST`) debe coincidir con `mcp.origins` o recibe `403`. Una solicitud sin `Origin`, procedente de un cliente MCP que no es navegador, se acepta. Esto evita que otros sitios web (y ataques de DNS rebinding) llamen a las herramientas a través del navegador de un lector.
* **Transporte.** MCP sin estado sobre HTTP: una respuesta JSON por cada `POST`, admite lotes, sin sesiones ni flujo de eventos. Los cuerpos tienen un límite de 1 MiB; los métodos distintos de `POST` reciben `405`.

El endpoint no tiene autenticación propia. Si tu documentación es privada, protege `/mcp` con el mismo proxy inverso que el resto del sitio.

Conexión de un cliente, por ejemplo Claude Code:

```bash
claude mcp add --transport http docmd https://docs.example.com/mcp
```

## Docker

La [imagen oficial de Docker](./docker) ejecuta `docmd serve --host 0.0.0.0` por defecto y su comprobación de estado llama a `/healthz`.
