# API de Solicitudes de Apoyo de Recursos y Notificaciones Operativas

Documentación de los contratos REST y eventos en tiempo real implementados en la migración `095_lider_cuadrante_solicitudes_apoyo_y_asignacion_temporal.ts`.

## 1. Modelo de Permisos (100% Configurable)

El flujo no depende de nombres o códigos de rol fijos (`LIDER_CUADRANTE`, `ENCARGADO`, etc.), sino de 3 permisos granulares del módulo **"Solicitudes de Apoyo"**:

| Permiso | Alcance | Implicación transitiva |
|---|---|---|
| `solicitudes_apoyo:leer` | Ver solicitudes y préstamos (del propio cuadrante si `es_global = false`, o globales si `es_global = true`) y recibir notificaciones. | — |
| `solicitudes_apoyo:crear` | Enviar solicitudes sin elegir cuadrante de origen, cancelar pendientes y finalizar/devolver apoyos propios. | `solicitudes_apoyo:leer` |
| `solicitudes_apoyo:gestionar` | Acceder a la bandeja centralizada (`solicitudes_apoyo:bandeja`), evaluar candidatos entre cuadrantes, aprobar, rechazar con motivo y cerrar. | `solicitudes_apoyo:leer` |

## 2. Endpoints de Solicitudes de Apoyo

### `GET /api/solicitudes-apoyo/catalogo-recursos`
- **Permiso:** `solicitudes_apoyo:crear` o `solicitudes_apoyo:gestionar`
- **Respuesta:** Catálogo agrupado por `clase` y `tipos[]`, indicando `esConsumible` (`!es_individual`), `cantidadTotal` y `cantidadDisponible`.

### `GET /api/solicitudes-apoyo`
- **Permiso:** `solicitudes_apoyo:leer` (o `crear`/`gestionar`)
- **Filtros:** `estado`, `urgencia`, `incidenteId`, `rolCuadrante` (`SOLICITANTE` | `CEDENTE` | `TODOS`), `page`, `limit`.
- **Seguridad:** Si el actor es territorial (`es_global = false`), se restringe obligatoriamente a solicitudes donde su `cuadrante_id` sea solicitante o cedente.

### `POST /api/solicitudes-apoyo`
- **Permiso:** `solicitudes_apoyo:crear`
- **Body:**
  ```json
  {
    "incidenteId": "<uuid>",
    "claseRecurso": "Maquinaria",
    "tipoRecurso": "Motobomba",
    "cantidadSolicitada": 2,
    "urgencia": "ALTA",
    "duracionEstimadaHoras": 6,
    "justificacion": "Anegamiento severo en calzada"
  }
  ```
- **Reglas:** No recibe `cuadranteOrigenId`. Valida que el incidente exista, esté activo (`DERIVADO_CUADRANTE`, `VERIFICANDO` o `EN_ATENCION`) y pertenezca al cuadrante del actor si es territorial. Genera código correlativo `SAP-YYYY-XXXX` con advisory lock. Persiste notificación `SOLICITUD_APOYO_CREADA` y emite `solicitud_apoyo:creada` a `solicitudes_apoyo:bandeja`.

### `GET /api/solicitudes-apoyo/[id]`
- **Permiso:** `solicitudes_apoyo:leer` (con validación horizontal de cuadrante si es territorial).

### `GET /api/solicitudes-apoyo/[id]/candidatos`
- **Permiso:** `solicitudes_apoyo:gestionar`
- **Respuesta:** Lista de recursos disponibles en todos los cuadrantes compatibles con la clase/tipo solicitado, ordenados por proximidad PostGIS (`ST_Distance`), disponibilidad y carga activa en misiones.

### `POST /api/solicitudes-apoyo/[id]/aprobar`
- **Permiso:** `solicitudes_apoyo:gestionar`
- **Body:**
  ```json
  {
    "asignaciones": [
      { "recursoId": "<uuid>", "cantidadAsignada": 1 }
    ]
  }
  ```
- **Reglas:** Transacción con `.forUpdate()` ordenado por `recurso_id`. Crea registros en `asignacion_temporal_recurso`, reserva stock (`recurso.cantidad_en_uso`), notifica a ambos cuadrantes (solicitante y cedente) y emite `solicitud_apoyo:actualizada`.

### `POST /api/solicitudes-apoyo/[id]/rechazar`
- **Permiso:** `solicitudes_apoyo:gestionar`
- **Body:** `{ "motivoRechazo": "Sin disponibilidad en otros cuadrantes" }`

### `POST /api/solicitudes-apoyo/[id]/cerrar`
- **Permiso:** `solicitudes_apoyo:crear` (si es del propio cuadrante) o `solicitudes_apoyo:gestionar`
- **Body:**
  ```json
  {
    "observacion": "Devolución parcial verificada",
    "devoluciones": [
      { "asignacionTemporalId": "<uuid>", "cantidadNoUtilizada": 15 }
    ]
  }
  ```
- **Contabilidad Retornable vs Consumible:**
  - `es_consumible = false` (**Retornable**, ej. motobomba): siempre retorna 100% al cuadrante base (`DEVUELTA`).
  - `es_consumible = true` (**Consumible**, ej. sacos de arena): exige/acepta `cantidadNoUtilizada` en `[0, saldoPendiente]`. El saldo consumido se descuenta definitivamente de `recurso.cantidad_inventario` y el excedente retorna a disponibilidad. Estado final: `DEVUELTA`, `DEVUELTA_PARCIAL` o `CONSUMIDA`.

## 3. Endpoints de Notificaciones Operativas

- `GET /api/notificaciones`: lista las notificaciones persistidas del usuario autenticado + `totalNoLeidas`.
- `PATCH /api/notificaciones/[id]/leer`: marca una notificación como leída (valida propiedad `usuario_id`).
- `PATCH /api/notificaciones/leer-todas`: marca todas como leídas.

## 4. Eventos Socket.IO

- Salas nuevas: `cuadrante:<uuid>`, `usuario:<uuid>`, `solicitudes_apoyo:bandeja`.
- Eventos emitidos: `solicitud_apoyo:creada`, `solicitud_apoyo:actualizada`, `notificacion:nueva`.
