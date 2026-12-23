---
title: "Plugin Threads"
description: "Comentarios en línea e hilos de revisión almacenados en tus propios archivos Markdown. Funciona con docmd dev y docmd serve, con sincronización Git opcional."
---

El plugin `@docmd/plugin-threads` permite a los lectores seleccionar texto en una página y comentar sobre él. Los comentarios se guardan en el propio archivo Markdown de la página, dentro de bloques `::: threads`. No requiere base de datos: los comentarios viven en tu repositorio, junto al texto que analizan.

Los comentarios nacen como borradores privados. Quien comenta los publica agrupados en una sola **revisión**, del mismo modo que funciona una revisión de código. Bajo [`docmd serve`](../deployment/docmd-serve), los comentarios se vinculan a la identidad que envía tu proxy inverso, se aplican permisos y las revisiones publicadas pueden confirmarse y enviarse a una rama Git.

Autor original: [@svallory](external:https://github.com/svallory)

::: callout info "Versión alfa" icon:flask
Este plugin se encuentra actualmente en fase alfa. Las APIs principales y los esquemas de almacenamiento son estables, mientras que los componentes de la interfaz continúan evolucionando activamente.
:::

## Instalación

```bash
npx @docmd/core add threads
```

Activa la configuración de hilos en `docmd.config.json`. Sin opciones adicionales, se aplican todos los valores predeterminados:

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "sidebar": true,
      "autoPublish": {
        "seconds": 180,
        "startOn": true
      }
    }
  }
}
```

Consulta la [referencia de opciones](#options-reference) para conocer todo lo que puedes configurar.

### Dónde se ejecuta

Threads necesita un servidor activo: la página se comunica con el servidor mediante WebSocket para leer y escribir comentarios.

* **`docmd dev`**: siempre activo. Cualquier persona que use el servidor de desarrollo puede comentar. Quien comenta escribe un nombre y no se aplican permisos.
* **`docmd serve`**: activo cuando [`serve.actions`](../deployment/docmd-serve#plugin-actions) está habilitado. Quienes comentan se identifican mediante tu proxy inverso y se aplican los [permisos](#under-docmd-serve-permissions).
* **`docmd build`**: la interfaz de comentarios queda fuera de las compilaciones estáticas. Los bloques `::: threads` existentes y las marcas `==text=={t-...}` siguen procesándose sin errores. Establece `"devOnly": false` en `plugins.threads` si deseas incluir igualmente los recursos del cliente.

## Vista previa interactiva

El texto con discusiones asociadas recibe <span class="threads-preview-highlight">resaltados de color en línea</span>. Las tarjetas de hilos se muestran así:

<div class="threads-preview-card">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;hace 2d</div>
    <div class="threads-preview-body">A esta sección le vendría bien un diagrama para explicar la arquitectura. ¿Qué te parece?</div>
  </div>
  <div class="threads-preview-comment threads-preview-reply">
    <div class="threads-preview-avatar">B</div>
    <div class="threads-preview-meta"><strong>Bob</strong>&nbsp;·&nbsp;hace 1d</div>
    <div class="threads-preview-body">Buena idea: añadiré un diagrama de flujo en Mermaid. ¿Funciona <code>sequenceDiagram</code> aquí?</div>
    <div class="threads-preview-reactions">
      <div class="threads-preview-reaction">+1 <span>2</span></div>
      <div class="threads-preview-reaction">Idea <span>1</span></div>
    </div>
  </div>
  <div class="threads-preview-comment threads-preview-reply">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;hace 12h</div>
    <div class="threads-preview-body">Perfecto. Un diagrama de flujo sencillo sería ideal.</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ Nuevo comentario</div>
  </div>
</div>

Los resaltados adicionales rotan automáticamente por <span class="threads-preview-highlight-blue">paletas de colores diferenciadas</span>:

<div class="threads-preview-card threads-preview-card-blue">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">C</div>
    <div class="threads-preview-meta"><strong>Charlie</strong>&nbsp;·&nbsp;hace 3d</div>
    <div class="threads-preview-body">¿Deberíamos mencionar la compatibilidad con versiones anteriores aquí?</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ Nuevo comentario</div>
  </div>
</div>

Las discusiones resueltas se muestran en estado atenuado:

<div class="threads-preview-card threads-preview-card-resolved">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;hace 5d&nbsp;&nbsp;<span class="threads-preview-resolved-badge">Resuelto</span></div>
    <div class="threads-preview-body">Corregida la errata en el ejemplo de configuración.</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ Nuevo comentario</div>
  </div>
</div>

Una pestaña acoplada al borde derecho <span class="threads-preview-fab"><span class="threads-preview-fab-badge">2</span></span> se mantiene pegada al lateral de la ventana gráfica y muestra el número de hilos sin resolver. Al pasar el cursor sobre cualquier texto resaltado aparece una tarjeta de vista previa del comentario directamente sobre el contenido, mientras que al pulsar la pestaña se abre el panel lateral de discusiones. Los hilos se mantienen de forma fluida al abrir y cerrar el panel sin recargar la página.

## Cómo se almacenan los comentarios

Los comentarios publicados se escriben en la página a la que pertenecen. El texto resaltado recibe una marca con el identificador del hilo y los hilos se guardan dentro de un bloque `::: threads`:

```markdown
# Engine Overview

