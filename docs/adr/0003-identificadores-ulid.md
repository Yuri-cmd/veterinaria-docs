# ADR-0003 — Identificadores ULID + códigos de negocio

**Estado:** Propuesta · **Fecha:** 2026-12-20

## Contexto
§2 exige identidad única para toda entidad. IDs autoincrementales son enumerables (facilitan ataques IDOR entre tenants) y colisionan en migraciones/importaciones.

## Decisión
- PK `id` ULID (`HasUlids`), ordenable por tiempo.
- Códigos legibles por organización (`PAC-000123`, `REC-2027-000045`) generados por el servicio `sequences` (R8).

## Consecuencias
+ No enumerables, seguros para URLs y sincronización.
− Índices algo mayores que `bigint`; aceptable.
