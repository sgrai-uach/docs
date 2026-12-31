# Catálogo de Componentes — Design System SGRAI

Este catálogo documenta los componentes base de presentación en `src/components/ui/`, construidos con React, TypeScript y CSS Puro (CSS Modules).

---

## 1. `<Heading />`

El componente `<Heading />` resuelve la inconsistencia tipográfica permitiendo desacoplar la **etiqueta HTML semántica** (`as`) del **tamaño visual** (`variant`).

### 1.1 Props
| Prop | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `as` | `'h1' \| 'h2' \| 'h3' \| 'h4' \| 'h5' \| 'h6' \| 'p' \| 'span'` | Infiere de `variant` | Etiqueta semántica en el DOM. |
| `variant` | `'display' \| 'h1' \| 'h2' \| 'h3' \| 'h4' \| 'h5' \| 'subtitle'` | Infiere de `as` o `'h2'` | Estilo visual del encabezado. |
| `color` | `'teal-dark' \| 'teal' \| 'charcoal-dark' \| 'charcoal' \| 'white' \| 'inherit'` | `'teal-dark'` | Token de color a aplicar. |
| `align` | `'left' \| 'center' \| 'right'` | `'left'` | Alineación del texto. |
| `noMargin` | `boolean` | `false` | Elimina márgenes superior e inferior. |

### 1.2 Ejemplos de Uso
```tsx
import Heading from '@/components/ui/Heading';

// Título de vista principal (SEO h1)
<Heading as="h1" variant="h1" color="teal-dark">
  Inventario Logístico de Recursos
</Heading>

// Título de tarjeta (semántica h3 con apariencia h3)
<Heading as="h3" variant="h3" color="charcoal-dark" noMargin>
  Camión Aljibe 10.000L
</Heading>

// Encabezado en cabecera oscura
<Heading as="h2" variant="h2" color="white" noMargin>
  Módulo de Auditoría y Roles
</Heading>
```

---

## 2. `<Button />`

El componente `<Button />` estandariza todas las acciones y enlaces de tipo botón del sistema, garantizando esquinas rectas (`borderRadius: 0`), estados interactivos completos (`:hover`, `:focus-visible`, `:active`, `:disabled`), spinners de carga y accesibilidad.

### 2.1 Props
| Prop | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `variant` | `'primary' \| 'secondary' \| 'teal' \| 'destructive' \| 'outline' \| 'ghost'` | `'primary'` | Estilo cromático según jerarquía institucional. |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Altura y padding del botón (`sm: 32px`, `md: 40px`, `lg: 48px`). |
| `href` | `string` | `undefined` | Si está presente, renderiza un `<Link>` de Next.js. |
| `fullWidth` | `boolean` | `false` | Ancho del 100% del contenedor. |
| `loading` | `boolean` | `false` | Muestra spinner y desactiva clics (`aria-busy="true"`). |
| `disabled` | `boolean` | `false` | Deshabilita el botón visual y funcionalmente. |
| `icon` | `React.ReactNode` | `undefined` | Ícono opcional. |
| `iconPosition` | `'left' \| 'right'` | `'left'` | Posición del ícono respecto al texto. |

### 2.2 Guía de Variantes
- **`primary` (`--color-accent-mint`):** Acción principal de éxito, creación, confirmación de formulario o CTA destacado ("Guardar Recurso", "Ingresar Aviso").
- **`secondary` (`--color-charcoal`):** Acciones secundarias o de navegación ("Cancelar", "Cerrar Detalle", accesos utilitarios).
- **`teal` (`--color-primary-teal`):** Acciones intermedias institucionales ("Simular como Administrador", "Ver Permisos").
- **`destructive` (`--color-danger`):** Acciones irreversibles o críticas ("Eliminar Recurso", "Confirmar Descarte de Aviso").
- **`outline`:** Botones neutros con borde ("Limpiar Filtros", "Ver Ficha").
- **`ghost`:** Botones transparentes ("&times;" cerrar modal o enlaces utilitarios).