Core architecture features ==highlighted text=={t-a1b2c3d4} with an attached thread.

::: threads
  ::: thread t-a1b2c3d4
    ::: anchor
      highlighted text
    :::

    ::: comment c-e5f6a7b8 "Alice" "2026-04-09" by alice review r-1a2b3c4d
      This text requires additional technical detail.
    :::
    ::: comment c-d9e0f1a2 "Bob" "2026-04-10" reply-to c-e5f6a7b8 by bob review r-5e6f7a8b
      Updated with extra specifications.

      ::: reactions
        - 👍 Alice Smith {alice}, Bob {8812031}
      :::
    :::
  :::
:::
```

* `::: thread <id>` contiene un hilo. Un hilo resuelto tiene la forma `::: thread <id> resolved "<name>" "<date>"`.
* `::: anchor` conserva el texto citado para que el hilo pueda seguir mostrando a qué se refería aunque el texto original cambie.
* `::: comment <id> "<name>" "<date>"` representa un comentario. Puede ir seguido de `reply-to <id>`, `edited "<date>"`, `by <author key>` y `review <review id>`, en ese orden y solo cuando están definidos.
* `by` es la clave de autor de quien comenta: bajo `docmd serve`, la identidad enviada por tu proxy. `review` es la revisión que publicó el comentario.
* Una página puede contener varios bloques `::: threads` y todos se leen. Los hilos nuevos se añaden al último bloque; solo se añade un bloque al final de la página cuando no existe ninguno. Un ejemplo `::: threads` dentro de un bloque de código cercado, como el anterior, se ignora.

Las páginas antiguas sin `by`, `review` ni `::: anchor` se siguen procesando igual que antes.

#### Reacciones en Markdown

Un bloque `::: reactions` contiene una línea por emoji. Cada persona que reacciona se guarda con su nombre visible y su clave de identidad entre llaves:

```markdown
::: reactions
- 👍 Alice Smith {alice}, Bob {8812031}
- 🎉 Alice Smith {alice}
:::
```

La clave distingue a dos personas con el mismo nombre, y un cambio de nombre conserva tus reacciones. Si un nombre o una clave contienen `\`, `,`, `{` o `}`, se escapan con una barra invertida. La interfaz muestra únicamente los nombres.

Las líneas antiguas que solo llevan nombres (`- 👍 Alice, Bob`) siguen leyéndose. Esas personas no tienen clave, por lo que sus nombres no se enlazan y esas líneas no se reescriben de forma masiva.

El cuerpo de un comentario no puede contener una línea que sea un delimitador de contenedor `:::`, ya que podría romper el marcado de la página. En ese caso se rechaza con `threads/invalid`.

## Borradores y revisiones

Los comentarios no se escriben en la página de inmediato. Cada nuevo hilo, respuesta, edición, eliminación, resolución y reacción se guarda en el **diario de borradores** privado de quien comenta. Solo esa persona ve sus borradores, identificados con una etiqueta de Borrador. El resto de los lectores ve la página publicada.

Cuando el autor publica, todos sus borradores se escriben en las páginas de una sola vez como una única **revisión**. O se escriben todas las páginas o no se escribe ninguna. Si el destino de un borrador ya no existe (por ejemplo, alguien borró el hilo entretanto), ese cambio se omite y el resto se publica.

### Publicación automática y modo de recopilación

Cada comentarista tiene un modo guardado en su diario:

* **Automático (Auto)**: los borradores se publican por sí solos transcurridos `autoPublish.seconds` desde el último cambio (180 segundos por defecto). La cuenta regresiva se muestra en la sección de revisión y sobrevive a recargas de página.
* **Recopilación (Collect)**: los borradores esperan hasta que el comentarista pulse **Publicar**.

El botón de reproducción/pausa alterna entre ambos modos. `autoPublish.startOn` define el modo inicial para cada nuevo comentarista (`true` equivale a automático). Establece `autoPublish` en `false` para que el sitio funcione solo en modo de recopilación: no aparecerá el botón de reproducción/pausa y nada se publicará automáticamente.

### Título y resumen de la revisión

Mientras un comentarista tenga comentarios sin publicar, la sección de revisión muestra los campos **Título de la revisión** y **Resumen**. Al guardarlos se reinicia la cuenta regresiva de publicación automática.

* El título ocupa una sola línea, con un máximo de 120 caracteres. Si se omite, la revisión recibe un título predeterminado como `Comments by Alice: 3 comments on Engine Overview, +1 page`.
* El resumen es opcional, conserva sus saltos de línea y se recorta a 2000 caracteres.
* Con la [sincronización Git](#git-sync), el título se convierte en el asunto del commit y el resumen en el cuerpo del commit.

La siguiente revisión comienza con el título y el resumen vacíos.

### Descartar una revisión

* **Tu revisión abierta**: **Descartar** elimina todos tus comentarios sin publicar tras pedir confirmación. No se modifica ninguna página.
* **Una revisión publicada**: su autor, o un administrador, puede descartarla desde la pestaña Revisiones. Los hilos que inició se eliminan junto con sus respuestas y resaltados. Las respuestas que añadió se eliminan. Sus ediciones, borrados, resoluciones y reacciones se revierten. La revisión permanece en la lista marcada como Descartada.

Bajo `docmd dev`, cualquiera puede descartar cualquier revisión.

### Editar, reaccionar y eliminar

* **Editar** está disponible en tus propios comentarios. Dentro de una revisión, una edición es un borrador más: el comentario la muestra como cambio pendiente hasta que publicas, y una edición publicada aparece marcada como «editado». Bajo `docmd serve`, un administrador también puede editar el comentario de cualquier persona.
* **Eliminar** está disponible en tus propios comentarios, en tus borradores y para los administradores. Consulta [Permisos](#under-docmd-serve-permissions).
* **Reacciones**: aparecen en cada comentario. Haz clic en un emoji para añadir tu reacción y vuelve a hacer clic para retirarla. Pasa el cursor sobre una reacción para ver quién reaccionó. Las reacciones también son borradores y se envían con tu siguiente revisión.

### Reacciones

Elige con qué emojis se puede reaccionar en `plugins.threads.reactions`:

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "reactions": {
        "emoji": ["👍", "👎", "😄", "🎉", "😕", "❤️", "🚀", "👀"],
        "restricted": false
      }
    }
  }
}
```

