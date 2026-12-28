# Sistema de Diseño — SGRAI (`sgrai-web`)

Este documento define la filosofía, principios rectores, tokens de diseño y estándares de accesibilidad para la interfaz web del **Sistema de Gestión de Recursos para Atención de Incidentes (SGRAI)** de la Municipalidad de Valdivia.

---

## 1. Filosofía y Principios Rectores

1. **Identidad Municipal Consistente:**
   - La interfaz refleja la identidad institucional del portal de la Municipalidad de Valdivia (`www.valdivia.cl`).
   - Todos los módulos comparten los mismos bloques de color sólido, tipografía y ritmos espaciales.

2. **Diseño Plano Estricto (Flat UI):**
   - **Esquinas rectas (`borderRadius: 0`):** Prohibido el uso de bordes redondeados (`border-radius` curvo o estilo "pill") en botones, tarjetas, inputs o modales.
   - **Cero difuminado ni sombras de elevación:** Prohibido el uso de `backdrop-filter: blur(...)` en overlays de modales y drawers, así como sombras pronunciadas (`box-shadow: none`). El contraste y la jerarquía se logran exclusivamente a través de bloques de color sólido.

3. **Tipografía Institucional:**
   - **Plus Jakarta Sans** para encabezados, títulos y bajadas de dirección (`--font-family-heading`), combinada con **Noto Sans** para cuerpo, tablas y formularios (`--font-family-base`), ambas cargadas localmente vía `next/font/local`. **Prohibido `next/font/google`.**

4. **Identidad Visual Oficial (Manual de Marca 2021):**
   - Adopta la paleta oficial de la I. Municipalidad de Valdivia (*Manual de Marca 2021*, Pantone Color Bridge Coated + rango digital): Verde Institucional (`#A0D0AD`, Pantone 345 CP), Gris Oscuro Corporativo (`#3B3C43`, Pantone Cool Gray 11 CP), Terracota (`#F39772`, Pantone 1635 CP) y Azul Petróleo (`#2D5E6E`).
   - Los logotipos oficiales residen en `public/branding/` y se renderizan exclusivamente mediante `<MunicipalBrand />`, respetando la zona de seguridad del Manual (pág. 6), la bajada de dirección Forma 2 (`| Dirección de Gestión de Riesgos de Desastres`, pág. 7) y las variantes autorizadas sobre fondo claro/oscuro (págs. 25–31).
   - **Favicon e Iconos PWA unificados:** Fondo plano `#3B3C43` (Cool Gray 11 CP) con logotipo municipal blanco oficial (`logo-valdivia-blanco.png`), compartido de forma idéntica entre `sgrai-web` y `sgrai-pwa` (sin variantes moradas prohibidas).

4. **Accesibilidad Universal (a11y):**
   - Indicador de foco visible estandarizado (`:focus-visible`) en todos los elementos interactivos con anillo de foco teal de 2px y offset de 2px.
   - Contraste de texto WCAG AA verificado en todas las combinaciones de color de fondo y texto.
   - Semántica HTML limpia: la apariencia visual (`variant`) está desacoplada de la etiqueta semántica (`as`) para encabezados y botones.

5. **Iconografía Estandarizada (Lucide Icons):**
   - **Prohibido el uso de emojis** en componentes de interfaz. Toda la iconografía se construye con **`lucide-react`** (SVG vectoriales sobrios y accesibles).

---

## 2. Catálogo de Design Tokens (CSS Puro)

Los tokens están declarados en `src/styles/tokens.css` y consumidos en `src/styles/globals.css`.

