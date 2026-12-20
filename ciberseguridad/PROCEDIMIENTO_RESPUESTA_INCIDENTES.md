# Procedimiento de Monitoreo, Alertas y Respuesta a Incidentes (`PCG-09`)

## 1. Registro de Auditoría y Protección de Logs

- **Tabla en PostgreSQL:** `auditoria_seguridad` (creada en migración `081`).
- **Módulo emisor:** `api/src/lib/logging/security-logger.ts`.
- **Eventos registrados:** `LOGIN_EXITOSO`, `LOGIN_FALLIDO`, `LOGIN_BLOQUEADO`, `CUENTA_BLOQUEADA_FUERZA_BRUTA`, `LOGIN_RATE_LIMIT_EXCEDIDO`, `ACCESO_DENEGADO_RBAC`, `CSRF_RECHAZADO`, `SOCKET_SALA_DENEGADA`, `EMPLEADO_DESACTIVADO`, `PERMISOS_ROL_ACTUALIZADOS`, `AUTH_DB_CHECK_ERROR`, `AUDIT_DB_WRITE_ERROR`.
- **Redacción automática (`sanitizarObjetoLog`):** Redacta con `[REDACTED]` credenciales (`password`, `token`, `secret`, `authorization`, `cookie`, `jwt`, `smtp_pass`) y datos personales (`rut`, `telefono`, `fono`, `email`, `correo`, `direccion`, `domicilio`, `fibe`, `informante_nombre`, `informanteNombre`).
- **Alertas en tiempo real:** Los eventos `HIGH` y `CRITICAL` emiten `SECURITY_ALERT:<evento>` en `stderr` JSON estructurado y notifican vía HTTP POST best-effort si `SECURITY_ALERT_WEBHOOK_URL` está configurado.

---

## 2. Flujo de Respuesta ante Incidentes (§9 del Protocolo PCG-CIB-001)

1. **Detección y Triaje (0–15 min):** Identificar la alerta en logs JSON, `auditoria_seguridad` o webhook. Clasificar impacto (confidencialidad, integridad, disponibilidad).
2. **Contención Inmediata (15–30 min):**
   - Revocar sesiones comprometidas incrementando `usuario.token_version` o desactivando la cuenta (`activo = false`).
   - Si hay exposición masiva, rotar `JWT_SECRET` (invalida todos los JWT activos al instante), credenciales de BD/Redis/SMTP y aislar el servicio afectado.
   - Bloquear IP/origen en Caddy/firewall si corresponde.
3. **Preservación de Evidencia:** Exportar registros de `auditoria_seguridad`, logs de Caddy y contenedores **sin difundir secretos ni PII**.
4. **Notificación Obligatoria:** Informar de inmediato a la **Jefatura de PCG**, al **funcionario responsable DGRD** y, si involucra datos personales (Ley 21.719) o incidentes mayores (Ley 21.663), coordinar con las áreas jurídicas municipales.
5. **Recuperación y Post-Mortem:** Restaurar desde respaldo verificado si hubo alteración, aplicar parche, ejecutar pruebas `PCG-10A` y documentar causa raíz.

---

## 3. Plantilla de Registro de Incidente / Simulacro

```markdown
- **ID Incidente / Simulacro:** INC-SEG-YYYY-NNN
- **Fecha/Hora detección y contención:** YYYY-MM-DD HH:MM UTC
- **Sistema / Versión afectada:** sgrai-api / sgrai-web / sgrai-pwa (commit)
- **Alcance y datos posiblemente afectados:** ...
- **Acciones de contención aplicadas:** (revocación, rotación, bloqueo)
- **Notificaciones realizadas:** PCG / DGRD / Jurídica
- **Lecciones aprendidas:** ...
```
