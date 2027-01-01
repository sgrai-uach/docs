# Procedimiento de Rotación de Secretos y Revocación de Sesiones (`PCG-01`)

**Versión:** `1.0.0` · **Control asociado:** `PCG-01` (Secretos y Acceso del Personal) · **Ámbito:** `sgrai-api`, `sgrai-web`, `sgrai-pwa`, PostgreSQL, Redis.

---

## 1. Inventario de Secretos y Periodicidad de Rotación

| Secreto / Credencial | Variable(s) de Entorno | Longitud / Formato Mínimo | Periodicidad Máxima | Soporte sin Corte (Zero-Downtime) |
|---|---|---|---|---|
| **Clave de firma JWT** | `JWT_SECRET`, `JWT_SECRET_PREVIOUS` | >= 32 caracteres aleatorios (256 bits) | Cada 90 días o ante incidente | Sí (`JWT_SECRET_PREVIOUS` + `kid` en header JWT) |
| **Clave de cifrado datos FIBE** | `DATA_ENCRYPTION_KEY`, `DATA_ENCRYPTION_KEY_PREVIOUS` | 32 bytes (64 hex o 44 base64) | Cada 180 días o ante incidente | Sí (`DATA_ENCRYPTION_KEY_PREVIOUS` + `kid` en sobre GCM) |
| **Credencial BD aplicación** | `DATABASE_URL` (`POSTGRES_APP_PASSWORD`) | >= 16 caracteres | Cada 90 días | Ventana programada breve o usuario dual |
| **Credencial BD migraciones / mantenimiento** | `POSTGRES_MIGRATOR_PASSWORD`, `POSTGRES_MAINTENANCE_PASSWORD` | >= 16 caracteres | Cada 90 días | Inmediato (uso exclusivo CLI/cron) |
| **Contraseña Redis** | `REDIS_PASSWORD`, `REDIS_URL` | >= 24 caracteres | Cada 90 días | Ventana controlada |
| **Credencial SMTP institucional** | `SMTP_PASS` | Según proveedor institucional | Cada 180 días | Inmediato |
| **Llave GPG de respaldos** | `BACKUP_GPG_RECIPIENT` | RSA 4096 / Ed25519 | Anual | Dual key / re-cifrado |
| **Secreto HMAC Webhook alertas** | `SECURITY_ALERT_WEBHOOK_SECRET` | >= 32 caracteres | Cada 90 días | Coordinado con receptor SIEM/monitoreo |

### Reglas de Custodia y Permisos Mínimos (Operación Nativa)
- Los archivos `.env` de producción residen fuera del directorio público web, con propietario del usuario de servicio y permisos **`0600`** (`chmod 600 .env`).
- Nunca versionar `.env`, llaves privadas `.pem`/`.key` ni volcados en Git.
- `api/src/lib/config/env.ts` valida en modo *fail-closed* al arrancar: ausencia o longitud < 32 de `JWT_SECRET`, `DATA_ENCRYPTION_KEY` faltante, `COOKIE_SECURE=false`, `ANTIVIRUS_FAIL_OPEN=true`, `MAIL_TRANSPORT!=smtp`, `ALLOWED_ORIGINS=*`, `REDIS_URL` sin contraseña, o `DATABASE_URL` usando superusuario `postgres`.

---

## 2. Runbook: Rotación de `JWT_SECRET` sin Corte de Sesiones

1. **Generar nuevo secreto (256 bits):**
   ```bash
   openssl rand -base64 48
   ```
2. **Paso 1 — Ventana de transición (en `api/.env`, `web/.env`, `web-app/.env`):**
   - Mover el valor actual de `JWT_SECRET` a `JWT_SECRET_PREVIOUS` (en `api/.env`).
   - Asignar el nuevo secreto a `JWT_SECRET` en `api/`, `web/` y `web-app/`.
   - Reiniciar ordenadamente el servicio `sgrai-api` y los frontends `sgrai-web` / `sgrai-pwa`.
   - *Efecto:* Los tokens nuevos se firman con el nuevo `kid`; los tokens emitidos antes del reinicio siguen siendo validados contra `JWT_SECRET_PREVIOUS` hasta completar su TTL máximo (8 horas).
3. **Paso 2 — Cierre de transición (tras >= 8 horas):**
   - Eliminar `JWT_SECRET_PREVIOUS` de `api/.env` y reiniciar `sgrai-api`.
4. **Registro de evidencia (sin secretos):**
   - Registrar fecha, responsable, motivo (rutina / incidente) y huella `kid` (12 chars hex del SHA-256, **nunca el secreto**) en la bitácora operativa.

---

## 3. Runbook: Rotación de `DATA_ENCRYPTION_KEY` (Datos FIBE AES-256-GCM)

1. Generar nueva clave de 32 bytes en hexadecimal: `openssl rand -hex 32`.
2. En `api/.env`, mover la clave vigente a `DATA_ENCRYPTION_KEY_PREVIOUS` y colocar la nueva en `DATA_ENCRYPTION_KEY`.
3. Reiniciar `sgrai-api`. Todo nuevo registro/actualización de Ficha FIBE se cifrará con la nueva clave, y los registros previos seguirán descifrándose con `DATA_ENCRYPTION_KEY_PREVIOUS`.
4. Re-cifrar registros antiguos si se retira la clave anterior antes de retirar `DATA_ENCRYPTION_KEY_PREVIOUS`.

---

## 4. Runbook: Revocación de Sesiones (Individual y Masiva)

### A. Revocación de un Usuario Específico
1. **Desde la API / UI:** Desactivar cuenta (`DELETE /api/personal/{id}`) o cambiar rol (`PATCH /api/personal/{id}`), lo que incrementa automáticamente `usuario.token_version = token_version + 1` y desconecta sockets activos.
2. **Desde SQL (emergencia operacional):**
   ```sql
   UPDATE usuario
   SET token_version = COALESCE(token_version, 1) + 1
   WHERE id = '<UUID_USUARIO>';
   ```
   En la siguiente petición HTTP o evento Socket.IO, `auth.guard.ts` detecta `payload.ver !== row.token_version` y rechaza con `401`.

### B. Revocación Masiva de Todas las Sesiones (Ante Compromiso de Secreto)
1. Generar un nuevo `JWT_SECRET` y configurarlo **sin** `JWT_SECRET_PREVIOUS` en `api/`, `web/` y `web-app/`.
2. Limpiar claves de revocación en Redis si aplica y reiniciar `sgrai-api`, `sgrai-web` y `sgrai-pwa`.
3. **Efecto inmediato:** el 100% de las cookies `sgrai_auth_token` y `sgrai_terreno_auth_token` emitidas previamente quedan criptográficamente inválidas (incluidos WebSockets tras reconexión).
4. Registrar el incidente en `auditoria_seguridad` y en el acta de respuesta a incidentes.