Los dos valores mostrados son los predeterminados.

* `emoji` es la lista rápida que se muestra en cada comentario. Admite entre 1 y 20 emojis individuales distintos (los tonos de piel, banderas y emojis compuestos cuentan como uno).
* Con `restricted: false`, un botón **+** después de las reacciones abre un selector completo de emojis para reaccionar con cualquiera. El selector y sus datos se sirven desde tu propio sitio, sin CDN, y se cargan con el primer clic.
* Con `restricted: true`, solo se ofrecen los emojis de `emoji`, no existe el botón **+** y el servidor rechaza cualquier otro emoji con `threads/reaction-not-allowed`. Una reacción ya existente en un comentario siempre puede retirarse, incluso si su emoji ya no figura en la lista.

Para permitir únicamente tres emojis:

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "reactions": { "emoji": ["👍", "❤️", "🎉"], "restricted": true }
    }
  }
}
```

### Enlaces de perfil

Configura `plugins.threads.profileUrl` para convertir los nombres de las personas en enlaces a sus perfiles. Afecta al autor del comentario, a quienes reaccionan y al autor de la revisión.

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "profileUrl": "https://github.com/{id}"
    }
  }
}
```

El valor debe ser una URL absoluta `http:` o `https:` que contenga `{id}`. `{id}` se sustituye por la clave de autor codificada para URL. El valor predeterminado es `null` (sin enlaces automáticos).

Configúralo solo cuando las claves de autor provengan de tu proveedor de identidad, por ejemplo nombres de usuario de GitHub detrás de un proxy con cabeceras de confianza. En `docmd dev`, el navegador elige la clave, así que un enlace automático apuntaría a lo que se haya escrito.

* Los enlaces se calculan al renderizar la página a partir de `authors.json` y el patrón configurado. El Markdown nunca almacena enlaces.
* «Resuelto por» muestra únicamente el nombre, nunca un enlace.
* Todos los enlaces llevan `rel="nofollow noopener ugc"`.
* La página generada sin JavaScript incluye los mismos enlaces vigentes en su última compilación.

### Ajuste de enlace de perfil

Cada persona elige en el panel de identidad hacia dónde enlaza su propio nombre:

| Opción | Efecto |
| :--- | :--- |
| Automático | Usa `profileUrl`, si el sitio lo tiene configurado. |
| Enlace personalizado | Su propia URL `http:` o `https:`, con un máximo de 2048 caracteres. |
| Sin enlace | Su nombre nunca se convierte en enlace. |

