# Matriz de Control de Cambios por Versión — SGRAI `v1.0.0` (`PCG-10`)

**Versión de lanzamiento:** `v1.0.0` (`api@1.0.0`, `sgrai-web@1.0.0`, `sgrai-pwa@1.0.0`) · **Rama base:** `develop` · **Fecha:** 2026-12-31

---

## 1. Alcance del Cambio
Consolidación de seguridad `PCG-CIB-001` (controles `PCG-01` a `PCG-10`, excluyendo MFA por definición de alcance):
- **Backend (`api/`):**
  - `PCG-01`/`PCG-06`: Validación *fail-closed* de entorno (`COOKIE_SECURE`, `ANTIVIRUS_FAIL_OPEN`, no superusuario en runtime, `DATA_ENCRYPTION_KEY`, webhook HTTPS sin IPs privadas), rotación JWT con `kid` + `JWT_SECRET_PREVIOUS`, cifrado AES-256-GCM en `evento_asistencia_social.datos_fibe`.
  - `PCG-02`: `DUMMY_BCRYPT_HASH` costo 12, respuesta `401` uniforme anti-enumeración, revocación de `jti` previo en login, limpieza dual de cookies y desconexión Socket.IO en logout, escape HTML en correo de recuperación.
  - `PCG-03`: Bloqueo de escalada `ADMIN` en `/api/personal`, aislamiento `soloTerreno` para `CAPATAZ_CUADRILLA`, servicio centralizado `expediente-auth.service.ts`, cierre de IDOR en misiones/patrullas/hitos/adjuntos/personal/relacionar, sesión obligatoria en `/api/incidentes/prioridad/base` y auditoría de descargas de evidencias y PDFs FIBE.
  - `PCG-04`/`PCG-05`: CSRF *fail-closed* en `proxy.ts` sin confiar en `X-Forwarded-Host`, `GET /api/reportes/senapred/alfa37g` -> `405`, rate limiting en exportaciones/descargas/notificaciones, política *allowlist* en Socket.IO y `-protocol_whitelist file` en `ffmpeg`.
  - `PCG-06`/`PCG-07`/`PCG-09`/`PCG-10`: `init-least-privilege.sql` con 3 roles (`sgrai_migrator`, `sgrai_app`, `sgrai_maintenance`) y matriz explícita para las 41 tablas + 2 tablas Kysely, migración `006_integridad_auditoria.ts`, scripts nativos `backup-db.sh` (streaming GPG sobre 4 activos) y `verify-restore.sh` (verificación BD ↔ uploads y RTO), retención ampliada, CLI ARCO (`arco-export.ts`, `arco-anonymize.ts`), FIM (`verify-file-integrity.sh`), detector de anomalías (`anomaly-detector.ts`), `/api/health` real y CLI `db:migrate:status` / `db:migrate:down`.
- **Frontends (`web/` y `web-app/`):**
  - Sanitización XSS en `L.divIcon` (`MapaLeafletView.tsx`), validación de host/proto en `resolverOrigenPublico`, CSP dinámico con `nonce` por petición (sin `'unsafe-inline'` en `script-src` ni `ws: wss:` comodín), `jwtVerifyEdge` estricto (`iss`/`aud` en prod), purga síncrona de IndexedDB/SW en `401`, aislamiento `ownerUserId` + TTL en `offlineQueue.ts`, `resolverUrlEvidencia` sin `//` ni orígenes externos, manejo `connect_error` en Socket.IO y `Button.tsx` seguro.

---

## 2. Revisión y Aprobaciones Previas
- **Revisión de pares / QA:** `@DsAlenRupailaf` (según `CODEOWNERS` y `.github/PULL_REQUEST_TEMPLATE.md`).
- **Commits:** Firmados criptográficamente con GPG (`git commit -S`) y Conventional Commits.

---