### 2.3 Ejemplos de Uso
```tsx
import Button from '@/components/ui/Button';

// Acción principal con estado de carga
<Button
  type="submit"
  variant="primary"
  size="md"
  loading={isSubmitting}
>
  Guardar Recurso
</Button>

// Enlace estilo botón a otra página
<Button
  href="/admin/recursos/nuevo"
  variant="primary"
  size="md"
>
  + Registrar Nuevo Recurso
</Button>

// Botón destructivo
<Button
  type="button"
  variant="destructive"
  size="md"
  onClick={handleDescartar}
>
  Confirmar Descarte de Aviso
</Button>
```

---

## 3. Layout Institucional (`<AppShell />`, `<AppSidebar />`, `<AppHeader />`, `<AppFooter />`)

Ubicado en `src/components/layout/`, provee la estructura envolvente unificada para todas las vistas internas de la plataforma web SGRAI.

### 3.1 Arquitectura del Shell
- **`<AppShell />`:** Maneja el estado contraído/expandido de la barra lateral, renderiza `<AppHeader />`, `<AppSidebar />`, el contenedor principal de ancho acotado (`--container-max-width: 1400px`) y `<AppFooter />`.
- **`<AppSidebar />`:** Menú lateral institucional (`#24252A`) con logotipo municipal blanco (`<MunicipalBrand />`) en cabecera, estructurado por grupos funcionales (*Operaciones*, *Estratégico*, *Administración*). Soporta colapsado compacto (`64px` a `240px`) y botón de salida al portal principal.
- **`<AppHeader />`:** Franja superior limpia (`--color-primary-teal-dark: #1F4552` con borde inferior `#A0D0AD`), título dinámico del módulo activo (`getSectionTitle()`) y, a la derecha, los controles utilitarios estandarizados (`<NotificacionesBellWidget />` y `<UiScaleWidget />`) junto a `<HeaderUserWidget />`.
- **`<MunicipalHeader />` y `<AuthHeader />`:** Cabeceras limpias para portal ciudadano y rutas `(auth)` respectivamente, incorporando `<MunicipalBrand />` con bajada DGRD (Forma 2, pág. 7 del Manual 2021). En móvil (`<= 640px`), `<MunicipalHeader />` oculta la franja superior verde salvia (trasladando noticias y redes al footer) y compacta logo, título y botón de emergencias en una sola fila (~58px).
- **`<AppFooter />`:** Pie institucional plano (`#24252A`) con tres variantes: `internal` (barra tipográfica compacta de `42px` en `AppShell`, sin imágenes diminutas), `citizen` (footer estructurado con `logo-slogan-blanco.png` legible a `68px` escritorio / `54px` móvil, emergencias, noticias, sitio oficial y redes sociales, sin mencionar `SGRAI`) y `public` (misma estructura para portada `/` y autenticación, incluyendo referencia `SGRAI`).

### 3.2 Ejemplo de Uso en Layouts de Ruta
```tsx
// src/app/(admin)/layout.tsx
import { AppShell } from '@/components/layout/AppShell';

export default function AdminLayout({ children }: { children: React.ReactNode }) {
  return <AppShell>{children}</AppShell>;
}
```

---

## 4. Notificaciones Flotantes (`ToastProvider` y `useToast`)

Ubicado en `src/components/ui/Toast.tsx` (junto a `ToastItem.tsx`), provee un sistema universal de alertas flotantes (toasts) montado en la raíz de la aplicación (`src/app/layout.tsx`).

