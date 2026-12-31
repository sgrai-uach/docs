# Matriz de Rutas API, Cuotas y Destinos Salientes Aprobados (`PCG-05`)

**Versión:** `1.0.0` · **Total de rutas:** `101` archivos `route.ts` / `144` operaciones HTTP + Socket.IO (`/api/socket.io/`).

---

## 1. Matriz de Rutas, Permisos, Aislamiento y Cuotas (`sgrai-api`)

| Grupo de Rutas | Métodos | Canal / Auth | Permisos RBAC Requeridos | Aislamiento / Titularidad | Cuota (Rate Limit) |
|---|---|---|---|---|---|
| `GET /api/health` | `GET` | Público | — | Estado BD/Redis sin detalles internos | Proxy / borde |
| `GET /openapi.json` | `GET` | JWT (prod) | `sistema:configuracion:leer` (prod) | Solo lectura | Proxy / borde |
| `POST /api/seguridad/login` | `POST` | Público | Credenciales válidas + ámbito `terreno` si aplica | Revoca `jti` previo | 15/5m IP, 10/5m cuenta, 8/5m par |
| `POST /api/seguridad/logout` | `POST` | Cookie / Bearer | Sesión vigente | Limpia cookie(s) y revoca `jti` + Socket.IO | Proxy / borde |
| `GET /api/seguridad/usuario-activo` | `GET` | Cookie / Bearer | JWT válido | Solo usuario propio | Proxy / borde |
| `POST /api/seguridad/recuperar-contrasena` | `POST` | Público | Anti-enumeración (200 genérico) | Token 256-bit SHA-256 | 5/15m IP + 3/15m cuenta |
| `POST /api/seguridad/restablecer-contrasena` | `POST` | Público | Token válido un solo uso | Incrementa `token_version` | 5/15m IP |
| `GET,POST /api/seguridad/roles` | `GET,POST` | Cookie / Bearer | `seguridad:roles:leer` / `crear` | Anti-auto-bloqueo | Proxy / borde |
| `GET,PATCH,DELETE /api/seguridad/roles/[id]` | `GET,PATCH,DELETE` | Cookie / Bearer | `seguridad:roles:leer` / `gestionar` / `eliminar` | Rol `ADMIN` protegido | Proxy / borde |
| `PUT /api/seguridad/roles/[id]/permisos` | `PUT` | Cookie / Bearer | `seguridad:roles:gestionar` | Incrementa `token_version` afectados | Proxy / borde |
| `GET /api/seguridad/permisos` | `GET` | Cookie / Bearer | `seguridad:roles:leer` | Catálogo oficial (63 permisos) | Proxy / borde |
| `GET,POST /api/personal` | `GET,POST` | Cookie / Bearer | `personal:leer` / `crear` | Cuadrante + anti-escalada `ADMIN` | Proxy / borde |
| `GET,PATCH,DELETE /api/personal/[id]` | `GET,PATCH,DELETE` | Cookie / Bearer | `personal:leer` / `gestionar` | Pertenencia cuadrante + anti-auto-escalada | Proxy / borde |
| `PATCH /api/personal/ubicacion` | `PATCH` | Cookie / Bearer | Usuario autenticado | Solo usuario propio | Proxy / borde |
| `GET,POST /api/incidentes/avisos` | `GET,POST` | Mixto | `POST` ciudadano público / `incidentes:avisos:leer` | CSRF en rama Call Center autenticada | 10/5m IP (público) |
| `GET /api/incidentes/avisos/seguimiento/[codigo]` | `GET` | Público | Código 8 dígitos | Respuesta sanitizada sin PII | 30/1m IP |
| `GET /api/incidentes/avisos/[id]` y `verificar`/`descartar` | `GET,POST` | Cookie / Bearer | `incidentes:avisos:leer` / `verificar` / `descartar` | Alcance Call Center / Mando | Proxy / borde |
| `POST /api/incidentes/manual` | `POST` | Cookie / Bearer | `crear_incidente_manual` | — | Proxy / borde |
| `POST /api/incidentes/verificar-duplicado` | `POST` | Cookie / Bearer | `crear_incidente_manual` | — | 60/1m usuario |
| `POST /api/incidentes/prioridad/base` | `POST` | Cookie / Bearer | `crear_incidente_manual` / `avisos:leer` / `kanban` | Sesión obligatoria | 60/1m usuario+IP |
| `GET /api/incidentes`, `kpis`, `mapa`, `[id]` | `GET,PATCH` | Cookie / Bearer | `incidentes:leer` / `kanban` | Pertenencia cuadrante + enmascaramiento PII | Proxy / borde |
| `POST /api/incidentes/[id]/derivar-cuadrante` | `POST` | Cookie / Bearer | `incidentes:derivar_cuadrante` | Mando global | Proxy / borde |
| `GET,POST,DELETE /api/incidentes/[id]/relacionar` | `GET,POST,DELETE` | Cookie / Bearer | `incidentes:leer` (GET) / `incidentes:kanban` (POST,DELETE) | Pertenencia cuadrante origen y destino | Proxy / borde |
| `PATCH /api/incidentes/[id]/tipologia` / `prioridad` | `PATCH,POST` | Cookie / Bearer | `incidentes:kanban` / terreno asignado | Titularidad expediente/misión | Proxy / borde |
| `GET,POST /api/misiones` | `GET,POST` | Cookie / Bearer | `misiones:leer` / terreno / `misiones:asignar` | `soloTerreno` solo unidad propia; cuadrante | Proxy / borde |
| `GET /api/misiones/[id]`, `hitos` | `GET` | Cookie / Bearer | `misiones:leer` | `autorizarAccesoMision` (unidad / cuadrante) | Proxy / borde |
| `POST /api/misiones/[id]/{aceptar,rechazar,llegada,reporte,apoyo,cerrar,reportar-cierre-recuperacion}` | `POST` | Cookie / Bearer | `misiones:terreno:*` / `reportes:crear` | `usuarioAutorizadoEnMision` | Proxy / borde |
| `GET,POST /api/evidencia/adjuntos` | `GET,POST` | Cookie / Bearer | `reportes:crear` / `misiones:leer` / `incidentes:*` | `autorizarAccesoAdjunto` + auditoría | 30/5m user, 60/5m IP (POST) |
| `OPTIONS,GET /uploads/evidencia/[filename]` | `OPTIONS,GET` | Cookie / Bearer | `reportes:crear` / `misiones:leer` / `incidentes:*` / `asistencia_social:leer` | `autorizarAccesoAdjunto` + auditoría descarga | 120/1m user+IP |
| `GET,POST,PUT,PATCH,DELETE /api/patrullas*` | `GET..DELETE` | Cookie / Bearer | `misiones:leer` / `recursos:*` | `soloTerreno` solo patrulla propia; cuadrante | Proxy / borde |
| `GET,POST,PUT,DELETE /api/cuadrillas*` | `GET..DELETE` | Cookie / Bearer | `cuadrillas:*` | Pertenencia cuadrante | Proxy / borde |
| `GET,POST,PUT,DELETE /api/recursos*` | `GET..DELETE` | Cookie / Bearer | `recursos:*` | Pertenencia cuadrante | Proxy / borde |
| `GET,POST,PUT,DELETE /api/puntos-criticos*` | `GET..DELETE` | Cookie / Bearer | `puntos_criticos:*` | Pertenencia cuadrante | Proxy / borde |
| `GET,POST,PATCH,DELETE /api/eventos-atp*` | `GET..DELETE` | Cookie / Bearer | `eventos_atp:*`, `prevencion:*`, `recuperacion:*` | Pertenencia cuadrante | Proxy / borde |
| `GET,POST,PATCH /api/eventos-atp/asistencia-social*` | `GET,POST,PATCH` | Cookie / Bearer | `asistencia_social:leer` / `crear` / `fibe:gestionar` | Asistente asignado o alcance global + auditoría FIBE | Proxy / borde |
| `GET /api/eventos-atp/asistencia-social/[id]/fibe/pdf` | `GET` | Cookie / Bearer | `asistencia_social:leer` | Asignación de caso + auditoría `FIBE_PDF_EXPORTADA` | 20/5m user+IP |
| `GET /api/reportes/senapred/alfa37g/borrador` | `GET` | Cookie / Bearer | `reportes:senapred:exportar` | Solo lectura | Proxy / borde |
| `POST /api/reportes/senapred/alfa37g` (`GET` = `405`) | `POST` | Cookie / Bearer | `reportes:senapred:exportar` | Auditoría emisión + correlativo | 10/5m user+IP |
| `GET /api/geolocalizacion/{geocodificar,geocodificar-inversa}` | `GET` | Cookie / Bearer | Usuario autenticado | Egress restringido a Nominatim | Rate-limit geocoding |
| `GET /api/geolocalizacion/posiciones` | `GET` | Cookie / Bearer | `geolocalizacion:mapa:leer` / `incidentes:kanban` | Pertenencia cuadrante | Proxy / borde |
| `GET,POST,PATCH /api/notificaciones*` | `GET,POST,PATCH` | Cookie / Bearer | Usuario autenticado | Solo notificaciones del usuario | 30/1m user+IP (POST) |
| `GET,POST /api/solicitudes-apoyo*` | `GET,POST` | Cookie / Bearer | `solicitudes_apoyo:leer` / `crear` / `gestionar` | Pertenencia cuadrante | Proxy / borde |
| `GET /api/sistema/auditoria`, `filtros`, `exportar` | `GET` | Cookie / Bearer | `sistema:auditoria:leer` | Solo lectura, máx 5.000 filas CSV | 5/5m user+IP (exportar) |
| `GET,POST,PATCH,DELETE /api/sistema/{info,cuadrantes*,tipos-afectacion*}` | `GET..DELETE` | Cookie / Bearer | `sistema:configuracion:leer` / `editar` | Administración | Proxy / borde |
| `GET,PATCH /api/terreno/*` | `GET,PATCH` | Cookie / Bearer | `misiones:terreno:*` | Solo unidad propia | Proxy / borde |
| `GET /api/catalogos`, `/api/cuadrantes/limites`, `/api/dashboard/estadisticas`, `/api/incidentes/tipos` | `GET` | Mixto / Auth | Según catálogo o `dashboard:estadisticas:leer` | Solo lectura | Proxy / borde |
| `WS /api/socket.io/` | WebSocket | JWT handshake (salvo `seguimiento:<código>`) | Allowlist estricto por sala y unidad/cuadrante | `join`, `telemetria:posicion`, `notificacion:ack` | 30/1m `join`, 60/1m telemetría |

