# Manual de Usuario: Registro de Ficha Básica de Emergencia (FIBE)

**Código Historia de Usuario:** HU-71  
**Módulo:** Asistencia Social — DGRD (`/gestion/asistente-social`)  
**Roles Permitidos:** Asistente Social, Administrador (usuarios con el permiso `asistencia_social:fibe:gestionar`)  
**Versión:** 2.0.0 (SGRAI v0.10.0)

---

## 1. Objetivo de la Funcionalidad

Permitir al **Asistente Social** de la Dirección de Gestión de Riesgos de Desastres (DGRD) ingresar o actualizar la información oficial recopilada en terreno de la **Ficha Básica de Emergencia (FIBE)** para un caso social asignado, formalizando la evaluación de vulnerabilidad de las familias damnificadas y registrando el número de folio oficial único en el expediente municipal.

---

## 2. Requisitos Previos

* Contar con sesión iniciada con un perfil que posea el permiso **`asistencia_social:fibe:gestionar`** (Asistente Social o Administrador).
* El caso social debe encontrarse en estado **`ASIGNADO`** (para registro inicial) o **`EN_EVALUACION_FIBE`** (para edición o corrección antes del cierre).

---

## 3. Flujo Paso a Paso para el Registro de la Ficha FIBE

### Paso 1: Ingresar a la Consola de Asistencia Social
1. En la barra de navegación lateral, ingresar a **Asistencia Social** (`/gestion/asistente-social`).
2. La bandeja muestra por defecto **Todos** los estados. Puede filtrar por estado **`ASIGNADO`** o **`EN_EVALUACION_FIBE`**, por cuadrante territorial, prioridad o búsqueda de texto.

### Paso 2: Abrir el Formulario de Ficha FIBE
1. Ubicar el caso social correspondiente en la tabla.
2. En la columna **Acciones**, presionar el botón:
   * **`Registrar Ficha FIBE`** cuando el caso está en estado `ASIGNADO`.
   * **`Editar Ficha FIBE`** cuando el caso ya se encuentra en estado `EN_EVALUACION_FIBE` y requiere actualización.

![Bandeja de Asistencia Social con acciones FIBE](./assets/H71-registro-ficha-fibe/01-bandeja-asistencia-social-boton-fibe.png)

### Paso 3: Completar los Datos Oficiales de Terreno (Formulario FIBE completo)
El modal organiza los campos oficiales de la Ficha Básica de Emergencia (FIBE) en **5 pestañas secuenciales** con precarga automática desde el expediente (Región de Los Ríos, Valdivia, dirección, coordenadas UTM WGS84, contacto preliminar y datos del encuestador en sesión):

1. **1. Cabecera y Dirección:**
   * **Folio oficial de Ficha FIBE (Obligatorio):** Código oficial (ej. `01.05.000001` o `FIBE-2026-0001`). Acepta letras, números, puntos y guiones (sin espacios, máx. 50 caracteres).
   * **Encabezado:** Nombre de Emergencia, Fecha Evento, Fecha Encuestaje y Fecha Digitación.
   * **1. Dirección del Hogar:** Región\*, Comuna\*, Ciudad/Localidad\*, Población/Sector/Villa, Unidad Vecinal, Avenida/Calle/Camino/Pasaje\*, Número\*, Departamento, Block, Teléfono #1, Teléfono #2, Localización UTM WGS84 (`Huso`, `Este`, `Norte` con cálculo automático desde el mapa) y Zona\* (`Urbana` / `Rural`).
2. **2. Composición del Hogar:**
   * Nómina numerada de integrantes (N° 1 fijo como `Jefatura hogar`): C.I./Documento de Identidad\* (valida RUT Módulo 11 si es nacionalidad `CH`), Nombre(s)\*, Primer Apellido\*, Segundo Apellido\*, Nacionalidad\* (`CH`/`EXT`), Género\* (`F`/`M`/`Otro`), Edad\*, indicadores individuales explícitos (`Sí`/`No` para `Estudia*`, `Trabaja*`, `Pérdida de Trabajo*`, `Discapacidad*`, `Dependencia*`), Rubro\* y Parentesco\*.
   * Totales de **N° Embarazadas\***, **N° Enfermos crónicos\*** y **Observaciones sociales** (máx. 2000 caracteres).
3. **3. Necesidades Especiales:**
   * **Cuidado especial** (`Atención de salud general`, `Apoyo en salud mental`, `Ayuda técnica por discapacidad`, `Otro`, o `No se requiere cuidado`) con casilla de activación y cantidad `N°` (desmarca automáticamente `No se requiere cuidado` al ingresar cantidad > 0).
   * **Dependencias** (`Electro`, `Oxígeno`, `Insulina`, `Otro`, o `No se presenta dependencia`) con casilla de activación y cantidad `N°`.
   * **Priorización de hasta 3 necesidades básicas** (`1°`, `2°`, `3°`): casilla de selección por necesidad + selector de orden con intercambio automático de prioridades sin perder selecciones previas; en `Pañales` permite marcar `Adulto`, `Niño` o ambos.
