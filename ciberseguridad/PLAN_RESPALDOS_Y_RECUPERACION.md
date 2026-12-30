# Plan de Respaldos, Mínimo Privilegio y Recuperación (`PCG-06`)

## 1. Mínimo Privilegio en Base de Datos

El script [`api/scripts/db/init-least-privilege.sql`](../../api/scripts/db/init-least-privilege.sql) crea el rol aplicativo **`sgrai_app`** con las siguientes restricciones:
- `NOSUPERUSER`, `NOCREATEDB`, `NOCREATEROLE`, `NOINHERIT`.
- `REVOKE CREATE ON SCHEMA public FROM PUBLIC;` (impide creación de objetos por usuarios no autorizados).
- Validación obligatoria de contraseña no vacía (mínimo 16 caracteres).
- Permisos limitados a `SELECT, INSERT, UPDATE, DELETE` sobre tablas (incluyendo `rate_limit_buckets` y `jwt_revocados` de la migración `082`) y `USAGE, SELECT` sobre secuencias.
- La cuenta `postgres` se reserva exclusivamente para administración y ejecución de migraciones Kysely (`npm run db:migrate`).

---

## 2. Respaldo Lógico Cifrado (`backup-db.sh`)

[`api/scripts/ops/backup-db.sh`](../../api/scripts/ops/backup-db.sh) ejecuta:
1. `docker exec -i` (sin `-t` TTY para no corromper el flujo binario ni fallar en `cron`) ejecutando `pg_dump --format=custom --compress=9 --no-owner --no-acl`.
2. Cifrado GPG obligatorio por defecto (`REQUIRE_GPG_ENCRYPTION=true`, exige `BACKUP_GPG_RECIPIENT`), eliminando el `.dump` en claro tras cifrar.
3. Generación de suma de verificación `sha256sum` y permisos `600` (`700` en directorio `/var/backups/sgrai`).
4. Rotación automática de respaldos antiguos (`RETENTION_DAYS=14`).

---

## 3. Verificación de Restauración Aislada (`verify-restore.sh`)

[`api/scripts/ops/verify-restore.sh`](../../api/scripts/ops/verify-restore.sh) valida la integridad de un respaldo en una base de datos temporal aislada:
- Descifra el paquete `.gpg` (si aplica) y verifica `sha256sum`.
- Crea una base temporal, ejecuta `pg_restore`, verifica conteo de tablas críticas (`usuario`, `incidente`, `mision`, `auditoria_seguridad`) y elimina la base temporal.

| Objetivo | Meta |
|---|---|
| **RPO (Punto Objetivo de Recuperación)** | <= 24 horas (respaldo diario automatizado vía cron) |
| **RTO (Tiempo Objetivo de Recuperación)** | <= 2 horas (restauración desde `.dump.gpg` + validación) |

---

## 4. Plantilla de Acta de Prueba de Restauración (Uso Operativo PCG)

```markdown
### Acta de Prueba de Restauración SGRAI
- **Fecha y hora UTC:** YYYY-MM-DDTHH:MM:SSZ
- **Archivo evaluado:** sgrai_sgrai_YYYYMMDDTHHMMSSZ.dump.gpg
- **Checksum SHA-256 verificado:** <hash>
- **Entorno de prueba:** Base temporal aislada en servidor PCG
- **Resultado de `verify-restore.sh`:** EXITOSO / FALLIDO
- **Responsable técnico (PCG / Operaciones):** ________________________
```
