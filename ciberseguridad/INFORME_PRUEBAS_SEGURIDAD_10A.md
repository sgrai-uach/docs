# Informe de Pruebas Internas de Seguridad (`PCG-10A`) y Plan de Despliegue

**Fecha de ejecución:** 19 de diciembre de 2026  
**Ramas evaluadas:** `bugfix/correcciones-ciberseguridad` (`api`, `web`, `web-app`) y `feature/ciberseguridad-y-estandarizacion` (`docs`).

---

## 1. Resumen de Resultados Verificados (`PCG-10A`)

| Repositorio | Suite Unitaria / Regresión | Lint (`eslint`) | Typecheck (`tsc --noEmit`) | Build (`next build`) | `npm audit` |
|---|---|---|---|---|---|
| **`api/` (`sgrai-api`)** | **226 / 226** archivos (**2014 / 2014** pruebas pasando) | `0` errores | `0` errores | Exitoso | **`0` vulnerabilidades** |
| **`web/` (`sgrai-web`)** | **230 / 230** archivos (**1894 / 1894** pruebas pasando) | `0` errores | `0` errores | Exitoso | **`0` vulnerabilidades** |
| **`web-app/` (`sgrai-pwa`)** | **86 / 86** archivos (**605 / 605** pruebas pasando) | `0` errores | `0` errores | Exitoso | **`0` vulnerabilidades** |

Adicionalmente:
- Validación sintáctica de scripts operativos: `bash -n api/scripts/ops/backup-db.sh` y `verify-restore.sh` → **OK (código 0)**.
- Validación de secuencia contigua de migraciones Kysely (`secuencia_migraciones.test.ts`): **001–082 sin saltos ni sufijos duplicados**.

---

## 2. Cobertura de Pruebas de Regresión de Ciberseguridad

1. **Observación 02 (Token en cookie vs. JSON):**
   - `POST /api/seguridad/login` desde navegador emite cookie `HttpOnly` `sgrai_auth_token` y omite `token` y `tipoToken` del JSON.
   - Cliente no-navegador con `X-Auth-Mode: bearer` (sin `Origin`/`Sec-Fetch-Mode`) recibe `token` en JSON sin cookie; navegadores con `X-Auth-Mode: bearer` reciben `400`.
   - `web` y `web-app` operan login y Socket.IO (`withCredentials: true`) con `token === null` en cliente; `/login?motivo=sesion_expirada` limpia la cookie evitando bucle infinito.
2. **Observación 03 (Rate-limit compartido ante caída de Redis):**
   - Simulación de Redis caído (`setRedisClientForTesting(null)`): el limitador conmuta al almacenamiento compartido en PostgreSQL (`rate_limit_buckets`) y bloquea con `429` + `Retry-After` por IP, cuenta SHA-256 y par cuenta+IP.
   - En `NODE_ENV=production`, si fallan simultáneamente Redis y PostgreSQL, responde *fail-closed* (`permitido: false`).
   - `obtenerIpCliente` resiste spoofing en el extremo izquierdo de `X-Forwarded-For`.
3. **Controles `PCG-01`..`PCG-09`:**
   - Bloqueo CSRF `cross-site` (`403`) en `api/src/proxy.ts`.
   - Redacción recursiva de PII y secretos en `security-logger.ts`.
   - Enmascaramiento de `informanteNombre` para roles de solo lectura en `GET /api/incidentes`.
   - `ANTIVIRUS_ENABLED=false` bloquea arranque en producción (`validarConfiguracionSeguridad()`).
   - Purga inmediata de IndexedDB (`limpiarAlmacenamientoOffline`) ante `401` en `web-app`.

---

## 3. Alcance `PCG-10B` (Evaluación Independiente)

Los controles `PCG-10B` y la verificación en entorno productivo de infraestructura (`Caddy`, restauración de respaldos en servidor municipal e implementación futura de MFA) quedan dispuestos para evaluación conjunta con el equipo de **PCG de la Municipalidad de Valdivia**.

---

## 4. Plan de Despliegue y Reversión (Rollback)

### Despliegue controlado
1. Ejecutar respaldo lógico previo (`backup-db.sh`) y verificar checksum.
2. Verificar variables obligatorias en `.env` productivo (`JWT_SECRET`, `DATABASE_URL` con usuario `sgrai_app`, `REDIS_URL`, `ALLOWED_ORIGINS`, `ANTIVIRUS_ENABLED=true`, `MAIL_TRANSPORT=smtp`).
3. Ejecutar `npm run db:migrate` en `api/` (la función `reconciliarMigracionesRenumeradas()` concilia automáticamente los prefijos `001`–`081` por sufijo y aplica la migración `082`).
4. Desplegar contenedores construidos por tag inmutable (`api`, `web`, `web-app`) y verificar `/api/health`.

### Plan de Reversión
1. Revertir contenedores al tag de imagen anterior estable en GHCR.
2. Si se requiere revertir la migración `082`, ejecutar `down()` de `082_rate_limit_y_revocacion_compartida.ts` o restaurar el respaldo `.dump.gpg` previo.