- **Sincronización con Centro de Notificaciones (`<NotificacionesBellWidget />`):** Cuando existe una sesión autenticada, toda notificación mostrada mediante `showToast` / `showSuccess` / `showError` / `showWarning` / `showInfo` se persiste automáticamente en `notificacion_operativa` vía `POST /api/notificaciones` (salvo que se indique `persistirEnCentro: false`) y actualiza en vivo la campanita de `AppHeader`. Asimismo, las notificaciones originadas en backend que llegan por Socket.IO (`notificacion:nueva` con `origen !== 'TOAST_WEB'`) se muestran en pantalla como toast flotante sin duplicar su registro.
- **Indicador de desaparición (`ToastItem`):** Incorpora una barra de progreso plana (`3px`, `border-radius: 0px`) en el borde inferior con color semántico según severidad (`success`, `error`, `warning`, `info`) que disminuye linealmente según `durationMs` y se pausa al posicionar el puntero (`hover`) o enfocar con teclado (`focus`).

### 4.1 Métodos Disponibles
```tsx
const { showSuccess, showError, showWarning, showInfo } = useToast();
```

### 4.2 Ejemplo de Uso
```tsx
import { useToast } from '@/components/ui/Toast';

export default function MiComponente() {
  const { showError, showSuccess } = useToast();

  const handleGuardar = async () => {
    try {
      await apiCall();
      showSuccess('Datos guardados exitosamente');
    } catch (err) {
      showError('Error al conectar con el servidor central');
    }
  };
}
```

---

## 5. `<BarraFiltrosSupervisor />` (H51)

Componente modular de cabecera para las vistas del módulo de Supervisión (`src/components/supervisor/BarraFiltrosSupervisor.tsx`), construido sobre `FilterBar`, `FilterSearchInput`, `FilterSelect`, `ActiveFilterChips`, `<Button />`, CSS Modules (`BarraFiltrosSupervisor.module.css`) y tokens institucionales (`--radius-none: 0px`, `--color-primary-teal`, `--color-danger`).

### 5.1 Props Principales
| Prop | Tipo | Descripción |
|---|---|---|
| `vista` | `'dashboard' \| 'incidentes' \| 'misiones' \| 'mapa'` | Identifica la vista actual para persistencia de colapso e IDs accesibles. |
| `filtros` | `FiltrosSupervisorState` | Estado actual de los 6 criterios homogéneos. |
| `onCambioFiltro` | `(campo, valor) => void` | Callback invocado al modificar cualquier criterio. |
| `onLimpiarFiltros` | `() => void` | Restablece todos los filtros y parámetros de la URL en un clic. |
| `opcionesEstado` | `readonly OpcionEstadoSupervisor[]` | Opciones de estado según la entidad de la vista (opcional). |
| `errorRangoFechas` | `string \| null` | Muestra alerta accesible (`role="alert"`) y marca los inputs de fecha con `aria-invalid`. |
| `filtrosAdicionales` | `React.ReactNode` | Slot opcional para controles propios de la vista (ej. `tipoMision`, `prioridad`). |
| `chipsAdicionales` | `ActiveChipItem[]` | Chips activos para filtros adicionales de la vista. |

### 5.2 Reglas de UI y Accesibilidad
- **Cero emojis:** Utiliza exclusivamente íconos vectoriales de `lucide-react` (`Calendar`, `FilterX`, `RotateCw`, `AlertCircle`).
- **Botón visible "Limpiar Filtros":** Ubicado en la cabecera de la barra; se habilita cuando existe al menos un filtro estándar o adicional activo.
- **Estado vacío consistente:** Cuando la combinación de filtros no arroja resultados, las vistas deben desplegar `<EmptyState />` con acción directa hacia `onLimpiarFiltros`.

---

## 6. Mapa Cartográfico Compartido (`<MapaOperativoMando />` / `<MapaCentroMando />`)

Ubicado en `src/components/mando/MapaOperativoMando.tsx` (junto con `MapaOperativoMandoInner.tsx`, `mapaCapasHelpers.ts`, `mapaTelemetriaHelpers.ts` y `MapaOperativoMando.module.css`), encapsula la integración con Leaflet + OpenStreetMap respetando los tokens municipales (esquinas rectas `0px`, `lucide-react` exclusivo, popups con CSS Modules y sanitización XSS `escapeHtml`).

### 6.1 Props principales

