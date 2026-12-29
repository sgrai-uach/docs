# Manual Operativo Web — Líder de Cuadrante y Solicitudes de Apoyo (H87)

## 1. Propósito

Este manual describe el funcionamiento del rol **Líder de Cuadrante** (`LIDER_CUADRANTE`), el aislamiento territorial estricto en el Centro de Mando y el flujo de **Solicitudes de Apoyo de Recursos inter-cuadrante** con trazabilidad de origen y diferenciación entre recursos **retornables** y **consumibles**.

## 2. Flujo Operativo Jerárquico

1. **Call Center** recibe avisos y promueve incidentes a estado `REPORTADO`.
2. **Encargado de Operaciones** (vista global) deriva cada incidente `REPORTADO` al cuadrante territorial correspondiente (`DERIVADO_CUADRANTE`).
3. **Líder de Cuadrante** (vista restringida a su cuadrante) visualiza únicamente los incidentes `DERIVADO_CUADRANTE`, `VERIFICANDO`, `EN_ATENCION`, `RESUELTO` y `NO_ABORDABLE` de su sector, despacha patrullas verificadoras y cuadrillas, y gestiona su operación territorial.
4. Si no dispone de recursos suficientes en su cuadrante, el Líder envía una **Solicitud de Apoyo** sin elegir cuadrante de origen.
5. **Encargado de Operaciones** (o cualquier rol con permiso `solicitudes_apoyo:gestionar`) evalúa recursos candidatos en todos los cuadrantes por disponibilidad, carga activa y proximidad, y **aprueba** (asignando 1 o más recursos) o **rechaza** con motivo.
6. Una vez aprobada, ambos líderes reciben notificación (campana + tiempo real) y el recurso queda disponible temporalmente para asignarse a una cuadrilla manteniendo el sello de su sector de origen.
7. Al cerrar el apoyo o resolver el incidente, los recursos **retornables** vuelven automáticamente a su cuadrante base y los **consumibles** permiten indicar explícitamente cuántas unidades **no se utilizaron** y retornarán al origen.

## 3. Vistas Habilitadas para Roles por Cuadrante (`es_global = false`)

- **Inicio Gestión**
- **Centro de Mando** (Tablero Incidentes sin columna `REPORTADO`, Mapa Operativo filtrado, Solicitudes de Apoyo, Eventos Preventivos, Recuperación, Historial)
- **Cuadrillas** (filtradas al propio cuadrante)
- **Inventario Logístico** (solo lectura del propio cuadrante + préstamos temporales entrantes/salientes)
- **Patrullas Verificadoras** (filtradas al propio cuadrante)

Se ocultan de la barra lateral las vistas exclusivamente globales: *Supervisión de Misiones*, *Incidentes Comunales*, *Mapa Integral* y *Gestión de Personal*.

## 4. Cómo Solicitar Apoyo de Recursos

1. Desde el **Centro de Mando** (botón *Solicitar Apoyo*) o desde el **Detalle de Incidente** (sección *Apoyos y recursos temporales* → *Solicitar apoyo de recursos*):
2. Seleccione el **Incidente asociado** (en estado `Derivado a Cuadrante`, `En Verificación` o `En Atención`).
3. Seleccione **Clase** y **Tipo de Recurso**, **Cantidad**, **Urgencia** y **Duración estimada**.
4. Opcionalmente agregue una **Justificación operativa** y presione **Enviar Solicitud**.

## 5. Cómo Finalizar un Apoyo / Devolver Recursos

El cierre puede realizarse de dos formas:
- **Manual:** Desde la pestaña *Solicitudes de Apoyo* o el detalle del incidente → **Finalizar apoyo / Devolver**.
- **Automático al resolver el incidente:** Desde el modal **Resolver Incidente**, donde se listan automáticamente los apoyos activos asociados.

En ambos casos:
- **Retornables** (ej. motobomba, camioneta): se indica retorno íntegro al cuadrante base.
- **Consumibles** (ej. sacos de arena): debe ingresar la **cantidad no utilizada que retorna** al cuadrante original (entre `0` y el saldo pendiente). El resto se consolida como consumo definitivo.

## 6. Configuración Flexible de Roles y Permisos

En **Configuración → Roles y Permisos**, cualquier rol puede ajustarse sin cambios de código asignando:
- `solicitudes_apoyo:leer` — Ver solicitudes y recibir notificaciones.
- `solicitudes_apoyo:crear` — Enviar solicitudes y cerrar apoyos propios.
- `solicitudes_apoyo:gestionar` — Recibir bandeja centralizada, evaluar candidatos y aprobar/rechazar.
