# ADR-0005 — MySQL 8.0 de Laragon, sin Docker

**Estado:** Aceptada · **Fecha:** 2026-12-20 · **Decidido por:** dueño del producto

## Contexto
Laragon ya provee PHP 8.3/8.5, MySQL 8.0.30, Redis, Mailpit y Node 22. Se evaluó PostgreSQL, pero se elige MySQL por familiaridad del equipo y porque ya está instalado. Producción: Amazon RDS / Aurora MySQL 8.0.

## Decisión
- **MySQL 8.0 (InnoDB, `utf8mb4`, collation `utf8mb4_0900_ai_ci`)**, modo `STRICT_ALL_TABLES`, aislamiento `REPEATABLE READ`.
- **Sin Docker** en local: MySQL, Redis y Mailpit de Laragon; archivos en disco `local` privado (S3 en staging/producción). La CI corre los tests sobre un servicio MySQL 8.0.

## Compensaciones obligatorias (lo que PostgreSQL hacía solo)

| Necesidad | Cómo se resuelve en MySQL |
|---|---|
| **Sin solapamiento de citas/camas** (R2, C05/C06) | No existe restricción de exclusión. Se usa **fila de bloqueo por recurso**: la Action hace `SELECT ... FOR UPDATE` sobre `resources` (o `hospitalization_spaces`) de los recursos involucrados, luego verifica solapamiento (`starts_at < :end AND ends_at > :start`) y escribe, todo en la misma transacción. Test concurrente obligatorio. Índice `(resource_id, starts_at, ends_at)`. |
| **Segunda barrera multi-tenant** (ADR-0002) | No hay RLS. Se refuerza con: global scope + test de arquitectura + `TenantIsolationTest` por endpoint + FKs compuestas `(organization_id, id)` en relaciones críticas para que un hijo no pueda apuntar a un padre de otra organización. |
| **Búsqueda tolerante** (R9) | Collation `ai_ci` ya ignora tildes y mayúsculas. Columna `search_text` normalizada (minúsculas, sin tildes, sin dobles espacios) + índice **FULLTEXT con parser `ngram`** para coincidencias parciales; teléfonos y documentos normalizados con índice B-tree exacto. Duplicados probables: comparación por documento/teléfono exactos + similitud de nombre calculada en PHP sobre candidatos. |
| **Fechas** (R20) | `DATETIME(6)` siempre en **UTC** (la conexión fija `time_zone = '+00:00'`); nunca `TIMESTAMP` (límite 2038). Zona horaria de la organización solo en presentación. |
| **Índices parciales** | Columnas generadas (`active_key AS (IF(status='active', microchip, NULL))`) + índice UNIQUE sobre ellas. |
| **DDL no transaccional** | Migraciones pequeñas (un cambio por archivo), probadas con `migrate:fresh` y `rollback` en CI. Cambios en tablas grandes en producción con estrategia online (`ALGORITHM=INSTANT/INPLACE`). |
| **Auditoría append-only** (R6) | Usuario de BD de la app sin `UPDATE/DELETE` sobre `audit_logs` (`GRANT INSERT, SELECT`) + cadena de hash. Particionado por rango de fecha. |
| **ULID** | `CHAR(26)` con collation `ascii_bin` (`HasUlids` de Laravel). |
| **JSON** | Tipo `JSON` solo para definiciones de formularios/configuración; nunca para datos clínicos consultables. |
| **CHECK** | MySQL 8.0.16+ los aplica: usarlos (`CHECK (ends_at > starts_at)`). |

## Consecuencias
+ Cero instalación extra; herramientas conocidas (HeidiSQL ya en Laragon).
− Más responsabilidad en el código para solapamientos y aislamiento → los tests C01, C05, C06 pasan a ser **bloqueantes** en CI desde H01/H02.
− Búsqueda difusa menos potente que `pg_trgm`; suficiente para el volumen de una clínica/cadena.
