# Inventario de Datos, Privacidad y Política de Retención (`PCG-07`)

**Marco normativo:** Ley N.º 19.628, Ley N.º 21.719 (Protección de Datos Personales) y Protocolo PCG-CIB-001 v4.2.

---

## 1. Inventario de Datos Personales y Sensibles

| Categoría | Tabla(s) | Campos Principales | Clasificación | Medidas de Protección |
|---|---|---|---|---|
| **Informantes / Ciudadanía** | `informante`, `incidente`, `aviso_incidente` | `nombre`, `rut`, `telefono`, `email`, `direccion_texto` | Personal / Contacto | Enmascaramiento automático de `nombre`, `rut` y `telefono` para perfiles de solo lectura (`incidentes:leer`). Acceso público limitado por `codigo_seguimiento`. |
| **Asistencia Social (FIBE)** | `evento_asistencia_social` | Datos de vulnerabilidad social, daños de vivienda, folio FIBE | **Sensible** | Acceso restringido por RBAC (`asistencia_social:leer` / `gestionar`), excluido de logs mediante `SENSITIVE_KEY_PATTERN`. |
| **Funcionarios Municipales** | `usuario`, `personal` | `rut`, `email`, `nombres`, `apellidos`, `telefono`, `password_hash` | Personal / Credencial | `password_hash` con bcrypt (costo 12 en prod), nunca expuesto en DTOs; `token_version` para revocación. |
| **Telemetría GPS en Terreno** | `cuadrilla`, `patrulla_verificadora` | `ultima_latitud`, `ultima_longitud`, `ultima_ubicacion_en` | Operativo | Transmisión cifrada WSS/HTTPS, acceso restringido a salas autorizadas (`mapa`, `patrulla:<id>`, `cuadrilla:<id>`). |
| **Auditoría y Sesiones** | `auditoria_seguridad`, `rate_limit_buckets`, `jwt_revocados`, `token_recuperacion_contrasena` | `ip`, `user_agent`, `jti`, `clave` (SHA-256), `token_hash` | Seguridad | Identificadores de cuenta seudonimizados (SHA-256) en `rate_limit_buckets`; redacción automática de PII y secretos en `security-logger.ts`. |

---

## 2. Política de Retención y Eliminación Segura

Implementada mediante el script automatizado [`api/scripts/ops/purge-retention.sql`](../../api/scripts/ops/purge-retention.sql):

| Registro | Retención Máxima | Mecanismo de Purga |
|---|---|---|
| `rate_limit_buckets` expirados | 24 horas tras vencimiento | `purge-retention.sql` (cron diario) |
| `jwt_revocados` expirados | 24 horas tras vencimiento | `purge-retention.sql` (cron diario) |
| `token_recuperacion_contrasena` vencidos | 7 días tras vencimiento | `purge-retention.sql` (cron diario) |
| `auditoria_seguridad` | 180 días | `purge-retention.sql` (cron diario) |
| Datos de incidentes / FIBE / SENAPRED | Según normativa municipal / DGRD | Custodia municipal en PostgreSQL bajo respaldo cifrado |
| Almacenamiento offline PWA (IndexedDB) | Duración de la sesión activa | Purga inmediata al recibir `401` o ejecutar `logout()` (`limpiarAlmacenamientoOffline`) |
