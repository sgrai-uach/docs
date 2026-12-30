# Manual de Usuario: Gestión de Cuadrantes Territoriales (`sgrai-web`)

## Propósito
Permite a los administradores y configuradores autorizados (`sistema:configuracion:leer` y `sistema:configuracion:editar`) administrar el catálogo dinámico de **cuadrantes territoriales** de la Municipalidad de Valdivia desde el módulo **Configuración del Sistema** (`/gestion/admin/configuracion`).

---

## 1. Acceso al Módulo
1. Inicia sesión con un perfil que posea el permiso `sistema:configuracion:leer` (y `sistema:configuracion:editar` para crear, modificar o eliminar).
2. En el menú lateral, ingresa a **Administración → Configuración del Sistema**.
3. Selecciona la pestaña **Cuadrantes**.

---

## 2. Crear o Editar un Cuadrante
Al presionar **Nuevo Cuadrante** o el botón de edición de un cuadrante existente, se abrirá el modal de configuración territorial:

1. **Datos generales:**
   - **Código:** Identificador único en mayúsculas (ej. `CUA_NORTE`, generado automáticamente al escribir el nombre si se desea).
   - **Nombre y Descripción:** Nombre oficial del cuadrante y sectores cubiertos.
   - **Estado Activo:** Permite habilitar o deshabilitar el cuadrante en selectores y mapas sin perder su historial.
2. **Color y Textura (Accesibilidad / Daltonismo):**
   - Selecciona un **color hexadecimal** desde la paleta accesible Okabe-Ito o mediante el selector libre.
   - Selecciona una **textura** (`Sólido`, `Diagonal derecha`, `Diagonal izquierda`, `Cuadrícula`, `Puntos`, `Rayas horizontales`, `Rayas verticales` o `Rombos`) para que personas con daltonismo distingan cada cuadrante sin depender únicamente del color.
3. **Delimitación Geográfica en Mapa (Mínimo 4 Coordenadas, Sin Límite Máximo):**
   - Haz clic directamente sobre el mapa interactivo para ir agregando pines de vértices en orden perimetral.
   - Arrastra cualquier pin en el mapa para ajustar su posición con precisión; la tabla de coordenadas (`Latitud` y `Longitud`) se actualizará en tiempo real.
   - También puedes editar manualmente las coordenadas en la tabla, agregar nuevas filas, reordenar vértices (subir/bajar) o eliminar puntos individuales.
   - El sistema requiere **al menos 4 coordenadas** válidas (sin límite máximo) y valida que los segmentos no se crucen entre sí antes de guardar.

---

## 3. Visualización y Filtros en Mapas del Sistema
- Todos los cuadrantes activos se dibujan automáticamente en los mapas de la plataforma Web (Reporte Ciudadano, Call Center, Centro de Mando, Puntos Críticos y Supervisor) y en el visor móvil PWA.
- Al pasar el cursor sobre un cuadrante se muestra su nombre y código (y en los mapas operativos de mando, la cantidad de incidentes activos en dicho cuadrante).
- Cada mapa incluye controles para **ocultar/mostrar cuadrantes** y activar las **texturas de daltonismo**.

---

## 4. Eliminación e Integridad Referencial
- Si un cuadrante ya está asociado a funcionarios, patrullas, cuadrillas, recursos, incidentes, puntos críticos o eventos ATP/Prevención/Recuperación/Asistencia Social, el botón de eliminación permanecerá bloqueado (`409 Conflict` en API) para resguardar la trazabilidad histórica. En ese caso, desactívalo cambiando **Activo** a `false`.
