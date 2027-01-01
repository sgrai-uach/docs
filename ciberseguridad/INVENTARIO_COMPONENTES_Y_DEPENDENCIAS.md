# Inventario de Componentes, Dependencias y Gestión de Hallazgos (`PCG-08`)

**Versión del Inventario:** `1.0.0` · **Fecha:** 2026-12-31 · **Repositorios:** `api@1.0.0`, `sgrai-web@1.0.0`, `sgrai-pwa@1.0.0`.

---

## 1. Inventario Versionado de Componentes y Ciclo de Soporte

| Componente | Versión Vigente | Proveedor / Mantenedor | Licencia | Soporte / EOL Estimado | Rol en SGRAI |
|---|---|---|---|---|---|
| **Node.js** | `24.11.1` (LTS) | OpenJS Foundation | MIT | LTS activo (hasta abr 2028) | Runtime backend y build frontends |
| **Next.js** | `16.5.3` | Vercel / Next.js | MIT | Rama 16.x activa | Framework API (`api/`), Web (`web/`), PWA (`web-app/`) |
| **React / React DOM** | `19.2.8` | Meta / React | MIT | Rama 19.x activa | Interfaz de usuario Web y PWA |
| **PostgreSQL + PostGIS** | `16.x` + `3.4` | PostgreSQL Global Dev Group | PostgreSQL / GPL-2.0 | PG 16 LTS hasta nov 2028 | Base de datos relacional y geoespacial |
| **Redis** | `7.x` | Redis Ltd / OSS | RSALv2 / SSPLv1 / BSD | Rama 7.x activa | Rate-limit distribuido, revocación JWT y Pub/Sub Socket.IO |
| **Kysely** | `0.29.5` | Kysely Org | MIT | Activa | Query builder SQL parametrizado y migraciones `001`–`006` |
| **Zod** | `4.5.4` | Colin McDonnell | MIT | Activa | Validación estricta de esquemas y OpenAPI |
| **jose** | `6.2.12` | Filip Skokan | MIT | Activa | Firma y verificación JWT HS256 con `kid` |
| **bcryptjs** | `3.0.3` | Daniel Wirtz | MIT | Activa | Hashing de contraseñas (costo 12 en prod) |
| **Socket.IO** | `4.8.3` | Socket.IO | MIT | Rama 4.x activa | Tiempo real (Centro de Mando, telemetría terreno) |
| **sharp** | `0.34.x` | Lovell Fuller | Apache-2.0 | Activa | Re-codificación de imágenes y remoción de EXIF |
| **ClamAV (`clamd`)** | `stable` | Cisco Talos | GPL-2.0 | Firmas diarias | Escaneo antivirus en memoria (`zINSTREAM`) |
| **FFmpeg** | `7.x` (SO) | FFmpeg Team | LGPL / GPL | Activa | Transcodificación segura (`-protocol_whitelist file`) |
| **Leaflet** | `1.9.4` | Vladimir Agafonkin | BSD-2-Clause | Activa | Cartografía GIS en Web y PWA |
| **idb** | `8.0.2` | Jake Archibald | ISC | Activa | Persistencia offline IndexedDB en `sgrai-pwa` |
| **Caddy** | `2.x` | Caddy / Light Code Labs | Apache-2.0 | Activa | Terminación TLS 1.2/1.3 y reverse proxy |

---

## 2. Flujo CI/CD de Auditoría y Conservación de Evidencia
En `.github/workflows/build.yml` de `api/`, `web/` y `web-app/` (ejecutado en `push`, `pull_request` y `schedule` semanal lunes 06:00 UTC):
1. `npm ci --ignore-scripts` (instalación determinista).
2. `npm audit --omit=dev --json > npm-audit-report.json` + fallo automático ante severidad `HIGH`/`CRITICAL`.
3. `aquasecurity/trivy-action` (`scan-type: fs`, `format: sarif`) sobre el código/dependencias.
4. `actions/upload-artifact` conserva `npm-audit-report.json` y `trivy-fs.sarif` por **90 días** como evidencia auditable.

---

## 3. Procedimiento de Gestión y Seguimiento de Hallazgos (SLAs)

| Severidad | Plazo Máximo de Remediación (SLA) | Responsable | Criterio de Cierre |
|---|---|---|---|
| **CRITICAL** | 24 – 48 horas | Equipo SGRAI + Operaciones | Parche aplicado, `npm audit`/Trivy verde, prueba de regresión |
| **HIGH** | 7 días corridos | Equipo SGRAI | Parche aplicado y validado en `develop` |
| **MEDIUM** | 30 días corridos | Equipo SGRAI | Remediación planificada en sprint o mitigación documentada |
| **LOW** | 90 días / próximo release | Equipo SGRAI | Revisión en ciclo regular de mantenimiento |

- **Excepciones temporales:** Solo proceden con justificación técnica, control compensatorio documentado y aprobación escrita de Jefatura DGRD / Ciberseguridad con fecha límite de expiración.
