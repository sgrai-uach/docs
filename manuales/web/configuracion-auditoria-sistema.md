# Manual de Usuario — Auditoría del Sistema (`sgrai-web`)

Este manual describe cómo consultar, filtrar, inspeccionar y exportar la bitácora de auditoría dentro de **Configuración del Sistema**.

---

## 1. Acceso y Permisos Requeridos

- **Ruta:** `/gestion/admin/configuracion` → pestaña **Auditoría**.
- **Permiso requerido:** `sistema:auditoria:leer` (asignado por defecto al perfil **Administrador**).
- Un usuario con permiso exclusivo `sistema:auditoria:leer` (por ejemplo, un perfil de Auditoría Interna) accederá directamente a la pestaña **Auditoría** sin visualizar ni poder editar los parámetros de configuración.

---

## 2. Indicadores y Filtros Disponibles

En la parte superior de la pestaña se muestran cuatro tarjetas resumen:
- **Eventos Coincidentes:** Total de registros que cumplen los filtros activos.
- **Últimas 24 Horas:** Actividad registrada en las últimas 24 horas.
- **Advertencias:** Eventos con severidad `WARN` (por ejemplo, cambios de permisos, cambios de rol o bajas).
- **Alertas Altas / Críticas:** Eventos con severidad `HIGH` o `CRITICAL` (bloqueos por fuerza bruta, rate-limit, etc.).

Puede filtrar los registros por:
- **Búsqueda libre:** Texto sobre resumen, código de evento, entidad afectada, ruta, IP o nombre/correo del responsable.
- **Módulo:** Autenticación, Roles y Permisos, Configuración, Personal, Recursos, Unidades, Operaciones, Reportes o Seguridad.
- **Acción:** Login, Logout, Crear, Actualizar, Eliminar, Desactivar, Cambio de permisos, Bloqueo, Denegado, Restablecer clave o Exportar.
- **Severidad:** Informativo (`INFO`), Advertencia (`WARN`), Alta (`HIGH`) o Crítica (`CRITICAL`).
- **Responsable:** Usuario que originó el evento.
- **Rango de fechas (`Desde` / `Hasta`):** Filtrado en zona horaria `America/Santiago` (máximo 366 días).

---

## 3. Inspección de Detalle y Exportación CSV

1. Haga clic en **Ver detalle** en cualquier fila para abrir el modal de solo lectura con:
   - Fecha/hora exacta, módulo, acción, responsable, entidad afectada, dirección IP y endpoint HTTP.
   - En eventos `PERMISOS_ROL_ACTUALIZADOS`, visualización diferenciada de **Permisos Agregados** (verde) y **Permisos Revocados** (rojo).
   - Payload técnico sanitizado (sin contraseñas, tokens ni PII).
2. Haga clic en **Exportar CSV** para descargar hasta 5.000 registros con los filtros activos en formato UTF-8 seguro. Toda exportación queda registrada con el evento `AUDITORIA_EXPORTADA`.
