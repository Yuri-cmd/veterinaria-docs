# ADR-0004 — Registros clínicos inmutables con adendas y auditoría encadenada

**Estado:** Propuesta · **Fecha:** 2026-12-20

## Contexto
§2 y §9: la historia es longitudinal; registros cerrados no se modifican silenciosamente. §31: evidencia de accesos y cambios.

## Decisión
- Eventos clínicos sin `deleted_at`; estado `cerrado` bloquea edición en Policy y modelo.
- Correcciones mediante `addenda` polimórfica (texto, motivo, autor, timestamp) o nueva versión (`*_versions`) en recetas/documentos/resultados.
- `occurred_at` y `recorded_at` en todo evento clínico (R3).
- `audit_logs` append-only con cadena de hash por organización (R6).
- Documentos emitidos guardan PDF exacto + hash SHA-256.

## Consecuencias
+ Valor probatorio, cumplimiento deontológico.
− Mayor volumen de datos; particionar `audit_logs` por mes.
