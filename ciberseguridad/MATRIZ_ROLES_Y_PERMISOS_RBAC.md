# Matriz de Roles, Permisos RBAC y Aislamiento de Datos (`PCG-03`)

## 1. Perfiles Institucionales (8 Roles Canónicos)

| Rol | Código | Ámbito | Descripción Operativa |
|---|---|---|---|
| **Administrador** | `ADMIN` | Global / Mando | Administración integral de personal, roles, permisos, cuadrantes, catálogos y configuración. |
| **Encargado** | `ENCARGADO` | Mando / Despacho | Gestión de Tablero Incidentes, derivación a cuadrantes, bandeja centralizada de solicitudes de apoyo, despacho de misiones, ATP, prevención y recuperación. |
| **Líder de Cuadrante** | `LIDER_CUADRANTE` | Mando Territorial (`es_global = false`) | Gestión operativa del Centro de Mando restringida estrictamente a su cuadrante (`usuario.cuadrante_id`), excluyendo incidentes `REPORTADO`. Puede crear y cerrar solicitudes de apoyo de recursos hacia la bandeja centralizada. |
| **Supervisor Estratégico** | `SUPERVISOR` | Supervisión (Solo Lectura + Reportería) | Visualización estratégica de incidentes, mapa, misiones, estadísticas y exportación de informes SENAPRED Alfa 37-G. |
| **Call Center** | `CALL_CENTER` | Recepción | Registro y seguimiento de avisos e incidentes ciudadanos. |
| **Asistente Social** | `ASISTENTE_SOCIAL` | Asistencia Social | Gestión de eventos de asistencia social, fichas FIBE y entrega de ayuda. |
| **Patrulla Verificadora** | `PATRULLA_VERIFICADORA` / `PATRULLA` | Terreno (`sgrai-pwa`) | Verificación en terreno de avisos/incidentes, evaluación de prioridad, tipología y reporte de cierre. |
| **Delegado de Cuadrilla** | `DELEGADO_CUADRILLA` / `CUADRILLA` | Terreno (`sgrai-pwa`) | Ejecución de misiones de respuesta/recuperación en terreno, solicitud de apoyo y cierre operativo. |
| **Observador Sin Permisos** | `OBSERVADOR` | Auditoría / Restringido | Perfil sin permisos operativos asignados para pruebas de denegación por defecto. |

---

## 2. Permisos Granulares por Módulo

| Módulo | Códigos de Permiso |
|---|---|
| **Seguridad y Personal** | `seguridad:roles:leer`, `seguridad:roles:gestionar`, `personal:leer`, `personal:crear`, `personal:gestionar` |
| **Incidentes y Avisos** | `incidentes:kanban`, `incidentes:leer`, `incidentes:crear`, `incidentes:editar` |
| **Misiones y Terreno** | `misiones:leer`, `misiones:asignar`, `misiones:terreno:verificar`, `misiones:terreno:ejecutar`, `reportes:crear`, `terreno:app:acceder`, `terreno:patrulla:asignable`, `terreno:cuadrilla:asignable`, `terreno:cuadrilla:delegable`, `terreno:telemetria:transmitir` |
| **Geolocalización** | `geolocalizacion:mapa:leer` |
| **Eventos ATP / Prevención / Recuperación** | `eventos_atp:leer`, `eventos_atp:crear`, `eventos_atp:editar`, `eventos_atp:eliminar`, `prevencion:eventos:leer`, `prevencion:eventos:cerrar`, `recuperacion:eventos:leer`, `recuperacion:eventos:gestionar` |
| **Asistencia Social** | `asistencia_social:leer`, `asistencia_social:gestionar`, `asistencia_social:asignable` |
| **Reportería SENAPRED** | `reportes:senapred:generar` |
| **Solicitudes de Apoyo** | `solicitudes_apoyo:leer`, `solicitudes_apoyo:crear`, `solicitudes_apoyo:gestionar` |

---

## 3. Alcance Territorial de Roles (`rol.es_global`)

- **Roles Globales (`es_global = true`):** `ADMIN`, `SUPERVISOR`, `CALL_CENTER` y `ENCARGADO`. Los funcionarios asignados a un rol global **no** pueden tener `cuadrante_id` asignado (`NULL`) y visualizan todos los cuadrantes por defecto.
- **Roles por Cuadrante (`es_global = false`):** `LIDER_CUADRANTE`, `PATRULLA_VERIFICADORA`, `DELEGADO_CUADRILLA`, `BRIGADISTA`, `ASISTENTE_SOCIAL` y roles personalizados no globales. Para perfiles web no globales (`soloTerreno = false`), la API y Socket.IO imponen **aislamiento territorial estricto** al `usuario.cuadrante_id` (`alcance-territorial.service.ts`), excluyendo incidentes en estado `REPORTADO` salvo que posean `incidentes:derivar_cuadrante`. Cualquier intento de acceso fuera del cuadrante asignado retorna `403 Forbidden` y se audita en `auditoria_seguridad`.
- **Solicitudes de Apoyo 100% configurables por permisos (sin roles hardcodeados):**
  - `solicitudes_apoyo:leer`: consultar solicitudes/préstamos (del propio cuadrante si `es_global = false`, o globales si `es_global = true`) y recibir notificaciones.
  - `solicitudes_apoyo:crear`: enviar solicitudes de apoyo, cancelar pendientes y finalizar/devolver apoyos del propio cuadrante (implica `solicitudes_apoyo:leer`).
  - `solicitudes_apoyo:gestionar`: recibir la bandeja centralizada (sala Socket.IO `solicitudes_apoyo:bandeja`), evaluar recursos candidatos entre cuadrantes, aprobar, rechazar con motivo y cerrar (implica `solicitudes_apoyo:leer`).
