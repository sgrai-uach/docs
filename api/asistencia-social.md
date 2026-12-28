# API de Asistencia Social (DGRD — Ficha FIBE)

Documentación técnica de los endpoints de `sgrai-api` consumidos por `sgrai-web` para la gestión de eventos de asistencia social, asignación de profesionales y derivación post-incidente (`HU-25`, `HU-28`, `HU-31`). Los formatos de RUT y teléfonos de contacto preliminar se rigen por [estandar-formatos-rut-telefono.md](estandar-formatos-rut-telefono.md).

> **Regla de negocio §3.5:** No existe módulo de Albergues ni integración con DIDECO. Toda derivación social en el sistema se orienta exclusivamente al levantamiento de la **Ficha Básica de Emergencia (FIBE)** y la gestión de casos de vulnerabilidad por parte de la **Dirección de Gestión del Riesgo de Desastres (DGRD)**.

---

## 1. Derivar incidente resuelto a Asistencia Social (`HU-25`)

Crea o actualiza (upsert) un registro en `evento_asistencia_social` en estado `ASIGNADO` a partir de un incidente en estado `RESUELTO` que registre personas damnificadas o marca de asistencia social, copiando automáticamente los datos de contacto y dirección del incidente, registrando un hito en `mision_hito` y emitiendo el evento WebSocket `asistencia_social:creada`.

- **Método y ruta:** `POST /api/incidentes/{id}/asistencia-social`
- **Permiso RBAC requerido:** `asistencia_social:crear`
- **Consumido en `sgrai-web`:** `derivarIncidenteAAsistenciaSocial` (`src/services/asistenciaSocialService.ts`)

### Parámetros de ruta

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | `string (UUID)` | Identificador del incidente en estado `RESUELTO`. |

### Cuerpo de la solicitud (`application/json`)

```json
{
  "asistenteSocialId": "50000000-0000-4000-8000-000000000001",
  "observaciones": "Grupo familiar con adultos mayores requiere levantamiento FIBE prioritario."
}
```

| Campo | Tipo | Obligatorio | Validación (Zod) |
|---|---|---|---|
| `asistenteSocialId` | `string` | Sí | UUID / identificador no vacío de un usuario activo con rol `ASISTENTE_SOCIAL` en estado `disponible`. |
| `observaciones` | `string` | No | Máximo 1000 caracteres. |

### Respuestas HTTP

| Código | Significado | Detalle |
|---|---|---|
| `201 Created` | Evento creado y asignado | Se creó un nuevo registro en `evento_asistencia_social` con estado `ASIGNADO` y se registró el hito en `mision_hito`. Retorna `{ message, accion, data, hito }`. |
| `200 OK` | Evento existente actualizado | El incidente ya tenía un evento en estado `PENDIENTE` o `ASIGNADO`; se actualizó su `asistente_social_id` y quedó en `ASIGNADO`. Retorna `{ message, accion, data, hito }`. |
| `400 Bad Request` | Error de validación | Payload inválido según esquema Zod. |
| `403 Forbidden` | Sin permiso RBAC | El usuario autenticado no posee el permiso `asistencia_social:crear`. |
| `404 Not Found` | Recurso inexistente | El incidente o el asistente social no existen. |
| `409 Conflict` | Conflicto operativo / elegibilidad | El incidente no está en estado `RESUELTO`, no registra `personas_afectadas > 0` ni `requiere_asistencia_social = true`, el asistente social ya no está `disponible`, o el incidente ya posee un evento en `EN_EVALUACION_FIBE` / `FINALIZADO`. |

---

## 2. Listar asistentes sociales disponibles (`HU-25` / `HU-31`)

- **Método y ruta:** `GET /api/personal?permiso=asistencia_social:asignable&estadoOperativo=disponible`
- **Consumido en `sgrai-web`:** `obtenerAsistentesSociales` (`src/services/asistentesSocialesService.ts`) y componente compartido `SelectorAsistenteSocialDisponible`.
- **Uso:** Poblar el selector del modal de derivación (`ModalDerivarAsistenciaSocial`) y del modal de asignación en panel social (`ModalAsignarAsistenteSocial`) únicamente con profesionales en estado `disponible`.

---

## 3. Eventos en tiempo real (Socket.io)

| Evento | Salas destino | Efecto en `sgrai-web` |
|---|---|---|
| `asistencia_social:creada` | `asistente_social`, `encargado`, `sala:encargados`, `centro_mando` | Actualiza la tarjeta del incidente en el Kanban (`Derivado FIBE`), recarga el detalle en `IncidenteDetalleDrawer`, actualiza la bitácora en `MisionDetalleModal`, agrega/actualiza el evento en `useEventosAsistenciaSocial` y muestra notificación Toast institucional deduplicada. |
| `asistencia_social:actualizada` | `asistente_social`, `encargado`, `sala:encargados`, `centro_mando` | Sincroniza cambios de estado (`ASIGNADO` → `EN_EVALUACION_FIBE` → `FINALIZADO` / `DESCARTADO`) en el panel y en el Centro de Mando. |

---

## 4. Endpoints complementarios (`HU-28` / `HU-31` / `HU-71`)

