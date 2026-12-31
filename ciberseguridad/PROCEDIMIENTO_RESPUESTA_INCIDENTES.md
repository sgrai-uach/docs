# Procedimiento de Detección, Monitoreo y Respuesta a Incidentes (`PCG-09`)

**Versión:** `1.0.0` · **Control:** `PCG-09` (Detección y Respuesta) · **Módulos:** `security-logger.ts`, `anomaly-detector.ts`, `verify-file-integrity.sh`.

---

## 1. Arquitectura de Auditoría y Protección de Registros
- **Campos obligatorios:** Todo evento en `auditoria_seguridad` registra **actor** (`usuario_id`, `ip`), **evento** (`evento`, `modulo`, `accion`), **objeto** (`entidad_tipo`, `entidad_id`, `entidad_nombre`, `ruta`), **hora** (`creado_en`) y **resultado** (`codigo_http`, `severidad`).
- **Redacción PII/Secretos:** `sanitizarObjetoLog` y `redactarValoresSensiblesTexto` redactan claves sensibles y patrones JWT/Bearer/RUT/email antes de escribir en consola o BD.
- **Inmutabilidad (*append-only*):** El rol `sgrai_app` tiene exclusivamente `SELECT, INSERT` sobre `auditoria_seguridad`, `auditoria_exportacion_reporte`, `log_cambios_usuarios`, `mision_hito` y `reporte_terreno` (`init-least-privilege.sql`). Además, `006_integridad_auditoria.ts` impide `ON DELETE CASCADE` en `log_cambios_usuarios`.

---

## 2. Detección de Anomalías, Alertas e Integridad de Archivos (FIM)

| Regla / Disparador | Umbral / Condición | Severidad / Evento Emitido | Canal de Notificación |
|---|---|---|---|
| **Ráfaga de accesos denegados** (`401`/`403`/IDOR/CSRF) | >= 10 eventos por IP/actor en 5 min | `CRITICAL` (`ANOMALIA_ACCESOS_DENEGADOS`) | `console.error` JSON + Webhook HTTPS HMAC |
| **Tasa creciente de errores 5xx** | >= 20 errores 5xx en 5 min | `CRITICAL` (`ANOMALIA_ERRORES_5XX`) | `console.error` JSON + Webhook HTTPS HMAC |
| **Cambios de privilegios / bajas / bloqueos** | `PERMISOS_ROL_ACTUALIZADOS`, `ROL_ELIMINADO`, `USUARIO_ROL_CAMBIADO`, `EMPLEADO_DESACTIVADO`, `CUENTA_BLOQUEADA_FUERZA_BRUTA`, `MALWARE_DETECTADO` | `HIGH` / `CRITICAL` | `console.error` JSON + Webhook HTTPS HMAC |
| **Integridad de archivos críticos (FIM)** | `verify-file-integrity.sh --check` (cron horario/diario) | Exit code `2` + alerta | Cron / operador / Webhook |

- **Autenticación y resiliencia de Webhook:** `SECURITY_ALERT_WEBHOOK_URL` exige `https://` y bloquea IPs privadas/loopback/metadata; firma cada payload con `X-SGRAI-Signature-256` (`HMAC-SHA256` vía `SECURITY_ALERT_WEBHOOK_SECRET`), realiza 1 reintento y registra `SECURITY_ALERT_WEBHOOK_FAILED` si no se logra entrega.

---

## 3. Flujo de Respuesta ante Incidentes (5 Fases)
1. **Detección y Triaje (<= 15 min):** Recepción de alerta `HIGH`/`CRITICAL`, correlación en `GET /api/sistema/auditoria` por `usuarioId`/`ip`/`ruta`.
2. **Contención (<= 30 min):** Revocación de sesión (`token_version + 1` o rotación `JWT_SECRET` sin `JWT_SECRET_PREVIOUS`), bloqueo de IP en reverse proxy/Caddy y aislamiento de cuenta comprometida.
3. **Erradicación:** Parche de causa raíz, limpieza de archivos maliciosos o rotación completa de credenciales (`PROCEDIMIENTO_ROTACION_SECRETOS_Y_SESIONES.md`).
4. **Recuperación:** Validación de `/api/health`, `verify-file-integrity.sh --check` y restauración verificada si hubo alteración de datos.
5. **Lecciones Aprendidas:** Acta de cierre con cronología, impacto y actualización de pruebas de regresión.

---

## 4. Guía de Simulacro Controlado y Registro de Acuse

### Escenarios Recomendados (Semestral)
1. **Simulacro A — Ráfaga 403 / IDOR:** Ejecutar 10 peticiones no autorizadas en < 5 min con identidad sintética y verificar emisión + recepción y acuse de `SECURITY_ALERT:ANOMALIA_ACCESOS_DENEGADOS`.
2. **Simulacro B — Alteración de Archivo Crítico:** Modificar un archivo de prueba monitoreado por `verify-file-integrity.sh` y verificar detección inmediata.

### Plantilla de Registro de Simulacro
| Campo | Valor |
|---|---|
| **Fecha / Hora Inicio y Fin** | `____-__-__ __:__` -> `__:__` |
| **Escenario Ejecutado** | `[ ] Simulacro A (Anomalía 403)  [ ] Simulacro B (FIM)` |
| **Hora de Recepción y Acuse en Monitoreo** | `__:__` (Tiempo de respuesta: `___ min`) |
| **Responsables Participantes** | ________________________ |
| **Medidas Adoptadas / Resultado** | ________________________ |