- **Configuración y edición:** Al crear un rol (`POST /api/seguridad/roles`) se define `esGlobal`. En roles personalizados (`es_sistema = false`) puede modificarse mediante `PATCH /api/seguridad/roles/{id}` (los roles de sistema retornan `403`). Si un usuario cambia de rol global a no global, debe seleccionarse obligatoriamente un cuadrante.

## 3. Controles de Aislamiento Horizontal (Anti-IDOR) y Enmascaramiento

1. **Aislamiento de Terreno (`terreno-scope.service.ts`) y Elegibilidad por Permisos:**
   - El acceso a `sgrai-pwa` (`/terreno`) y el aislamiento horizontal no dependen de nombres o códigos de rol hardcodeados, sino de los permisos efectivos del usuario (`evaluarCapacidadesTerreno()` y `terreno:app:acceder`).
   - **Implicación transitiva estática (`permiso_implicacion`):** Al asignar un permiso padre (ej. `terreno:patrulla:asignable`, `terreno:cuadrilla:asignable`, `terreno:cuadrilla:delegable`, `asistencia_social:asignable` o permisos de escritura CRUD), el sistema calcula el cierre transitivo y persiste automáticamente sus subpermisos en `rol_permiso`. En particular, `terreno:cuadrilla:delegable` implica de forma 100% estática `terreno:cuadrilla:asignable`, `misiones:terreno:ejecutar`, `reportes:crear` y `terreno:telemetria:transmitir` (además de `terreno:app:acceder` y `misiones:leer`).
   - **Delegado de Cuadrilla sin mutación de `rol_id`:** Designar a un usuario con `terreno:cuadrilla:delegable` como líder activo (`cuadrilla.usuario_delegado_id`) **no** muta `usuario.rol_id`; sus permisos provienen 100% de `rol_permiso`, y el endpoint de sesión expone `esLiderUnidad` para distinguir al delegado titular frente a integrantes en `cuadrilla_personal`.
   - **Exclusión en `ADMIN`:** El comodín de `ADMIN` excluye explícitamente `PERMISOS_EXCLUSIVOS_TERRENO_Y_ELEGIBILIDAD` (`terreno:app:acceder`, `terreno:patrulla:asignable`, `terreno:cuadrilla:asignable`, `terreno:cuadrilla:delegable`, `asistencia_social:asignable`) para no mezclar administradores en selectores de terreno ni redirigirlos a `/terreno`.
   - En `GET /uploads/evidencia/[filename]`, se consulta por coincidencia exacta (`nombre_archivo` o `url`) devolviendo todos los registros asociados (por deduplicación SHA-256) y verificando autorización horizontal contra `incidente_id` / `reporte_terreno_id`.
2. **Salas Socket.IO (`telemetria.handler.ts`):**
   - Las suscripciones a `patrulla:<id>`, `cuadrilla:<id>` y `mision:<id>` validan pertenencia real del usuario en BD (y pertenencia de cuadrante para actores territoriales) antes de ejecutar `socket.join(room)`.
   - Los actores restringidos a cuadrante solo pueden unirse a `cuadrante:<su_cuadrante_id>` y `usuario:<su_usuario_id>`; se deniega la suscripción a salas globales (`sala:encargados`, `encargado`, `mapa`, etc.).
   - La sala `solicitudes_apoyo:bandeja` se reserva exclusivamente a usuarios con `solicitudes_apoyo:gestionar` (o `ADMIN`).
   - Todo rechazo se audita en `auditoria_seguridad` (`SOCKET_SALA_DENEGADA`).
3. **Enmascaramiento de PII para Solo Lectura:**
   - En `GET /api/incidentes` y `GET /api/incidentes/[id]`, cuando el actor posee `incidentes:leer` sin `incidentes:kanban` ni rol `ADMIN`, se enmascaran `informanteNombre`, RUT y teléfono del informante.
4. **Auditoría de Denegaciones RBAC y Cambios del Sistema (PCG-09):**
   - Todo rechazo `403` en `validarAccesoRoles()` registra el evento `ACCESO_DENEGADO_RBAC` en `auditoria_seguridad`.
   - La migración `090_auditoria_sistema_estructurada.ts` registra el permiso granular `sistema:auditoria:leer` (para consulta y exportación CSV de `/api/sistema/auditoria*` en solo lectura) y asigna tanto `sistema:auditoria:leer` como `dashboard:estadisticas:leer` al perfil `Administrador`.
   - La bitácora `auditoria_seguridad` consolida eventos de autenticación, roles y permisos (con diff de permisos agregados/revocados), configuración, personal, recursos, unidades, operaciones, reportes y seguridad técnica.