| Prop | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `readOnly` | `boolean` | `false` | Bloquea y oculta cualquier acción táctica, creación de eventos o despacho en barra y popups. |
| `modoIntegral` | `boolean` | `false` | Habilita las 5 capas integrales (Incidentes, Puntos Críticos, Recursos, Unidades, Límites de Cuadrantes), leyenda, filtro por cuadrante y botón **Centrar en Valdivia** (`-39.8142, -73.2459`). |
| `incidentes` | `(IncidenteResumen \| IncidenteMapaItem)[]` | `[]` | Capa 1 de incidentes georreferenciados. |
| `puntosCriticos` | `PuntoCriticoMapaItem[]` | `[]` | Capa 2 de puntos críticos activos con simbología por `prioridad`. |
| `recursos` | `RecursoMapaItem[]` | `[]` | Capa 3 de recursos individuales disponibles/operativos en base. |
| `limitesCuadrantes` | `CuadranteLimiteItem[]` | `[]` | Capa 5 de límites GeoJSON (maneja `geometry: null` sin fallar). |
| `unidadesTerrenoExternas` | `PosicionUnidadActivaDTO[]` | `undefined` | Capa 4 provista externamente (distingue `senalActiva: true` vs `false`). Si se omite, consume `useMapaTelemetria`. |
| `truncadoPorCapa` | `TruncamientoPorCapa` | `undefined` | Despliega aviso no intrusivo cuando una capa supera el tope de `2000` elementos (`meta.truncado`). |
| `cargandoCapas` | `boolean` | `false` | Muestra overlay de carga cartográfica sin destruir el estado del mapa. |

### 6.2 Ejemplo de Uso en Solo Lectura (HU-49)

```tsx
import MapaOperativoMando from '@/components/mando/MapaOperativoMando';

<MapaOperativoMando
  readOnly
  modoIntegral
  telemetriaHabilitada
  incidentes={incidentes}
  puntosCriticos={puntosCriticos}
  recursos={recursos}
  limitesCuadrantes={limitesCuadrantes}
  unidadesTerrenoExternas={unidadesTerreno}
  estadoConexionExterna={estadoConexion}
  cargandoCapas={cargandoInicial}
  truncadoPorCapa={truncadoPorCapa}
  height="620px"
/>
```

---

## 7. Historial de Misiones Finalizadas (H24)

Ubicado en `src/components/mando/historial/`, compone la pestaña **Historial / Misiones Finalizadas** del Centro de Mando:

- **`HistorialMisionesView`:** orquesta el hook `useHistorialMisiones`, la cabecera, el estado vacío/error, la tabla y la paginación.
- **`HistorialMisionesFiltros`:** búsqueda textual, tipo de misión y rango de fecha de cierre (`fechaDesde` / `fechaHasta`) usando los componentes estandarizados `FilterBar`, `FilterSearchInput` y `FilterSelect`.
- **`HistorialMisionesTabla`:** muestra código, tipo, incidente, unidad ejecutora, fechas de inicio/cierre y funcionario evaluador, con acción **Ver informe**.
- **`HistorialMisiones.module.css`:** estilos planos, esquinas rectas, tokens institucionales y comportamiento responsive.

El detalle reutiliza `MisionDetalleModal` y `MisionReportesSection`. Cuando el informe final constata damnificados, `requiereApoyoAdicional` o FIBE, `MisionDetalleModal` muestra el banner `bannerAlertaSocial` con acceso directo al drawer del incidente para ejecutar la derivación H25. La galería `MisionEvidenciasGallery` conserva el visor Lightbox para imágenes, videos y PDFs.

---

## 8. Barra Lateral Derecha de Detalle (`<DetailDrawer />`)

Ubicada en `src/components/common/drawer/`, provee el contenedor lateral derecho unificado para inspeccionar incidentes (Mando y Supervisión), cuadrillas, patrullas verificadoras y unidades en terreno, respetando la identidad visual municipal (Manual de Marca 2021, Flat UI `0px` sin sombras).

