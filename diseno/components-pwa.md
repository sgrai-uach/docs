# Catálogo de Componentes UI — `sgrai-pwa`

Este documento describe los componentes visuales reutilizables construidos en `src/components/ui/`, `src/components/common/` y `src/components/terreno/` bajo TypeScript, React y CSS Modules *Mobile-First*.

---

## 1. `<Button />`

Componente principal para acciones táctiles de terreno con esquinas rectas (`--radius-none`), soporte para estados de carga (*spinners* sin solapamiento), iconos vectoriales y enlace tipo botón con Next.js `<Link>`.

### Props
| Prop | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `variant` | `'primary' \| 'secondary' \| 'teal' \| 'destructive' \| 'outline' \| 'ghost'` | `'primary'` | Jerarquía cromática institucional. |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Altura táctil (`sm: 38px`, `md: 48px`, `lg: 54px`). |
| `href` | `string` | `undefined` | Si está presente, renderiza un `<Link>`. |
| `fullWidth` | `boolean` | `false` | Ocupa el 100% del ancho del contenedor. |
| `loading` | `boolean` | `false` | Muestra spinner y bloquea eventos de clic. |
| `disabled` | `boolean` | `false` | Deshabilita el botón. |
| `icon` | `React.ReactNode` | `undefined` | Icono vectorial de `lucide-react`. |
| `iconPosition` | `'left' \| 'right'` | `'left'` | Posición del icono. |

---

## 2. `<Heading />`

Desacopla la etiqueta semántica HTML (`as`) de la escala tipográfica visual (`variant`), garantizando la jerarquía de accesibilidad sin comprometer el diseño.

### Props
| Prop | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `as` | `'h1' \| 'h2' \| 'h3' \| 'h4' \| 'h5' \| 'h6' \| 'p' \| 'span'` | Infiere de `variant` | Etiqueta semántica en el DOM. |
| `variant` | `'display' \| 'h1' \| 'h2' \| 'h3' \| 'h4' \| 'h5' \| 'subtitle'` | Infiere de `as` o `'h2'` | Estilo visual del encabezado. |
| `color` | `'teal-dark' \| 'teal' \| 'charcoal-dark' \| 'charcoal' \| 'white' \| 'inherit'` | `'teal-dark'` | Token de color institucional. |
| `align` | `'left' \| 'center' \| 'right'` | `'left'` | Alineación del texto. |
| `noMargin` | `boolean` | `false` | Remueve márgenes superior e inferior. |

---

## 3. `<Input />`, `<Select />` y `<Textarea />`

Controles de entrada planos con foco accesible teal de 2px, fuente de `16px` (`1rem`) para evitar auto-zoom en navegadores móviles, etiquetas asociadas por `id` y mensajes de error con soporte de `aria-invalid` y `role="alert"`.

---

## 4. `<ConnectionStatusBadge />`

Barra de conectividad persistente que informa al funcionario en terreno si su dispositivo se encuentra sincronizado con el servidor central, operando en modo offline o transmitiendo datos pendientes. Soporta exportación nombrada (`{ ConnectionStatusBadge }`) y por defecto.

### Props
| Prop | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `connected` | `boolean` | `true` | Estado de conectividad de red. |
| `pendingCount` | `number` | `0` | Cantidad de mutaciones en cola local de IndexedDB. |
| `status` | `'connected' \| 'offline' \| 'syncing'` | Infiere | Estado forzado opcional. |
| `onRetry` | `() => void` | `undefined` | Callback al pulsar el badge para reintentar sincronización manual. |

---

## 5. Componentes del Hub y Navegación de Terreno (`src/components/terreno/`)

### 5.1 `<TerrenoBottomNav />`
Barra de navegación inferior fija (`min-height: 56px`, ubicada en la *Thumb Zone* móvil) que adapta el patrón `AppSidebar` de `sgrai-web` para teléfonos en terreno.
- **Pestañas incluidas:**
  1. `Inicio` (`/`) — Hub Operativo de Terreno.
  2. `Misiones` / `Faenas` / `Historial` (`/patrulla/misiones` o `/cuadrilla/misiones` según el rol activo).
  3. `Perfil` (`/perfil`) — Identidad del operador, unidad asignada y cierre seguro de sesión.

### 5.2 `<TerrenoWelcomeBanner />`
Banner institucional de bienvenida en `/terreno` homologado con `GestionWelcomeBanner` de `sgrai-web`, mostrando exclusivamente el mensaje de bienvenida y el badge con el rol asignado.

