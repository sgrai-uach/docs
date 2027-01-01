# Manual de Operaciones DevOps e Infraestructura — SGRAI

**Dirección de Gestión de Riesgos de Desastres (DGRD) • Ilustre Municipalidad de Valdivia**  
*Sistema de Gestión de Respuesta ante Incidentes · sgrai.inf.uach.cl*

---

## Índice General

1. [Arquitectura de Despliegue y Topología de Servicios (API + Web + PWA)](#1-arquitectura-de-despliegue-y-topología-de-servicios-api--web--pwa)
2. [Configuración de Entornos y Gestión de Variables (.env)](#2-configuración-de-entornos-y-gestión-de-variables-env)
3. [Contenedorización con Docker (Multi-Stage Build Endurecido)](#3-contenedorización-con-docker-multi-stage-build-endurecido)
4. [Orquestación con Docker Compose (Local vs. Producción)](#4-orquestación-con-docker-compose-local-vs-producción)
5. [Contrato de Interoperabilidad, OpenAPI y Socket.IO](#5-contrato-de-interoperabilidad-openapi-y-socketio)
6. [Pipeline de Integración y Entrega Continua (CI/CD)](#6-pipeline-de-integración-y-entrega-continua-cicd)
7. [Operación y Mantenimiento de Base de Datos (PostGIS + Kysely)](#7-operación-y-mantenimiento-de-base-de-datos-postgis--kysely)
8. [Monitoreo, Auditoría, Telemetría y Respuesta a Incidentes (PCG-09)](#8-monitoreo-auditoría-telemetría-y-respuesta-a-incidentes-pcg-09)
9. [Matrices Consolidadas de Referencia Operativa](#9-matrices-consolidadas-de-referencia-operativa)

---

## 1. Arquitectura de Despliegue y Topología de Servicios (API + Web + PWA)

### 1.1 Componentes del Sistema
El **Sistema de Gestión de Respuesta ante Incidentes (SGRAI)** opera como una plataforma modular desacoplada en tres servicios principales (`api@1.0.0`, `sgrai-web@1.0.0`, `sgrai-pwa@1.0.0`):

1. **`sgrai-api` (Backend Monolítico Modular):**  
   Concentra toda la lógica de negocio, validaciones territoriales, reglas de despacho, cálculo de disponibilidad de cuadrillas y persistencia de datos. Expone **101 rutas REST (144 endpoints HTTP)** y un canal de WebSockets (Socket.IO en `/api/socket.io/`) sobre PostgreSQL 16 + PostGIS 3.4, Redis 7 y ClamAV.
2. **`sgrai-web` (Plataforma Web de Escritorio):**  
   Cliente de presentación en Next.js 16.5.3 (React 19) que agrupa todos los roles de escritorio:
   - **Portal Informante:** Reporte ciudadano guiado y seguimiento público sin autenticación.
   - **Centro Call Center:** Recepción, filtrado y formalización manual de alertas telefónicas.
   - **Centro de Mando (Encargado / Líder de Cuadrante):** Tablero de incidentes, mapa cartográfico interactivo (Leaflet), despacho de patrullas/cuadrillas y eventos preventivos (ATP).
   - **Dashboard Estratégico (Supervisor):** Indicadores de gestión, consulta de inventario y reportería SENAPRED (Alfa 37-G).
   - **Panel Administrador:** Catastro de puntos críticos, gestión de personal, cuadrantes y seguridad RBAC.
   - **Panel Asistente Social:** Fichas Básicas de Emergencia (FIBE) y asistencia social prioritaria.
3. **`sgrai-pwa` (Aplicación Móvil en Terreno):**  
   Cliente PWA en Next.js 16.5.3 (React 19, `basePath: /terreno`) para **Patrulla Verificadora** y **Capataz de Cuadrilla** (`CAPATAZ_CUADRILLA`) / **Brigadista**, con soporte *offline-first* (IndexedDB), geolocalización GPS y Socket.IO.

> **Regla de Arquitectura:** `sgrai-web` y `sgrai-pwa` no poseen lógica de negocio propia; consumen exclusivamente `sgrai-api` vía HTTPS/REST (`openapi-fetch`) y Socket.IO para sincronización cartográfica en vivo.

### 1.2 Topología Docker Conjunta y Red Compartida (`red_taller_software`)
Todos los servicios y sus dependencias se orquestan en contenedores Docker comunicados mediante la red bridge compartida `red_taller_software`:

```text
======================== [ RED DOCKER COMPARTIDA: red_taller_software ] =========================
         |                                    |
         | /api/* y /api/socket.io/*          | /*, /terreno/* y /uploads/*
         v                                    v
+-------------------------------+  +-----------------------------+  +-----------------------------+
|  grupo1_backend               |  |  grupo1_frontend            |  |  grupo1_pwa                 |
|  Next.js + Socket.IO (:4001)  |  |  Next.js (:3000 dev / :3001)|  |  Next.js Standalone (:7001) |
+-------------------------------+  +-----------------------------+  +-----------------------------+
   |            |             |             (rewrite /terreno/* -> grupo1_pwa:7001)
   v            v             v
+------------------+ +------------------+ +------------------------+ +--------------------+
| grupo1_postgres  | | grupo1_redis     | | grupo1_mailpit (dev)   | | grupo1_clamav      |
| (:5001 -> :5432) | | (:6001 -> :6379) | | (:9001 / :9101)        | | (:8001 -> :3310)   |
+------------------+ +------------------+ +------------------------+ +--------------------+
=================================================================================================
```

- **Punto de Entrada Institucional (Caddy):** En producción ([Caddyfile.production.example](../ciberseguridad/Caddyfile.production.example)), Caddy termina TLS 1.2/1.3, aplica cabeceras de seguridad (`HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`) y enruta `/api/*` (incluyendo `/api/socket.io/*`) hacia `grupo1_backend:4001` y `/` hacia `grupo1_frontend:3001`. A su vez, `grupo1_frontend` reescribe internamente `/terreno*` hacia `grupo1_pwa:7001` y `/uploads/*` hacia `grupo1_backend:4001`.
- **Aislamiento por Prefijo y Puertos `*01`:** Todos los servicios operan con prefijo `grupo1_*` y enlazan sus puertos exclusivamente en loopback `127.0.0.1` terminados en `01` (`3001` frontend prod, `4001` backend, `5001` Postgres, `6001` Redis, `7001` PWA, `8001` ClamAV; y `9001`/`9101` Mailpit en desarrollo).

---

## 2. Configuración de Entornos y Gestión de Variables (.env)

Toda la configuración se gestiona mediante variables de entorno bajo los principios de Twelve-Factor App. Cada repositorio (`api/`, `web/`, `web-app/`) provee un `.env.example` que **debe copiarse a `.env`** antes de iniciar el entorno local.

> [!IMPORTANT]
> **Política `PCG-01` / `PCG-06` (Arranque *Fail-Closed*):**
> - Los archivos `.env.example` dejan `JWT_SECRET=` y `DATA_ENCRYPTION_KEY=` **vacíos** intencionalmente para impedir secretos predeterminados versionados en Git (`obtenerJwtSecret()` rechaza claves < 32 caracteres o secretos legacy; `DATA_ENCRYPTION_KEY` exige 32 bytes en 64 hex o 44 base64).
> - Antes de levantar Docker (o en producción), genera un `JWT_SECRET` único (`openssl rand -base64 48`) y asígnalo con el **mismo valor** en `api/.env`, `web/.env` y `web-app/.env`, junto con `DATA_ENCRYPTION_KEY` (`openssl rand -hex 32`) en `api/.env`.
> - En `NODE_ENV=production`, `validarConfiguracionSeguridad()` en `api/src/lib/config/env.ts` aborta el arranque si falta `DATA_ENCRYPTION_KEY`, `DATABASE_URL` apunta al superusuario `postgres` (sin `ALLOW_SUPERUSER_DB_IN_PROD=true`), `ALLOWED_ORIGINS` está vacío o usa `*`, `COOKIE_SECURE=false`, `REDIS_URL` no tiene contraseña, `MAIL_TRANSPORT!=smtp`, `ANTIVIRUS_ENABLED=false`, `ANTIVIRUS_FAIL_OPEN=true`, o `SECURITY_ALERT_WEBHOOK_URL` no es HTTPS externo.

### 2.1 Variables del Backend (`sgrai-api`)

```bash
# Conexión a Base de Datos en host (docker-compose*.yml sobreescribe a grupo1_postgres:5432)
DATABASE_URL=postgresql://sgrai:sgrai_dev@localhost:5001/sgrai
DATABASE_SSL=false
DATABASE_SSL_REJECT_UNAUTHORIZED=true
DATABASE_STATEMENT_TIMEOUT_MS=15000
# URL privilegiada opcional para `npm run db:apply-privileges` (por defecto usa DATABASE_URL)
MIGRATION_DATABASE_URL=
MIGRATION_STATEMENT_TIMEOUT_MS=0

# Memoria Caché y Mensajería Redis en host (docker-compose*.yml sobreescribe a grupo1_redis:6379)
REDIS_URL=redis://:sgrai_redis_dev@localhost:6001
REDIS_PASSWORD=sgrai_redis_dev

# Puerto de Escucha HTTP y WebSockets
PORT=4001
NODE_ENV=development

# Seguridad, Firma JWT y Cifrado AES-256-GCM (OBLIGATORIOS en Docker y producción)
JWT_SECRET=<generar-con-openssl-rand-base64-48>
JWT_SECRET_PREVIOUS=                         # Opcional para rotación sin corte
JWT_EXPIRES_IN=8h
DATA_ENCRYPTION_KEY=<generar-con-openssl-rand-hex-32>
DATA_ENCRYPTION_KEY_PREVIOUS=                # Opcional para rotación sin corte de datos FIBE
AUTH_MAX_FAILED_ATTEMPTS=5
AUTH_LOCKOUT_MINUTES=15
COOKIE_SECURE=false # Solo `npm run dev` HTTP local; usar `true` en Docker y producción HTTPS

# CORS / CSRF y Alertas (en prod: ALLOWED_ORIGINS=https://sgrai.inf.uach.cl, APP_WEB_URL=https://sgrai.inf.uach.cl)
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001,http://localhost:7001,http://127.0.0.1:3000,http://127.0.0.1:3001,http://127.0.0.1:7001
TRUSTED_PROXY_HOPS=1
SECURITY_ALERT_WEBHOOK_URL=                  # Debe ser HTTPS externo (no loopback/IP privada)
SECURITY_ALERT_WEBHOOK_SECRET=               # Opcional: firma HMAC de alertas salientes

# Antivirus ClamAV (en Docker se sobreescribe a grupo1_clamav:3310, ANTIVIRUS_ENABLED=true, ANTIVIRUS_FAIL_OPEN=false)
CLAMAV_HOST=127.0.0.1
CLAMAV_PORT=8001
ANTIVIRUS_ENABLED=false
ANTIVIRUS_FAIL_OPEN=true

# Recuperación de Contraseñas y Correo SMTP (en Docker dev apunta a grupo1_mailpit:1025)
APP_WEB_URL=http://localhost:3000
PASSWORD_RESET_TOKEN_TTL_MINUTES=30
PASSWORD_RESET_MAX_REQUESTS=3
PASSWORD_RESET_WINDOW_MINUTES=15
MAIL_TRANSPORT=smtp
SMTP_HOST=localhost
SMTP_PORT=9101
SMTP_SECURE=false
SMTP_FROM=Dirección de Gestión de Riesgos <no-reply@valdivia.cl>

# Variables PostgreSQL local (en servidor se segregan 3 roles sin superusuario)
POSTGRES_DB=sgrai
POSTGRES_USER=sgrai
POSTGRES_PASSWORD=sgrai_dev
```

#### Variables Adicionales de Producción, Roles BD y Scripts Operativos (`api/`)
- **Segregación de 3 roles PostgreSQL (`init-least-privilege.sql`):** `POSTGRES_APP_USER` (`sgrai_app`), `POSTGRES_APP_PASSWORD` (>= 16 chars, obligatorio), `POSTGRES_MIGRATOR_USER` (`sgrai_migrator`), `POSTGRES_MIGRATOR_PASSWORD` (>= 16 chars), `POSTGRES_MAINTENANCE_USER` (`sgrai_maintenance`), `POSTGRES_MAINTENANCE_PASSWORD` (>= 16 chars).
- **Provisión efímera del primer Administrador (`npm run db:bootstrap-admin`):** `BOOTSTRAP_ADMIN_EMAIL` (`@valdivia.cl`), `BOOTSTRAP_ADMIN_RUT` (Módulo 11 válido), `BOOTSTRAP_ADMIN_PASSWORD` (cumple `PoliticaPasswordSchema`, distinta de dev), `BOOTSTRAP_ADMIN_NOMBRES`, `BOOTSTRAP_ADMIN_APELLIDOS`, `BOOTSTRAP_ADMIN_TELEFONO` (opcional E.164) y `BOOTSTRAP_ADMIN_FORCE_PASSWORD_CHANGE` (`true` por defecto). **Nunca deben guardarse en `.env`.**
- **Respaldos nativos, FIM y retención (`api/scripts/ops/*.sh`):** `BACKUP_DIR` (`/var/backups/sgrai`), `BACKUP_GPG_RECIPIENT`, `REQUIRE_GPG_ENCRYPTION` (`true`), `INCLUDE_ENV_ENCRYPTED` (`false`), `BACKUP_OFFSITE_TARGET`, `RETENTION_DAYS` (`14`), `UPLOAD_DIR` (`/var/lib/sgrai/uploads`), `POSTGRES_BACKUP_USER`, `RTO_TARGET_SECONDS` (`7200`), `FIM_BASELINE_FILE` (`scripts/ops/.fim-baseline.sha256`).

### 2.2 Variables de los Frontends (`sgrai-web` y `sgrai-pwa`)

```bash
# URL base de la API REST y Socket.IO consumidas por el navegador (local: http://localhost:4001; prod: "" same-origin)
NEXT_PUBLIC_API_URL=http://localhost:4001
NEXT_PUBLIC_SOCKET_URL=http://localhost:4001

# URLs internas para rewrites Next.js y SSR en host (Docker sobreescribe a http://grupo1_backend:4001 y http://grupo1_pwa:7001)
INTERNAL_API_URL=http://localhost:4001
INTERNAL_PWA_URL=http://localhost:7001

# Secreto compartido en servidor (proxy.ts) — DEBE ser idéntico al de api/.env (NUNCA usar NEXT_PUBLIC_)
JWT_SECRET=<mismo-secreto-que-api/.env>

# Protección contra Host Header Injection y rutas en producción (opcional en local)
PUBLIC_APP_ORIGIN=https://sgrai.inf.uach.cl
ALLOWED_HOSTS=sgrai.inf.uach.cl
NEXT_PUBLIC_LOGIN_URL=/login                 # Solo sgrai-pwa

# Teléfono municipal de emergencias e institucionales (solo sgrai-web)
NEXT_PUBLIC_EMERGENCY_PHONE="632 288600"
```

---

## 3. Contenedorización con Docker (Multi-Stage Build Endurecido)

Los tres repositorios implementan compilación multi-etapa sobre `node:24-alpine`, eliminan gestores de paquetes (`npm`, `npx`, `corepack`, `yarn`) en la etapa `runner`, corren bajo usuario no root `nextjs:nodejs` (`UID/GID 1001`) y declaran `HEALTHCHECK` nativo.

### 3.1 Comparativa de Arquitectura de Contenedores

| Característica | `sgrai-api` (`grupo1_backend`) | `sgrai-web` (`grupo1_frontend`) | `sgrai-pwa` (`grupo1_pwa`) |
|---|---|---|---|
| **Imagen Base** | `node:24-alpine` | `node:24-alpine` | `node:24-alpine` |
| **Etapas de Build** | `deps` &rarr; `prod-deps` &rarr; `builder` &rarr; `runner` | `deps` &rarr; `builder` &rarr; `runner` | `deps` &rarr; `builder` &rarr; `runner` |
| **Punto de Arranque** | Bundle CJS compilado: `node dist/server.cjs` | Servidor standalone: `node server.js` | Servidor standalone: `node server.js` |
| **Puerto Expuesto** | `4001` (HTTP REST + `/api/socket.io/`) | `3000` (local) / `3001` (servidor) | `7001` (local y servidor, `basePath: /terreno`) |
| **Build Arguments** | Ninguno (100% en runtime) | `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SOCKET_URL`, `INTERNAL_API_URL`, `INTERNAL_PWA_URL` | `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SOCKET_URL`, `INTERNAL_API_URL` |
| **Healthcheck** | `http://127.0.0.1:4001/api/health` | `http://127.0.0.1:3000/` | `http://127.0.0.1:7001/terreno/site.webmanifest` |

### 3.2 Peculiaridades Operativas de Runtime
- **Backend Híbrido Endurecido (`PCG-08`):** `sgrai-api` compila `src/server.ts` a `dist/server.cjs` con `esbuild`, instala `ffmpeg` en el runner y copia únicamente `prod-deps` (sin `npm`, `npx`, `tsx` ni `src/`). Por esta razón, las migraciones Kysely (`npm run db:migrate`) **no** deben ejecutarse con `docker exec grupo1_backend npx tsx ...`.
- **Frontends Standalone:** `sgrai-web` y `sgrai-pwa` compilan mediante `output: 'standalone'` en Next.js. Los `rewrites()` (`/api/:path*`, `/uploads/:path*`, `/terreno/:path*`) quedan compilados en `.next/routes-manifest.json` durante `docker build` usando `INTERNAL_API_URL` e `INTERNAL_PWA_URL`.

---

## 4. Orquestación con Docker Compose (Local vs. Producción)

### 4.1 Entorno de Desarrollo Local (`docker-compose.yml`)

1. **Preparar variables de entorno:**
   ```bash
   cp api/.env.example api/.env && cp web/.env.example web/.env && cp web-app/.env.example web-app/.env
   # Generar e inyectar el MISMO JWT_SECRET en los 3 .env: openssl rand -base64 48
   # Generar DATA_ENCRYPTION_KEY en api/.env: openssl rand -hex 32
   ```
2. **Modo Híbrido Recomendado (infraestructura en Docker + apps en host con hot-reload):**
   ```bash
   cd api && docker compose up -d postgres redis mailpit clamav
   npm run db:migrate && npm run db:seed
   npm run dev          # en api/ (:4001)
   # En otras terminales: (cd web && npm run dev) y (cd web-app && npm run dev)
   ```
3. **Modo Docker Completo (todos los contenedores):**
   ```bash
   cd api && docker compose up -d --build
   npm run db:migrate && npm run db:seed
   (cd ../web && docker compose up -d --build) &
   (cd ../web-app && docker compose up -d --build) &
   wait
   ```

> [!NOTE]
> `grupo1_backend` depende de `grupo1_clamav` con `condition: service_started`. En el primer arranque `grupo1_clamav` tarda ~60–120 s en cargar sus firmas; mientras no pase a `healthy`, la carga de adjuntos (`POST /api/evidencia/adjuntos`) rechazará archivos en modo *fail-closed* (`ANTIVIRUS_FAIL_OPEN=false`). Asimismo, `api/docker-compose.yml` fija `NODE_ENV=production` y `COOKIE_SECURE=true` por defecto.

### 4.2 Servidor de Producción On-Premise (`docker-compose.server.yml`)
En producción, los 3 repositorios consumen imágenes inmutables publicadas en GHCR (exigiendo `IMAGE_TAG` obligatorio sin valor por defecto), enlazan puertos exclusivamente en `127.0.0.1:*01`, habilitan Redis AOF (`--appendonly yes`), segregan los 3 roles PostgreSQL (`./scripts/db/init-least-privilege.sql`) y aplican endurecimiento de contenedores (`cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`, `read_only: true`, `tmpfs: [/tmp]` en apps):

#### 4.2.1 Arranque Inicial desde Cero (Bootstrap de Producción)
```bash
# 1. Crear red compartida y configurar .env en api/, web/ y web-app/
#    (JWT_SECRET, DATA_ENCRYPTION_KEY, IMAGE_TAG, POSTGRES_PASSWORD, POSTGRES_APP_PASSWORD,
#     POSTGRES_MIGRATOR_PASSWORD, POSTGRES_MAINTENANCE_PASSWORD, REDIS_PASSWORD, ALLOWED_ORIGINS)
docker network inspect red_taller_software >/dev/null 2>&1 || docker network create red_taller_software

# 2. Descargar imágenes y levantar infraestructura + servicios
docker compose -f api/docker-compose.server.yml pull && docker compose -f api/docker-compose.server.yml up -d --remove-orphans
docker compose -f web/docker-compose.server.yml pull && docker compose -f web/docker-compose.server.yml up -d --remove-orphans
docker compose -f web-app/docker-compose.server.yml pull && docker compose -f web-app/docker-compose.server.yml up -d --remove-orphans

# 3. Aplicar roles PostgreSQL (sgrai_app, sgrai_migrator, sgrai_maintenance), ejecutar migraciones 001–006 y sellar privilegios tabla por tabla
cd api
MIGRATION_DATABASE_URL="postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" npm run db:apply-privileges
DATABASE_URL="postgresql://${POSTGRES_MIGRATOR_USER:-sgrai_migrator}:${POSTGRES_MIGRATOR_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" npm run db:migrate
DATABASE_URL="postgresql://${POSTGRES_MIGRATOR_USER:-sgrai_migrator}:${POSTGRES_MIGRATOR_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" npm run db:migrate:status
MIGRATION_DATABASE_URL="postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" npm run db:apply-privileges

# 4. Crear el primer ADMIN real por variables efímeras (NUNCA usar db:seed en producción)
DATABASE_URL="postgresql://${POSTGRES_MIGRATOR_USER:-sgrai_migrator}:${POSTGRES_MIGRATOR_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" \
  BOOTSTRAP_ADMIN_EMAIL="admin.dgrd@valdivia.cl" \
  BOOTSTRAP_ADMIN_RUT="<RUT-VALIDO>" \
  BOOTSTRAP_ADMIN_PASSWORD="<CLAVE-SEGURA>" \
  BOOTSTRAP_ADMIN_NOMBRES="Administrador" \
  BOOTSTRAP_ADMIN_APELLIDOS="DGRD" \
  npm run db:bootstrap-admin

# 5. Inicializar baseline FIM de archivos críticos
./scripts/ops/verify-file-integrity.sh --init
```

#### 4.2.2 Despliegue Incremental (Actualización de Versión)
Para actualizaciones posteriores sobre un entorno ya inicializado, seguir el procedimiento de la Sección 6 (respaldo previo, actualización de `IMAGE_TAG`, `db:migrate`, `db:apply-privileges` y verificación FIM).

---

## 5. Contrato de Interoperabilidad, OpenAPI y Socket.IO

### 5.1 Generación Automática de Tipos en `sgrai-web` y `sgrai-pwa`
`sgrai-api` expone su especificación OpenAPI 3.0 generada desde Zod en `/openapi.json`.
- En `sgrai-web`: `npm run generate-api-types` (`openapi-typescript ${API_SPEC_URL:-http://localhost:4001/openapi.json} -o src/types/api-generated.d.ts`).
- En `sgrai-pwa`: `npm run api:generate` (`openapi-typescript http://localhost:4001/openapi.json -o src/types/api-generated.d.ts`).

> [!IMPORTANT]
> Cuando `NODE_ENV=production`, `GET /openapi.json` exige sesión autenticada con el permiso RBAC `sistema:configuracion:leer` (`api/src/app/openapi.json/route.ts`). Para regenerar tipos localmente ejecuta `npm run dev` en `api/`.

### 5.2 Canal en Tiempo Real (Socket.IO + Redis Pub/Sub)
- Ruta unificada en el mismo puerto HTTP de `sgrai-api`: `/api/socket.io/`.
- Autenticación JWT obligatoria en handshake (`withCredentials: true`, `auth.client`: `web` | `terreno`), recuperación de estado tras microcortes (`2 min`, `skipMiddlewares: false`), acuse `notificacion:ack` y sincronización multi-instancia mediante canal Redis `sgrai:socket-events`.

### 5.3 Resumen de Endpoints de la API REST (89 Rutas / 131 Endpoints HTTP)
El catálogo completo verificado contra `api/src/app/**/route.ts` se mantiene centralizado en [inventario-rutas.md](../api/inventario-rutas.md):

| Dominio Funcional | Rutas | Endpoints HTTP | Cobertura Principal |
|---|---|---|---|
| **Infraestructura y Catálogos** | 3 | 3 | `/api/health`, `/openapi.json`, `/api/catalogos` |
| **Seguridad y RBAC** | 9 | 14 | Login cookie-first / `bearer`, logout `jti`, recuperación, roles y permisos |
| **Personal, Patrullas y Cuadrillas** | 8 | 19 | Nómina, ubicación, patrullas verificadoras, estados y cuadrillas |
| **Recursos Logísticos** | 4 | 7 | Inventario municipal, mapa de mando y recursos en terreno |
| **Geolocalización y Cuadrantes** | 2 | 2 | Límites GeoJSON y posiciones GPS en vivo |
| **Incidentes y Avisos Ciudadanos** | 16 | 24 | Avisos, seguimiento, verificación/descarte, duplicados, prioridad, relaciones |
| **Operaciones Tácticas y Misiones** | 10 | 11 | Despacho, aceptación/rechazo PWA, llegada, reporte, apoyo, hitos, cierre |
| **Terreno y Evidencia Multimedia** | 4 | 6 | Bandeja pendiente, acuse notificaciones, adjuntos ClamAV, descarga segura |
| **Puntos Críticos** | 3 | 6 | Catastro georreferenciado, mapa y baja lógica |
| **Eventos ATP (Prevención, Recuperación, FIBE)** | 18 | 26 | ATP, vínculos, prevención, recuperación, asistencia social y PDF FIBE |
| **Dashboard y Reportería SENAPRED** | 3 | 4 | Estadísticas estratégicas, borrador y emisión Alfa 37-G |
| **Configuración y Auditoría del Sistema** | 8 | 11 | `/api/sistema/info`, tipos de afectación, cuadrantes, auditoría y exportación CSV |

---

## 6. Pipeline de Integración y Entrega Continua (CI/CD)

Los tres repositorios (`api/.github/workflows/build.yml`, `web/.github/workflows/build.yml`, `web-app/.github/workflows/build.yml`) ejecutan un pipeline idéntico de dos etapas:

1. **Job `security-and-quality` (`ubuntu-latest`, Node `24.11.1`):**
   - `npm ci --ignore-scripts`
   - `npm audit --omit=dev --audit-level=high` (`PCG-08`)
   - `npm run lint`, `npm run typecheck`, `npm test`
2. **Job `build` (`needs: security-and-quality`):**
   - Build local con Docker Buildx (caché GHA) e inyección de build-args en `web` y `web-app`.
   - Escaneo de vulnerabilidades con **Trivy** (`severity: CRITICAL,HIGH`, `ignore-unfixed: true`, `exit-code: '1'`).
   - En push a `main`, `develop` o tags `v*`, publicación en GHCR (`ghcr.io/sgrai-uach/api`, `ghcr.io/sgrai-uach/web`, `ghcr.io/sgrai-uach/web-app`) con `provenance: true` y `sbom: true`.
- **Política de Tags Inmutables:** Se generan únicamente etiquetas `vX.Y.Z` (semver) y `sha-<short>` (sin tags mutables `latest`, `stable` ni `develop`).

### Procedimiento de Despliegue en Servidor
```bash
cd /srv/sgrai
# 1. Respaldo previo obligatorio
./api/scripts/ops/backup-db.sh
# 2. Actualizar IMAGE_TAG=sha-<commit> en .env y descargar/recrear los 3 servicios
docker compose -f api/docker-compose.server.yml pull && docker compose -f api/docker-compose.server.yml up -d --remove-orphans
docker compose -f web/docker-compose.server.yml pull && docker compose -f web/docker-compose.server.yml up -d --remove-orphans
docker compose -f web-app/docker-compose.server.yml pull && docker compose -f web-app/docker-compose.server.yml up -d --remove-orphans
# 3. Ejecutar migraciones como sgrai_migrator (nunca dentro de grupo1_backend) y verificar estado
cd api
DATABASE_URL="postgresql://${POSTGRES_MIGRATOR_USER:-sgrai_migrator}:${POSTGRES_MIGRATOR_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" npm run db:migrate
DATABASE_URL="postgresql://${POSTGRES_MIGRATOR_USER:-sgrai_migrator}:${POSTGRES_MIGRATOR_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" npm run db:migrate:status
# 4. Re-aplicar privilegios mínimos tabla por tabla (incluye auditoría append-only y protección de kysely_migration)
MIGRATION_DATABASE_URL="postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD}@127.0.0.1:5001/${POSTGRES_DB:-sgrai}" npm run db:apply-privileges
# 5. Validar integridad de archivos críticos (FIM)
./scripts/ops/verify-file-integrity.sh --check
```

---

## 7. Operación y Mantenimiento de Base de Datos (PostGIS + Kysely)

### 7.1 Migraciones, Mínimo Privilegio, Bootstrap, ARCO y Semillas
- **Motor y esquema:** PostgreSQL 16 + PostGIS 3.4, SRID 4326 (WGS84), **6 migraciones fundacionales v1.0** (`001`–`006`, incluyendo `006_integridad_auditoria.ts` para `log_cambios_usuarios` con `ON DELETE RESTRICT` e `integrity_hash` en `auditoria_seguridad`) con **0 usuarios**. El runner `migrator.ts` opera en modo estricto (`allowUnorderedMigrations: false`, soporta `npm run db:migrate:status` y `npm run db:migrate:down -- --confirm`).
- **Mínimo privilegio y append-only (`PCG-03`/`PCG-06`/`PCG-09`):** `api/scripts/db/init-least-privilege.sql` (`npm run db:apply-privileges`) define 3 roles sin privilegios de superusuario (`sgrai_migrator`, `sgrai_app`, `sgrai_maintenance`), otorga permisos explícitos tabla por tabla (sin `GRANT ON ALL TABLES` ni `ALTER DEFAULT PRIVILEGES`), fuerza *append-only* (`SELECT, INSERT`) sobre `auditoria_seguridad`, `auditoria_exportacion_reporte`, `log_cambios_usuarios` y `mision_hito`, y restringe `kysely_migration*`.
- **Provisión de Administrador (`db:bootstrap-admin`):** crea de forma idempotente el primer `ADMIN` activo leyendo `BOOTSTRAP_ADMIN_{EMAIL,RUT,PASSWORD,...}` de variables de entorno efímeras (validando `PoliticaPasswordSchema`, costo bcrypt 12 y auditoría `ADMIN_BOOTSTRAP_CREADO`).
- **Derechos ARCO (`PCG-07`):** `npm run arco:export -- --rut <RUT>` (portabilidad/acceso) y `npm run arco:anonymize -- --rut <RUT> --dry-run|--apply` (supresión/anonimización preservando integridad referencial y registrando auditoría).
- **Saneamiento de cuentas demo (`db:purge-demo-users`):** en entornos heredados, audita con `--dry-run` y elimina o neutraliza con `--apply` las cuentas demo (protegido por guardrail anti-lockout).
- **Semillas (bloqueadas si `NODE_ENV=production`):** `npm run db:seed` (completo, incluye `usuarios-base` y `usuarios-qa`), `npm run db:seed:base` (operativo limpio con `usuarios-base`), `npm run db:limites`, flags `--only=<id>`, `--skip=<id>`, `--clean`. Las cuentas demo (`Valdivia2026!`) jamás se crean en `db:migrate`.

### 7.2 Respaldos Cifrados Nativos, Verificación Aislada, Integridad y Retención (`PCG-06` / `PCG-07`)
- **Respaldo diario nativo (`api/scripts/ops/backup-db.sh`):** Ejecución nativa sin Docker mediante `pg_dump`/`pg_dumpall` (con `--format=custom --compress=9 --no-owner --no-acl`), cifrado GPG en *streaming* (`pipe` directo sin `.dump` en claro en disco), respaldo cifrado de `uploads/` y configuración/scripts críticos, manifiesto `SHA256SUMS`, permisos `600` y rotación de `14` días en `/var/backups/sgrai`.
- **Verificación aislada (`api/scripts/ops/verify-restore.sh`):** Valida `SHA256SUMS` obligatorio, descifra en *streaming* hacia una base PostgreSQL temporal nativa con `--exit-on-error`, verifica conteo de tablas (`>= 41`), tablas críticas, integridad de `adjunto.url` vs archivos en `uploads/` y mide el RTO real antes de limpiar la BD temporal.
- **Integridad de archivos críticos — FIM (`api/scripts/ops/verify-file-integrity.sh`):** Genera (`--init`) y verifica (`--check`) las sumas SHA-256 de archivos críticos del servidor (`package.json`, `next.config.ts`, `src/proxy.ts`, `src/lib/config/env.ts`, `scripts/db/init-least-privilege.sql`, `scripts/ops/backup-db.sh`, `scripts/ops/verify-restore.sh`, `scripts/ops/purge-retention.sql`) contra `scripts/ops/.fim-baseline.sha256`.
- **Purga de retención y huérfanos (`api/scripts/ops/purge-retention.sql` y `purge-orphan-uploads.sh`):** Elimina `rate_limit_buckets` > 1 día, `jwt_revocados` > 1 día, `token_recuperacion_contrasena` > 7 días, `auditoria_seguridad` > 180 días y limpia archivos huérfanos en `uploads/` fuera de BD.
- **Metas operativas:** **RPO <= 24 horas** · **RTO <= 2 horas**.

### 7.3 Matriz de Scripts Operativos (`npm run` y `scripts/ops/`)

| Comando / Script | Propósito | Rol BD / Permiso | Variables / Flags Requeridas | Apto en Producción |
|---|---|---|---|---|
| `npm run db:migrate` | Ejecuta migraciones pendientes (`001`–`006`) | `sgrai_migrator` o admin | `DATABASE_URL`, `MIGRATION_STATEMENT_TIMEOUT_MS` | Sí |
| `npm run db:migrate:status` | Lista estado (`APLICADA` / `PENDIENTE`) | `sgrai_migrator` / `sgrai_app` | `DATABASE_URL` | Sí |
| `npm run db:migrate:down -- --confirm` | Revierte la última migración | `sgrai_migrator` o admin | `DATABASE_URL`, flag `--confirm` obligatorio | Solo contingencia |
| `npm run db:apply-privileges` | Crea roles y aplica matriz por tabla | `postgres` (admin BD) | `MIGRATION_DATABASE_URL`, `POSTGRES_APP_PASSWORD` (>= 16 chars) | Sí (obligatorio post-migrate) |
| `npm run db:bootstrap-admin` | Crea el 1er `ADMIN` idempotente | `sgrai_migrator` o admin | `BOOTSTRAP_ADMIN_{EMAIL,RUT,PASSWORD,NOMBRES,APELLIDOS}` | Sí (solo bootstrap) |
| `npm run db:purge-demo-users` | Audita/purga cuentas demo heredadas | `sgrai_migrator` o admin | `--dry-run` (auditar) / `--apply` (ejecutar) | Sí (saneamiento) |
| `npm run db:seed` / `db:seed:base` | Pobla datos de desarrollo/QA | `sgrai` (dev) | Bloqueado si `NODE_ENV=production` | **No** |
| `npm run arco:export` | Exporta datos personales de un titular | `sgrai_maintenance` o admin | `--rut <RUT> [--ticket <ID>]`, `DATA_ENCRYPTION_KEY` | Sí |
| `npm run arco:anonymize` | Anonimiza registros ARCO | `sgrai_maintenance` o admin | `--rut <RUT> --ticket <ID> [--apply]` | Sí |
| `./scripts/ops/backup-db.sh` | Respaldo nativo cifrado GPG (4 activos) | `postgres` / `BACKUP_USER` | `BACKUP_GPG_RECIPIENT`, `BACKUP_DIR`, `UPLOAD_DIR` | Sí |
| `./scripts/ops/verify-restore.sh` | Prueba aislada de restauración y RTO | `postgres` | Ruta a `sgrai_backup_...`, `MIN_EXPECTED_TABLES=41` | Sí |
| `./scripts/ops/verify-file-integrity.sh` | Monitoreo FIM sobre código/scripts críticos | Sistema de archivos | `--init` o `--check` | Sí |
| `./scripts/ops/purge-orphan-uploads.sh` | Detecta/limpia archivos huérfanos en disco | `sgrai_maintenance` | `--apply` (sin flag opera en dry-run) | Sí |

---

## 8. Monitoreo, Auditoría, Telemetría y Respuesta a Incidentes (`PCG-09`)

- **Endpoints de salud y diagnóstico:**
  - `GET /api/health` (público): liveness check para sondas Docker (`{ status: "ok", timestamp }`).
  - `GET /api/sistema/info` (Administrador / `sistema:configuracion:leer`): verifica conectividad real de PostgreSQL + Redis (`PING`), versión, uptime y conteo operativo.
- **Auditoría y alertas:** `auditoria_seguridad` + `sanitizarObjetoLog` (redacta credenciales y PII con `[REDACTED]`), alertas `SECURITY_ALERT:<evento>` en `stderr` JSON + webhook `SECURITY_ALERT_WEBHOOK_URL`, exportación CSV en `/api/sistema/auditoria/exportar`.
- **Respuesta a incidentes (`PCG-09`):** 1) Detección/triaje (0–15 min); 2) Contención (15–30 min: incrementar `token_version`, desactivar cuenta o rotar `JWT_SECRET`); 3) Preservación de evidencia sin exponer PII; 4) Notificación a PCG/DGRD; 5) Recuperación y post-mortem.
- **Rollback determinista:** Fijar `IMAGE_TAG=sha-<previo>` en `.env` y recrear `grupo1_backend`, `grupo1_frontend` y/o `grupo1_pwa` con `docker compose -f <repo>/docker-compose.server.yml up -d --force-recreate`.

---

## 9. Matrices Consolidadas de Referencia Operativa

### 9.1 Matriz de Servicios y Puertos `*01` en Docker

| Contenedor | Repositorio | Puerto Interno | Puerto Host (`127.0.0.1`) | Red Docker | Propósito |
|---|---|---|---|---|---|
| `grupo1_backend` | `sgrai-api` | `4001/TCP` | `4001:4001` | `red_taller_software` | API REST y Socket.IO (`/api/socket.io/`) |
| `grupo1_frontend` | `sgrai-web` | `3000` (dev) / `3001` (prod) | `3000:3000` (dev) / `3001:3001` (prod) | `red_taller_software` | UI Web, SSR y rewrites a PWA/API |
| `grupo1_pwa` | `sgrai-pwa` | `7001/TCP` | `7001:7001` | `red_taller_software` | PWA Terreno (`basePath: /terreno`) |
| `grupo1_postgres` | `sgrai-api` | `5432/TCP` | `5001:5432` | `red_taller_software` | PostgreSQL 16 + PostGIS 3.4 |
| `grupo1_redis` | `sgrai-api` | `6379/TCP` | `6001:6379` | `red_taller_software` | Caché, rate-limit, revocación y Pub/Sub |
| `grupo1_clamav` | `sgrai-api` | `3310/TCP` | `8001:3310` | `red_taller_software` | Antivirus de adjuntos (`zINSTREAM`) |
| `grupo1_mailpit` | `sgrai-api` | `8025, 1025/TCP` | `9001:8025`, `9101:1025` (solo dev) | `red_taller_software` | Captura SMTP local |

### 9.2 Guía Rápida de Mitigación de Incidentes

| Síntoma | Causa Probable | Mitigación Inmediata |
|---|---|---|
| **API aborta al arrancar** | `JWT_SECRET` o `DATA_ENCRYPTION_KEY` faltante/inválida, `COOKIE_SECURE=false` en prod, `DATABASE_URL` como `postgres` o falla `validarConfiguracionSeguridad()`. | Verificar `JWT_SECRET` (`>= 32` chars, idéntico en 3 `.env`), `DATA_ENCRYPTION_KEY` (32 bytes hex/base64), `COOKIE_SECURE=true`, `DATABASE_URL` con `sgrai_app`, `ALLOWED_ORIGINS` y `REDIS_URL`. |
| **Adjuntos fallan tras levantar Docker** | `grupo1_clamav` aún cargando firmas (60–120 s). | Esperar estado `healthy`: `docker inspect --format='{{.State.Health.Status}}' grupo1_clamav`. |
| **`403 CSRF_RECHAZADO`** | `Origin`/`Referer` fuera de `ALLOWED_ORIGINS` o `TRUSTED_PROXY_HOPS`. | Verificar `ALLOWED_ORIGINS=https://sgrai.inf.uach.cl` y cabeceras `X-Forwarded-Host` en Caddy. |
| **Error `401`/`403` en `/openapi.json`** | En `NODE_ENV=production` exige sesión con permiso `sistema:configuracion:leer`. | Regenerar tipos localmente con `npm run dev` en `api/`. |
| **Error `permission denied` en migración/app** | `db:migrate` corrió como `sgrai_app`, o faltó re-ejecutar `db:apply-privileges`. | Ejecutar `db:migrate` con `sgrai_migrator` y luego `npm run db:apply-privileges` como admin de BD. |
| **Redis no responde** | Servicio detenido o contraseña incorrecta en `REDIS_URL`. | Verificar `REDISCLI_AUTH=<clave> redis-cli ping`; el rate-limit opera con fallback en `rate_limit_buckets` (PostgreSQL). |
| **Regresión tras despliegue** | Bug en nueva imagen GHCR. | Fijar `IMAGE_TAG=sha-<previo>` en `.env` y ejecutar `docker compose -f <repo>/docker-compose.server.yml up -d --force-recreate`. |
