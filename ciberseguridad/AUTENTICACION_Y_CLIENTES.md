# Autenticación, Transporte de Sesión y Controles de Acceso (`PCG-02` / `PCG-05`)

Este documento respalda técnicamente la remediación de las observaciones **02** y **03** de `INFORME_PCG_2.pdf`.

---

## 1. Entrega del Token de Sesión (Observación 02)

### Flujo por defecto (Navegadores: `sgrai-web` y `sgrai-pwa`)
- `POST /api/seguridad/login` valida credenciales y establece una cookie `HttpOnly` aislada por portal en la cabecera `Set-Cookie`:
  - `sgrai-web` (`X-Auth-Client: web` o perfiles con acceso web / `soloTerreno = false`): cookie `sgrai_auth_token`.
  - `sgrai-pwa` (`X-Auth-Client: terreno`, autorizado exclusivamente cuando `puedeAccederTerreno === true` por poseer `terreno:app:acceder` directo o implicado): cookie `sgrai_terreno_auth_token`. Si el usuario no posee `terreno:app:acceder`, `X-Auth-Client: terreno` responde `403 Forbidden`.
- El JWT emitido incluye `puedeAccederTerreno` y `soloTerreno` (calculados por `evaluarCapacidadesTerreno()`), permitiendo que los middlewares/proxies de `sgrai-web` y `sgrai-pwa` enruten y protejan portales sin hardcodear códigos de rol.
- **El cuerpo JSON de respuesta omite `token` y `tipoToken`**, retornando únicamente:
  ```json
  {
    "data": {
      "tipoSesion": "cookie",
      "expiraEn": "2026-12-20T05:00:00.000Z",
      "usuario": { "..." : "..." }
    }
  }
  ```
- Todas las peticiones desde `sgrai-web` (`:3000` local / `:3001` servidor) y `sgrai-pwa` (`:7001`) viajan en modo `same-origin` vía rewrites / Caddy con `credentials: 'include'`, cabecera `X-Auth-Client` (`web` | `terreno`) y Socket.IO en `/api/socket.io/` con `withCredentials: true` y `auth.client` (`web` | `terreno`).
- El perfil retornado en `data.usuario` (`POST /api/seguridad/login` y `GET /api/seguridad/usuario-activo`) incluye el alcance territorial del rol (`rolEsGlobal` / `rol.esGlobal`), `puedeAccederTerreno`, `soloTerreno`, `unidadTipo` y `esLiderUnidad` (indica si el usuario es el líder/delegado titular de su unidad operativa); todo usuario con rol global posee `cuadranteId = null`.

### Flujo explícito para clientes no-navegador / integraciones PCG
- Un cliente CLI, script o servicio backend-to-backend que requiera `Bearer` en JSON debe enviar la cabecera `X-Auth-Mode: bearer` **sin** cabeceras de navegador (`Origin` ni `Sec-Fetch-Mode`).
- Si un navegador intenta solicitar `X-Auth-Mode: bearer`, el endpoint responde **`400 Bad Request`**.
- Cuando es válido, el servidor retorna `token` y `tipoToken: "Bearer"` (`tipoSesion: "bearer"`) en el JSON y **no** emite cookie `Set-Cookie`.

### Atributos de Cookie de Sesión (sin valores)
| Cookie | Portal / Ámbito | `HttpOnly` | `Secure` | `SameSite` | `Path` | `Max-Age` |
|---|---|---|---|---|---|---|
| `sgrai_auth_token` | `sgrai-web` (`X-Auth-Client: web`) | `true` | `true` en producción (`NODE_ENV=production` o `COOKIE_SECURE=true`) | `Lax` | `/` | Derivado de `expiraEn` (default `8h`) |
| `sgrai_terreno_auth_token` | `sgrai-pwa` (`X-Auth-Client: terreno`) | `true` | `true` en producción (`NODE_ENV=production` o `COOKIE_SECURE=true`) | `Lax` | `/` | Derivado de `expiraEn` (default `8h`) |