### 2.1 Paleta Institucional (Manual de Marca 2021 + WCAG AA/AAA)
```css
/* Marca Oficial 2021 */
--color-brand-green: #A0D0AD;         /* Pantone 345 CP */
--color-brand-gray: #3B3C43;          /* Pantone Cool Gray 11 CP */
--color-brand-coral: #F39772;         /* Pantone 1635 CP */
--color-brand-petrol: #2D5E6E;        /* Complementario digital oficial */

/* Primarios y Acento (WCAG AA/AAA con texto blanco) */
--color-primary-teal: #2D5E6E;        /* Encabezados, enlaces y acentos principales */
--color-primary-teal-dark: #1F4552;   /* Barra institucional superior y títulos destacados */
--color-accent-mint: #2E7D6B;         /* Botones de acción principal (CTAs, crear, confirmar) */
--color-sage: #A0D0AD;                /* Franjas utilitarias institucionales (siempre con texto #3B3C43) */

/* Neutros y Texto */
--color-charcoal: #3B3C43;            /* Cool Gray 11 CP: headers públicos, botones secundarios */
--color-charcoal-dark: #24252A;       /* Fondos oscuros de sidebar y footer */
--color-bg-light: #ECEFF3;            /* Fondo de páginas y contenedores neutros */
--color-white: #FFFFFF;               /* Fondo de tarjetas y texto sobre fondos oscuros */
--color-text-dark: #2B2B2B;           /* Texto principal sobre fondos claros */
--color-text-light: #FFFFFF;          /* Texto sobre fondos oscuros */
--color-text-muted: #5F676E;          /* Texto secundario y leyendas */
```

> **Regla de contraste WCAG AA:** Nunca renderizar texto blanco pequeño sobre `--color-brand-green` (`#A0D0AD`, contraste 1.8:1). Sobre `#A0D0AD` usar siempre `--color-charcoal` (`#3B3C43`, contraste 6.3:1).

### 2.2 Estados Semánticos (Alertas y Feedback)
```css
--color-danger: #D32F2F;              /* Error, descarte, bloqueo 403 */
--color-danger-dark: #B71C1C;
--color-danger-bg: #FFEBEE;
--color-danger-border: #FFCDD2;

--color-success: #2E7D32;             /* Éxito, confirmación, verificación */
--color-success-bg: #E8F5E9;
--color-success-border: #A5D6A7;

--color-warning: #E65100;             /* Advertencias, precaución SLA */
--color-warning-bg: #FFF3E0;
--color-warning-border: #FFE0B2;

--color-info: var(--color-primary-teal);
--color-info-bg: #E0F2F1;
--color-info-border: #B2DFDB;
```

### 2.3 Escala Tipográfica (Noto Sans)
| Token | Valor | Uso Recomendado |
|---|---|---|
| `--font-size-3xl` | `1.75rem` (28px) | Portadas y títulos display |
| `--font-size-2xl` | `1.5rem` (24px) | Título principal de página (`h1`) |
| `--font-size-xl` | `1.25rem` (20px) | Título de módulo o drawer (`h2`) |
| `--font-size-lg` | `1.125rem` (18px) | Título de card o sección (`h3`) |
| `--font-size-md` | `1rem` (16px) | Subtítulo (`h4`), inputs, botones grandes |
| `--font-size-base` | `0.875rem` (14px) | Párrafos, tablas, botones medianos |
| `--font-size-sm` | `0.8125rem` (13px) | Metadata, botones pequeños, filtros |
| `--font-size-xs` | `0.75rem` (12px) | Badges, microetiquetas uppercase |

### 2.4 Escala de Espaciado (Sistema Base 4px / 8px)
`--space-1: 4px;` &bull; `--space-2: 8px;` &bull; `--space-3: 12px;` &bull; `--space-4: 16px;` &bull; `--space-5: 20px;` &bull; `--space-6: 24px;` &bull; `--space-8: 32px;` &bull; `--space-10: 40px;` &bull; `--space-12: 48px;` &bull; `--space-16: 64px;`.

### 2.5 Escala Z-Index
```css
--z-base: 1;
--z-sticky: 100;
--z-dropdown: 500;
--z-drawer: 1000;
--z-modal-backdrop: 2000;
--z-modal: 2010;
--z-toast: 9999;
```

### 2.6 Tokens de Layout y Arquitectura de Cabeceras
```css
--container-max-width: 1400px;
--sidebar-width: 240px;
--sidebar-collapsed-width: 64px;
```

- **Vistas internas (`(admin)`, `(callcenter)`, `(mando)`, `(gestion)`, `(asistente-social)`, `(dashboard)`):** Envueltas en `<AppShell />` (`<AppHeader />` + `<AppSidebar />` + `<AppFooter />`).
- **Portal público (`/`, `(ciudadania)`, `(informante)`):** Sin `AppShell`; usa `<MunicipalHeader />` (o hero institucional en `/`) + `<AppFooter />`.
- **Autenticación (`(auth)`):** Envuelta en `src/app/(auth)/layout.tsx` con `<AuthHeader />` (sin `AppSidebar` ni `HeaderUserWidget`) + `<AppFooter />`.

---

