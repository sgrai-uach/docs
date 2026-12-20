# Inventario de Componentes, Dependencias y Cadena de Suministro (`PCG-08`)

## 1. Stack Tecnológico y Versiones Soportadas

| Componente | Versión Vigente | Repositorio / Servicio | Soporte / Estado |
|---|---|---|---|
| **Node.js** | `24.11.1` (Alpine en Docker) | `api/`, `web/`, `web-app/` | LTS vigente |
| **Next.js** | `^16.5.3` | `api/`, `web/`, `web-app/` | Vigente |
| **React / React DOM** | `19.2.8` | `api/`, `web/`, `web-app/` | Vigente |
| **TypeScript** | `^5` | `api/`, `web/`, `web-app/` | Vigente |
| **PostgreSQL + PostGIS** | `16` + PostGIS `3.4` | Infraestructura Docker | LTS vigente |
| **Redis** | `7` (Alpine) | Infraestructura Docker | Vigente |
| **ClamAV** | Imagen oficial `clamav/clamav` | Infraestructura Docker | Escaneo `zINSTREAM` obligatorio en prod |
| **Socket.IO** | `^4.8.3` | `api/`, `web/`, `web-app/` | Vigente |
| **Kysely** | `^0.29.5` | `api/` | Migraciones contiguas `001`–`082` |
| **Zod** | `^4.x` | `api/`, `web/`, `web-app/` | Validación estricta en servidor y cliente |
| **Vitest** | `^4.1.12` (devDependency) | `api/`, `web/`, `web-app/` | Actualizado para remediar CVE de `vitest`/`tinypool`/`@vitest/mocker` |

---

## 2. Estado de Auditoría de Dependencias (`npm audit`)

| Repositorio | Vulnerabilidades Producción | Vulnerabilidades Totales (`dev` + `prod`) | Resultado |
|---|---|---|---|
| `api/` (`sgrai-api`) | `0` | **`0`** (`found 0 vulnerabilities`) | Aprobado |
| `web/` (`sgrai-web`) | `0` | **`0`** (`found 0 vulnerabilities`) | Aprobado |
| `web-app/` (`sgrai-pwa`) | `0` | **`0`** (`found 0 vulnerabilities`) | Aprobado |

---

## 3. Controles de Contenedores y CI/CD

- **Sin `devDependencies` ni herramientas de build en runtime (`api/Dockerfile`):** El servidor personalizado `src/server.ts` se empaqueta con `esbuild` en la etapa `builder` (`dist/server.cjs`) y la etapa `runner` instala únicamente dependencias de producción (`npm ci --omit=dev --ignore-scripts`), ejecutándose como usuario no privilegiado `nextjs` (`UID 1001`) compatible con `read_only: true`.
- **Variables de build seguras (`web/Dockerfile`):** Los `ARG NEXT_PUBLIC_*` tienen valor por defecto vacío (`""`), evitando hornear URLs locales en imágenes productivas.
- **Pipeline CI/CD (`.github/workflows/build.yml`):** Incluye `npm ci --ignore-scripts`, `npm audit --omit=dev --audit-level=high`, `npm run lint`, `npm run typecheck`, `npm test`, escaneo de imagen con **Trivy** (`CRITICAL,HIGH`, `exit-code: '1'`) y publicación en GHCR con **SBOM y provenance**.