---

## 2. Límites de Intentos Compartidos y Resiliencia ante Caída de Redis (Observación 03)

1. **Conexión activa a Redis (`api/src/lib/redis/index.ts`):** `ensureRedisReady()` conecta activamente el cliente `ioredis` aunque `lazyConnect: true` esté habilitado y pre-conecta en `server.ts`.
2. **Atomicidad en Redis:** `verificarRateLimit()` ejecuta un script Lua (`INCR` + `PEXPIRE` + `PTTL`) evitando ventanas sin TTL.
3. **Respaldo compartido multi-instancia en PostgreSQL:** Si Redis cae o no responde, `verificarRateLimit()` ejecuta un `INSERT ... ON CONFLICT DO UPDATE ... RETURNING` atómico sobre la tabla compartida `rate_limit_buckets` (migración `082`).
4. **Modo *fail-closed* en producción:** Si fallan simultáneamente Redis y PostgreSQL con `NODE_ENV=production`, el limitador deniega la solicitud (`permitido: false`, HTTP `429`) y emite alerta `CRITICAL`.
5. **Limitación en 3 dimensiones en `/api/seguridad/login`:**
   - Por IP confiable (`login:ip:<ip>`, default `15` intentos).
   - Por cuenta seudonimizada con SHA-256 (`login:cuenta:<sha256>`, default `10` intentos).
   - Por par cuenta+origen (`login:par:<sha256>:<ip>`, default `8` intentos).
6. **Protección anti-spoofing de IP (`obtenerIpCliente`):** Prioriza `x-real-ip` inyectada por Caddy o extrae el salto confiable desde la derecha de `X-Forwarded-For` según `TRUSTED_PROXY_HOPS` (default `1`).

---

## 3. Verificación JWT, Revocación y Guarda CSRF

- **Firma y verificación JWT (`jwt.ts`, `jwtVerifyEdge.ts`):** Algoritmo estricto `HS256`, `iss = "sgrai-api"`, `aud = "sgrai-clients"`.
- **Revocación distribuida multi-instancia (`session-revocation.service.ts`):**
  - Al ejecutar `POST /api/seguridad/logout`, el `jti` se registra tanto en Redis como en la tabla `jwt_revocados` en PostgreSQL.
  - Ante baja lógica (`eliminar-empleado.service.ts`), cambio de permisos de un rol (`actualizarPermisosRol`) o recuperación de contraseña, se incrementa `usuario.token_version`.
  - Tanto `auth.guard.ts` como el handshake de Socket.IO (`telemetria.handler.ts`) validan `jti`, `token_version` y `usuario.activo === true` (en modo *fail-closed* si falla la BD en producción).
  - En `web/src/proxy.ts`, `/login?motivo=sesion_expirada` limpia la cookie para evitar bucles de redirección ante tokens revocados en servidor.
- **Guarda CSRF (`api/src/proxy.ts`):** Toda petición mutable (`POST`, `PUT`, `PATCH`, `DELETE`) sobre `/api/*` con cookie de sesión (`sgrai_auth_token` o `sgrai_terreno_auth_token`) y sin `Authorization: Bearer` valida `Sec-Fetch-Site !== "cross-site"` y origen (`Origin`/`Referer`) contra `ALLOWED_ORIGINS`, `Host` y `X-Forwarded-Host`, rechazando con `403` y registrando `CSRF_RECHAZADO`. Las rutas públicas de entrada (`login`, `recuperar-contrasena`, `restablecer-contrasena`, `POST /api/incidentes/avisos`) están exentas de bloqueo por cookie previa.
- **Purga offline en terreno (`web-app`):** Ante cualquier `401` en rutas protegidas o `logout()`, se ejecuta `limpiarAlmacenamientoOffline()` (IndexedDB) junto con `purgarAlmacenamientoSensiblePwa()` (`sessionStorage`, `localStorage`, caché SW).
