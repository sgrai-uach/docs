# Índice Maestro de Diagramas UML (`sgrai-docs`)

Este directorio contiene los **90 diagramas UML** del sistema SGRAI (fuentes PlantUML en [`src/`](src/) y renderizados `.png` en esta carpeta).

---

## 1. Diagramas Estructurales y de Estado (4)

| Diagrama | Tipo | Descripción |
|---|---|---|
| [`diagrama_componentes_general.png`](diagrama_componentes_general.png) | Componentes | Arquitectura completa (`sgrai-web`, `sgrai-pwa`, `sgrai-api`, Caddy, PostgreSQL 16 + PostGIS, Redis 7, ClamAV, 8 roles) |
| [`diagrama_er.png`](diagrama_er.png) | Entidad-Relación (Chen) | Modelo conceptual en notación Chen clásica (migraciones `001`–`082`; tablas auxiliares sin FK documentadas en el diccionario) |
| [`H25-estados-evento-asistencia-social.png`](H25-estados-evento-asistencia-social.png) | Estados | Ciclo de estado de derivación a Asistencia Social post-incidente |
| [`H72-ciclo-estado-social.png`](H72-ciclo-estado-social.png) | Estados | Ciclo completo de caso de Asistencia Social hasta su cierre |

---

## 2. Diagramas de Secuencia (`H1`–`H86` — Cobertura 100%)

| Módulo | Historias de Usuario |
|---|---|
| **Ciudadanía y Portal Público** | [`H1`](H1-secuencia.png), [`H2`](H2-secuencia.png), [`H3`](H3-secuencia.png) |
| **Autenticación, Seguridad, Roles y Catálogos** | [`H4`](H4-secuencia.png), [`H5`](H5-secuencia.png), [`H27`](H27-secuencia.png), [`H59`](H59-secuencia.png), [`H65`](H65-secuencia.png), [`H66`](H66-secuencia.png), [`H67`](H67-secuencia.png) |
| **Logística, Recursos, Personal, Cuadrillas y Patrullas** | [`H6`](H6-secuencia.png)–[`H14`](H14-secuencia.png), [`H16`](H16-secuencia.png), [`H79`](H79-secuencia.png)–[`H85`](H85-secuencia.png) |
| **Centro de Mando, Call Center, Despacho y GIS** | [`H15`](H15-secuencia.png), [`H17`](H17-secuencia.png)–[`H24`](H24-secuencia.png), [`H34`](H34-secuencia.png), [`H52`](H52-secuencia.png)–[`H54`](H54-secuencia.png), [`H86`](H86-secuencia.png) |
| **Asistencia Social (FIBE / DGRD)** | [`H25`](H25-secuencia.png), [`H26`](H26-secuencia.png), [`H28`](H28-secuencia.png), [`H31`](H31-secuencia.png), [`H71`](H71-secuencia.png), [`H72`](H72-secuencia.png) |
| **Prevención, Puntos Críticos, Recuperación y Eventos ATP** | [`H29`](H29-secuencia.png), [`H30`](H30-secuencia.png), [`H32`](H32-secuencia.png), [`H33`](H33-secuencia.png), [`H55`](H55-secuencia.png)–[`H58`](H58-secuencia.png), [`H60`](H60-secuencia.png)–[`H64`](H64-secuencia.png), [`H73`](H73-secuencia.png)–[`H78`](H78-secuencia.png) |
| **Terreno PWA (`sgrai-pwa`) y Telemetría** | [`H35`](H35-secuencia.png)–[`H44`](H44-secuencia.png), [`H68`](H68-secuencia.png)–[`H70`](H70-secuencia.png) |
| **Supervisión y Reportería SENAPRED** | [`H45`](H45-secuencia.png)–[`H51`](H51-secuencia.png) |
