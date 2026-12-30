# Anexo A — Ficha Técnica y Evaluación de Soberanía de Datos (SGRAI)

**Referencia:** Protocolo PCG-CIB-001 v4.2 (Anexo A — Registro mínimo de solicitud y evaluación de soberanía de datos).

| N° | Campo Obligatorio (Anexo A) | Información de la Plataforma SGRAI |
|---|---|---|
| 1 | **Nombre y objetivo de la plataforma** | **SGRAI** (Sistema de Gestión de Respuesta ante Incidentes). Gestionar el ciclo de vida completo de incidentes municipales, despacho operativo de patrullas/cuadrillas, telemetría en terreno, asistencia social (FIBE), prevención, recuperación y reportería SENAPRED (Alfa 37-G). |
| 2 | **Dirección, departamento, sección o unidad solicitante** | Dirección de Gestión de Riesgos de Desastres (DGRD) — Ilustre Municipalidad de Valdivia. |
| 3 | **Funcionario responsable y suplente** | Por designar formalmente por la Dirección DGRD (contraparte técnica institucional ante PCG). |
| 4 | **Modalidad propuesta** | Desarrollo académico/institucional UACh con entrega íntegra de código fuente, arquitectura y bases de datos bajo control municipal / PCG. |
| 5 | **Costo estimado de referencia** | Sin costo de licenciamiento externo (desarrollo institucional UACh / software libre). |
| 6 | **Desarrollador o proveedor y contacto** | Equipo SGRAI (Universidad Austral de Chile — `sgrai-uach`). |
| 7 | **Dominio / subdominio solicitado** | Subdominio institucional bajo `valdiviadigital.cl` / `sgrai.inf.uach.cl` (por confirmar subdominio productivo definitivo con PCG). |
| 8 | **Dónde se alojará y qué recursos PCG utilizará** | Contenedores Docker en servidor Linux administrado por PCG / Informática Municipal (reverse proxy Caddy TLS 1.2/1.3, PostgreSQL 16 + PostGIS, Redis 7, ClamAV, red interna aislada `sgrai_internal`). |
| 9 | **Datos personales, sensibles o reservados que tratará** | Datos de informantes (nombre, RUT, teléfono, dirección georreferenciada), fichas sociales FIBE (composición familiar, vulnerabilidad, daños), nómina de funcionarios municipales y telemetría GPS de unidades operativas. Ver [INVENTARIO_DATOS_Y_PRIVACIDAD.md](INVENTARIO_DATOS_Y_PRIVACIDAD.md). |
| 10 | **Garantía de soberanía de datos** | Propiedad municipal íntegra de la base de datos PostgreSQL + PostGIS, adjuntos multimedia y diccionario de datos completo ([diccionario-de-datos.md](../base-de-datos/diccionario-de-datos.md)). Sin dependencia de APIs propietarias ni silos cerrados. |
| 11 | **Mecanismo de interoperabilidad con ecosistema PCG** | API REST documentada vía OpenAPI 3 (`/openapi.json`, 77 rutas/métodos), autenticación soportada para integraciones no-navegador (`X-Auth-Mode: bearer` + JWT HS256) y acceso estructurado a réplica/esquema PostgreSQL institucional. |
| 12 | **Tecnologías, versiones, repositorio y dependencias** | Node.js `24.11.1`, Next.js `16.5.3` (`sgrai-api`, `sgrai-web`, `sgrai-pwa`), TypeScript 5, PostgreSQL 16 + PostGIS, Kysely (migraciones `001`–`082`), Redis 7, Socket.IO `4.8.3`, ClamAV, Zod 4. Repositorios Git bajo organización `sgrai-uach` (`api`, `web`, `web-app`, `docs`). Ver [INVENTARIO_COMPONENTES_Y_DEPENDENCIAS.md](INVENTARIO_COMPONENTES_Y_DEPENDENCIAS.md). |
| 13 | **Evaluación de factibilidad de desarrollo interno / reutilización (PCG)** | Sujeta a visado de Jefatura PCG conforme a §3 del protocolo PCG-CIB-001 v4.2. |
| 14 | **Autorización de Jefatura de PCG para iniciar revisión técnica** | En trámite mediante entrega de este expediente y remediación de las observaciones del Informe PCG 2. |
| 15 | **Versión / commit que se somete a evaluación** | Ramas `bugfix/correcciones-ciberseguridad` (`api/`, `web/`, `web-app/`) y `feature/ciberseguridad-y-estandarizacion` (`docs/`) — diciembre 2026 (commits firmados con GPG). |
| 16 | **Plan de respaldo, recuperación e incidentes** | Respaldos lógicos comprimidos y cifrados con GPG (`backup-db.sh`), prueba de restauración aislada (`verify-restore.sh`), purga de retención (`purge-retention.sql`), auditoría en `auditoria_seguridad` y procedimiento formal en [PLAN_RESPALDOS_Y_RECUPERACION.md](PLAN_RESPALDOS_Y_RECUPERACION.md) y [PROCEDIMIENTO_RESPUESTA_INCIDENTES.md](PROCEDIMIENTO_RESPUESTA_INCIDENTES.md). |
| 17 | **Aceptación escrita de administración técnica PCG** | Aceptación total del modelo de administración y control institucional en `valdiviadigital.cl` (§2.2 del protocolo) para firma del responsable/unidad al aprobar el despliegue. |
| 18 | **Resultado final de PCG, fecha y condiciones** | Pendiente de dictamen formal de PCG tras verificación de este expediente (observaciones 02 y 03 remediadas; observación 01 MFA diferida a implementación de PCG). |
