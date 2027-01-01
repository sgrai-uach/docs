# Matriz de Roles, Permisos RBAC y Aislamiento de Datos (`PCG-03`)

## 1. Perfiles Institucionales (9 Roles del Sistema — todos `es_sistema = true`)

| Rol | Código | Ámbito | Descripción Operativa |
|---|---|---|---|
| **Administrador** | `ADMIN` | Global / Mando | Administración integral de personal, roles, permisos, cuadrantes, catálogos y configuración. |
| **Encargado de Operaciones** | `ENCARGADO` | Global / Despacho | Gestión de Tablero Incidentes, verificación de avisos, derivación a cuadrantes, ATP, prevención y recuperación. |
| **Encargado Comunal** | `SUPERVISOR` | Global / Supervisión + Reportería | Visualización estratégica de incidentes, mapa, misiones, estadísticas y exportación de informes SENAPRED Alfa 37-G. |
| **Call Center** | `CALL_CENTER` | Global / Recepción | Registro y seguimiento de avisos e incidentes ciudadanos. |
| **Líder de Cuadrante** | `LIDER_CUADRANTE` | Territorial (Cuadrante) | Gestión operativa de incidentes derivados a su cuadrante, patrullas, cuadrillas y solicitudes de apoyo. |
| **Patrulla Verificadora** | `PATRULLA_VERIFICADORA` | Terreno (`sgrai-pwa`) | Verificación en terreno de avisos/incidentes, evaluación de prioridad, tipología y reporte de cierre. |
| **Capataz de Cuadrilla** | `CAPATAZ_CUADRILLA` | Terreno (`sgrai-pwa`) | Ejecución y liderazgo de misiones de respuesta/recuperación en terreno, solicitud de apoyo y cierre operativo. |
| **Brigadista** | `BRIGADISTA` | Terreno (`sgrai-pwa`) | Miembro operativo ejecutor integrante de cuadrilla en terreno. |
| **Asistente Social** | `ASISTENTE_SOCIAL` | Territorial / Asistencia Social | Gestión de eventos de asistencia social, fichas FIBE y entrega de ayuda. |

---

## 2. Permisos Granulares por Módulo

| Módulo | Códigos de Permiso |
|---|---|
| **Seguridad y Personal** | `seguridad:roles:leer`, `seguridad:roles:gestionar`, `personal:leer`, `personal:crear`, `personal:gestionar` |
| **Incidentes y Avisos** | `incidentes:kanban`, `incidentes:leer`, `incidentes:crear`, `incidentes:editar` |
| **Misiones y Terreno** | `misiones:leer`, `misiones:asignar`, `misiones:terreno:verificar`, `misiones:terreno:ejecutar`, `reportes:crear`, `terreno:app:acceder`, `terreno:patrulla:asignable`, `terreno:cuadrilla:asignable`, `terreno:cuadrilla:delegable`, `terreno:telemetria:transmitir`, `terreno:unidades:supervisar` |
| **Geolocalización** | `geolocalizacion:mapa:leer` |
| **Eventos ATP / Prevención / Recuperación** | `eventos_atp:leer`, `eventos_atp:crear`, `eventos_atp:editar`, `eventos_atp:eliminar`, `prevencion:eventos:leer`, `prevencion:eventos:cerrar`, `recuperacion:eventos:leer`, `recuperacion:eventos:gestionar` |
| **Asistencia Social** | `asistencia_social:leer`, `asistencia_social:gestionar`, `asistencia_social:asignable` |
| **Reportería SENAPRED** | `reportes:senapred:generar` |

---

## 3. Alcance Territorial de Roles (`rol.es_global`)

- **Roles Globales (`es_global = true`):** `ADMIN`, `SUPERVISOR`, `CALL_CENTER` y `ENCARGADO`. Los funcionarios asignados a un rol global **no** pueden tener `cuadrante_id` asignado (`NULL`) y visualizan todos los cuadrantes por defecto.
- **Roles por Cuadrante (`es_global = false`):** `LIDER_CUADRANTE`, `PATRULLA_VERIFICADORA`, `CAPATAZ_CUADRILLA`, `BRIGADISTA`, `ASISTENTE_SOCIAL` y roles personalizados no globales. Los funcionarios con cuadrante asignado inician sus listados operativos, de monitoreo y administración filtrados por su cuadrante por defecto, pudiendo cambiar o limpiar el filtro manualmente para consultar otros cuadrantes.
- **Configuración y edición:** Al crear un rol (`POST /api/seguridad/roles`) se define `esGlobal`. En roles personalizados (`es_sistema = false`) puede modificarse mediante `PATCH /api/seguridad/roles/{id}` (los roles de sistema retornan `403`). Si un usuario cambia de rol global a no global, debe seleccionarse obligatoriamente un cuadrante.

## 4. Controles de Aislamiento Horizontal (Anti-IDOR), Titularidad por Expediente y Enmascaramiento

La autorización por usuario, operación y expediente se centraliza en `api/src/modules/seguridad/expediente-auth.service.ts` (`PCG-03`), con auditoría de lecturas/descargas sensibles y de toda denegación (`403`):

