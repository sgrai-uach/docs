# SGRAI — Documentación Centralizada del Sistema (`sgrai-docs`)

Repositorio oficial de documentación técnica, funcional, arquitectónica, operativa, de ciberseguridad y aseguramiento de calidad (QA) del **Sistema de Gestión de Respuesta ante Incidentes (SGRAI)** de la Dirección de Gestión de Riesgos de Desastres (DGRD) de la Ilustre Municipalidad de Valdivia.

---

## 1. Mapa del Ecosistema Multi-Repositorio

| Repositorio | Carpeta Local | Rol Técnico | Stack y Puerto |
|---|---|---|---|
| `sgrai-uach/api` | `api/` | Backend REST, WebSockets/Socket.IO y BD | Next.js 16.5.3 (custom server), Node 24.11.1, PostgreSQL 16 + PostGIS, Kysely (`001`–`082`), Redis 7, ClamAV — `:3001` dev / `:4001` Docker |
| `sgrai-uach/web` | `web/` | Centro de Mando, Despacho, Call Center, Supervisión y Portal Ciudadano | Next.js 16.5.3, React 19, `next/font/local`, Leaflet — `:3000` |
| `sgrai-uach/web-app` | `web-app/` | Aplicación Móvil en Terreno (PWA) para Patrulla Verificadora y Cuadrillas | Next.js 16.5.3 (`basePath: /terreno`), IndexedDB offline queue — `:3002` |
| `sgrai-uach/docs` | `docs/` | Fuente de verdad documental, Historias de Usuario (`H1`–`H86`), diagramas UML y expediente PCG | Markdown, PlantUML, CSV Anexo B |

---

## 2. Índice Maestro de Documentación

| Carpeta | Contenido | Enlace |
|---|---|---|
| **Ciberseguridad (PCG)** | Expediente completo `PCG-CIB-001 v4.2`, Anexo A (18 campos), Matriz CSV Anexo B, evidencias Informe PCG 2, RBAC, privacidad, respaldos e incidentes | [ciberseguridad/README.md](ciberseguridad/README.md) |
| **Arquitectura y Diagramas** | Arquitectura del sistema, integraciones y **90 diagramas UML** (Componentes, ER, 2 estados y 86 secuencias `H1`–`H86`) | [arquitectura/README.md](arquitectura/README.md) |
| **API REST y WebSockets** | Inventario completo de las 77 rutas/métodos HTTP, contratos de seguridad (`HttpOnly` vs. `X-Auth-Mode: bearer`), eventos Socket.IO | [api/README.md](api/README.md) |
| **Base de Datos** | Diccionario de datos actualizado a migraciones contiguas **`001`–`082`**, modelo ER y privilegios mínimos (`sgrai_app`) | [base-de-datos/diccionario-de-datos.md](base-de-datos/diccionario-de-datos.md) |
| **Diseño e Interfaz** | Sistema de diseño, tipografía local (`next/font/local`), tokens y estándares visuales | [diseno/README.md](diseno/README.md) |
| **Operaciones (DevOps)** | Despliegue Docker multi-contenedor, Caddy, Redis, ClamAV, respaldos cifrados y retención | [operaciones/manual-devops.md](operaciones/manual-devops.md) |
| **Manuales de Usuario** | Manuales operativos para Centro de Mando (`web`) y Terreno (`pwa`) | [manuales/README.md](manuales/README.md) |
| **Aseguramiento de Calidad (QA)** | Plantilla de casos de prueba, matriz de terreno, registros de defectos e histórico completo (`H1`–`H86`) | [qa/README.md](qa/README.md) |

---

## 3. Flujo de Trabajo Git Flow en los 4 Repositorios

Los cuatro repositorios utilizan **Git Flow**:
- **`main`**: rama estable de producción / entregas aprobadas.
- **`develop`**: rama base de integración continua.
- **`feature/*`**, **`fix/*`**, **`bugfix/*`**, **`docs/*`**: ramas de trabajo creadas desde `develop` para integración vía Pull Request hacia `develop`.
- Todos los commits deben usar **Conventional Commits** en español y estar **firmados criptográficamente con GPG (`git commit -S`)**.

> [!NOTE]
> Consulta las normas de redacción, nomenclatura y trazabilidad en [ESTANDAR_DOCUMENTACION.md](ESTANDAR_DOCUMENTACION.md).
