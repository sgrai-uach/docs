# Estándar de Formatos para RUT y Teléfonos Chilenos

Este documento define las reglas canónicas de validación, normalización, persistencia, presentación visual, búsqueda y enmascaramiento de **RUT chilenos** y **números de teléfono chilenos** en todo el ecosistema SGRAI (`sgrai-api`, `sgrai-web`, `sgrai-pwa` y `sgrai-docs`).

---

## 1. RUT Chileno (Módulo 11)

### 1.1 Regla de Validación

- **Algoritmo:** Módulo 11 estándar chileno sobre el cuerpo numérico (serie de multiplicadores cíclicos `2, 3, 4, 5, 6, 7` de derecha a izquierda; `DV = 11 - (suma % 11)`, donde `11 -> '0'`, `10 -> 'K'`, otro -> dígito).
- **Rango de cuerpo admitido:** Entero positivo de **1 a 8 dígitos** (`1` a `99.999.999`).
  - Se aceptan RUTs cortos históricos desde 1 dígito (por ejemplo, `1-9`, `2-7`, `3-5`, `6-K`, `10-8`, `1.234-3`) hasta 8 dígitos (`12.345.678-5`).
  - Se rechazan cuerpos iguales a `0` (`0-0`, `00000000-0`), prefijos o texto basura (`"RUT: 12.345.678-5"`), puntos mal ubicados (`12.34.567-8`) y dígitos verificadores matemáticamente inválidos (por ejemplo `1-7` o `12.345.678-9`).
- **Sintaxis de entrada tolerada:** Con o sin puntos de miles, con o sin guion, espacios extremos y dígito verificador en minúscula o mayúscula (`k`/`K`).

### 1.2 Formatos Canónicos

| Contexto | Formato | Ejemplos |
|---|---|---|
| **Persistencia BD y Contrato API (JSON)** | `XXXXXXXX-Y` (sin puntos, sin ceros a la izquierda, con guion, DV en mayúscula) | `1-9`, `2-7`, `1234-3`, `12345678-5`, `11111112-K` |
| **Visualización UI (Web / PWA)** | `XX.XXX.XXX-Y` (con puntos de miles, con guion, DV en mayúscula) | `1-9`, `2-7`, `1.234-3`, `12.345.678-5`, `11.111.112-K` |
| **Enmascarado PII (`incidentes:leer`)** | Cuerpo `< 3` díg.: `***-Y` · `3..6` díg.: `X.***-Y` · `7..8` díg.: `X(X).***.***-Y` | `***-9`, `1.***-3`, `12.***.***-5` |

### 1.3 Búsqueda y Autenticación Tolerante

- En endpoints de autenticación (`POST /api/seguridad/login`, `POST /api/seguridad/recuperar-contrasena`) y listados de personal (`GET /api/personal?busqueda=...`), las entradas de RUT con o sin puntos/guion se normalizan antes de consultar la base de datos.

---

## 2. Números de Teléfono Chilenos (Plan SUBTEL)

### 2.1 Regla de Validación

- **Plan de numeración:** Numeración nacional única chilena de **9 dígitos** iniciados entre `2` y `9` (`[2-9]\d{8}`), cubriendo telefonía móvil (`9XXXXXXXX`), fija Región Metropolitana (`2XXXXXXXX`), fija regional (ej. Valdivia `63XXXXXXX`) y VoIP (`44XXXXXXX`).
- **Sintaxis de entrada tolerada:** Con o sin prefijo país `+56` o `56`, espacios, guiones y paréntesis (por ejemplo: `912345678`, `+56 9 1234 5678`, `632288600`, `+56 (63) 228-8600`).
- **Rechazos:** Cadenas vacías (cuando es obligatorio), letras, números iniciados en `0` o `1`, longitudes distintas a 9 dígitos nacionales o códigos de país distintos a `+56`.

### 2.2 Formatos Canónicos

| Contexto | Formato | Ejemplos |
|---|---|---|
| **Persistencia BD y Contrato API (JSON)** | E.164 estricto `+56XXXXXXXXX` (12 caracteres sin espacios) | `+56912345678`, `+56632288600`, `+56221234567` |
| **Visualización UI — Móvil (`9`) y Fijo RM (`2`)** | `+56 X XXXX XXXX` | `+56 9 1234 5678`, `+56 2 2123 4567` |
| **Visualización UI — Fijo Regional (ej. Valdivia `63`)** | `+56 XX XXX XXXX` | `+56 63 228 8600` |
| **Enlaces `tel:` (`href`)** | Siempre E.164 sin espacios (`tel:+56XXXXXXXXX`) | `tel:+56912345678`, `tel:+56632288600` |
| **Enmascarado PII (`incidentes:leer`)** | Prefijo + últimos 4 dígitos preservados | `+56 9 **** 5678`, `+56 **** 8600` |

### 2.3 Excepción Controlada (`asteriskCallerPhone`)

- El campo técnico `asteriskCallerPhone` (CallerID recibido desde centralita Asterisk en ingreso manual) se normaliza a `+56XXXXXXXXX` cuando corresponde a un número chileno válido; si corresponde a un anexo interno o identificador técnico de centralita, se conserva su valor original sin bloquear el registro del incidente.

---

## 3. Referencia de Implementación

- **Backend (`sgrai-api`):** `src/lib/shared/chilean-formats.ts` y migración `091_estandarizar_formato_rut_y_telefono.ts`.
- **Web (`sgrai-web`):** `src/lib/validations/rut.ts` y `src/lib/validations/telefono.ts`.
- **PWA (`sgrai-pwa`):** `src/lib/validations/rut.ts` y `src/lib/validations/telefono.ts`.
