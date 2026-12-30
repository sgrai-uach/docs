# AGENTS.md — `sgrai-docs` (`docs/`)

Este archivo define el contexto, la estructura y las normas editoriales para cualquier asistente de IA que trabaje sobre `sgrai-docs` (`docs/`), la **fuente de verdad documental centralizada** del Sistema de Gestión de Respuesta ante Incidentes (SGRAI) de la Dirección de Gestión de Riesgos de Desastres (DGRD) de la Ilustre Municipalidad de Valdivia.

---

## 1. Índice Maestro del Repositorio

Consulta siempre [README.md](README.md), [ESTANDAR_DOCUMENTACION.md](ESTANDAR_DOCUMENTACION.md) y [CHANGELOG.md](CHANGELOG.md) como punto de partida.

| Carpeta | Propósito | Documentos Clave |
|---|---|---|
| `api/` | Contratos funcionales REST, WebSockets e inventario de rutas | [api/README.md](api/README.md), [api/inventario-rutas.md](api/inventario-rutas.md), [api/seguridad.md](api/seguridad.md), [api/sistema.md](api/sistema.md), [api/incidentes.md](api/incidentes.md), [api/misiones.md](api/misiones.md), [api/eventos-atp.md](api/eventos-atp.md), [api/contratos-terreno.md](api/contratos-terreno.md), [api/estandar-filtros-listados.md](api/estandar-filtros-listados.md) |
| `arquitectura/` | Arquitectura del sistema, mapas Leaflet y 90 diagramas UML (`H1`–`H86`) | [arquitectura/README.md](arquitectura/README.md), [arquitectura/arquitectura-sistema.md](arquitectura/arquitectura-sistema.md), [arquitectura/architecture.md](arquitectura/architecture.md), [arquitectura/architecture-pwa.md](arquitectura/architecture-pwa.md), [arquitectura/capas-cartograficas.md](arquitectura/capas-cartograficas.md), [arquitectura/tecnica-mapa-leaflet-h19.md](arquitectura/tecnica-mapa-leaflet-h19.md) |
| `base-de-datos/` | Diccionario físico de tablas, relaciones y privilegios mínimos | [base-de-datos/diccionario-de-datos.md](base-de-datos/diccionario-de-datos.md) |
| `ciberseguridad/` | Expediente `PCG-CIB-001 v4.2`, RBAC, privacidad, respaldos e incidentes | [ciberseguridad/README.md](ciberseguridad/README.md), [ciberseguridad/AUTENTICACION_Y_CLIENTES.md](ciberseguridad/AUTENTICACION_Y_CLIENTES.md), [ciberseguridad/MATRIZ_ROLES_Y_PERMISOS_RBAC.md](ciberseguridad/MATRIZ_ROLES_Y_PERMISOS_RBAC.md), [ciberseguridad/MATRIZ_CUMPLIMIENTO_PCG_CIB_001.csv](ciberseguridad/MATRIZ_CUMPLIMIENTO_PCG_CIB_001.csv) |
| `diseno/` | Sistemas de diseño y catálogo de componentes Web y PWA | [diseno/README.md](diseno/README.md), [diseno/design-system-web.md](diseno/design-system-web.md), [diseno/components-web.md](diseno/components-web.md), [diseno/design-system-pwa.md](diseno/design-system-pwa.md), [diseno/components-pwa.md](diseno/components-pwa.md), [diseno/estandar-tarjetas-reportes-mando.md](diseno/estandar-tarjetas-reportes-mando.md) |
| `manuales/` | Manuales de usuario por Historia de Usuario (`web/` y `pwa/`) | [manuales/README.md](manuales/README.md), `manuales/web/`, `manuales/pwa/` |
| `operaciones/` | Despliegue Docker, Caddy, Redis, ClamAV y respaldos cifrados | [operaciones/manual-devops.md](operaciones/manual-devops.md) |
| `qa/` | Plantillas, matrices de terreno y registros de defectos por repo | [qa/README.md](qa/README.md), [qa/PLANTILLA_CASOS_DE_PRUEBA.md](qa/PLANTILLA_CASOS_DE_PRUEBA.md), [qa/matriz-pruebas-terreno.md](qa/matriz-pruebas-terreno.md), [qa/registro-defectos-api.md](qa/registro-defectos-api.md), [qa/registro-defectos-web.md](qa/registro-defectos-web.md), [qa/registro-defectos-pwa.md](qa/registro-defectos-pwa.md) |

---

## 2. Qué Actualizar Según el Tipo de Cambio en Código

| Cambio realizado en `api/`, `web/` o `web-app/` | Archivos a actualizar en `docs/` |
|---|---|
| Nuevo endpoint o cambio de contrato HTTP/Socket.IO | `api/<modulo>.md` y `api/inventario-rutas.md` (o `api/contratos-terreno.md` si afecta PWA) |
| Nueva migración Kysely o cambio de columnas/tablas | `base-de-datos/diccionario-de-datos.md` |
| Nuevo permiso RBAC, rol o cambio de autenticación | `ciberseguridad/MATRIZ_ROLES_Y_PERMISOS_RBAC.md` y/o `ciberseguridad/AUTENTICACION_Y_CLIENTES.md` |
| Nuevo flujo de usuario o pantalla (Web / PWA) | `manuales/web/H<n>-<slug>.md` o `manuales/pwa/H<n>-<slug>.md` (en PWA incluir siempre sección offline y permisos GPS/cámara) |
| Cambio en sistema de diseño o componentes compartidos | `diseno/design-system-*.md` y `diseno/components-*.md` |
| Defectos encontrados o resueltos en QA | `qa/registro-defectos-{api,web,pwa}.md` |

---

## 3. Reglas Editoriales y de Dominio

1. **Estándar obligatorio:** Sigue [ESTANDAR_DOCUMENTACION.md](ESTANDAR_DOCUMENTACION.md).
2. **Idioma:** Redacción en **Español**, manteniendo identificadores técnicos en inglés cuando correspondan al código o contrato OpenAPI.
3. **Consistencia de dominio:**
   - Enfoque ICS (Operaciones y Logística).
   - Alerta Temprana Preventiva (ATP) como instrumento agrupador transversal.
   - DIDECO completamente excluido del alcance (gestión social exclusivamente mediante Ficha FIBE por la DGRD).
4. **No duplicar el OpenAPI:** En `api/*.md` explica reglas de negocio, propósito de cada endpoint y errores no obvios (`403`, `409`); el detalle exacto de schemas vive en `../api/src/lib/openapi/index.ts`.

---

## 4. Flujo de Trabajo Git

- **Ramas:** Git Flow (`develop` como rama base; ramas `feature/...`, `docs/...`, `fix/...`).
- **Commits:** Conventional Commits en español (`docs(api): ...`, `docs(manuales): ...`) firmados criptográficamente con GPG (`git commit -S`).
- **Push:** Por SSH con `GIT_TERMINAL_PROMPT=0`.