## 3. Arquitectura de Layout y Navegación Institucional

1. **`AppShell` Único para Vistas Internas:**
   - Toda página interna de gestión (Call Center, Recursos, Roles, Centro de Mando) se renderiza dentro del envoltorio `<AppShell />`.
   - La barra de navegación lateral (`AppSidebar`) organiza los accesos por tres áreas funcionales: **Operaciones**, **Estratégico** y **Administración**.
   - Colapsable a modo compacto de 64px para maximizar el área de trabajo en pantallas reducidas o modales extensos.

2. **Consistencia de Ancho y Ritmo Vertical:**
   - El contenido principal se centra en un contenedor uniforme de `max-width: 1400px`.
   - Cada pantalla interna sigue un ritmo vertical estandarizado de 4 partes:
     1. *Migas de pan (Breadcrumbs) y Barra de Contexto/RBAC*.
     2. *Título de Módulo (Heading variant="h1" con barra Teal y acción principal a la derecha)*.
     3. *Tarjetas de Métricas/KPI a ancho completo (100% flush)*.
     4. *Filtros (`<FilterBar />` siempre colapsado al inicio con chips activos en `pinnedContent`), Tabla/Grid de contenido y Paginación*.

3. **Notificaciones y Feedback Flotante:**
   - Cualquier error de conectividad, validación o aviso operativo debe mostrarse a través del sistema de toasts flotantes (`--z-toast: 9999`), nunca mediante banners inline estáticos que desplacen el contenido o modifiquen el ancho de la página.

4. **Navegación en Barra Lateral (Sin Subrayados):**
   - Los ítems de navegación y enlaces en `AppSidebar` **no deben presentar subrayado** (`text-decoration: none !important`), diferenciándose mediante fondo sutil en `:hover` y borde de acento menta en estado activo (`itemActive`).

5. **Acceso al Portal Principal y Cabecera Limpia:**
   - El acceso al portal principal vive exclusivamente al pie de la barra lateral con el ícono `Home` ("Portal Principal") en tono neutro y discreto, evitando interferir con el flujo operativo.
   - La cabecera superior (`AppHeader`) se mantiene minimalista: muestra el título del módulo activo y el identificador `DGRD • Municipalidad de Valdivia`, sin barras dobles, botones de salida redundantes ni leyendas de entorno de ejecución.

6. **Accesibilidad Cartográfica y Modo Daltonismo (Cuadrantes):**
   - Todos los mapas del sistema (`LocationPickerMap`, `AvisoMap`, `IncidenteMiniMapa`, `PuntosCriticosMapa`, `MapaOperativoMando` H19 y H49) muestran los cuadrantes territoriales con su color asignado (paleta base Okabe-Ito: `#0072B2`, `#E69F00`, `#009E73`, `#CC79A7`, `#D55E00`, `#56B4E9`, `#F0E442`, `#3B3F45`).
   - Cada mapa integra controles para **ocultar/mostrar cuadrantes** y activar el **Modo Daltonismo (Texturas)**, el cual aplica patrones `<pattern>` SVG (`SOLIDO`, `DIAGONAL_DER`, `DIAGONAL_IZQ`, `CUADRICULA`, `PUNTOS`, `HORIZONTAL`, `VERTICAL`, `ROMBOS`), bordes con `dashArray` diferenciado y etiquetas permanentes en el centroide del cuadrante.
   - El tooltip al posicionar el cursor muestra el nombre del cuadrante y, únicamente en mapas operativos de mando (`MapaOperativoMando`), la cantidad de incidentes activos asociados.

7. **Formateo Visual e Inputs de RUT y Teléfonos Chilenos:**
   - **RUT:** Los inputs aceptan ingreso libre y aplican formateo en vivo con puntos de miles (`12.345.678-5`) mediante `formatearRutEnVivo` / `formatearIdentificadorLoginEnVivo`, enviando la forma canónica sin puntos (`XXXXXXXX-Y`) a la API. En ejemplos, placeholders y textos de ayuda al usuario **solo usar ejemplos comunes como `12.345.678-5`** (no mostrar ejemplos como `1-9`). En tablas, drawers y modales se despliega con `formatearRutVisual` preservando enmascarados PII (`***-9`, `12.***.***-5`).
   - **Teléfonos:** Se validan bajo numeración chilena SUBTEL de 9 dígitos, se envían en formato E.164 (`+56XXXXXXXXX`) y se renderizan con `formatearTelefonoVisual` (`+56 9 1234 5678`, `+56 2 2123 4567`, `+56 63 228 8600`), manteniendo `tel:+56XXXXXXXXX` en enlaces `href`. Placeholders estándar: `Ej. 12.345.678-5` y `Ej. +56 9 1234 5678`.

