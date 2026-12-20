# ADR-0001 — Monolito modular Laravel + SPA React

**Estado:** Propuesta · **Fecha:** 2026-12-20

## Contexto
La especificación (§36) sugiere Laravel + React + PostgreSQL (se usará MySQL, ver ADR-0005) y "monolito modular inicialmente". Equipo pequeño, 30 módulos, alto acoplamiento de datos alrededor del paciente.

## Decisión
- Un solo backend Laravel con módulos en `app/Modules/*` y límites explícitos (un módulo no escribe tablas de otro; usa Actions o eventos).
- Frontend SPA React + TypeScript consumiendo `/api/v1`; misma API para Flutter y portal.
- Sin microservicios hasta tener una razón medible (escala o equipo).

## Consecuencias
+ Transacciones simples, un despliegue, refactor barato.
− Requiere disciplina de límites; se refuerza con tests de arquitectura (Pest arch).
