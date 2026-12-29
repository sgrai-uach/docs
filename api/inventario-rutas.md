# Inventario Completo de Rutas HTTP (`sgrai-api`)

**Total:** 96 rutas (`route.ts`) bajo `api/src/app/` — verificado contra el código fuente vigente.

> [!NOTE]
> Todos los endpoints protegidos requieren autenticación vía cookie `HttpOnly` `sgrai_auth_token` (navegadores) o cabecera `Authorization: Bearer <jwt>` (clientes no-navegador con `X-Auth-Mode: bearer`), además de verificación RBAC y guarda CSRF en métodos mutables con cookie.

| N° | Ruta | Métodos HTTP | Módulo / Propósito |
|---|---|---|---|
| 1 | `/api/health` | `GET` | Healthcheck de servicio, BD y Redis |
| 2 | `/openapi.json` | `GET` | Especificación OpenAPI 3 generada desde Zod |
| 3 | `/api/catalogos` | `GET` | Catálogos maestros del sistema (H67) |
| 4 | `/api/seguridad/login` | `POST` | Inicio de sesión cookie-first / `X-Auth-Mode: bearer` + rate-limit 3D (H59) |
| 5 | `/api/seguridad/logout` | `POST` | Cierre de sesión con revocación `jti` en Redis + PostgreSQL (H27) |
| 6 | `/api/seguridad/recuperar-contrasena` | `POST` | Solicitud de recuperación de contraseña por correo/RUT (H65) |
| 7 | `/api/seguridad/restablecer-contrasena` | `POST` | Restablecimiento de contraseña mediante token de un solo uso (H65) |
| 8 | `/api/seguridad/usuario-activo` | `GET` | Perfil, unidad operativa y permisos dinámicos del usuario autenticado (H66) |
| 9 | `/api/seguridad/permisos` | `GET` | Listado completo de permisos granulares (H5) |
| 10 | `/api/seguridad/roles` | `GET, POST` | Listado y creación de roles institucionales con alcance `esGlobal` (H5) |
| 11 | `/api/seguridad/roles/[id]` | `GET, PATCH` | Detalle y actualización de alcance territorial `esGlobal` en roles personalizados (H5) |
| 12 | `/api/seguridad/roles/[id]/permisos` | `PUT` | Actualización atómica de permisos de un rol (H5) |
| 13 | `/api/personal` | `GET, POST` | Directorio y alta de funcionarios municipales con validación `es_global` vs `cuadranteId` (H11, H12) |
| 14 | `/api/personal/[id]` | `GET, PATCH, DELETE` | Detalle, edición (validando cambio de rol global a no global) y baja lógica con revocación `token_version` (H13) |
| 15 | `/api/personal/ubicacion` | `PATCH` | Actualización de ubicación operativa de personal |
| 16 | `/api/patrullas` | `GET, POST` | Listado y creación de patrullas verificadoras (H80, H81) |
| 17 | `/api/patrullas/[id]` | `GET, PATCH, PUT, DELETE` | Detalle, edición y baja lógica de patrulla (H81–H85) |
| 18 | `/api/patrullas/[id]/estado` | `PATCH` | Cambio de estado operativo de patrulla |
| 19 | `/api/cuadrillas` | `GET, POST` | Listado y creación de cuadrillas (H79, H80) |
| 20 | `/api/cuadrillas/[id]` | `GET, PUT, DELETE` | Detalle, edición y baja lógica de cuadrilla (H82–H84) |
| 21 | `/api/recursos` | `GET, POST` | Inventario municipal de recursos físicos (H14, H15) |
| 22 | `/api/recursos/[id]` | `GET, PUT, DELETE` | Detalle, edición y baja lógica de recurso (H16, H17) |
| 23 | `/api/recursos/mapa` | `GET` | Recursos georreferenciados en mapa de mando |
| 24 | `/api/recursos/terreno/mapa` | `GET` | Recursos asignados visibles en terreno |
| 25 | `/api/cuadrantes/limites` | `GET` | Límites GeoJSON, color, textura y conteo operativo opcional de cuadrantes territoriales |
| 26 | `/api/geolocalizacion/posiciones` | `GET` | Posiciones GPS en vivo de patrullas y cuadrillas (H19, H70) |
| 27 | `/api/incidentes` | `GET` | Tablero Incidentes y listado de supervisión (enmascara PII a solo lectura) (H18, H47) |
| 28 | `/api/incidentes/mapa` | `GET` | Incidentes georreferenciados para visor GIS (H19) |
| 29 | `/api/incidentes/kpis` | `GET` | Indicadores rápidos del centro de incidentes |
| 30 | `/api/incidentes/tipos` | `GET` | Catálogo de tipos de afectación |
| 31 | `/api/incidentes/manual` | `POST` | Ingreso manual por Call Center (H10) |
| 32 | `/api/incidentes/verificar-duplicado` | `POST` | Detección espacial/temporal de incidentes duplicados (H9) |
| 33 | `/api/incidentes/[id]` | `GET, PATCH` | Detalle de incidente y actualización operativa |
| 34 | `/api/incidentes/[id]/prioridad` | `PATCH` | Ajuste manual de prioridad |
| 35 | `/api/incidentes/[id]/prioridad/calcular` | `POST` | Cálculo automático de prioridad sugerida |
| 36 | `/api/incidentes/[id]/tipologia` | `PATCH` | Clasificación de tipología de incidente |
| 37 | `/api/incidentes/[id]/asistencia-social` | `POST` | Derivación de incidente a Asistencia Social (H25, H26) |
| 38 | `/api/incidentes/avisos` | `GET, POST` | Recepción ciudadana de avisos e historial (H1, H4, H6) |
| 39 | `/api/incidentes/avisos/[id]` | `GET` | Detalle de aviso ciudadano |
| 40 | `/api/incidentes/avisos/[id]/verificar` | `POST` | Verificación y conversión de aviso a incidente oficial (H7) |
| 41 | `/api/incidentes/avisos/[id]/descartar` | `POST` | Descarte fundamentado de aviso ciudadano (H8) |
| 42 | `/api/incidentes/avisos/seguimiento/[codigo]` | `GET` | Consulta pública de estado por código de seguimiento (H2) |
| 43 | `/api/misiones` | `GET, POST` | Listado y despacho de misiones a terreno (H20, H21) |
| 44 | `/api/misiones/[id]` | `GET` | Detalle completo de misión |
| 45 | `/api/misiones/[id]/aceptar` | `POST` | Aceptación de misión desde PWA (H36, H40) |
| 46 | `/api/misiones/[id]/rechazar` | `POST` | Rechazo justificado de misión desde PWA (H37, H41) |
| 47 | `/api/misiones/[id]/llegada` | `POST` | Registro de llegada a terreno |
| 48 | `/api/misiones/[id]/reporte` | `POST` | Reporte técnico de verificación o avance (H38, H39) |
| 49 | `/api/misiones/[id]/apoyo` | `POST` | Solicitud de cuadrilla de apoyo adicional |
| 50 | `/api/misiones/[id]/cerrar` | `POST` | Cierre operativo de misión (H42, H68) |
| 51 | `/api/misiones/[id]/reportar-cierre-recuperacion` | `POST` | Reporte de cierre de recuperación desde terreno |
| 52 | `/api/misiones/[id]/hitos` | `GET` | Bitácora cronológica de hitos de la misión (H23, H24) |
| 53 | `/api/terreno/misiones/pendientes` | `GET` | Bandeja de misiones pendientes para PWA |
| 54 | `/api/terreno/notificaciones/[id]/estado` | `PATCH` | Confirmación de lectura/recepción de notificación táctica (H35) |
| 55 | `/api/evidencia/adjuntos` | `GET, POST` | Listado y carga multimedia (rate-limit + magic bytes + ClamAV) (H43) |
| 56 | `/uploads/evidencia/[filename]` | `OPTIONS, GET` | Descarga segura con rango de bytes y control horizontal dedup SHA-256 (H43) |
| 57 | `/api/puntos-criticos` | `GET, POST` | Listado y creación de puntos críticos (H52, H58) |
| 58 | `/api/puntos-criticos/mapa` | `GET` | Puntos críticos georreferenciados en mapa (H57) |
| 59 | `/api/puntos-criticos/[id]` | `GET, PUT, DELETE` | Detalle, edición y baja lógica de punto crítico (H53–H56) |
| 60 | `/api/eventos-atp` | `GET, POST` | Listado y creación de Eventos ATP (H60, H61) |
| 61 | `/api/eventos-atp/[id]` | `GET, PATCH, DELETE` | Detalle, edición y baja lógica de Evento ATP (H62–H64) |
| 62 | `/api/eventos-atp/[id]/resumen` | `GET` | Resumen consolidado del Evento ATP |
| 63 | `/api/eventos-atp/[id]/vinculos` | `POST, DELETE` | Vinculación/desvinculación de incidentes a Evento ATP (H61) |
| 64 | `/api/eventos-atp/prevencion` | `GET, POST` | Listado y creación de eventos de prevención (H73, H74) |
| 65 | `/api/eventos-atp/prevencion/[id]` | `GET, PATCH` | Detalle y actualización de evento de prevención |
| 66 | `/api/eventos-atp/prevencion/[id]/recursos` | `POST` | Asignación de recursos a prevención (H75) |
| 67 | `/api/eventos-atp/prevencion/[id]/cerrar` | `POST` | Cierre y restitución de recursos de prevención (H78) |
| 68 | `/api/eventos-atp/recuperacion` | `GET, POST` | Listado y creación de eventos de recuperación (H28, H32, H76) |
| 69 | `/api/eventos-atp/recuperacion/[id]` | `GET, PATCH` | Detalle y edición de evento de recuperación |
| 70 | `/api/eventos-atp/recuperacion/[id]/asignar` | `POST` | Asignación de cuadrilla/recursos a recuperación (H29) |
| 71 | `/api/eventos-atp/recuperacion/[id]/cerrar` | `POST` | Cierre de evento de recuperación e inventario (H30, H77) |
| 72 | `/api/eventos-atp/asistencia-social` | `GET, POST` | Listado y registro de casos sociales (H25, H71) |
| 73 | `/api/eventos-atp/asistencia-social/[id]` | `PATCH` | Actualización de estado de caso social y cierre (H26, H72) |
| 74 | `/api/eventos-atp/asistencia-social/[id]/fibe` | `PATCH` | Registro/actualización de ficha FIBE (H31) |
| 75 | `/api/dashboard/estadisticas` | `GET` | Estadísticas y métricas estratégicas de supervisión (H45, H46) |
| 76 | `/api/reportes/senapred/alfa37g` | `GET, POST` | Historial y emisión oficial de Informe Alfa 37-G SENAPRED (H48, H50, H51) |
| 77 | `/api/reportes/senapred/alfa37g/borrador` | `GET` | Generación de borrador previo Alfa 37-G (H49) |
| 78 | `/api/sistema/info` | `GET` | Estado de servicios y métricas resumen del sistema |
| 79 | `/api/sistema/tipos-afectacion` | `GET, POST` | Listado y creación de tipos de afectación |
| 80 | `/api/sistema/tipos-afectacion/[id]` | `PATCH, DELETE` | Edición y eliminación de tipo de afectación |
| 81 | `/api/sistema/cuadrantes` | `GET, POST` | Listado y creación de cuadrantes territoriales con polígono, color y textura |
| 82 | `/api/sistema/cuadrantes/[id]` | `PATCH, DELETE` | Edición y eliminación de cuadrante territorial |
| 83 | `/api/sistema/auditoria` | `GET` | Listado paginado y filtrable del registro inmutable de auditoría del sistema |
| 84 | `/api/sistema/auditoria/filtros` | `GET` | Opciones de módulos, acciones, severidades, eventos y usuarios para filtros de auditoría |
| 85 | `/api/sistema/auditoria/exportar` | `GET` | Exportación CSV (máx. 5.000 registros) de eventos de auditoría filtrados |
| 86 | `/api/incidentes/[id]/derivar-cuadrante` | `POST` | Derivación de incidente `REPORTADO` al cuadrante territorial (genera notificación operativa `INCIDENTE_DERIVADO`) |
| 87 | `/api/solicitudes-apoyo` | `GET, POST` | Listado (global o por cuadrante según RBAC) y creación de solicitudes de apoyo de recursos inter-cuadrante |
| 88 | `/api/solicitudes-apoyo/catalogo-recursos` | `GET` | Catálogo agrupado de clases y tipos de recursos disponibles para solicitar apoyo |
| 89 | `/api/solicitudes-apoyo/[id]` | `GET` | Detalle de solicitud de apoyo y sus asignaciones temporales |
| 90 | `/api/solicitudes-apoyo/[id]/candidatos` | `GET` | Evaluación global de recursos candidatos (disponibilidad, carga activa y proximidad PostGIS) |
| 91 | `/api/solicitudes-apoyo/[id]/aprobar` | `POST` | Aprobación multi-recurso y creación de asignaciones temporales (`asignacion_temporal_recurso`) |
| 92 | `/api/solicitudes-apoyo/[id]/rechazar` | `POST` | Rechazo justificado de solicitud de apoyo con notificación al solicitante |
| 93 | `/api/solicitudes-apoyo/[id]/cerrar` | `POST` | Cancelación de pendiente o cierre/devolución explícita (`cantidadNoUtilizada` para consumibles) |
| 94 | `/api/notificaciones` | `GET` | Bandeja de notificaciones operativas persistidas del usuario autenticado |
| 95 | `/api/notificaciones/[id]/leer` | `PATCH` | Marcar una notificación operativa como leída |
| 96 | `/api/notificaciones/leer-todas` | `PATCH` | Marcar todas las notificaciones operativas del usuario como leídas |