8. **Prohibición de Enums Crudos en Interfaz de Usuario:**
   - **Nunca** renderizar valores crudos de enums de base de datos o API (ej. `WEB`, `SIN_ATENDER`, `REPORTADO`, `EN_MISION`, `DISPONIBLE`, `DERIVADO_CUADRANTE`, `ALTA`) directamente en JSX, toasts, tooltips ni mensajes visibles al usuario.
   - Todo enum debe transformarse mediante los formateadores centralizados en `src/lib/utils/estadoUtils.ts` (`formatearEstado`, `formatearFuenteOrigen`, `formatearPrioridad`, `formatearTipoMision`, `formatearCompromisoVivienda`, etc.) o diccionarios de etiquetas legibles en español institucional.

---

## 4. Sistema de Movimiento y Animaciones (Motion System SGRAI)

Las animaciones en `sgrai-web` refuerzan la jerarquía espacial y la retroalimentación inmediata manteniendo la sobriedad institucional del estándar **Flat UI** (sin rebotes, sin desenfoques `backdrop-filter` y sin bloquear la interacción).

### 4.1 Tokens de Movimiento (`src/styles/tokens.css`)
- **Duraciones:**
  - `--motion-duration-instant: 100ms` (respuesta táctil `:active` en botones)
  - `--motion-duration-fast: 150ms` (hover, focus, bordes, rotación de chevrones, fade de backdrops, avisos inline)
  - `--motion-duration-base: 200ms` (entrada de modales, toasts y menús desplegables)
  - `--motion-duration-panel: 240ms` (entrada lateral de `<DetailDrawer />`)
  - `--motion-duration-pulse: 2000ms` (pulso de indicadores en vivo `dotPulse`)
  - `--motion-duration-shimmer: 1400ms` (skeletons de carga)
- **Curvas de aceleración:**
  - `--motion-ease-standard: cubic-bezier(0.2, 0, 0, 1)` (transiciones de estado y hover)
  - `--motion-ease-enter: cubic-bezier(0, 0, 0.2, 1)` (entrada de elementos a pantalla)
  - `--motion-ease-exit: cubic-bezier(0.4, 0, 1, 1)` (salida)
  - `--transition-fast` y `--transition-normal` apuntan a estos tokens.

### 4.2 Catálogo Estándar y Accesibilidad
| Superficie / Componente | Animación autorizada | Token |
|---|---|---|
| `<Modal />` | Backdrop `fadeIn` + diálogo `scaleInModalDialog` (`translateY(6px) scale(0.99) → none`) | `150ms` / `200ms enter` |
| `<DetailDrawer />` | Backdrop `fadeIn` + panel `slideInRight` (`translateX(100%) → 0`) | `150ms` / `240ms enter` |
| `<ToastItem />` | Entrada lateral `toastSlideInRight` (`translateX(16px) → 0`), plano sin sombra | `200ms enter` |
| Acordeones / Desplegables | Rotación de chevrón `180deg` + revelación `fadeSlideDown` | `150ms standard` / `enter` |
| `<InlineNotice />` | Entrada sutil `fadeSlideDownNotice` (`translateY(-4px) → 0`) | `150ms enter` |
| `<Button />`, `<PageTabs />`, `<Pagination />`, `<StandardTable />` | Transiciones de color/borde/fondo y micro-escala `0.985` al pulsar botones | `100ms`–`150ms standard` |
| Indicadores en vivo (`ConnectionStatusBadge`) | Pulso de punto `chipDotPulse` cuando `dotPulse={true}` | `2000ms` |

- **Accesibilidad obligatoria:** `src/styles/globals.css` incluye `@media (prefers-reduced-motion: reduce)` para desactivar animaciones y transiciones decorativas (`0.01ms !important`) cuando el usuario solicita movimiento reducido en su sistema operativo.
- **Anti-patrones prohibidos:** `backdrop-filter: blur(...)`, animaciones con *overshoot/bounce*, y duraciones superiores a `260ms` en transiciones de interfaz.


