# ADR-0002 — Multi-tenancy por columna `organization_id`

**Estado:** Propuesta · **Fecha:** 2026-12-20

## Contexto
Multiempresa y multisede desde el diseño (§2, §36). Riesgo crítico C01: fuga de datos entre clínicas. Opciones: BD por tenant, esquema por tenant, columna discriminadora.

## Decisión
- BD compartida, columna `organization_id` (+ `branch_id`) en toda tabla de negocio.
- Global scope obligatorio vía trait, route model binding con scope, test de arquitectura que lo exige.
- Suite `TenantIsolationTest` en CI para cada endpoint con ID.
- Segunda barrera (MySQL no tiene RLS, ver ADR-0005): FKs compuestas `(organization_id, id)` en relaciones críticas y tests de aislamiento bloqueantes en CI.

## Consecuencias
+ Operación sencilla (una migración, un backup), reportes consolidados de cadena fáciles.
− Un olvido de scope es una fuga → mitigado con test de arquitectura + FKs compuestas + `TenantIsolationTest`.
− Exportación por tenant requiere herramienta propia (R11).
