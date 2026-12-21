# API de Configuración del Sistema (`sistema`)

Documentación técnica de los endpoints de información del sistema y administración del catálogo oficial de tipos de afectación (`tipo_incidente`).

## Reglas de Negocio y Seguridad (RBAC)

- **Permiso de lectura (`sistema:configuracion:leer`):** Requerido para consultar la información operativa del sistema y listar el catálogo de tipos de afectación (activos e inactivos).
- **Permiso de modificación (`sistema:configuracion:editar`):** Requerido para crear, editar, activar/desactivar o eliminar tipos de afectación.
- **Integridad referencial de tipos de afectación:** Un tipo de afectación asociado a uno o más incidentes registrados no puede ser eliminado físicamente (`409 Conflict`); en su lugar debe desactivarse mediante `PATCH` (`activo: false`).

## Endpoints

- `GET /api/sistema/info` — Retorna versión, entorno, versión de Node.js, tiempo activo, estado de PostgreSQL/Redis y conteos resumen de roles, permisos y tipos de afectación.
- `GET /api/sistema/tipos-afectacion` — Lista todos los tipos de afectación (`id`, `nombre`, `descripcion`, `activo`, `creadoEn`) ordenados alfabéticamente.
- `POST /api/sistema/tipos-afectacion` — Crea un nuevo tipo de afectación validando unicidad de nombre (`409 Conflict` si ya existe).
- `PATCH /api/sistema/tipos-afectacion/{id}` — Actualiza nombre, descripción o estado `activo` de un tipo de afectación.
- `DELETE /api/sistema/tipos-afectacion/{id}` — Elimina un tipo de afectación si no está referenciado por incidentes.

## Roles: Creación y Eliminación (`seguridad`)

- `POST /api/seguridad/roles` — Crea un rol personalizado con permisos iniciales. Requiere `seguridad:roles:crear` o perfil `Administrador`.
- `DELETE /api/seguridad/roles/{id}` — Elimina un rol existente. Requiere `seguridad:roles:eliminar` o perfil `Administrador`.
  - El único perfil protegido contra eliminación es **Administrador** (`403 Forbidden`).
  - Si el rol posee usuarios asignados en `usuario.rol_id`, retorna `409 Conflict`.