4. **4. Vivienda y Daño:**
   * **4. Información de la Vivienda:** Tipo de vivienda\*, Seguro de hogar\*, Más de una vivienda en el sitio\*, Ocupación del sitio\*, Pérdida de servicios\* (`Agua Potable`, `Electricidad`, `Alcantarillado`, `Gas`) y dónde duerme el grupo familiar actualmente\*.
   * **5. Apreciación de Daño (Uso exclusivo del Encuestador):** Afectación de enseres\* (1–4), Afectación de la vivienda\* (1–5: `No afectada`, `Poco afectada`, `Medianamente afectada`, `Muy afectada`, `Destruida`), Daño significativo\* (`Sí`/`No`) y Habitabilidad\* (`Sí`/`No`).
5. **5. Redes y Firmas:**
   * **6. Redes y Participación:** Posibilidad de recibir ayuda en el corto plazo, tipos de ayuda y participación en organizaciones durante los últimos 3 meses.
   * **Declaración Jurada y Firmas:** RUT\*, Nombre Completo\*, Correo Electrónico y confirmación de declaración jurada del Encuestado/a; RUT\*, Nombre Completo\* y confirmación de firma del Encuestador/a.

![Modal Registrar Ficha FIBE](./assets/H71-registro-ficha-fibe/02-modal-registrar-ficha-fibe.png)

### Paso 4: Guardar, Verificar la Transición y Descargar PDF Oficial
1. Presionar **`Guardar Ficha FIBE`** (o **`Actualizar Ficha FIBE`** en modo edición).
2. Al confirmarse el guardado (`200 OK`):
   * El caso transiciona automáticamente al estado **`EN_EVALUACION_FIBE`**.
   * El folio oficial queda visible en la columna **Estado** y en el modal **`Ver Detalle`** del expediente.
   * La actualización se sincroniza en tiempo real con el resto de usuarios conectados mediante Socket.io (`asistencia_social:actualizada`).
3. **Descarga en formato PDF:** Una vez guardada la ficha (con `folioFibe` registrado), el PDF oficial de la Ficha FIBE (diagramado según el formulario oficial en A4 Horizontal) puede descargarse desde:
   * El botón **`Descargar FIBE (PDF)`** en el banner de confirmación posterior al guardado.
   * El botón **`PDF FIBE`** en la columna de acciones de la tabla.
   * El botón **`Descargar Ficha FIBE (PDF)`** en el modal **`Ver Detalle`** o **`Descargar PDF`** dentro del modal de edición.

![Caso actualizado a En Evaluación FIBE](./assets/H71-registro-ficha-fibe/03-caso-en-evaluacion-fibe.png)

![Detalle de Ficha FIBE en el expediente](./assets/H71-registro-ficha-fibe/04-detalle-expediente-fibe.png)

---

## 4. Casos Especiales y Mensajes de Error

| Situación / Código HTTP | Mensaje / Comportamiento en UI | Acción Correctiva |
|---|---|---|
| **Folio vacío o con caracteres inválidos (`400`)** | Error inline bajo el campo folio indicando formato alfanumérico y guiones sin espacios. | Corregir el folio (ej. `FIBE-2026-0001`) y volver a guardar. |
| **Folio FIBE duplicado (`409 Conflict`)** | Alerta junto al campo folio indicando que el folio ya está registrado en otro expediente activo. | Verificar el número de folio físico oficial para evitar duplicidad en la DGRD. |
| **Estado incompatible (`409 Conflict`)** | El botón de registro no se muestra en estados `PENDIENTE`, `FINALIZADO` o `DESCARTADO`; si ocurre vía API, se notifica el conflicto. | Solicitar la asignación previa del caso (estado `ASIGNADO`) antes de registrar la Ficha FIBE. |
| **Sin permiso (`403 Forbidden`)** | El botón de acción permanece oculto en la tabla y el endpoint rechaza la operación. | Verificar con el Administrador que el perfil cuente con `asistencia_social:fibe:gestionar`. |

![Error de folio FIBE duplicado](./assets/H71-registro-ficha-fibe/05-error-folio-duplicado.png)

---

## 5. Relación con Otros Componentes del Sistema

* **`sgrai-api`:** Consume `PATCH /api/eventos-atp/asistencia-social/{id}/fibe` (registro/actualización con unicidad de `folio_fibe`, auditoría y Socket.io `asistencia_social:actualizada`) y `GET /api/eventos-atp/asistencia-social/{id}/fibe/pdf` (exportación oficial en PDF).
* **Flujos previos relacionados:** [H28 — Creación de Eventos de Asistencia Social](./H28-crear-evento-asistencia-social.md) y [H26 — Listado de Asistentes Sociales](./H26-listado-asistentes-sociales.md).