### 8.1 Anatomía de 4 Zonas Fijas y Primitivas
- **Cabecera fija (`Header`):** Fondo `--color-primary-teal-dark` (`#1F4552`), borde inferior `3px solid var(--color-sage)` (`#A0D0AD`), fila de título con `min-height: 32px` y centrado vertical respecto al botón de cierre, eyebrow institucional, `<Heading as="h2" variant="h3" color="white" />`, subtítulo contextual (`0.8125rem`), chips de estado estandarizados (`size="sm"`) **debajo** del título/subtítulo, metadatos (`headerMeta`) y **un único botón de cierre (`X`)** en la esquina superior derecha. Todos los drawers de `sgrai-web` (10/10) utilizan `<DetailDrawer />`.
- **Pestañas compactas (`tabs`):** Slot opcional fijo conectado directamente bajo la cabecera para `<PageTabs variant="compact" />` (sin banners flotantes intermedios). En detalle de incidente organiza el contenido en 4 vistas (`Resumen`, `Operación`, `Historial`, `Vinculaciones`).
- **Cuerpo scrollable único (`body`):** Fondo `--color-bg-light` (`#ECEFF3`) compuesto por tarjetas blancas `<DetailSectionCard />` (incluyendo estado operativo, acuse/lectura y misiones activas), avisos de estado autocontenidos `<DetailAlertBanner />` y `<TrazabilidadLecturaBox variante="drawer" />` renderizados directamente dentro de `body` (sin envolverse en `<DetailSectionCard />` para evitar doble recuadro y doble franja lateral), grillas `<DetailKeyValueGrid />`, tablas compactas (`StandardTable.module.css` con `.tableWrapper` + `.table` + `.tableCompact`) y `<DetailAuditMeta />`.
- **Pie fijo estructurado (`footerNotice`, `footerNote`, `footerActions`):** Solo se renderiza cuando existen avisos contextuales, notas o acciones/derivaciones (`size="sm"`), **sin botón de cerrar duplicado**.

### 8.2 Tamaños y Variantes Estándar
| Tamaño | Ancho máximo | Uso estándar |
|---|---|---|
| `size="md"` | `600px` | `CuadrillaDetalleDrawer`, `PatrullaDetalleDrawer`, `UnidadTerrenoDrawer` |
| `size="lg"` | `680px` | `IncidenteDetalleDrawer`, `SupervisorIncidenteDrawer` |

---

## 9. Ventana Modal Estándar (`<Modal />`)

Ubicado en `src/components/common/modal/` (re-exportado por `@/components/common/Modal` para retrocompatibilidad), unifica todos los diálogos del sistema bajo Flat UI institucional (`border-radius: 0px`, `box-shadow: none`, **sin `backdrop-filter: blur(...)`**).

### 9.1 Anatomía y Tonos
- **Backdrop (`--z-modal-backdrop: 2000`):** Superposición plana `rgba(36, 37, 42, 0.55)` sin difuminado.
- **Cabecera fija:** Fondo `--color-primary-teal-dark` (`#1F4552`), fila de título (`min-height: 32px`, centrado vertical automático incluso sin subtítulo ni chips) con ícono opcional, eyebrow y `<Heading as="h3" variant="h3" color="white" />`; debajo de ella se renderizan `subtitle` (`0.8125rem`), `headerBadges` (exclusivamente `size="sm"`, incluyendo `ConnectionStatusBadge size="sm"`) y `headerMeta`; botón de cierre único (`<X size={18} />`). Borde inferior de `3px` según `tone`: `institutional` (`--color-sage`), `danger` (`--color-danger`), `warning` (`--color-warning`).
- **Cuerpo scrollable único:** `bodySurface="white"` (formularios/confirmaciones) o `bodySurface="light"` (`#ECEFF3`, fichas multi-sección con tarjetas blancas `<ModalSectionCard />` y `<ModalKeyValueGrid />`), sin hex legacy (uso estricto de `tokens.css`), con soporte nativo para `loading`, `error` (+ `onRetry`) y `forbidden` (403), además de `onSubmit` para envolver cuerpo y pie en un `<form>` único manteniendo el scroll independiente.
- **Pie fijo estructurado:** `footerNotice`, `footerNote` y `footerActions` alineados a la derecha.
- **Tamaños estándar (`size`):** `sm` (`460px`), `md` (`560px`), `lg` (`760px`), `xl` (`980px`), `2xl` (`1100px`).