- `GET /api/eventos-atp/asistencia-social` — Listado paginado y filtrado de eventos de asistencia social.
- `POST /api/eventos-atp/asistencia-social` — Creación manual de evento de asistencia social (`HU-28`).
- `PATCH /api/eventos-atp/asistencia-social/{id}` — Asignación de asistente social a un evento `PENDIENTE` existente (`HU-31`).
- `PATCH /api/eventos-atp/asistencia-social/{id}/fibe` — Registro o actualización de la **Ficha Básica de Emergencia (FIBE)** (`HU-71`).

---

## 5. Registrar o actualizar Ficha FIBE (`HU-71`)

Registra o actualiza los datos oficiales recopilados en terreno de la Ficha Básica de Emergencia (FIBE) para un caso en estado `ASIGNADO` o `EN_EVALUACION_FIBE`, transicionando el expediente a `EN_EVALUACION_FIBE` y emitiendo `asistencia_social:actualizada` vía Socket.io.

- **Método y ruta:** `PATCH /api/eventos-atp/asistencia-social/{id}/fibe`
- **Permiso RBAC requerido:** `asistencia_social:fibe:gestionar` (y estar asignado al caso, o poseer rol `Administrador`).
- **Consumido en `sgrai-web`:** `registrarFichaFibe` (`src/services/asistenciaSocialService.ts`)

### Reglas de negocio y sincronización

| Campo | Regla |
|---|---|
| `folioFibe` | Obligatorio, alfanumérico con puntos y guiones (ej. `01.05.000001` o `FIBE-2026-0001`), sin espacios, máx. 50 caracteres. Único en expedientes no eliminados (`409 Conflict` si está duplicado). |
| `nivelDanoVivienda` | Catálogo oficial FIBE: `NO_AFECTADA`, `LEVE`, `MODERADO`, `MAYOR_NO_HABITABLE`, `DESTRUCCION_TOTAL`. Si se omite y se envía `datosFibe.apreciacionDano.afectacionVivienda`, se deriva automáticamente y alimenta el Informe ALFA 37G de SENAPRED. |
| `datosFibe` | Estructura JSONB completa alineada al formulario oficial FIBE: `encabezado` (nombre emergencia y fechas), `direccionHogar` (región, comuna, dirección, teléfonos, UTM WGS84 y zona Urbana/Rural), `composicionHogar` (integrantes con documento/RUT, nacionalidad `CH`/`EXT`, género, edad, estudia, trabaja, pérdida de trabajo, rubro, discapacidad, dependencia, parentesco, N° embarazadas, N° enfermos crónicos y observaciones), `necesidadesEspeciales` (cuidado especial, dependencias y hasta 3 necesidades básicas prioritarias), `informacionVivienda`, `apreciacionDano`, `redesParticipacion` y `firmas`. |
| `personasAfectadas` | Entero entre 1 y 5000. Si se omite y se envía `datosFibe.composicionHogar.integrantes`, se calcula automáticamente desde la cantidad de integrantes. |

### Respuestas HTTP

| Código | Significado |
|---|---|
| `200 OK` | Ficha FIBE registrada/actualizada exitosamente (`estado = EN_EVALUACION_FIBE`). |
| `400 Bad Request` | Datos inválidos según Zod o inconsistencia entre `personasAfectadas` y el desglose familiar. |
| `403 Forbidden` | Sin permiso `asistencia_social:fibe:gestionar` o caso asignado a otro profesional. |
| `404 Not Found` | Evento de asistencia social no encontrado. |
| `409 Conflict` | Folio FIBE duplicado en otro expediente activo o estado incompatible (debe estar en `ASIGNADO` o `EN_EVALUACION_FIBE`). |

---

## 6. Descarga de Ficha Básica de Emergencia (FIBE) en PDF

### `GET /api/eventos-atp/asistencia-social/{id}/fibe/pdf`

Genera y descarga en formato PDF oficial (A4 Horizontal, replicando la diagramación institucional de la Ficha Básica de Emergencia) el expediente FIBE previamente registrado.

- **Autenticación y RBAC:** `BearerAuth` + permiso `asistencia_social:leer`. Si el actor tiene rol `Asistente Social`, solo puede descargar expedientes asignados a su usuario (`403 Forbidden` en casos de terceros).
- **Nota de compatibilidad:** En `necesidadesEspeciales.necesidadesBasicasPrioritarias`, el campo `tipoPanales` admite `ADULTO`, `NINO` o `AMBOS`.

#### Cabeceras de Respuesta Exitosa (`200 OK`)

- `Content-Type: application/pdf`
- `Content-Disposition: attachment; filename="ficha-fibe-<folio>-<codigo>.pdf"`
- `Cache-Control: no-store`
- `X-Content-Type-Options: nosniff`

#### Códigos de Respuesta

| Código | Descripción |
|---|---|
| `200 OK` | Documento PDF oficial generado y descargado. |
| `400 Bad Request` | Identificador UUID inválido. |
| `401 Unauthorized` | Token ausente o inválido. |
| `403 Forbidden` | Sin permiso `asistencia_social:leer` o intento de descarga de caso asignado a otro Asistente Social. |
| `404 Not Found` | Evento de asistencia social no encontrado. |
| `409 Conflict` | El caso social aún no cuenta con una Ficha FIBE (`folioFibe`) registrada. |
