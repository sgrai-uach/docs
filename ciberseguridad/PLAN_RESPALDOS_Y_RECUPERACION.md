# Plan de Respaldos, Mínimo Privilegio y Recuperación (`PCG-06`)

**Versión:** `1.0.0` · **Operación:** Nativa en servidor (PostgreSQL + sistema de archivos) · **RPO Objetivo:** `<= 24 horas` · **RTO Objetivo:** `<= 2 horas (7200 s)`.

---

## 1. Segregación de Roles y Matriz de Privilegios en PostgreSQL

El script idempotente [`api/scripts/db/init-least-privilege.sql`](../../api/scripts/db/init-least-privilege.sql) segrega **3 roles sin superusuario** (`NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT`):

1. **`sgrai_migrator`:** Uso exclusivo en CLI de migraciones (`npm run db:migrate`, `db:migrate:down`, `db:apply-privileges`).
2. **`sgrai_app`:** Rol único de ejecución de `sgrai-api` en producción (`DATABASE_URL`), sin privilegios globales `ON ALL TABLES` ni `ALTER DEFAULT PRIVILEGES` abiertos.
3. **`sgrai_maintenance`:** Rol para respaldos lógicos (`pg_dump`), retención (`purge-retention.sql`) y CLI ARCO.

### Permisos de `sgrai_app` por Tabla (41 tablas de negocio + 2 Kysely)
- **Solo `SELECT` (5):** `kysely_migration`, `kysely_migration_lock`, `permiso`, `permiso_implicacion`, `fuente_incidente`.
- **Solo `SELECT, INSERT` — *append-only* estricto (5):** `auditoria_seguridad`, `auditoria_exportacion_reporte`, `log_cambios_usuarios`, `mision_hito`, `reporte_terreno`.
- **Solo `SELECT, INSERT, UPDATE` — sin `DELETE` (23):** `usuario`, `informante`, `aviso_incidente`, `incidente`, `adjunto`, `recurso`, `cuadrilla`, `cuadrilla_personal`, `cuadrilla_recurso`, `patrulla_verificadora`, `mision`, `notificaciones_mision`, `notificacion_operativa`, `solicitud_apoyo_recurso`, `asignacion_temporal_recurso`, `evento_atp`, `prevencion`, `evento_prevencion`, `recuperacion`, `evento_asistencia_social`, `token_recuperacion_contrasena`, `rate_limit_buckets`, `jwt_revocados`.
- **`SELECT, INSERT, UPDATE, DELETE` — justificado por negocio (10):** `incidente_relacion`, `patrulla_personal`, `personal`, `evento_atp_cuadrante`, `evento_prevencion_recurso`, `recuperacion_recurso`, `rol_permiso`, `rol`, `tipo_incidente`, `cuadrante`.

> [!IMPORTANT]
> Tras cada `npm run db:migrate` o restauración (`pg_restore`), ejecutar obligatoriamente `cd api && npm run db:apply-privileges`.

---

## 2. Respaldo Integral Cifrado (`backup-db.sh`)

El script [`api/scripts/ops/backup-db.sh`](../../api/scripts/ops/backup-db.sh) opera de forma **nativa** y cifra por **streaming (pipe directo a `gpg`)** sin escribir dumps en texto plano en disco (`BACKUP_GPG_RECIPIENT` obligatorio por defecto). Incluye **4 activos**:
1. **Base de datos:** `db.dump.gpg` (`pg_dump --format=custom --compress=9 --no-owner --no-acl`).
2. **Roles globales:** `globals.sql.gpg` (`pg_dumpall --globals-only`).
3. **Archivos multimedia privados:** `uploads.tar.gz.gpg` (`UPLOAD_DIR`).
4. **Rutinas y configuración:** `config-manifest.tar.gz.gpg` (`scripts/ops/`, `scripts/db/`, `package.json`), más `SHA256SUMS`, `MANIFEST.txt`, rotación a 14 días y replicación offsite opcional (`BACKUP_OFFSITE_TARGET`).

---

## 3. Verificación Aislada de Restauración (`verify-restore.sh`)

El script [`api/scripts/ops/verify-restore.sh`](../../api/scripts/ops/verify-restore.sh):
1. Exige y verifica obligatoriamente `SHA256SUMS` (falla si falta).
2. Crea una base temporal aislada `sgrai_restore_verify_<ts>` y restaura por pipe con `pg_restore --exit-on-error`.
3. Valida conteo mínimo de tablas (`>= 41`) y presencia de tablas críticas (`usuario`, `rol`, `permiso`, `incidente`, `mision`, `adjunto`, `auditoria_seguridad`).
4. Extrae `uploads.tar.gz.gpg` en directorio temporal y **verifica que cada registro en `adjunto.url` exista físicamente** en el respaldo.
5. Mide la duración total y valida cumplimiento contra `RTO_TARGET_SECONDS=7200` (2 horas), limpiando todo en `trap EXIT`.

---

## 4. Plantilla de Acta de Prueba de Restauración

| Campo | Registro |
|---|---|
| **Fecha / Hora Prueba** | `____-__-__ __:__ UTC` |
| **Paquete Verificado** | `sgrai_backup_...` |
| **Tablas Restauradas / Críticas** | `__ / 41+` · Vínculos `adjunto` <-> archivos: `OK / FALLO` |
| **Duración Medida (RTO real vs 2h)** | `___ s` |
| **Pérdida de Datos (RPO real vs 24h)** | `___ h` |
| **Responsable Operaciones / Firma** | ________________________ |
