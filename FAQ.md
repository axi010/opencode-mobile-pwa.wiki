# FAQ / Troubleshooting

## "Sin conexión con el servidor opencode"

La app intenta conectar a la URL guardada y falla (red, servidor apagado, CORS).

- Comprueba que opencode esté corriendo: `curl http://127.0.0.1:28894/api/info` (o la URL que tengas).
- Si estás en LAN, el servidor opencode debe escuchar en `0.0.0.0`, no solo en `localhost`:
  `opencode-cli service set hostname 0.0.0.0` + reiniciar.
- Si usas túnel, la URL del túnel debe estar guardada en Ajustes.
- La app cae automáticamente a la URL alternativa guardada si la principal falla.

## El demo no arranca (`npm run demo`)

- `npm run demo` sirve la carpeta `demo/` en el puerto 4174. Si da 404, ejecuta antes `pwsh scripts/generar-demo.ps1`.
- El puerto 4174 puede estar ocupado: `npm run demo` usa `--port 4174`.

## Las notificaciones no llegan con la app cerrada

Las notificaciones "locales" solo funcionan ~30 s tras ocultar la app. Para avisos con la app cerrada hace falta Web Push:

1. Instala la dependencia: `npm i web-push`
2. Arranca el servicio: `npm run push` (o `node server/push-server.mjs`)
3. En la app: Ajustes → Notificaciones push → activar.
4. Requiere HTTPS o localhost (contexto seguro) para que el navegador permita suscribirse.

## El PIN no se activa

El PIN requiere contexto seguro (HTTPS o localhost) porque usa Web Crypto. En LAN por HTTP no funciona. Usa el túnel o localhost.

## La captura de pantalla sale con el banner "DEMO"

Eso es la demo pública (GitHub Pages). Si quieres capturas limpias para el README, sirve la app en local (`npm run dev`) sin el mock.

## Error `provider.free-limit` (429)

Los modelos gratuitos de opencode tienen límite diario. Espera ~13 h o cambia de modelo en Ajustes → Chat.

## El explorador de archivos da 400

La API de opencode exige **ruta absoluta** (`/api/fs/list?path=/ruta/absoluta`). La app ya convierte relativas a absolutas deduciendo el home del servidor (Windows, macOS, Linux).

## `npm run build` falla con "Duplicate key"

Editaste `package.json` con un editor que duplicó la clave `dependencies`. Valida con `node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"`. Repara a mano o restaura con git.

## CORS en LAN

Si la PWA está en otro origen que el servidor opencode, el servidor debe permitir CORS. La app envía `Authorization: Basic ...`. Configura opencode para aceptar el origen o usa el túnel (mismo origen).

## iOS: no llegan notificaciones

En iOS las notificaciones solo funcionan si la PWA está **instalada** en la pantalla de inicio (iOS 16.4+). Además Apple no despierta la app en segundo plano: para avisos fiables en iOS hace falta empaquetarla (Capacitor/Tauri), que está en el roadmap.