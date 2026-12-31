# Expediente de Ciberseguridad SGRAI — Protocolo PCG-CIB-001 (v4.2)

Este directorio reúne las evidencias técnicas, matrices, inventarios y procedimientos exigidos por el **Departamento de Planificación y Control de Gestión (PCG)** de la Ilustre Municipalidad de Valdivia conforme al **Protocolo PCG-CIB-001 v4.2** y al **Informe PCG 2** (18 de diciembre de 2026).

---

## 1. Trazabilidad Directa al Informe PCG 2

| N° | Severidad | Hallazgo del Informe | Estado / Resolución Documentada |
|---|---|---|---|
| **01** | Alta | Autenticación multifactor (MFA) (`PCG-02.06`, `PCG-08.13`) | **Excluido de implementación en esta entrega** por indicación expresa: será implementado posteriormente por el equipo de PCG de la Municipalidad de Valdivia. Registrado en matriz como `EXCEPCIÓN DOCUMENTADA` / `EN PROCESO` con controles compensatorios (rate-limit 3 dimensiones, bloqueo tras 5 intentos, `token_version`, revocación inmediata). |
| **02** | Media | Entrega simultánea de JWT en cookie `HttpOnly` y cuerpo JSON (`POST /api/seguridad/login`) | **Resuelto y verificado.** Los flujos de navegador (`sgrai-web`, `sgrai-pwa`) reciben únicamente la cookie `HttpOnly` `sgrai_auth_token` (`SameSite=Lax`) omitiendo `token` y `tipoToken` del JSON. Clientes no-navegador usan `X-Auth-Mode: bearer` (rechazado con `400` si proviene de navegador con `Origin`/`Sec-Fetch-Mode`). Ver [AUTENTICACION_Y_CLIENTES.md](AUTENTICACION_Y_CLIENTES.md). |
| **03** | Media | Límites de intentos de acceso por cuenta y origen no compartidos ante caída de Redis | **Resuelto y verificado.** Se habilita conexión activa de Redis (`ensureRedisReady`) con script Lua atómico, respaldo compartido multi-instancia en PostgreSQL (`rate_limit_buckets`), limitación en 3 dimensiones (`IP`, `cuenta SHA-256`, `par cuenta+IP`), protección anti-spoofing de `X-Forwarded-For` (`TRUSTED_PROXY_HOPS`) y modo *fail-closed* en producción si fallan ambos almacenes. Ver [AUTENTICACION_Y_CLIENTES.md](AUTENTICACION_Y_CLIENTES.md) e [INFORME_PRUEBAS_SEGURIDAD_10A.md](INFORME_PRUEBAS_SEGURIDAD_10A.md). |

---

## 2. Documentos del Expediente

1. [ANEXO_A_FICHA_TECNICA_SGRAI.md](ANEXO_A_FICHA_TECNICA_SGRAI.md) — Registro mínimo obligatorio (18 campos Anexo A).
2. [MATRIZ_CUMPLIMIENTO_PCG_CIB_001.csv](MATRIZ_CUMPLIMIENTO_PCG_CIB_001.csv) — Matriz de implementación y auditoría (`PCG-01`..`PCG-10B`, columnas Anexo B, estados canónicos §8.2).
3. [AUTENTICACION_Y_CLIENTES.md](AUTENTICACION_Y_CLIENTES.md) — Arquitectura de autenticación, cookies `HttpOnly`, modo `bearer` no-navegador, CSRF, revocación y rate-limit compartido.
4. [MATRIZ_ROLES_Y_PERMISOS_RBAC.md](MATRIZ_ROLES_Y_PERMISOS_RBAC.md) — Los 8 perfiles institucionales, permisos granulares, aislamiento horizontal y enmascaramiento PII.
5. [INVENTARIO_DATOS_Y_PRIVACIDAD.md](INVENTARIO_DATOS_Y_PRIVACIDAD.md) — Inventario de datos personales/sensibles (FIBE, informantes, personal, telemetría), minimización y retención (Ley 19.628 / 21.719).
6. [INVENTARIO_COMPONENTES_Y_DEPENDENCIAS.md](INVENTARIO_COMPONENTES_Y_DEPENDENCIAS.md) — Stack, versiones soportadas, resultados `npm audit`, Trivy y cadena de suministro CI/CD.
7. [PLAN_RESPALDOS_Y_RECUPERACION.md](PLAN_RESPALDOS_Y_RECUPERACION.md) — Mínimo privilegio en BD (`sgrai_app`), respaldo cifrado (`backup-db.sh`), verificación aislada y acta de restauración.
8. [PROCEDIMIENTO_RESPUESTA_INCIDENTES.md](PROCEDIMIENTO_RESPUESTA_INCIDENTES.md) — Trazabilidad `auditoria_seguridad`, alertas webhook, contención, escalamiento PCG/DGRD y simulacro.
9. [INFORME_PRUEBAS_SEGURIDAD_10A.md](INFORME_PRUEBAS_SEGURIDAD_10A.md) — Resultados verificados de pruebas internas (`PCG-10A`), alcance `PCG-10B` y plan de despliegue/reversión.
10. [Caddyfile.production.example](Caddyfile.production.example) — Plantilla de reverse proxy TLS 1.2/1.3 y cabeceras de seguridad.

> [!NOTE]
> **Provisión segura de usuarios (`PCG-02` / `PCG-06`):** Las migraciones Kysely (`001`–`005`) no crean usuarios ni embeben contraseñas predeterminadas. Las cuentas de desarrollo/QA viven únicamente en `api/scripts/seed/` (bloqueado en `NODE_ENV=production`), y la provisión inicial en producción se realiza vía `npm run db:bootstrap-admin` (además de `npm run db:purge-demo-users` para saneamiento). El rol de BD `sgrai_app` opera con tablas de auditoría estrictamente *append-only* (`SELECT, INSERT`).
