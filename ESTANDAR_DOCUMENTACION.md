# Estándar de Documentación SGRAI

## 1. Principios Generales
1. **Fuente única de verdad:** Toda documentación técnica, funcional, de ciberseguridad, manuales de usuario, diagramas UML y evidencia QA reside en `sgrai-docs` (`docs/`). Los repositorios de código (`api/`, `web/`, `web-app/`) conservan únicamente su `README.md`, `GEMINI.md` y `CHANGELOG.md` enlazados hacia este repositorio.
2. **Idioma y ortografía:** Redacción en **español** con tildes y puntuación correctas, manteniendo identificadores técnicos, rutas y nombres de símbolos en su forma exacta de código.
3. **Veracidad técnica:** Prohibido documentar endpoints, tablas, tecnologías, puertos o controles inexistentes. Toda afirmación debe corresponder al código fuente y configuración vigente.

## 2. Reglas de Seguridad Documental
- **Prohibidas rutas locales absolutas:** Nunca incluir enlaces con esquema `file://` a directorios personales (`/home/...`, `C:\Users\...`). Usar siempre rutas relativas dentro del repositorio.
- **Prohibidos secretos y credenciales reales:** Nunca incluir contraseñas, claves privadas, tokens JWT activos ni secretos `.env` reales. Usar placeholders explícitos (ej. `<POSTGRES_APP_PASSWORD>`).
- **Prohibidos datos personales reales (PII):** No incluir RUTs, teléfonos, correos o fichas FIBE reales de ciudadanos en ejemplos o capturas.

## 3. Nomenclatura de Archivos y Carpetas
- **Documentos normativos / expedientes PCG / matrices:** `MAYUSCULAS_CON_GUIONES_BAJOS.md` / `.csv` (ej. `ANEXO_A_FICHA_TECNICA_SGRAI.md`, `MATRIZ_CUMPLIMIENTO_PCG_CIB_001.csv`).
- **Documentación técnica y manuales:** `kebab-case.md` (ej. `arquitectura-sistema.md`, `inventario-rutas.md`).
- **Diagramas UML:**
  - Fuentes PlantUML en `docs/arquitectura/diagramas/src/<identificador>.puml`.
  - Imágenes renderizadas en `docs/arquitectura/diagramas/<identificador>.png`.
  - Secuencias de Historia de Usuario: `H<N>-secuencia.puml` / `.png`.
- **Histórico QA:** `docs/qa/historico/{api,web,pwa}/HU<N>_CASOS_DE_PRUEBA.md`.

## 4. Estándar para Diagramas de Secuencia PlantUML
Todo diagrama de secuencia `H<N>-secuencia.puml` debe cumplir:
1. **Participantes reales:** Actor municipal/ciudadano, componente UI (`sgrai-web` / `sgrai-pwa`), hook/servicio cliente, Route Handler exacto en `sgrai-api`, guardias (`auth.guard`, RBAC, CSRF, rate-limit), Service/Repository y motores reales (`PostgreSQL + PostGIS`, `Redis`, `Socket.IO`, `ClamAV`, `IndexedDB`).
2. **Operaciones y validaciones explícitas:** Esquemas Zod, validaciones de negocio, consultas/transacciones SQL reales (`BEGIN`, `FOR UPDATE`, `COMMIT`), eventos Socket.IO/Redis y respuestas HTTP exactas (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `429`) mediante bloques `alt`/`else`.
3. **Cero plantillas genéricas:** Quedan prohibidos los textos `Operación Genérica`, `/api/...`, `SQL Query Compleja`, `Nest.js`, `MapBox`, `sgrai_token` o `x-user-id`.

## 5. Flujo Git Flow Documental
- Toda actualización documental en `sgrai-docs` se desarrolla en una rama `feature/*` o `docs/*` nacida de `develop`, mediante commits atómicos firmados (`git commit -S`) bajo Conventional Commits (`docs(ciberseguridad): ...`, `docs(diagramas): ...`, `docs(qa): ...`).