### 5.3 `<TerrenoResumenOperativo />`
Panel de resumen con contadores operativos de misiones (*Pendientes*, *En Curso* y *Finalizadas*) y el bloque **Sincronización fuera de línea** con su botón **Sincronizar** (incluyendo `<UnidadInactivaBanner />` cuando `unidadActiva === false` para H82/H85).

### 5.4 `<TerrenoModulosGrid />`
Catálogo dinámico de módulos y funcionalidades habilitadas en terreno filtrado por el rol (`PATRULLA_VERIFICADORA` o `DELEGADO_CUADRILLA`) y permisos RBAC del usuario activo, sin anotaciones superiores en las tarjetas. En móvil renderiza tarjetas en 1 columna con botones de acción de `48px` a ancho completo (`100%`).

---

## 6. `<ToastProvider />` y `useToast`

Sistema universal de alertas flotantes montado en la raíz (`layout.tsx`). Soporta `dedupKey` opcional (ventana de deduplicación de 3 segundos) vía `useToastOptional()` para evitar duplicados en terreno al confirmar o sincronizar acciones. `ToastItem` muestra una barra de progreso plana (`3px`, `border-radius: 0px`) en el borde inferior que indica el tiempo restante antes de desaparecer y pausa la cuenta regresiva al interactuar (`hover`/`focus`).

---

## 7. Componentes Compartidos de Detalle de Misión (`src/components/misiones/MisionDetalleShared.tsx`)

Primitivas visuales homologadas bajo Flat UI (`border-radius: 0px`, `MisionDetailLayout.module.css`, iconografía `lucide-react`) compartidas entre **Patrulla Verificadora** (`/patrulla/misiones/[id]`) y **Delegado de Cuadrilla** (`/cuadrilla/misiones/[id]`):

- **`<MisionDetalleTopBar />`:** Barra superior (`#14505A`) con retorno a bandeja y `<ConnectionStatusBadge />`.
- **`<MisionDetalleHeaderCard />`:** Ficha superior con código de incidente, chip de prioridad, `<EstadoBadge />`, tipología formateada, ubicación con visor `<MapaModal />` y fecha operativa (`Despachada` / `Inicio de trayecto` / `Finalizada`).
- **`<MisionDespachoActionsCard />`:** Tarjeta de acciones operativas para misiones `DESPACHADA` que unifica el botón primario táctil de confirmación (`Aceptar Misión` en H36 o `Aceptar Asignación` en H40, `min-height: 56px`), alerta inline de error (`role="alert"`) y el botón secundario `Rechazar Misión` (H41/H69).
- **`<MisionEstadoActivoCard />`:** Tarjeta de estado activo (`En Trayecto / Evaluación` para patrulla o `Faena en Curso` para cuadrilla) con banner de sincronización pendiente/confirmada y grilla de los 3 estados canónicos (`Misión`, `Patrulla`/`Cuadrilla`, `Incidente`).
- **`<MisionNoEncontradaCard />` y `<MisionSoloLecturaNotice />`:** Estados de respaldo para misiones ausentes en caché o en modo solo lectura.
- **`<SolicitudApoyoCuadrillaCard />`:** Formulario táctil de solicitud de refuerzos en terreno (HU-44) que reutiliza `AlertaFeedbackReporte`, `BloqueFormularioReporte`, `ContadorCaracteresReporte`, `NotaInformativaReporte` y `ResumenReporteTerreno` de `ReporteTerrenoBase.tsx`. Incluye casilla destacada `Requiere apoyo adicional`, panel condicional animado con checkbox `Requiere cuadrilla adicional` (`requiereCuadrillaAdicional`) y campo `Detalle de apoyo requerido` ($\ge 5$ caracteres), suscripción a `sgrai:sync-error` e historial de solicitudes sincronizadas o pendientes en cola offline.

---

## 8. Componentes de Prevención Territorial (HU-33)

- **`PrevencionMisionCard` (`src/components/misiones/PrevencionMisionCard.tsx`):** Reutiliza `BloqueFormularioReporte`, `CampoResumenReporte`, `NotaInformativaReporte`, `Chip` y `Button` bajo diseño plano (`border-radius: 0px`) e iconos `lucide-react` (`ShieldCheck`, `Package`, `Wrench`, `Map`). Presenta el evento preventivo, punto crítico monitoreado, acceso directo al mapa y listado de activos individuales e insumos a granel vinculados a `mision_id`.
- **Indicadores en Cabeceras y Alertas:** `MisionAsignadaBanner`, `MisionCard`, `MisionDetalleHeaderCard` (`MisionDetalleShared.tsx`), `TerrenoSiguienteMision` y `/perfil` muestran las insignias semánticas `Prevención territorial`, `Prevención` y `En prevención` cuando corresponde.