La preferencia se guarda en `.threads/authors.json` como `link` y se aplica en todos los lugares donde aparezca su nombre. La ausencia de la clave significa automático, una cadena define el enlace personalizado y `false` indica sin enlace. Un enlace personalizado es declarado por la propia persona y no se verifica.

```json ".threads/authors.json"
{
  "alice": { "name": "Alice", "link": "https://example.com/alice" },
  "bob": { "name": "Bob", "link": false }
}
```

## Temas y componentes personalizados

### Variables CSS y estilos

La interfaz está construida con web components que se renderizan en Shadow DOM, de modo que el CSS de tu sitio no interfiere con ella. Su aspecto se personaliza mediante propiedades personalizadas CSS `--threads-*`. El plugin las asigna automáticamente desde las variables de plantilla y tema de `docmd`, tanto en modo claro como en modo oscuro, por lo que Threads sigue el estilo de tu sitio sin configuración adicional.

Sobrescribe cualquier token en `:root`, `body`, `threads-app` o cualquier ancestro:

```css
:root {
  --threads-accent: #7c3aed;
  --threads-radius: 2px;
  --threads-panel-width: 420px;
}
```

Los tokens se agrupan en las siguientes categorías:

| Grupo | Tokens |
| :--- | :--- |
| Superficies | `--threads-surface`, `-surface-raised`, `-surface-muted` |
| Texto | `--threads-fg`, `-fg-strong`, `-fg-muted` |
| Bordes y foco | `--threads-border`, `-border-strong`, `-focus` |
| Acento y estado | `--threads-accent`, `-accent-strong`, `-accent-soft`, `-on-accent`, `-danger`, `-danger-soft`, `-draft` |
| Resaltados | `--threads-hl-<colour>` y `-hl-<colour>-strong`, para yellow, blue, green, pink, purple, orange y neutral |
| Tipografía | `--threads-font`, `-font-mono`, `-font-size`, `-font-size-sm`, `-line-height` |
| Forma | `--threads-radius`, `-radius-lg`, `-shadow`, `-shadow-lg`, `-control-height`, `-control-height-sm` |
| Disposición | `--threads-panel-width`, `-z-panel`, `-z-fab` |

Para ajustes más precisos, cada componente expone puntos de enganche `::part()`:

```css
threads-comment::part(author) { font-weight: 700; }
threads-button::part(base) { text-transform: uppercase; }
```