## 3. Pruebas Representativas Ejecutadas
1. **Backend (`api/`):** `npm run typecheck`, `npm run lint`, `npm test` (incluyendo suite `pcg-cib-001-regresion.test.ts` y `expediente-auth.test.ts` con identidades sintéticas del mismo rol) y `npm run build`.
2. **Plataforma Web (`web/`):** `npm run typecheck`, `npm run lint`, `npm test` (incluyendo `ciberseguridad-web.regresion.test.ts`) y `npm run build`.
3. **App Terreno (`web-app/`):** `npm run typecheck`, `npm run lint`, `npm test` (incluyendo `ciberseguridad-pwa.regresion.test.ts`) y `npm run build`.
4. **Scripts Operativos:** `bash -n` sobre `backup-db.sh`, `verify-restore.sh`, `purge-orphan-uploads.sh` y `verify-file-integrity.sh`.

---

## 4. Criterios de Activación (Go / No-Go) y Respaldo Previo
- **Respaldo previo obligatorio:** Ejecutar `api/scripts/ops/backup-db.sh` antes de aplicar migraciones o cambiar binarios, verificando con `verify-restore.sh`.
- **Variables obligatorias en `.env` de producción:** `JWT_SECRET`, `DATA_ENCRYPTION_KEY`, `DATABASE_URL` (usuario `sgrai_app`), `REDIS_URL` con contraseña, `ALLOWED_ORIGINS`, `PUBLIC_APP_ORIGIN`, `MAIL_TRANSPORT=smtp`, `ANTIVIRUS_ENABLED=true`.
- **Criterio No-Go:** Falla de `verify-restore.sh`, fallo de healthcheck `/api/health` (`503`), o ausencia de `DATA_ENCRYPTION_KEY` / `JWT_SECRET`.

---

## 5. Plan de Reversión (Rollback)
1. **Criterios para activar reversión:** Error `5xx` sostenido > 5% en endpoints críticos, indisponibilidad de login/despacho por > 5 minutos o fallo en migración `006`.
2. **Pasos de reversión:**
   ```bash
   # 1. Detener servicios de aplicación (sgrai-api, sgrai-web, sgrai-pwa)
   # 2. Si se aplicó migración 006 y requiere revertirse:
   cd api && ALLOW_SUPERUSER_DB_IN_PROD=true npm run db:migrate:down -- --confirm
   # 3. Reaplicar privilegios mínimos si corresponde:
   cd api && npm run db:apply-privileges
   # 4. Restaurar tag/artefacto de versión previa y reiniciar servicios
   # 5. Si hubo corrupción de datos, restaurar paquete GPG previo (bd + uploads)
   ```

---

## 6. Checklist de Verificación Post-Despliegue
- [ ] `GET /api/health` retorna `200` con `database: "ok"`.
- [ ] `GET /api/reportes/senapred/alfa37g` retorna `405 Method Not Allowed`.
- [ ] Login Web y Terreno emiten cookies con atributos `HttpOnly; Secure; SameSite=Lax` detrás de TLS 1.2/1.3.
- [ ] Cabecera `Content-Security-Policy` incluye `nonce-...` en `sgrai-web` y `sgrai-pwa`.
- [ ] `psql` conectado como `sgrai_app` confirma `permission denied` al intentar `UPDATE`/`DELETE` sobre `auditoria_seguridad`, `log_cambios_usuarios` y `kysely_migration`.
- [ ] `verify-file-integrity.sh --init` ejecutado tras el despliegue.

---

## 7. Aceptación Escrita

| Rol / Unidad | Nombre | Fecha | Firma / Aprobación |
|---|---|---|---|
| **Jefatura DGRD (Unidad Dueña)** | ________________________ | ____/____/2026 | ________________________ |
| **Encargado de Operaciones SGRAI** | ________________________ | ____/____/2026 | ________________________ |
| **Responsable Ciberseguridad / QA** | ________________________ | ____/____/2026 | ________________________ |