---

## 2. Destinos Salientes Aprobados (Egress) y Política TLS

| Destino Saliente | Componente Origen | Protocolo / Puerto | Propósito Operativo | Controles Aplicados |
|---|---|---|---|---|
| `https://nominatim.openstreetmap.org` | `sgrai-api` (`geocoding.service.ts`) | HTTPS / `443` | Geocodificación directa e inversa de direcciones comunales | URL base fija, `encodeURIComponent`, timeout `AbortController`, sin parámetros de host del cliente |
| Servidor SMTP Institucional (`SMTP_HOST`) | `sgrai-api` (`lib/mail/`) | SMTPS / STARTTLS (`465`/`587`) | Envío de enlaces de recuperación de contraseña | `MAIL_TRANSPORT=smtp` obligatorio en prod; plantillas con escape HTML |
| `SECURITY_ALERT_WEBHOOK_URL` | `sgrai-api` (`security-logger.ts`) | HTTPS / `443` | Notificación de alertas `HIGH`/`CRITICAL` y anomalías | Validado con `validarUrlWebhookSegura()` (`https://`, bloqueo IPs privadas/loopback/metadata) + firma HMAC `X-SGRAI-Signature-256` |
| `database.clamav.net` | Servicio `clamd` / `freshclam` | HTTPS / `443` | Actualización de firmas antivirus | Exclusivo del demonio `freshclam` en el servidor |
| `https://*.tile.openstreetmap.org` y `https://*.basemaps.cartocdn.com` | Navegadores (`sgrai-web`, `sgrai-pwa`) | HTTPS / `443` | Carga de tiles cartográficos Leaflet | Restringido explícitamente en directivas `img-src` y `connect-src` de la CSP |

- **Política TLS en borde:** Reverse proxy (Caddy/Nginx) exige TLS `1.2` y `1.3` con HSTS (`max-age=31536000; includeSubDomains; preload`) y redirección automática HTTP -> HTTPS.