Las partes disponibles de cada componente se listan en el [README del paquete](https://github.com/docmd-io/docmd/blob/main/packages/plugins/threads/README.md#theming).

::: callout warning "Cambio incompatible para sitios que sobrescribían las variables antiguas" icon:triangle-alert
Se han eliminado las variables `--tc-*` y ya no se utiliza ni se carga Shoelace. Si tu sitio definía variables `--tc-*` o estilaba partes de Shoelace para la interfaz de hilos, migra a los tokens `--threads-*`.
:::

### Uso de los componentes fuera de docmd

Los bloques base de la interfaz (`threads-button`, `threads-dialog`, `threads-editor`, `threads-reactions` y `threads-comment`) son custom elements estándar. Puedes usarlos fuera de `docmd`, en cualquier framework:

```js
import '@docmd/plugin-threads/components';
import '@docmd/plugin-threads/threads.css'; // opcional: asigna los tokens desde tu tema
```

Sin la hoja de estilos, cada componente utiliza sus valores claros predeterminados. También puedes definir tú mismo los tokens `--threads-*`. Cada etiqueta se registra solo si aún no está definida, por lo que cargar dos copias en la misma página no genera errores.

* Los datos entran como propiedades (`comment`, `bodyHtml`, `reactions`, `viewer`, `options`).
* Las acciones salen como eventos `threads-*`, como `threads-submit`, `threads-react`, `threads-reply`, `threads-edit` y `threads-delete`.
* `bodyHtml` se considera contenido confiable: `threads-comment` lo renderiza como HTML sin sanear. Si pasas el tuyo propio, sanéalo primero.

React 19 y versiones posteriores usan los elementos directamente. React 18 y versiones anteriores pasan todo como atributos y no escuchan eventos personalizados, por lo que conviene envolver cada elemento con `@lit/react`:

```jsx
import React from 'react';
import { createComponent } from '@lit/react';
import { ThreadsReactions } from '@docmd/plugin-threads/components';

export const Reactions = createComponent({
  tagName: 'threads-reactions',
  elementClass: ThreadsReactions,
  react: React,
  events: { onReact: 'threads-react' },
});
```

El paquete no distribuye envoltorios. Otros frameworks están documentados en el [README del paquete](https://github.com/docmd-io/docmd/blob/main/packages/plugins/threads/README.md#using-the-components-without-docmd). Los navegadores mínimos compatibles son Chrome y Edge 114, Safari 17 y Firefox 125.

### El panel de revisión

En una página activa, el panel lateral de hilos tiene dos pestañas.

* **Hilos (Threads)** muestra los hilos de la página. Los hilos cuyo texto resaltado ya no está presente en la página aparecen en su propio grupo **Huérfanos (Orphaned)** con la cita almacenada. El panel también indica cuántos de tus propios hilos perdieron su ancla en todo el sitio.
* **Revisiones (Reviews)** enumera todas las revisiones, de la más reciente a la más antigua: título, autor, fecha, insignia de Publicada o Descartada y un enlace a cada comentario. Una revisión publicada muestra **Descartar** cuando tienes permiso para descartarla.

En la parte inferior del panel, la **sección de revisión** muestra el número de comentarios sin publicar, **Publicar**, el botón automático/recopilación con su cuenta regresiva, **Descartar** y los campos de título y resumen. Sigue funcionando aunque el panel esté cerrado, de modo que la publicación automática se dispara a tiempo. Con el panel cerrado, la pestaña lateral muestra un indicador con tus comentarios sin publicar.

Un enlace hacia `<page>#thread-<id>` desplaza la vista hasta ese hilo y lo resalta brevemente.

## Bajo docmd serve

### Identidad

`docmd` no dispone de un sistema de inicio de sesión propio. Bajo `docmd serve`, quien comenta es quien indique tu proxy inverso autenticado mediante la cabecera configurada en [`serve.actions.identityHeader`](../deployment/docmd-serve#plugin-actions-identity-behind-a-reverse-proxy). La página nunca solicita un nombre y cualquier nombre o clave enviado desde el navegador se ignora.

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

La cabecera debe contener un **identificador de usuario estable**, no una dirección de correo electrónico. Con `oauth2-proxy`, usa `X-Auth-Request-User` y no `X-Auth-Request-Email`.

La identidad pasa a ser la clave de autor. Se escribe en tu Markdown (`by <key>`) y en `.threads/authors.json`, y `authors.json` se incrusta en cada página del sitio. Poner allí una dirección de correo la expondría a cualquier lector y quedaría registrada en el historial de Git. Por eso, bajo `docmd serve`, cualquier identidad que parezca un correo electrónico se rechaza en las escrituras con `threads/email-identity`. Las lecturas siguen funcionando, sin borradores, igual que para un lector anónimo. El servidor registra una sola advertencia sin incluir el valor.

Una petición sin esta cabecera puede leer hilos pero no escribir: las escrituras se rechazan con `threads/no-identity`.

Los nombres visibles y avatares proceden de `.threads/authors.json`. Cada persona configura los suyos en el panel de identidad y solo puede modificar su propia entrada. Si no existe entrada, se muestra la clave de autor.

::: callout warning "Confía únicamente en una cabecera controlada por tu proxy" icon:shield-alert
Consulta [Identidad detrás de un proxy inverso](../deployment/docmd-serve#plugin-actions-identity-behind-a-reverse-proxy). Si los clientes pueden definir la cabecera por sí mismos, cualquiera podría comentar haciéndose pasar por otra persona.
:::

### Permisos

Bajo `docmd serve`:

* Un comentario puede editarlo o eliminarlo su autor. Un comentario sin clave de autor solo puede editarlo o eliminarlo un administrador.
* Un hilo puede eliminarlo el autor de todos sus comentarios publicados.
* Eliminar el comentario inicial de un hilo que ya tiene respuestas elimina el hilo completo, por lo que solo un administrador puede hacerlo.
* Resolver un hilo sigue `permissions.resolve`: `"anyone"` (valor por defecto) permite resolver a cualquier usuario identificado; `"author"` solo al autor del hilo.
* Una revisión publicada puede descartarla su autor.
* Los administradores, listados por su clave de autor en `permissions.admins`, pueden realizar cualquiera de las acciones anteriores sobre comentarios ajenos. No pueden modificar el perfil de otra persona.
* Tus propios borradores siempre puedes modificarlos tú.

Una acción rechazada devuelve `threads/forbidden`. La página oculta los botones que no puedes utilizar y la lista de administradores nunca se envía al navegador.

Bajo `docmd dev` no se aplica ninguna restricción.

## Sincronización Git

Con la opción `git`, cada revisión publicada bajo `docmd serve` se convierte en un commit enviado a una rama, y el servidor descarga esa rama periódicamente para incorporar los cambios de otras personas. Bajo `docmd dev` la opción se ignora: el servidor registra una línea indicándolo y no ejecuta ningún comando Git.

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "git": {
        "branch": "main"
      }
    }
  }
}
```

Inicia el servidor con un token que tenga permiso de push sobre la rama:

```bash
DOCMD_THREADS_GIT_TOKEN=<token> npx @docmd/core serve
```

`docmd serve` rechaza arrancar si `git` está configurado y `DOCMD_THREADS_GIT_TOKEN` no está definido o está vacío. El token se pasa a Git mediante un asistente de credenciales con el usuario `x-access-token`. Nunca aparece en argumentos de comandos, URLs remotas, archivos, registros ni mensajes de error. Usa un remoto HTTPS: el asistente de credenciales solo responde a HTTPS.

### Qué ocurre al publicar

1. Descarga (`fetch`) la rama y restablece el checkout del servidor a ella.
2. Escribe la revisión en las páginas, igual que sin Git.
3. Crea un único commit con las páginas modificadas y el registro de la revisión. El comentarista es el autor del commit y `git.committer` es el committer.
4. Envía (`push`) el commit a la rama.

El asunto del commit es el título de la revisión seguido de `git.skipDeployMarker` (`[skip ci]` por defecto), para que tu CI pueda omitir un despliegue cuando solo haya comentarios. El resumen de la revisión, si existe, forma el cuerpo del commit.

Descartar una revisión publicada crea un commit adicional, `revert(threads): discard review "<title>" [skip ci]`, con autoría de quien la descarta. Descartar tu propia revisión abierta no genera ningún commit.

Si el push es rechazado porque la rama avanzó, el servidor vuelve a descargar, aplica la revisión sobre el nuevo HEAD e intenta enviar de nuevo, hasta un máximo de 3 intentos. Si aun así falla, o falla el fetch o el commit, el comentarista recibe `threads/push-failed`. Nada queda a medias: la revisión sigue abierta con todos sus comentarios y puede publicarse de nuevo.

Con la sincronización Git activa, un cambio en tu nombre visible o avatar espera en tu diario y sale con tu próxima publicación. Un cambio de perfil por sí solo cuenta como un cambio sin publicar y se confirma como `<name> updated their profile [skip ci]`.

### Descargar los cambios de otras personas

Cada `git.pullSeconds` (60 por defecto), el servidor descarga la rama. Si ha cambiado, restablece su checkout a esa revisión y recompila lo necesario: solo las páginas modificadas si todos los cambios corresponden a archivos Markdown editados, o todo el sitio en caso contrario. Un fallo al descargar o recompilar se registra en una línea y se reintenta en el siguiente ciclo. Los diarios de borradores están ignorados por Git y sobreviven al restablecimiento.

::: callout warning "El servidor controla su propio checkout" icon:git-branch
Cada publicación, descarte y actualización restablece el checkout a la rama remota. No edites archivos directamente en el árbol de trabajo del servidor: confirma y envía tus cambios a la rama.
:::

### Comprobación al iniciar

Debido a ese restablecimiento, `docmd serve` rehúsa iniciar (`threads/config`) si el checkout contiene trabajo que no está en la rama remota:

* cambios en archivos rastreados;
* páginas sin rastrear, `.threads/authors.json` o registros de revisión dentro del directorio fuente de documentación;
* commits locales que no están en la rama remota.

El error enumera los archivos y commits implicados. Los archivos ignorados y otros archivos sin rastrear no cuentan, y un checkout que simplemente está atrasado respecto al remoto arranca con normalidad.

Para conservar ese trabajo en su lugar, arranca una vez con `DOCMD_THREADS_GIT_COMMIT_PENDING=1` (o `true`). El servidor coloca los commits locales y un commit con los cambios listados encima de la rama remota, los sube y solo entonces actualiza el checkout. Si algo falla (un conflicto o un push rechazado), el checkout queda exactamente como estaba y el servidor no arranca. Requiere Git 2.40 o superior.

### Correo electrónico del autor del commit

Por defecto, el correo del autor de un commit es `<author key>@threads.invalid`. La identidad del comentarista nunca se utiliza como dirección de correo.

Para usar la dirección real de quien comenta, configura `git.authorEmailHeader` con la cabecera que envía tu proxy, por ejemplo `X-Auth-Request-Email`. La cabecera se lee únicamente al crear el commit de esa persona y solo bajo `docmd serve`. La dirección se escribe en el campo de autor del commit y en ningún otro sitio: no se almacena en archivos, registros, errores ni respuestas. Si falta la cabecera o no contiene una dirección válida, se usa el respaldo `@threads.invalid`.

Activa `authorEmailHeader` únicamente si tu proxy elimina cualquier copia de esa cabecera enviada por el cliente.

### Límites

Dos límites protegen frente a scripts o agentes descontrolados que publiquen comentarios. No constituyen una función de moderación.

* `limits.maxCommentChars` (por defecto `5000`): longitud máxima del cuerpo de un comentario medida en caracteres (puntos de código Unicode). Se aplica a nuevos hilos, respuestas y ediciones. Un cuerpo más largo se rechaza con `threads/limit-chars`.
* `limits.commentsPerMinute` (por defecto `10`): cuántos hilos nuevos y respuestas puede añadir una misma clave de autor en cualquier ventana de 60 segundos. El siguiente se rechaza con `threads/rate-limited`. Las ediciones, eliminaciones, resoluciones, reacciones y acciones de revisión no cuentan.

Un comentario rechazado no se guarda. La caja de comentarios mantiene el texto escrito y muestra un mensaje breve: «This comment is too long. Shorten it and try again.» o «You are commenting too fast. Wait a minute and try again.»

Los contadores se mantienen en memoria y se reinician al reiniciar el servidor. Ambos límites se aplican tanto bajo `docmd dev` como bajo `docmd serve`.

## Referencia de opciones

Todas las opciones se colocan bajo `plugins.threads`. Un valor no válido se notifica con un error `threads/config` indicando la opción afectada, y `docmd serve` no arranca.

| Opción | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `sidebar` | `boolean` | `false` | Muestra los hilos en un panel dedicado en lugar de en línea junto a los resaltados. |
| `devOnly` | `boolean` | `true` | Excluye los recursos del cliente de las compilaciones estáticas. Usa `false` para incluirlos. |
| `autoPublish` | `false` u objeto | `{ "seconds": 180, "startOn": true }` | `false` configura el sitio solo en modo de recopilación. |
| `autoPublish.seconds` | `number` | `180` | Segundos tras el último cambio antes de publicar borradores en modo automático. Debe ser positivo. |
| `autoPublish.startOn` | `boolean` | `true` | Indica si un nuevo comentarista comienza en modo automático. |
| `permissions.admins` | `string[]` | `[]` | Claves de autor que pueden modificar y descartar los comentarios y revisiones de cualquier persona bajo `docmd serve`. |
| `permissions.resolve` | `"anyone"` o `"author"` | `"anyone"` | Quién puede resolver un hilo bajo `docmd serve`. |
| `limits.maxCommentChars` | `integer` | `5000` | Longitud máxima del cuerpo de un comentario en caracteres. Debe ser positivo. |
| `limits.commentsPerMinute` | `integer` | `10` | Nuevos hilos y respuestas por clave de autor y minuto. Debe ser positivo. |
| `reactions.emoji` | `string[]` | Los ocho de GitHub: 👍 👎 😄 🎉 😕 ❤️ 🚀 👀 | Lista rápida: de 1 a 20 emojis individuales distintos. Consulta [Reacciones](#reactions). |
| `reactions.restricted` | `boolean` | `false` | `true` ofrece únicamente los emojis listados y rechaza cualquier otro. `false` añade un selector **+** con todos los emojis. |
| `profileUrl` | `string` o `null` | `null` | URL absoluta `http` o `https` con `{id}` hacia la que enlazan los nombres. Consulta [Enlaces de perfil](#profile-links). |
| `git` | objeto o `null` | `null` | [Sincronización Git](#git-sync), solo bajo `docmd serve`. Desactivada si falta o es `null`. |
| `git.branch` | `string` | ninguno (obligatorio) | Rama en la que se hacen commits y de la que se descargan cambios. |
| `git.remote` | `string` | `"origin"` | Remoto desde el que se descarga y al que se envía. |
| `git.skipDeployMarker` | `string` | `"[skip ci]"` | Texto añadido al asunto de cada commit. |
| `git.pullSeconds` | `number` | `60` | Segundos entre descargas. Debe ser positivo. |
| `git.authorEmailHeader` | `string` | ninguno | Cabecera de petición que transporta el correo del comentarista para el autor del commit. No puede ser `cookie` ni `set-cookie`. |
| `git.committer.name` | `string` | `"docmd threads"` | Nombre del committer. |
| `git.committer.email` | `string` | `"threads@docmd.invalid"` | Correo electrónico del committer. |

`git.branch` y `git.remote` no pueden empezar por `-`.

| Variable de entorno | Descripción |
| :--- | :--- |
| `DOCMD_THREADS_GIT_TOKEN` | Token empleado para descargar y enviar cambios. Obligatorio cuando `git` está configurado bajo `docmd serve`. |
| `DOCMD_THREADS_GIT_COMMIT_PENDING` | `1` o `true`: al arrancar, confirma y envía el trabajo local encontrado en el checkout en lugar de rechazar el inicio. Cualquier otro valor no vacío genera un error. |

### Ejemplo de configuración completa

```json "docmd.config.json"
{
  "serve": {
    "actions": {
      "enabled": true,
      "origins": ["https://docs.example.com"],
      "identityHeader": "x-auth-request-user"
    }
  },
  "plugins": {
    "threads": {
      "sidebar": true,
      "autoPublish": { "seconds": 180, "startOn": true },
      "permissions": {
        "admins": ["alice"],
        "resolve": "author"
      },
      "limits": { "maxCommentChars": 5000, "commentsPerMinute": 10 },
      "git": {
        "branch": "main",
        "remote": "origin",
        "skipDeployMarker": "[skip ci]",
        "pullSeconds": 60,
        "authorEmailHeader": "x-auth-request-email",
        "committer": { "name": "docmd threads", "email": "threads@docmd.invalid" }
      }
    }
  }
}
```

```bash
DOCMD_THREADS_GIT_TOKEN=<token> npx @docmd/core serve
```

### Códigos de error

Los errores devueltos a la página comienzan por `threads/<code>: `.

| Código | Cuándo ocurre |
| :--- | :--- |
| `threads/config` | Una opción tiene un valor inválido; `git` está activado sin `DOCMD_THREADS_GIT_TOKEN`; o la [comprobación al iniciar](#git-sync-startup-check) encontró trabajo ausente en la rama remota. |
| `threads/no-identity` | Llegó una escritura bajo `docmd serve` sin la cabecera de identidad. |
| `threads/email-identity` | Llegó una escritura bajo `docmd serve` con una identidad que parece un correo electrónico. Apunta `serve.actions.identityHeader` a una cabecera de ID de usuario. |
| `threads/forbidden` | Quien comenta no tiene permiso para realizar esta acción. Consulta [Permisos](#under-docmd-serve-permissions). |
| `threads/not-found` | El hilo o el comentario no existe. |
| `threads/invalid` | A la petición le falta un campo o contiene un valor incorrecto. |
| `threads/empty-review` | Se invocó la publicación sin nada que publicar. |
| `threads/push-failed` | La sincronización Git no pudo descargar, confirmar ni enviar. La revisión permanece intacta y puede publicarse de nuevo. |
| `threads/limit-chars` | El comentario supera `limits.maxCommentChars`. |
| `threads/reaction-not-allowed` | El emoji no está en `reactions.emoji` y `reactions.restricted` es `true`. |
| `threads/rate-limited` | El autor añadió más de `limits.commentsPerMinute` hilos y respuestas en el último minuto. |

### Archivos creados por el plugin

Todos residen dentro del directorio fuente de documentación, en `.threads/`:

| Ruta | Contenido | En Git |
| :--- | :--- | :--- |
| `.threads/drafts/` | Un diario de borradores por comentarista. | No: la carpeta incluye su propio `.gitignore`. |
| `.threads/reviews/<id>.json` | Un registro por revisión publicada: autor, título, resumen, fechas y cambios realizados, para poder listarlas y descartarlas. | Sí |
| `.threads/authors.json` | Nombre visible, avatar y [ajuste de enlace de perfil](#the-profile-link-setting) por clave de autor. Se incrusta en cada página. | Sí |

```json ".threads/authors.json"
{
  "alice": {
    "name": "Alice",
    "avatarUrl": "https://example.com/avatars/alice.png"
  }
}
```

## API de acciones

La página se comunica con el servidor mediante estas [acciones de plugin](../development/building-plugins), invocables con `docmd.call()`:

| Acción | Descripción |
| :--- | :--- |
| `threads:get-threads` | Hilos publicados de una página, más los borradores propios de quien consulta. Los hilos huérfanos aparecen marcados. |
| `threads:add-thread` | Crea en borrador un nuevo hilo con su primer comentario. |
| `threads:add-comment` | Crea en borrador una respuesta. |
| `threads:edit-comment` | Crea en borrador la edición de un comentario. |
| `threads:delete-comment` | Crea en borrador la eliminación de un comentario. |
| `threads:delete-thread` | Crea en borrador la eliminación de un hilo y su resaltado. |
| `threads:resolve-thread` | Crea en borrador una resolución o reapertura. |
| `threads:toggle-reaction` | Crea en borrador añadir o quitar una reacción. |
| `threads:whoami` | Identidad del solicitante y su diario de borradores. |
| `threads:set-mode` | Alterna al solicitante entre `auto` y `collect`. |
| `threads:update-review` | Establece el título y el resumen de la revisión abierta del solicitante. |
| `threads:publish-review` | Publica los borradores del solicitante como una sola revisión. |
| `threads:discard-review` | Descarta la revisión abierta del solicitante o una revisión publicada. |
| `threads:list-reviews` | Todas las revisiones, de la más reciente a la más antigua. |
| `threads:get-authors` | Contenido de `authors.json`. |
| `threads:upsert-author` | Actualiza el nombre visible, avatar y ajuste de enlace de perfil del solicitante. |
