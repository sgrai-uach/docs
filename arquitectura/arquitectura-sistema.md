# Arquitectura Integral del Sistema SGRAI

## 1. Visión General

SGRAI opera como un ecosistema desacoplado de **tres aplicaciones Next.js 16.5.3 (Node 24.11.1)** publicadas bajo un único dominio mediante **Caddy** (same-origin TLS 1.2/1.3) sobre la red Docker `red_taller_software` con servicios prefijados `grupo1_*`:

1. **`sgrai-web` (`:3000` local / `:3001` servidor):** Centro de Mando, Call Center, Tablero Incidentes, Asistencia Social, Prevención/Recuperación, Supervisión y Portal Ciudadano (`/ciudadania`). Además reescribe `/terreno*` hacia `grupo1_pwa:7001` y `/uploads/*` hacia `grupo1_backend:4001`.
2. **`sgrai-pwa` (`:7001`, `basePath: /terreno`):** Aplicación móvil progresiva para **Patrulla Verificadora** y **Cuadrillas**, con cola offline en IndexedDB y sincronización automática.
3. **`sgrai-api` (`:4001` local `.env` / Docker, fallback `:3001`):** Servidor personalizado Node + Next.js + Socket.IO (`/api/socket.io/`) que expone **89 rutas REST (131 endpoints HTTP)**, especificación OpenAPI (`/openapi.json`, restringida a Administrador en producción) y salas WebSocket autenticadas.

## 2. Infraestructura Compartida

| Componente | Rol en la Arquitectura |
|---|---|
| **PostgreSQL 16 + PostGIS** | Persistencia transaccional, consultas espaciales, `auditoria_seguridad`, `rate_limit_buckets` y `jwt_revocados` (usuario operativo `sgrai_app` con mínimo privilegio). |
| **Redis 7** | Caché rápida, broker Pub/Sub (`sgrai:socket-events`), rate-limiting atómico vía Lua y revocación distribuida por `jti`. |
| **ClamAV** | Escaneo antivirus (`zINSTREAM`, modo *fail-closed* en producción) de evidencias multimedia antes de persistirlas. |
| **Caddy** | Terminación TLS, cabeceras de seguridad HTTP (`HSTS`, `X-Frame-Options`, `nosniff`) y enrutamiento same-origin (`/api/*` incluyendo `/api/socket.io/*` → `grupo1_backend:4001`; `/*` → `grupo1_frontend:3001`). |

## 3. Modelo de Seguridad Transversal

- **Sesiones:** Cookies `HttpOnly` aisladas por portal (`sgrai_auth_token` para `sgrai-web` y `sgrai_terreno_auth_token` para `sgrai-pwa`, `SameSite=Lax`) con cabecera `X-Auth-Client` (`web` | `terreno`), omitiendo `token` en el JSON de login; modo `X-Auth-Mode: bearer` exclusivo para integraciones no-navegador.
- **Protección CSRF y CORS:** Guarda CSRF explícita en `api/src/proxy.ts` (`Origin`, `Referer`, `Sec-Fetch-Site`, `X-Forwarded-Host`) + lista blanca `ALLOWED_ORIGINS`.
- **Autorización y Aislamiento:** JWT `HS256` (`iss: sgrai-api`, `aud: sgrai-clients`), verificación de `jti`, `token_version` y `usuario.activo` tanto en HTTP como en Socket.IO, y control horizontal anti-IDOR por unidad operativa.
