# Inventario de Datos Personales, Retención y Derechos ARCO (`PCG-07`)

**Versión:** `1.0.0` · **Marco aplicable:** Ley N° 19.628 y Ley N° 21.719 (Chile) · **Control:** `PCG-07`.

---

## 1. Inventario de Categorías de Datos Personales y Sensibles

| Categoría | Tablas / Campos Asociados | Nivel de Sensibilidad | Cifrado / Protección |
|---|---|---|---|
| **Identificación de funcionarios** | `usuario` (`rut`, `nombres`, `apellidos`, `email`, `telefono`, `password_hash`), `personal` | Personal / Credencial | `password_hash` con bcrypt (costo 12); `log_cambios_usuarios` sin PII en claro; TLS en tránsito |
| **Identificación de informantes / ciudadanos** | `informante` (`rut`, `nombre`, `telefono`), `aviso_incidente` (`informante_nombre`, `informante_rut`, `informante_telefono`, `direccion_texto`), `incidente` (`asterisk_caller_phone`, `direccion_texto`) | Personal | Enmascaramiento automático para perfiles sin `incidentes:kanban`; seguimiento público sin PII |
| **Datos sociales y de vulnerabilidad (FIBE)** | `evento_asistencia_social` (`contacto_rut`, `contacto_nombre`, `contacto_telefono`, `direccion_texto`, `folio_fibe`, `datos_fibe` JSONB) | **Dato Sensible** | **Cifrado autenticado AES-256-GCM** en capa de aplicación sobre `datos_fibe` (`DATA_ENCRYPTION_KEY`); acceso restringido a caso asignado; auditoría de lectura/descarga PDF |
| **Evidencia multimedia** | `adjunto` + `/app/uploads/evidencia/*` (fotos/videos de viviendas y personas, PDFs) | Personal / Sensible | Almacenamiento privado fuera de `public/`; re-codificación WebP (`sharp` elimina EXIF); ClamAV; descarga autenticada con auditoría |
| **Trazabilidad y seguridad** | `auditoria_seguridad`, `auditoria_exportacion_reporte`, `log_cambios_usuarios`, `token_recuperacion_contrasena`, `jwt_revocados`, `rate_limit_buckets` | Operativo / Seguridad | `sanitizarObjetoLog` redacta claves y strings PII/JWT; tablas de auditoría *append-only* para `sgrai_app` |

---

## 2. Plazos de Retención por Categoría (`purge-retention.sql`)

| Categoría / Tabla | Plazo de Retención Activa | Acción al Vencer | Responsable |
|---|---|---|---|
| `rate_limit_buckets`, `jwt_revocados` | 24 horas tras expiración | Eliminación física (`DELETE`) | Cron mantenimiento (`sgrai_maintenance`) |
| `token_recuperacion_contrasena` | 7 días tras expiración | Eliminación física (`DELETE`) | Cron mantenimiento (`sgrai_maintenance`) |
| `notificacion_operativa`, `notificaciones_mision` (leídas) | 180 días desde lectura | Eliminación física (`DELETE`) | Cron mantenimiento (`sgrai_maintenance`) |
| `aviso_incidente` en estado `DESCARTADO` | 180 días | Anonimización de PII (`[ANONIMIZADO-RETENCION]`) | Cron mantenimiento (`sgrai_maintenance`) |
| `auditoria_seguridad`, `log_cambios_usuarios` | 365 días en BD activa (previo respaldo anual cifrado) | Purga en BD activa conservando respaldo histórico GPG | Operaciones / DGRD |
| Archivos huérfanos en `UPLOAD_DIR/evidencia` | > 24 horas sin vínculo en `adjunto` | Detección/purga vía `purge-orphan-uploads.sh` | Operaciones |
| `incidente`, `evento_asistencia_social` (FIBE), `recuperacion` | Según vigencia administrativa municipal (mín. 5 años para rendición SENAPRED/Contraloría) | Respaldo cifrado y anonimización bajo solicitud ARCO cuando proceda | Jefatura DGRD |

---

## 3. Canal y Procedimiento de Derechos de los Titulares (ARCO)

Los titulares de datos personales pueden ejercer sus derechos de **Acceso, Rectificación, Cancelación/Supresión y Oposición** a través de la **OIRS Municipal / Encargado de Protección de Datos (DPO) de la Ilustre Municipalidad de Valdivia**, generando un ticket oficial (ej. `OIRS-2026-XXXX`).

### Flujo Técnico Operativo (CLI Auditado)
1. **Derecho de Acceso (Exportación consolidada por RUT):**
   ```bash
   cd api && npm run arco:export -- --rut "12345678-5" --ticket "OIRS-2026-001"
   ```
   - Descifra `datos_fibe` en memoria (si aplica), consolida registros de `informante`, `aviso_incidente`, `evento_asistencia_social` y `usuario`, y registra el evento `ARCO_EXPORTACION` en `auditoria_seguridad`.
2. **Derecho de Cancelación / Oposición (Anonimización preservando métricas DGRD/SENAPRED):**
   ```bash
   # Simulación obligatoria previa:
   cd api && npm run arco:anonymize -- --rut "12345678-5" --ticket "OIRS-2026-001"
   # Ejecución confirmada:
   cd api && npm run arco:anonymize -- --rut "12345678-5" --ticket "OIRS-2026-001" --apply
   ```
   - Anonimiza PII en `informante`, `aviso_incidente` y `evento_asistencia_social` (`[ANONIMIZADO-ARCO:<ticket>]`), manteniendo intactos los conteos agregados e integridad referencial histórica, y registra `ARCO_ANONIMIZACION` (`HIGH`) en `auditoria_seguridad`.
3. **Plazo de respuesta:** Máximo 10 días hábiles desde la recepción del ticket OIRS validado.
