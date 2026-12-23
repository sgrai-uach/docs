# Manual de Operaciones DevOps e Infraestructura — SGRAI

**Dirección de Gestión de Riesgos de Desastres (DGRD) • Ilustre Municipalidad de Valdivia**  
*Sistema de Gestión de Recursos para Atención de Incidentes · sgrai.inf.uach.cl*

---

## Índice General

1. [Arquitectura de Despliegue y Topología de Servicios (API + Web)](#1-arquitectura-de-despliegue-y-topología-de-servicios-api--web)
2. [Configuración de Entornos y Gestión de Variables (.env)](#2-configuración-de-entornos-y-gestión-de-variables-env)
3. [Contenedorización con Docker (Multi-Stage Build)](#3-contenedorización-con-docker-multi-stage-build)
4. [Orquestación con Docker Compose (Local vs. Producción)](#4-orquestación-con-docker-compose-local-vs-producción)
5. [Contrato de Interoperabilidad y Catálogo de Endpoints de la API](#5-contrato-de-interoperabilidad-y-catálogo-de-endpoints-de-la-api)
6. [Pipeline de Integración y Entrega Continua (CI/CD)](#6-pipeline-de-integración-y-entrega-continua-cicd)
7. [Operación y Mantenimiento de Base de Datos (PostGIS + Kysely)](#7-operación-y-mantenimiento-de-base-de-datos-postgis--kysely)
8. [Monitoreo, Telemetría y Diagnóstico Operativo](#8-monitoreo-telemetría-y-diagnóstico-operativo)
9. [Matrices Consolidadas de Referencia Operativa](#9-matrices-consolidadas-de-referencia-operativa)

---

## 1. Arquitectura de Despliegue y Topología de Servicios (API + Web)

### 1.1 Componentes del Sistema: Monolito Backend y Frontend Web
El Sistema de Gestión de Recursos para Atención de Incidentes (SGRAI) opera como una plataforma modular desacoplada en dos servicios principales contenerizados:

1. **`sgrai-api` (Backend Monolítico Modular):**  
   Concentra toda la lógica de negocio, validaciones territoriales, reglas de despacho, cálculo de disponibilidad de cuadrillas y persistencia de datos. Expone una API REST y un canal de WebSockets (Socket.io) sobre una base de datos relacional PostgreSQL con extensión espacial PostGIS y una caché Redis.
2. **`sgrai-web` (Plataforma Web de Escritorio):**  
   Cliente de presentación en Next.js (React 19) que agrupa todos los roles que interactúan desde navegadores de escritorio:
   - **Portal Informante:** Reporte ciudadano guiado y seguimiento público sin autenticación.
   - **Centro Call Center:** Recepción, filtrado y formalización manual de alertas telefónicas (14XX).
   - **Centro de Mando (Encargado):** Tablero Incidentes táctico, mapa cartográfico interactivo (Leaflet), despacho de patrullas/cuadrillas y eventos preventivos (ATP).
   - **Dashboard Estratégico (Supervisor):** Indicadores de gestión, consulta de inventario y reportería SENAPRED.
   - **Panel Administrador:** Catastro de puntos críticos, gestión de personal y seguridad RBAC.
   - **Panel Asistente Social:** Fichas Básicas de Emergencia (FIBE) y asistencia social prioritaria.

3. **`sgrai-pwa` (Aplicación Móvil en Terreno):**  
   Cliente PWA en Next.js (React 19, `basePath: /terreno`) para **Patrulla Verificadora** y **Delegado de Cuadrilla**, con soporte *offline-first* (IndexedDB), geolocalización GPS y Socket.io.

> **Regla de Arquitectura:** `sgrai-web` y `sgrai-pwa` no poseen lógica de negocio propia; consumen exclusivamente `sgrai-api` vía HTTPS/REST (`openapi-fetch`) y Socket.io para sincronización cartográfica en vivo.

### 1.2 Topología Docker Conjunta y Red Compartida (`red_taller_software`)
Todos los servicios y sus dependencias se orquestan en contenedores Docker comunicados mediante una red bridge compartida (`red_taller_software`):

```text
======================== [ RED DOCKER COMPARTIDA: red_taller_software ] =========================
         |                                    |
         | /api/* y /api/socket.io/*          | /*, /terreno/* y /uploads/*
         v                                    v
+-------------------------------+  +-----------------------------+  +-----------------------------+
|  grupo1_backend               |  |  grupo1_frontend            |  |  grupo1_pwa                 |
|  Next.js + Socket.io (:4001)  |  |  Next.js (:3000 dev / :3001)|  |  Next.js Standalone (:7001) |
+-------------------------------+  +-----------------------------+  +-----------------------------+
   |            |             |             (rewrite /terreno/* -> grupo1_pwa:7001)
   v            v             v
+------------------+ +------------------+ +------------------------+ +--------------------+
| grupo1_postgres  | | grupo1_redis     | | grupo1_mailpit (dev)   | | grupo1_clamav      |
| (:5001 -> :5432) | | (:6001 -> :6379) | | (:9001 / :9101)        | | (:8001 -> :3310)   |
+------------------+ +------------------+ +------------------------+ +--------------------+
=================================================================================================
```

- **Punto de Entrada Institucional:** En producción, Caddy enruta exclusivamente `/api/*` (incluyendo `/api/socket.io/*`) hacia `grupo1_backend:4001` y `/` hacia `grupo1_frontend:3001`. A su vez, `grupo1_frontend` reescribe internamente `/terreno*` hacia `grupo1_pwa:7001` y `/uploads/*` hacia `grupo1_backend:4001`. Todos los puertos del Grupo 1 en servidor terminan en `01` (`3001`, `4001`, `5001`, `6001`, `7001`, `8001`).
- **Aislamiento por Prefijo y Puertos `*01` en Red Compartida:** En producción (`docker-compose.server.yml`) y desarrollo (`docker-compose.yml`), todos los servicios operan sobre `red_taller_software` con prefijo único `grupo1_*` (`grupo1_postgres`, `grupo1_redis`, `grupo1_clamav`) evitando colisiones DNS con otros grupos, y exponen sus puertos en loopback `127.0.0.1` usando exclusivamente puertos `*01` (`5001` Postgres, `6001` Redis, `8001` ClamAV; y `9001`/`9101` Mailpit en dev).

---

## 2. Configuración de Entornos y Gestión de Variables (.env)

Toda la configuración se gestiona mediante variables de entorno bajo los principios de Twelve-Factor App. Cada repositorio (`api/`, `web/`, `web-app/`) provee un `.env.example` que **debe copiarse a `.env`** antes de iniciar el entorno local.

> [!IMPORTANT]
> **Política `PCG-01` / H-01 para `JWT_SECRET`:**
> Los archivos `.env.example` dejan `JWT_SECRET=` **vacío** intencionalmente para impedir secretos predeterminados versionados en Git. Antes de levantar Docker, es obligatorio generar un secreto único (`openssl rand -base64 48`) y asignarlo con el **mismo valor** en `api/.env`, `web/.env` y `web-app/.env`. Si falta, `docker compose` aborta el arranque (*fail-fast*).

### 2.1 Variables del Backend (`sgrai-api`)

```bash
# Conexión a Base de Datos en host (docker-compose.yml local sobreescribe a grupo1_postgres:5432)
DATABASE_URL=postgresql://sgrai:sgrai_dev@localhost:5001/sgrai

# Memoria Caché y Mensajería Redis en host (docker-compose.yml local sobreescribe a grupo1_redis:6379)
REDIS_URL=redis://:sgrai_redis_dev@localhost:6001
REDIS_PASSWORD=sgrai_redis_dev

# Puerto de Escucha HTTP y WebSockets
PORT=4001
NODE_ENV=development

# Seguridad y Firma Criptográfica JWT (OBLIGATORIO, mínimo 32 bytes aleatorios)
JWT_SECRET=<generar-con-openssl-rand-base64-48>
JWT_EXPIRES_IN=8h
AUTH_MAX_FAILED_ATTEMPTS=5
AUTH_LOCKOUT_MINUTES=15
COOKIE_SECURE=false # Solo para desarrollo local sobre HTTP; omitir o usar true en producción HTTPS

# CORS / CSRF (lista blanca explícita; en producción: ALLOWED_ORIGINS=https://sgrai.inf.uach.cl y APP_WEB_URL=https://sgrai.inf.uach.cl)
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001,http://localhost:7001,http://127.0.0.1:3000,http://127.0.0.1:3001,http://127.0.0.1:7001

# Correo local (docker-compose.yml local sobreescribe a SMTP_HOST=grupo1_mailpit y SMTP_PORT=1025)
MAIL_TRANSPORT=smtp
SMTP_HOST=localhost
SMTP_PORT=9101

# Antivirus ClamAV (docker-compose.yml local sobreescribe a CLAMAV_HOST=grupo1_clamav, CLAMAV_PORT=3310 y ANTIVIRUS_ENABLED=true)
CLAMAV_HOST=127.0.0.1
CLAMAV_PORT=8001
ANTIVIRUS_ENABLED=false
ANTIVIRUS_FAIL_OPEN=true

# Variables del contenedor PostgreSQL local (en servidor se usa sgrai_app vía init-least-privilege.sql)
POSTGRES_DB=sgrai
POSTGRES_USER=sgrai
POSTGRES_PASSWORD=sgrai_dev
```

### 2.2 Variables de los Frontends (`sgrai-web` y `sgrai-pwa`)

```bash
# URL base de la API REST consumida por el navegador (local: http://localhost:4001; servidor: vacío same-origin)
NEXT_PUBLIC_API_URL=http://localhost:4001

# URL del servidor Socket.io consumida por el navegador (local: http://localhost:4001; servidor: vacío same-origin)
NEXT_PUBLIC_SOCKET_URL=http://localhost:4001

# URLs internas para rewrites Next.js y SSR en host (docker-compose.yml sobreescribe a http://grupo1_backend:4001 y http://grupo1_pwa:7001)
INTERNAL_API_URL=http://localhost:4001
INTERNAL_PWA_URL=http://localhost:7001

# Secreto compartido en servidor (proxy.ts) — DEBE ser idéntico al de api/.env
JWT_SECRET=<mismo-secreto-que-api/.env>

# Teléfono municipal de emergencias (solo sgrai-web)
NEXT_PUBLIC_EMERGENCY_PHONE="632 288600"
```

---

## 3. Contenedorización con Docker (Multi-Stage Build)

Ambos repositorios implementan compilación multi-etapa sobre `node:24-alpine` para minimizar el tamaño de las imágenes y ejecutar procesos con usuarios no root (`UID 1001`).

### 3.1 Comparativa de Arquitectura de Contenedores

| Característica | `sgrai-api` (`grupo1_backend`) | `sgrai-web` (`grupo1_frontend`) | `sgrai-pwa` (`grupo1_pwa`) |
|---|---|---|---|
| **Imagen Base** | `node:24-alpine` | `node:24-alpine` | `node:24-alpine` |
| **Etapas de Build** | `deps` &rarr; `prod-deps` &rarr; `builder` &rarr; `runner` | `deps` &rarr; `builder` &rarr; `runner` | `deps` &rarr; `builder` &rarr; `runner` |
| **Punto de Arranque** | Bundle CJS compilado: `node dist/server.cjs` | Servidor standalone: `node server.js` | Servidor standalone: `node server.js` |
| **Puerto Expuesto** | `4001` (HTTP REST + Socket.io unificados) | `3000` (local) / `3001` (servidor) | `7001` (local y servidor, `basePath: /terreno`) |
| **Build Arguments** | Ninguno (100% en runtime) | `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SOCKET_URL`, `INTERNAL_API_URL`, `INTERNAL_PWA_URL` | `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SOCKET_URL`, `INTERNAL_API_URL` |
| **Usuario de Ejecución**| `nextjs:nodejs` (UID/GID 1001) | `nextjs:nodejs` (UID/GID 1001) | `nextjs:nodejs` (UID/GID 1001) |

### 3.2 Peculiaridades Operativas de Runtime
- **Backend Híbrido Endurecido (`PCG-08`):** `sgrai-api` compila `src/server.ts` a `dist/server.cjs` con `esbuild` e incluye únicamente `prod-deps` en el contenedor final (sin `npm`, `npx`, `tsx` ni `src/`). Por esta razón, las migraciones Kysely (`npm run db:migrate`) no deben ejecutarse con `docker exec grupo1_backend npx tsx ...`.
- **Frontends Standalone:** `sgrai-web` y `sgrai-pwa` compilan mediante `output: 'standalone'` en Next.js. Los `rewrites()` (`/api/:path*`, `/uploads/:path*`, `/terreno/:path*`) quedan compilados en `.next/routes-manifest.json` durante `docker build` usando `INTERNAL_API_URL` e `INTERNAL_PWA_URL`.

---

## 4. Orquestación con Docker Compose (Local vs. Producción)

El despliegue se organiza en dos configuraciones según el entorno operativo:

### 4.1 Entorno de Desarrollo Local (`docker-compose.yml`)

#### Pasos previos obligatorios antes de iniciar con Docker

1. **Crear los archivos `.env` a partir de `.env.example` en los tres repositorios:**
   ```bash
   cp api/.env.example api/.env
   cp web/.env.example web/.env
   cp web-app/.env.example web-app/.env
   ```
2. **Generar un `JWT_SECRET` único y configurarlo en los tres `.env`:**
   ```bash
   openssl rand -base64 48
   ```
   Pegar el **mismo valor generado** en la línea `JWT_SECRET=` de `api/.env`, `web/.env` y `web-app/.env`.
   - **Qué requiere edición obligatoria:** únicamente `JWT_SECRET` (si falta, `docker compose` falla inmediatamente).
   - **Qué ya viene listo / sobreescrito por Docker:** `api/docker-compose.yml`, `web/docker-compose.yml` y `web-app/docker-compose.yml` sobreescriben automáticamente las URLs internas (`grupo1_postgres:5432`, `grupo1_redis:6379`, `grupo1_mailpit:1025`, `grupo1_clamav:3310`, `http://grupo1_backend:4001`, `http://grupo1_pwa:7001`), `MAIL_TRANSPORT=smtp`, `ANTIVIRUS_ENABLED=true` y `COOKIE_SECURE=false`, manteniendo intactos los `.env` para que también funcionen si ejecutas `npm run dev`, `npm run db:migrate` o `npm run db:seed` directamente en el host.

#### Secuencia de arranque completo (`sgrai-api` + `sgrai-web` + `sgrai-pwa`)

```bash
# 1. Levantar la API y toda su infraestructura (crea la red compartida red_taller_software)
cd api && docker compose up -d --build

# 2. En base de datos nueva o con migraciones pendientes, ejecutar desde el host:
npm run db:migrate && npm run db:seed

# 3. Levantar sgrai-web y sgrai-pwa en paralelo (se conectan a red_taller_software)
(cd ../web && docker compose up -d --build) &
(cd ../web-app && docker compose up -d --build) &
wait
```

> [!NOTE]
> `grupo1_backend` depende de `clamav` con `condition: service_started`, por lo que la API inicia en pocos segundos mientras `grupo1_clamav` descarga/carga sus firmas en segundo plano (~60–120 s la primera vez). La subida de evidencias (`POST /api/evidencia/adjuntos`) responderá `503`/`400` hasta que `grupo1_clamav` pase a estado `healthy`.

- **Puertos y URLs locales:**
  - `grupo1_frontend` (`sgrai-web`): `http://localhost:3000` (y proxy a PWA en `http://localhost:3000/terreno`)
  - `grupo1_pwa` (`sgrai-pwa`): `http://localhost:7001/terreno`
  - `grupo1_backend` (`sgrai-api`): `http://127.0.0.1:4001` (`GET /api/health`)
  - `grupo1_mailpit` (bandeja de correos): `http://127.0.0.1:9001` (UI) / `127.0.0.1:9101` (SMTP)
  - `grupo1_postgres`: `127.0.0.1:5001` (`sgrai` / `sgrai_dev`)
  - `grupo1_redis`: `127.0.0.1:6001` (`sgrai_redis_dev`)
  - `grupo1_clamav`: `127.0.0.1:8001`

### 4.2 Servidor de Producción On-Premise (`docker-compose.server.yml`)
En producción, los servicios consumen imágenes inmutables publicadas en GitHub Container Registry (GHCR) sin publicar puertos al host:

```bash
# 1. Asegurar la existencia de la red Docker compartida
docker network inspect red_taller_software >/dev/null 2>&1 || docker network create red_taller_software

# 2. Descargar las imágenes oficiales publicadas
docker compose -f docker-compose.server.yml pull

# 3. Iniciar los contenedores en segundo plano
docker compose -f docker-compose.server.yml up -d --remove-orphans

# 4. Verificar salud operativa
docker compose -f docker-compose.server.yml ps
```

- **Imágenes consumidas:**
  - `ghcr.io/sgrai-uach/api:${IMAGE_TAG:-develop}`
  - `ghcr.io/sgrai-uach/web:${IMAGE_TAG:-develop}`

---

## 5. Contrato de Interoperabilidad y Catálogo de Endpoints de la API

### 5.1 Generación Automática de Tipos en `sgrai-web`
Para garantizar que el frontend y el backend nunca diverjan en sus tipos de datos, `sgrai-api` publica automáticamente su especificación OpenAPI en `/openapi.json` generada desde esquemas Zod. 

En `sgrai-web`, los desarrolladores ejecutan:
```bash
npm run generate-api-types
```
Este script invoca `openapi-typescript` apuntando a `${API_SPEC_URL:-http://localhost:4001/openapi.json}` y genera de forma automática el archivo `src/types/api-generated.d.ts`, alimentando el cliente tipado `openapi-fetch`. (Nota: cuando `sgrai-api` corre en `NODE_ENV=production`, `/openapi.json` exige sesión de Administrador; para regenerar tipos localmente usa `npm run dev` en `api/`).

### 5.2 Catálogo Consolidado de Endpoints de la API REST (42 Endpoints)

#### A. Infraestructura y Salud
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `GET` | `/api/health` | Pública | Sondeo de salud del backend para sondas Docker. | `200`, `503` |
| `GET` | `/openapi.json` | Pública | Especificación OpenAPI 3.0 auto-generada desde esquemas Zod. | `200` |

#### B. Seguridad y Control de Acceso (RBAC)
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `POST` | `/api/seguridad/login` | Pública | Autenticación institucional por RUT/Email; emisión de token JWT. | `200`, `400`, `401`, `423` |
| `GET` | `/api/seguridad/usuario-activo` | JWT Bearer | Consulta de sesión activa, rol y permisos del usuario conectado. | `200`, `401` |
| `GET` | `/api/seguridad/roles` | JWT Bearer | Nómina completa de roles institucionales configurados. | `200`, `401`, `403` |
| `GET` | `/api/seguridad/roles/{id}` | JWT Bearer | Detalle de rol y matriz granular de permisos asignados. | `200`, `401`, `403`, `404` |
| `GET` | `/api/seguridad/permisos` | JWT Bearer | Catálogo maestro de permisos granulares del sistema. | `200`, `401`, `403` |
| `PUT` | `/api/seguridad/roles/{id}/permisos` | JWT (`roles:admin`) | Modificación granular de permisos asignados a un rol. | `200`, `400`, `401`, `403`, `404` |

#### C. Incidentes, Avisos Ciudadanos y Cartografía
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `GET` | `/api/incidentes/avisos` | JWT Bearer | Bandeja de avisos del Call Center con filtros por URL. | `200`, `401`, `403` |
| `POST` | `/api/incidentes/avisos` | Pública | Reporte ciudadano de emergencia con georreferenciación WGS84. | `201`, `400` |
| `GET` | `/api/incidentes/avisos/{id}` | JWT Bearer | Ficha técnica de aviso ciudadano con adjuntos multimedia. | `200`, `401`, `404` |
| `POST` | `/api/incidentes/avisos/{id}/verificar` | JWT (`avisos:verificar`) | Aprobación de aviso y elevación a incidente táctico formal. | `200`, `401`, `403`, `404`, `409` |
| `POST` | `/api/incidentes/avisos/{id}/descartar` | JWT (`avisos:descartar`) | Descarte formal justificado de aviso con motivo obligatorio. | `200`, `400`, `401`, `403`, `404` |
| `GET` | `/api/incidentes/avisos/seguimiento/{codigo}` | Pública | Consulta pública del avance de aviso mediante código único. | `200`, `404` |
| `POST` | `/api/incidentes/manual` | JWT (`incidentes:crear`) | Ingreso manual directo de incidente por operador de turno. | `201`, `400`, `401`, `403` |
| `POST` | `/api/incidentes/verificar-duplicado` | JWT Bearer | Detección espacial de proximidad para alertar duplicados. | `200`, `400`, `401` |
| `GET` | `/api/incidentes/tipos` | Pública / JWT | Catálogo oficial de tipologías de incidentes y factores de riesgo. | `200` |
| `GET` | `/api/incidentes` | JWT Bearer | Listado táctico para Tablero Incidentes y mapa interactivo. | `200`, `401`, `403` |
| `GET` | `/api/incidentes/{id}` | JWT Bearer | Expediente completo de incidente con misiones y recursos. | `200`, `401`, `404` |
| `GET` | `/api/incidentes/kpis` | JWT (`incidentes:kpis`) | Métricas consolidadas de gestión para el Encargado de Mando. | `200`, `401`, `403` |

#### D. Operaciones Tácticas y Misiones
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `GET` | `/api/misiones` | JWT Bearer | Listado de misiones asignadas a patrullas y cuadrillas. | `200`, `401`, `403` |
| `GET` | `/api/misiones/{id}` | JWT Bearer | Detalle técnico de misión, bitácora y cuadrilla asignada. | `200`, `401`, `404` |

#### E. Recursos Logísticos y Personal Municipal
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `GET` | `/api/recursos` | JWT Bearer | Inventario logístico de insumos, herramientas y maquinaria. | `200`, `401`, `403` |
| `POST` | `/api/recursos` | JWT (`recursos:crear`) | Alta de nuevo recurso material en bodega municipal. | `201`, `400`, `401`, `403` |
| `GET` | `/api/recursos/{id}` | JWT Bearer | Ficha técnica de existencias, stock en uso y disponibilidad. | `200`, `401`, `404` |
| `PUT` | `/api/recursos/{id}` | JWT (`recursos:editar`) | Modificación de stock o datos de recurso logístico. | `200`, `400`, `401`, `403`, `404` |
| `DELETE` | `/api/recursos/{id}` | JWT (`recursos:eliminar`)| Baja lógica de recurso municipal. | `200`, `401`, `403`, `404`, `409` |
| `GET` | `/api/personal` | JWT Bearer | Nómina de personal municipal, operadores y brigadistas. | `200`, `401`, `403` |
| `POST` | `/api/personal` | JWT (`personal:crear`) | Registro de nuevo funcionario y vinculación a cuadrante. | `201`, `400`, `401`, `403` |
| `GET` | `/api/personal/{id}` | JWT Bearer | Ficha de funcionario con rol institucional y cuadrilla. | `200`, `401`, `404` |
| `PATCH` | `/api/personal/{id}` | JWT (`personal:editar`)| Edición parcial de datos o estado de funcionario. | `200`, `400`, `401`, `403`, `404` |
| `DELETE` | `/api/personal/{id}` | JWT (`personal:eliminar`)| Desactivación de funcionario en el sistema. | `200`, `401`, `403`, `404` |

#### F. Puntos Críticos y Prevención Territorial (ATP)
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `GET` | `/api/puntos-criticos` | JWT Bearer | Catastro de sectores vulnerables con coordenadas y radio. | `200`, `401`, `403` |
| `POST` | `/api/puntos-criticos` | JWT (`puntos_criticos:crear`) | Alta guiada de punto crítico con correlativo automático. | `201`, `400`, `401`, `403` |
| `GET` | `/api/puntos-criticos/{id}` | JWT Bearer | Detalle de punto crítico, amenaza y radio de afectación. | `200`, `401`, `404` |
| `PUT` | `/api/puntos-criticos/{id}` | JWT (`puntos_criticos:editar`) | Actualización de prioridad, amenaza o georreferenciación. | `200`, `400`, `401`, `403`, `404` |
| `DELETE` | `/api/puntos-criticos/{id}` | JWT (`puntos_criticos:eliminar`) | Baja lógica de punto crítico catastrado. | `200`, `401`, `403`, `404` |
| `POST` | `/api/eventos-atp/prevencion` | JWT (`eventos_atp:crear`) | Despacho preventivo y mitigación sin requerir incidente previo. | `201`, `400`, `401`, `403` |

#### G. Recuperación y Asistencia Social (FIBE)
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `POST` | `/api/eventos-atp/recuperacion` | JWT (`eventos_atp:crear`) | Evento de recuperación y despacho de insumos/cuadrillas. | `201`, `400`, `401`, `403` |
| `GET` | `/api/eventos-atp/asistencia-social` | JWT (`asistencia_social:leer`) | Listado de casos sociales para levantamiento de ficha FIBE. | `200`, `401`, `403` |
| `POST` | `/api/eventos-atp/asistencia-social` | JWT (`asistencia_social:crear`) | Registro prioritario de caso social con correlativo anual. | `201`, `400`, `401`, `403` |

#### H. Catálogos Maestros
| Método | Ruta Canónica | Autenticación | Propósito Operativo | Códigos HTTP |
|---|---|---|---|---|
| `GET` | `/api/catalogos` | Pública / JWT | Catálogo maestro de cuadrantes territoriales, estados y prioridades. | `200` |

---

## 6. Pipeline de Integración y Entrega Continua (CI/CD)

Ambos proyectos automatizan su integración continua mediante GitHub Actions, compilando con Docker Buildx y publicando imágenes en GitHub Container Registry (GHCR).

### 6.1 Esquema de Pipelines en GitHub Actions
- **`sgrai-api` (`.github/workflows/build.yml`):**  
  Publica en `ghcr.io/sgrai-uach/api`. No utiliza build args de frontend.
- **`sgrai-web` (`.github/workflows/build.yml`):**  
  Publica en `ghcr.io/sgrai-uach/web`. Inyecta `NEXT_PUBLIC_API_URL` y `NEXT_PUBLIC_SOCKET_URL` mediante variables del repositorio (`vars.*`).

### 6.2 Estrategia de Versionado y Etiquetas (Tags)
- Rama `main` &rarr; Etiquetas `latest` y `stable`.
- Rama `develop` &rarr; Etiqueta `develop`.
- Commits &rarr; Etiqueta `sha-{hash}` para rollbacks deterministas.

### 6.3 Procedimiento Unificado de Despliegue en Servidor

```bash
# 1. Ingresar al directorio de infraestructura
cd /srv/sgrai

# 2. Descargar las imágenes más recientes de los servicios
docker compose -f api/docker-compose.server.yml pull
docker compose -f web/docker-compose.server.yml pull
docker compose -f web-app/docker-compose.server.yml pull

# 3. Recrear los contenedores actualizados
docker compose -f api/docker-compose.server.yml up -d --remove-orphans
docker compose -f web/docker-compose.server.yml up -d --remove-orphans
docker compose -f web-app/docker-compose.server.yml up -d --remove-orphans

# 4. Ejecutar migraciones pendientes desde un entorno con Node/tsx conectado a PostgreSQL
# (El contenedor grupo1_backend es hardened sin npx/tsx/src/)
npm run db:migrate
```

---

## 7. Operación y Mantenimiento de Base de Datos (PostGIS + Kysely)

### 7.1 Migraciones y Semillas
- **Motor:** `postgis/postgis:16-3.4-alpine`, con tipos geométricos espaciales SRID 4326 (WGS84).
- **Ejecución de migraciones:** `npm run db:migrate` (gestión Kysely; carga catálogos maestros, roles, permisos y 7 cuentas base).
- **Semillas de desarrollo/QA (solo desarrollo local, bloqueadas automáticamente si `NODE_ENV=production`):**
  - `npm run db:seed`: orquestador completo (módulos operativos base + fixtures QA `h25`, `h21`, `h38`, `h41`, `h46`, `h71`, `h72`, `h73`, `h74`, `h75`, `h19`) de forma idempotente.
  - `npm run db:seed:base` (equivalente a `npm run db:seed -- --profile=base`): siembra únicamente los módulos operativos base limpios (patrullas, 4 `LIDER_CUADRANTE`, recursos clasificados, incidentes en los 6 estados incluyendo `DERIVADO_CUADRANTE`, relaciones, avisos Call Center, puntos críticos, ATP, recuperación, prevención COGRID y límites dev) sin fixtures QA históricos.
  - Opciones CLI: `--only=<id1,id2>`, `--skip=<id>`, `--clean` (limpia y recrea fixtures QA), `--force-production` (anula guardia de entorno).
- **Cuentas de desarrollo sembradas (`Valdivia2026!`):**
  - `admin@valdivia.cl` (`ADMIN`), `encargado@valdivia.cl` (`ENCARGADO`), `supervisor@valdivia.cl` (`SUPERVISOR` / *Encargado Comunal*), `callcenter@valdivia.cl` (`CALL_CENTER`).
  - `lider.norte@valdivia.cl`, `lider.sur@valdivia.cl`, `lider.costa@valdivia.cl`, `lider.callecalle@valdivia.cl` (`LIDER_CUADRANTE` por cuadrante).
  - `delegado@valdivia.cl` (`DELEGADO_CUADRILLA`), `pedro.patrulla@valdivia.cl` (`PATRULLA_VERIFICADORA`), `asistente.social@valdivia.cl` (`ASISTENTE_SOCIAL`).

### 7.2 Respaldos Lógicos y Restauración

```bash
# Generar respaldo binario comprimido con extensiones PostGIS
FECHA=$(date +%Y%m%d_%H%M%S)
docker exec -t grupo1_postgres pg_dump -U sgrai -d sgrai -Fc -Z 9 -f /tmp/sgrai_backup_${FECHA}.dump
docker cp grupo1_postgres:/tmp/sgrai_backup_${FECHA}.dump /srv/backups/

# Restauración ante contingencia
docker exec -i grupo1_postgres pg_restore -U sgrai -d sgrai --clean --if-exists /tmp/sgrai_backup_${FECHA}.dump
```

---

## 8. Monitoreo, Telemetría y Diagnóstico Operativo

```bash
# Inspección de logs en tiempo real
docker compose -f docker-compose.server.yml logs -f --tail=100 grupo1_backend
docker compose -f docker-compose.server.yml logs -f --tail=100 grupo1_frontend

# Estadísticas de uso de recursos
docker stats --no-stream
```

### Protocolo Rápido de Rollback
1. Configurar `IMAGE_TAG=sha-previo` en `.env`.
2. Re-desplegar: `docker compose -f docker-compose.server.yml up -d --force-recreate <servicio>`.
3. Validar estado con `docker compose -f docker-compose.server.yml ps`.

---

## 9. Matrices Consolidadas de Referencia Operativa

### 9.1 Matriz de Variables de Entorno (API + Web + PWA)
| Variable | Ámbito | Valor por Defecto / Ejemplo | Propósito Técnico |
|---|---|---|---|
| `DATABASE_URL` | `sgrai-api` | `postgresql://sgrai_app:<clave>@grupo1_postgres:5432/sgrai` | Conexión Kysely (`sgrai_app` en prod; `sgrai:sgrai_dev` en dev). |
| `REDIS_URL` | `sgrai-api` | `redis://:<clave>@grupo1_redis:6379` | Instancia Redis autenticada para caché y mensajería. |
| `PORT` | `sgrai-api` | `4001` | Puerto TCP de escucha del servidor HTTP/Socket.io. |
| `JWT_SECRET` | `api/web/web-app` | `<secreto_min_32_bytes>` | Clave criptográfica HMAC-SHA256 compartida para firma y verificación en proxy. |
| `JWT_EXPIRES_IN` | `sgrai-api` | `8h` | Duración de sesión de funcionarios. |
| `COOKIE_SECURE` | `sgrai-api` | `false` (dev HTTP) / omitido o `true` (prod HTTPS) | Control explícito del atributo `Secure` en `sgrai_auth_token` y `sgrai_terreno_auth_token`. |
| `MAIL_TRANSPORT` / `SMTP_HOST` | `sgrai-api` | `smtp` / `grupo1_mailpit` (dev Docker) | Transporte SMTP obligatorio en `NODE_ENV=production` (en dev apunta a `grupo1_mailpit:1025` interno / `9101` host). |
| `ANTIVIRUS_ENABLED` | `sgrai-api` | `true` (Docker/Prod) | Activa escaneo ClamAV (`grupo1_clamav:3310` interno / `127.0.0.1:8001` host). |
| `INTERNAL_API_URL` | `web` / `web-app` | `http://grupo1_backend:4001` | Destino interno de rewrites `/api/*` y `/uploads/*` en Docker. |
| `INTERNAL_PWA_URL` | `web` | `http://grupo1_pwa:7001` | Destino interno de rewrites `/terreno*` desde `sgrai-web`. |
| `NEXT_PUBLIC_API_URL` | `web` / `web-app` | `http://localhost:4001` (dev) / `""` (prod) | Endpoint público de la API consumido por el navegador. |
| `NEXT_PUBLIC_SOCKET_URL` | `web` / `web-app` | `http://localhost:4001` (dev) / `""` (prod) | Servidor WebSocket consumido por `socket.io-client`. |
| `NEXT_PUBLIC_EMERGENCY_PHONE`| `sgrai-web` | `"632 288600"` | Teléfono municipal de emergencias. |
| `PORT` | `web` / `web-app` | `3000` (`web` dev) / `3001` (`web` prod) / `7001` (`web-app`) | Puerto de escucha de las aplicaciones Next.js. |
| `IMAGE_TAG` | DevOps | `sha-<commit>` / `vX.Y.Z` | Tag inmutable obligatorio de las imágenes en `docker-compose.server.yml`. |

### 9.2 Matriz de Servicios, Respaldos y Puertos en Docker
| Contenedor | Repositorio | Puerto Interno | Puerto Host (Dev / Prod) | Red Docker | Propósito |
|---|---|---|---|---|---|
| `grupo1_backend` | `sgrai-api` | `4001/TCP` | `127.0.0.1:4001:4001` | `red_taller_software` | API REST y WebSockets (`/api/socket.io/`) |
| `grupo1_frontend` | `sgrai-web` | `3000` (dev) / `3001` (prod) | `3000:3000` (dev) / `127.0.0.1:3001:3001` (prod) | `red_taller_software` | UI Web y SSR Next.js |
| `grupo1_pwa` | `sgrai-pwa` | `7001/TCP` | `7001:7001` (dev) / `127.0.0.1:7001:7001` (prod) | `red_taller_software` | PWA Terreno |
| `grupo1_postgres` | `sgrai-api` | `5432/TCP` | `127.0.0.1:5001:5432` (dev y prod) | `red_taller_software` | PostgreSQL 16 + PostGIS 3.4 |
| `grupo1_redis` | `sgrai-api` | `6379/TCP` | `127.0.0.1:6001:6379` (dev y prod) | `red_taller_software` | Memoria caché autenticada |
| `grupo1_mailpit` | `sgrai-api` | `8025, 1025/TCP` | `127.0.0.1:9001:8025`, `127.0.0.1:9101:1025` (dev) | `red_taller_software` | Captura SMTP local |
| `grupo1_clamav` | `sgrai-api` | `3310/TCP` | `127.0.0.1:8001:3310` (dev y prod) | `red_taller_software` | Antivirus de adjuntos |

> **Respaldos y retención (PCG-06 / PCG-07):** Utilizar `api/scripts/ops/backup-db.sh` (respaldo diario con `docker exec -i`, hash SHA-256 y cifrado GPG obligatorio por defecto vía `REQUIRE_GPG_ENCRYPTION=true`), `api/scripts/ops/verify-restore.sh` (prueba aislada de restauración) y `api/scripts/ops/purge-retention.sql` (purga de `rate_limit_buckets`, `jwt_revocados`, tokens vencidos y `auditoria_seguridad` > 180 días). Variables adicionales en `sgrai-api`: `ALLOWED_ORIGINS`, `TRUSTED_PROXY_HOPS=1`, `SECURITY_ALERT_WEBHOOK_URL`.

### 9.3 Guía Rápida de Mitigación de Incidentes
| Síntoma | Causa Probable | Mitigación Inmediata |
|---|---|---|
| **API caída o reiniciando** | Falla de inicio o dependencia de Postgres/Redis. | `docker compose -f docker-compose.server.yml restart grupo1_backend` |
| **Web no conecta con la API** | `NEXT_PUBLIC_API_URL` incorrecta o API inaccesible. | Verificar conectividad a `/api/health` y variable de entorno en frontend. |
| **Error Kysely de conexión** | Postgres aún inicializando o fallo en red Docker. | `docker exec grupo1_postgres pg_isready -U sgrai -d sgrai` |
| **Divergencia de tipos Web** | Endpoints modificados en API sin regenerar tipos. | Ejecutar en `sgrai-web`: `npm run generate-api-types` |
| **Disco lleno en host** | Capas de imágenes antiguas o logs acumulados. | `docker system prune -f && find /var/lib/docker/containers -name '*.log' -size +500M` |
| **Fallo tras actualización** | Regresión en la nueva versión desplegada. | Fijar `IMAGE_TAG=sha-previo` en `.env` y ejecutar `docker compose up -d` |