### 9.2 Primitivas Internas Reutilizables
- `<ModalSectionCard />`: Tarjeta blanca plana con cabecera opcional, ícono, contador y borde lateral de acento (`none | teal | warning | danger | success`).
- `<ModalSummaryBox />`: Bloque resumen de entidad (`#ECEFF3`, borde izquierdo teal de `4px`) con título, chips y contenido.
- `<ModalAlertBox />`: Caja de alerta semántica (`info | success | warning | danger | neutral`) para bloqueos `409`, rechazos, advertencias operativas y notas SENAPRED.
- `<ModalKeyValueGrid />`: Grilla responsiva de `1`, `2` o `'auto'` columnas para metadatos clave-valor.
- `<ModalFooterActions />`: Contenedor alineado para botones de acción del pie.

---

## 10. Estándar `<Chip />` (Sincronizado 1:1 con `sgrai-pwa`)

Ubicado en `src/components/ui/Chip.tsx` y `src/lib/utils/chipVariants.ts`:
- **Tamaños homogéneos y ajuste de ancho:** `sm` (`min-height: 20px`) y `md` (`min-height: 26px`), con `width: fit-content` para evitar que el chip se estire al 100% dentro de contenedores flex columna. En grupos horizontales de chips (ej. cabeceras o tarjetas de estado), todos los chips hermanos deben compartir el mismo `size` (`sm` en cabeceras de modal/drawer).
- **Variantes:** `neutral`, `info`, `success`, `warning`, `danger`, `teal`, `solid-teal`, `sage` (fondos claros `#A0D0AD` con texto `#24252A` sobre cabeceras oscuras) e `inverse` (etiquetas translúcidas sobre cabeceras `#1F4552`).
- **Íconos, puntos y multilínea:** Los íconos (`icon`) están protegidos con `flex-shrink: 0` tanto en el contenedor como en el SVG interno para impedir que se encojan si el texto envuelve (`multiline={true}`). Soporta `dot` y `dotPulse` para indicadores de estado en vivo.

---

## 11. Catálogo de Primitivas y Componentes Comunes Adicionales

| Categoría | Componentes | Ubicación | Propósito |
|---|---|---|---|
| **Identidad 2021** | `MunicipalBrand`, `AuthHeader`, `MunicipalHeader`, `HeaderUserWidget` | `src/components/common/`, `src/components/layout/` | Logotipos oficiales 2021, bajadas DGRD y cabeceras públicas/auth sin widgets internos indebidos. |
| **Primitivas UI** | `Chip` (+ `chipVariants.ts`), `Input`, `Select`, `Textarea`, `InlineNotice`, `ToastItem` | `src/components/ui/` | Controles planos (`0px`) sincronizados con `sgrai-pwa`. |
| **Estructura y Listados** | `PageTitleCard`, `Breadcrumbs`, `EmptyState`, `Pagination`, `Modal` (+ primitivas), `AccesoDenegadoState`, `ConnectionStatusBadge`, `SessionContextBar`, `BuscadorRecursosSelect` | `src/components/common/` | Ritmo vertical estándar de 4 bloques, ventanas modales unificadas y feedback de conexión. |
| **Filtros Estándar** | `FilterBar`, `FilterSearchInput`, `FilterSelect`, `ActiveFilterChips`, `SegmentedButtonGroup` | `src/components/common/filters/` | Barra unificada de filtrado que inicia siempre colapsada al cargar (`defaultCollapsed = true`, sin persistencia en `localStorage`) y muestra chips activos removibles en `pinnedContent`. |