---

## 9. Ventana Modal Estándar (`<Modal />`) y Primitivas de Diálogo

Ubicado en `src/components/common/modal/`, provee la base única *Mobile-First* para todos los modales de terreno (`ConfirmModal`, `RechazoMisionModal`, `MapaModal`), bajo Flat UI (`border-radius: 0px`, `box-shadow: none`, **sin `backdrop-filter`**):
- **Cabecera institucional:** Fondo `#1F4552`, borde inferior `3px` (`institutional`: `--color-sage`, `danger`: `--color-danger`, `warning`: `--color-warning`), fila de título con `min-height: 44px` para centrado vertical exacto con el botón de cierre táctil (`44px` estándar / `48px` en `fullscreen`), subtítulo y `headerBadges` debajo del título. Animación de entrada estándar (`fadeIn` 150ms en backdrop / `modalEnter` 200ms en diálogo).
- **Tamaños (`size`):** `sm` (`420px`), `md` (`520px`), `fullscreen` (`100vw × 100dvh` con `bodyPadding="none"` para visor cartográfico).
- **Primitivas internas:** `<ModalSectionCard />`, `<ModalAlertBox />` (`info | warning | danger`) y `<ModalFooterActions />` (2 columnas en `>= 440px`, apilado `column-reverse` en `< 440px`).

---

## 10. Estándar `<Chip />` en Terreno (Sincronizado 1:1 con `sgrai-web`)

- **Tamaños homogéneos y ajuste de ancho:** `sm` (`min-height: 20px`) y `md` (`min-height: 26px`), con `width: fit-content` para que el chip (como el rol en `/perfil`) se ajuste siempre a su contenido y nunca ocupe el 100% del banner. En recuadros de estado activo (como `Misión activa` junto a `GPS activo` / `Sin señal GPS`), todos los chips comparten `size="md"` (`26px`) para mantener alineación y proporción idénticas.
- **Ergonomía táctil sin deformación (`touchTarget`):** Cuando un chip es interactivo (`onClick`, ej. `TelemetryStatusBadge` en `ERROR_GPS` o `SIN_PERMISO`), `touchTarget` expande su área pulsable a $\ge 48\text{px}$ mediante pseudo-elemento transparente (`::after`) sin alterar su altura visual de `26px`.
- **Protección de íconos y multilínea (`multiline`):** Los íconos SVG cuentan con `flex-shrink: 0` en contenedor y SVG para no encogerse cuando el texto envuelve en 2+ líneas (ej. chip de rol/unidad en `TerrenoWelcomeBanner` y `/perfil`). Soporta `dot`, `dotPulse` y variantes `sage` e `inverse`.

---

## 11. Primitivas y Componentes Comunes Adicionales (`ui/`, `common/`, `terreno/`)

| Categoría | Componentes | Ubicación | Propósito |
|---|---|---|---|
| **Identidad y Estructura** | `MunicipalBrand`, `SectionHeader`, `EmptyState` | `src/components/common/` | Logotipo oficial 2021 (`/terreno/branding/...`), cabeceras de sección unificadas y estados vacíos mobile-first (botones `fullWidth` ≥ 48px). |
| **Primitivas UI** | `Chip` (+ `chipVariants.ts`), `SeccionDesplegable`, `ToastItem` | `src/components/ui/` | Chips sincronizados 1:1 con `sgrai-web` (`0px`) y acordeones táctiles planos. |
| **Modales y Estado de Unidad** | `Modal` (+ primitivas), `ConfirmModal`, `ConfirmacionResumen`, `SinUnidadBanner`, `UnidadEstadoBanner` | `src/components/common/` | Diálogos planos unificados, confirmación de acciones críticas y banners persistentes de unidad inactiva/sin asignar. |
| **Terreno y Telemetría** | `TelemetryStatusBadge`, `TerrenoMisionesPendientes`, `TerrenoMisionesSeccion`, `TerrenoSyncCompactCard` | `src/components/terreno/` | Indicador GPS, bloques de bandejas en el hub y tarjeta compacta de sincronización offline. |
