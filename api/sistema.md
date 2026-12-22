# API de Configuración del Sistema (`sistema`)

Documentación técnica de los endpoints de información del sistema y administración de los catálogos oficiales de tipos de afectación (`tipo_incidente`) y cuadrantes territoriales (`cuadrante`).

## Reglas de Negocio y Seguridad (RBAC)

- **Permiso de lectura (`sistema:configuracion:leer`):** Requerido para consultar la información operativa del sistema y listar los catálogos de tipos de afectación y cuadrantes (activos e inactivos).
- **Permiso de modificación (`sistema:configuracion:editar`):** Requerido para crear, editar, activar/desactivar o eliminar tipos de afectación y cuadrantes.
- **Permiso de auditoría (`sistema:auditoria:leer`):** Requerido para consultar, filtrar y exportar el registro inmutable de auditoría del sistema (`GET /api/sistema/auditoria*`). Asignado por defecto al perfil `Administrador`.
- **Integridad referencial de tipos de afectación:** Un tipo de afectación asociado a uno o más incidentes registrados no puede ser eliminado físicamente (`409 Conflict`); en su lugar debe desactivarse mediante `PATCH` (`activo: false`).
- **Validación geoespacial e integridad de cuadrantes:** Cada cuadrante requiere al menos **4 coordenadas** (`latitud`, `longitud` en WGS84, sin límite máximo) que conformen un polígono válido (`ST_IsValid`), además de `color` hexadecimal (`#RRGGBB`) y `textura` accesible para modo daltonismo. Si el cuadrante está referenciado por usuarios, patrullas, cuadrillas, recursos, incidentes o eventos, no puede eliminarse (`409 Conflict`). Toda mutación invalida la caché Redis e informa a los mapas conectados vía Socket.IO (`cuadrantes:actualizados`).

## Endpoints

- `GET /api/sistema/info` — Retorna versión, entorno, versión de Node.js, tiempo activo, estado de PostgreSQL/Redis y conteos resumen de roles, permisos, tipos de afectación y cuadrantes.
- `GET /api/sistema/tipos-afectacion` — Lista todos los tipos de afectación (`id`, `nombre`, `descripcion`, `activo`, `creadoEn`) ordenados alfabéticamente.
- `POST /api/sistema/tipos-afectacion` — Crea un nuevo tipo de afectación validando unicidad de nombre (`409 Conflict` si ya existe).
- `PATCH /api/sistema/tipos-afectacion/{id}` — Actualiza nombre, descripción o estado `activo` de un tipo de afectación.
- `DELETE /api/sistema/tipos-afectacion/{id}` — Elimina un tipo de afectación si no está referenciado por incidentes.
- `GET /api/sistema/cuadrantes` — Lista todos los cuadrantes (activos e inactivos) con sus vértices (`coordenadas`), `color`, `textura` y `totalReferencias`.
- `POST /api/sistema/cuadrantes` — Crea un cuadrante validando código/nombre único, `>= 4` coordenadas (sin máximo), `color` hex, `textura` y validez PostGIS.
- `PATCH /api/sistema/cuadrantes/{id}` — Actualiza metadatos, `color`, `textura`, estado `activo` o geometría de vértices de un cuadrante.
- `DELETE /api/sistema/cuadrantes/{id}` — Elimina físicamente un cuadrante sin referencias asociadas (`409 Conflict` si posee registros vinculados).
- `GET /api/sistema/auditoria` — Lista de forma paginada (`page`, `limit`) los eventos de auditoría del sistema con filtros por `modulo`, `accion`, `severidad`, `evento`, `usuarioId`, `fechaDesde`, `fechaHasta` (máx. 366 días, zona `America/Santiago`) y `busqueda` libre, además de KPIs resumen. Solo lectura (append-only).
- `GET /api/sistema/auditoria/filtros` — Retorna catálogos de módulos, acciones, severidades, códigos de eventos y usuarios para poblar filtros de UI.
- `GET /api/sistema/auditoria/exportar` — Exporta hasta 5.000 registros de auditoría filtrados en CSV UTF-8 con mitigación contra CSV Formula Injection y registra el evento `AUDITORIA_EXPORTADA`.

### Módulos Auditados

`AUTENTICACION`, `ROLES_PERMISOS` (incluyendo diff `permisosAgregados`/`permisosRevocados`), `CONFIGURACION`, `PERSONAL` (incluyendo `USUARIO_ROL_CAMBIADO`), `RECURSOS`, `UNIDADES`, `OPERACIONES`, `REPORTES` y `SEGURIDAD`.

## Roles: Creación y Eliminación (`seguridad`)

- `POST /api/seguridad/roles` — Crea un rol personalizado con permisos iniciales. Requiere `seguridad:roles:crear` o perfil `Administrador`.
- `DELETE /api/seguridad/roles/{id}` — Elimina un rol existente. Requiere `seguridad:roles:eliminar` o perfil `Administrador`.
  - El único perfil protegido contra eliminación es **Administrador** (`403 Forbidden`).
  - Si el rol posee usuarios asignados en `usuario.rol_id`, retorna `409 Conflict`.