| Expediente / Recurso | Perfiles Globales (`ADMIN`, `ENCARGADO`, `SUPERVISOR`) | `LIDER_CUADRANTE` (`es_global=false`) | `ASISTENTE_SOCIAL` | `PATRULLA_VERIFICADORA`, `CAPATAZ_CUADRILLA`, `BRIGADISTA` (`soloTerreno=true`) |
|---|---|---|---|---|
| **Incidentes y Relaciones** | Acceso según permiso (`incidentes:leer` / `kanban`) | Solo incidentes de su `cuadrante_id` | Casos vinculados | Solo incidentes de su misión asignada |
| **Misiones e Hitos** | Acceso según permiso (`misiones:leer` / `asignar`) | Solo misiones de su `cuadrante_id` | No aplica | Solo misiones de su patrulla/cuadrilla |
| **Evidencias y Adjuntos (`/api/evidencia/adjuntos`, `/uploads/evidencia/[filename]`)** | Acceso completo + auditoría `ADJUNTO_DESCARGADO` | Solo evidencias de su `cuadrante_id` + auditoría | Solo evidencias de incidentes con caso social asignado + auditoría | Solo evidencias de incidentes/reportes de su unidad + auditoría |
| **Fichas FIBE y PDF (`/fibe/pdf`)** | Acceso según permiso + auditoría `FIBE_PDF_EXPORTADA` | No aplica | Solo casos donde `asistente_social_id = actor.id` + auditoría | No aplica |
| **Personal (`/api/personal/[id]`)** | Lectura/gestión (escalada `ADMIN` bloqueada sin `seguridad:roles:gestionar`) | Solo personal de su `cuadrante_id` | No aplica | No aplica |

1. **Aislamiento de Terreno (`terreno-scope.service.ts`) y Elegibilidad por Permisos:**
   - El acceso a `sgrai-pwa` (`/terreno`) y el aislamiento horizontal no dependen de nombres o códigos de rol hardcodeados, sino de los permisos efectivos del usuario (`evaluarCapacidadesTerreno()` y `terreno:app:acceder`).
   - **Implicación transitiva estática (`permiso_implicacion`):** Al asignar un permiso padre (ej. `terreno:patrulla:asignable`, `terreno:cuadrilla:asignable`, `terreno:cuadrilla:delegable`, `asistencia_social:asignable` o permisos de escritura CRUD), el sistema calcula el cierre transitivo y persiste automáticamente sus subpermisos en `rol_permiso`. En particular, `terreno:cuadrilla:delegable` implica de forma 100% estática `terreno:cuadrilla:asignable`, `misiones:terreno:ejecutar`, `reportes:crear` y `terreno:telemetria:transmitir` (además de `terreno:app:acceder` y `misiones:leer`).
   - **Delegado de Cuadrilla sin mutación de `rol_id`:** Designar a un usuario con `terreno:cuadrilla:delegable` como líder activo (`cuadrilla.usuario_delegado_id`) **no** muta `usuario.rol_id`; sus permisos provienen 100% de `rol_permiso`, y el endpoint de sesión expone `esLiderUnidad` para distinguir al delegado titular frente a integrantes en `cuadrilla_personal`.
   - **Exclusión en `ADMIN`:** El comodín de `ADMIN` excluye explícitamente `PERMISOS_EXCLUSIVOS_TERRENO_Y_ELEGIBILIDAD` (`terreno:app:acceder`, `terreno:patrulla:asignable`, `terreno:cuadrilla:asignable`, `terreno:cuadrilla:delegable`, `asistencia_social:asignable`) para no mezclar administradores en selectores de terreno ni redirigirlos a `/terreno`. Toda autorización y enrutamiento operativo (incluida la supervisión transversal con `terreno:unidades:supervisar`) se evalúa estrictamente contra `rol_permiso` sin bypasses por código o nombre de rol.
   - En `GET /uploads/evidencia/[filename]`, se consulta por coincidencia exacta (`nombre_archivo` o `url`) devolviendo todos los registros asociados (por deduplicación SHA-256) y verificando autorización horizontal contra `incidente_id` / `reporte_terreno_id`.
2. **Salas Socket.IO (`telemetria.handler.ts`):**
   - Las suscripciones a `patrulla:<id>`, `cuadrilla:<id>` y `mision:<id>` validan pertenencia real del usuario en BD antes de ejecutar `socket.join(room)`.
   - Todo rechazo se audita en `auditoria_seguridad` (`SOCKET_SALA_DENEGADA`).
3. **Enmascaramiento de PII para Solo Lectura:**
   - En `GET /api/incidentes` y `GET /api/incidentes/[id]`, cuando el actor posee `incidentes:leer` sin `incidentes:kanban` ni rol `ADMIN`, se enmascaran `informanteNombre`, RUT y teléfono del informante.
4. **Auditoría de Denegaciones RBAC y Cambios del Sistema (PCG-09):**
   - Todo rechazo `403` en `validarAccesoRoles()` registra el evento `ACCESO_DENEGADO_RBAC` en `auditoria_seguridad`.
   - La migración `090_auditoria_sistema_estructurada.ts` registra el permiso granular `sistema:auditoria:leer` (para consulta y exportación CSV de `/api/sistema/auditoria*` en solo lectura) y asigna tanto `sistema:auditoria:leer` como `dashboard:estadisticas:leer` al perfil `Administrador`.
   - La bitácora `auditoria_seguridad` consolida eventos de autenticación, roles y permisos (con diff de permisos agregados/revocados), configuración, personal, recursos, unidades, operaciones, reportes y seguridad técnica.
