# Arquitectura

Visión general de cómo funciona la app por dentro. Para contribuidores que quieren entender el código antes de tocarlo.

## Stack

- **Vanilla JS + Vite**. Sin frameworks. El helper `h()` (en `src/ui/dom.js`) construye el DOM.
- **SSE** para streaming de chat en tiempo real.
- **Web Push / VAPID** para notificaciones con la app cerrada (servicio propio en `server/push-server.mjs`).
- **CSP estricta** en producción (`script-src 'self'`, sin inline).

## Estructura de `src/`

| Carpeta | Qué contiene |
|---|---|
| `core/` | Lógica de negocio (sesiones, mensajes, permisos) |
| `io/` | Cliente HTTP del servidor opencode, SSE, fetch |
| `security/` | PIN (PBKDF2), env, lock |
| `ui/` | `dom.js` (h, markdown, escapeHtml), `chat-controls.js`, `atajos.js`, `notify.js`, `push.js`, `theme.js` |
| `views/` | Una vista por pantalla (sessions, chat, permissions, settings, setup, system) |
| `i18n/` | Diccionarios por idioma (`es` es la fuente) |
| `i18n.js` | `t()`, `setIdioma()`, `DICCIONARIOS`, `IDIOMAS` |

## Flujos principales

### Chat en tiempo real (SSE)
1. `src/io/` abre un `EventSource` al endpoint de SSE del servidor opencode.
2. Los deltas llegan como eventos `message` y se acumulan en el estado de la sesión.
3. El chat se repinta con backoff exponencial (1 s → 30 s + jitter) si se cae la conexión.
4. La reconexión restablecida muestra un aviso.

### Permisos del agente
1. El agente pide permiso → el servidor opencode lo encola.
2. La app consulta `/api/permission/request` (polling cada ~8 s) y `/api/session/{id}/permission`.
3. Se muestra el banner en el chat + badge en la lista de sesiones + vista `/permissions`.
4. El usuario aprueba/rechaza con `POST .../reply` (`{ decision: "once" | "always" | "reject" }`).

### Adjuntar archivos
- `POST /prompt` acepta `files: [{ uri, name }]`.
- El URI debe ser `file:///C:/ruta/con/barras` (probado: rutas relativas dan 400).
- El servidor opencode **lee el archivo del PC y embebe el contenido** (base64 + mime). No hay endpoint de subida: solo se referencian archivos del PC.

### Explorador de archivos
- `GET /api/fs/list?path=<ruta ABSOLUTA>` (relativa da 400).
- Las rutas vienen **relativas al HOME** del servidor → se deduce el home por prefijo común.
- Agnóstico al separador (`\` o `/`): funciona en Windows, macOS y Linux.

### Notificaciones push (app cerrada)
- `server/push-server.mjs` (Node, ~250 líneas) vigila `/api/permission/request` y envía Web Push (VAPID).
- Se autentica con la misma contraseña de opencode (Basic `opencode:<pass>`).
- Claves y suscripciones fuera del repo (`~/.opencode-mobile/`).
- La PWA se suscribe vía `/push` (proxy de Vite → 127.0.0.1:8099).

### Filtro por proyecto
- La sesión trae `projectID` y `location.directory`.
- `GET /api/project` devuelve la lista de proyectos.
- Se filtra por `projectID`, no por directorio: un proyecto puede tener varios worktrees y todos son el mismo proyecto.

## Decisiones de diseño

- **Sin frameworks**: vanilla JS + `h()`. Deliberado: CSP estricta, tamaño mínimo (32 kB gzip), sin dependencias de runtime.
- **Sin inline scripts/styles**: la CSP de producción lo prohíbe. Todo va en ficheros.
- **Mobile-first**: la app se usa en el móvil; el escritorio es secundario.
- **Tests sin DOM**: `node --test` sobre funciones puras (markdown, escapeHtml, rutas, i18n). Rápidos y sin dependencias.
- **Credenciales solo en `.env`/localStorage**: nunca en el repo ni en conversación.

## Build y deploy

- `npm run build` → `dist/` (Vite).
- `npm run demo` → `demo/` con mock de datos ficticios (para GitHub Pages).
- `git subtree push --prefix demo origin gh-pages` publica la demo.
- CSP solo en build (plugin `transformIndexHtml` con `order:"post"` y guard `ctx.bundle`).

## Seguridad

- PIN: PBKDF2-SHA256 (150k iteraciones) + salt 16 B. Solo se guarda el hash (`ocmovil.lock`).
- Cooldown progresivo contra fuerza bruta (≥5 fallos → 30 s, doblando hasta 5 min).
- Cierre por inactividad (1-30 min, por defecto 10) y a los 30 s en segundo plano.
- Borrado de emergencia (olvido de PIN → borra PIN + credenciales).
- Requiere contexto seguro (HTTPS o localhost) para Web Crypto.