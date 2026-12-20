---
name: laravel-module
description: Crear, extender o revisar un módulo del backend Laravel del VMS (app/Modules/*) con arquitectura limpia - Domain/Application/Infrastructure/Http, Actions, Policies, máquina de estados, multi-tenant, auditoría y tests. Usar al agregar entidades, endpoints, casos de uso o migraciones en backend/.
---

# Módulo Laravel del VMS

Referencia completa: `docs/09-arquitectura-backend.md`. Convenciones: `docs/05-convenciones.md`. Reglas transversales: `docs/01-alcance-y-principios.md` y `docs/08-robustez-adiciones.md`.

## Antes de escribir código
1. Identifica el hito y la tarea en `docs/hitos/HNN-*.md` y la sección `§N` del PDF.
2. Revisa `docs/03-modelo-datos.md` y completa el **Diccionario** de las tablas que vas a crear.
3. Confirma el permiso en `docs/04-roles-permisos.md`.

## Estructura obligatoria (`backend/app/Modules/<Modulo>/`)
```
Domain/{Enums,States,ValueObjects,Rules,Events,Exceptions,Contracts}
Application/{Actions,Data,Queries,Listeners}
Infrastructure/{Models,Repositories,Jobs,Providers}
Http/{Controllers,Requests,Resources,routes.php}
Policies/  Contracts/  Database/{Migrations,Factories,Seeders}  Tests/{Unit,Feature,Arch}
```
Crea solo las carpetas que uses.

## Receta para un caso de uso nuevo
1. **Migración** (MySQL 8.0, ADR-0005): PK `ulid('id')`, `foreignUlid('organization_id')`, `branch_id` si aplica, `created_by`/`updated_by`, instantes con `dateTime(..., 6)` en UTC (nunca `timestamp`). Eventos clínicos: `occurred_at`, `recorded_at`, `is_late_entry`, `lock_version`, sin `softDeletes`. Índices empezando por `organization_id`. Restricciones en BD (`CHECK`, `UNIQUE`, FKs compuestas `(organization_id, id)` en relaciones críticas). Unicidad condicional → columna generada + UNIQUE. Una migración = un cambio (MySQL no revierte DDL).
   - **Solapamientos**: no hay restricción de exclusión; usar el patrón de bloqueo por recurso de `docs/09-arquitectura-backend.md` (`lockForUpdate` ordenado + verificación de rango) y test concurrente.
2. **Modelo** en `Infrastructure/Models`: `HasUlids`, `BelongsToOrganization`, `Auditable`, casts a enums/VO. Sin lógica de negocio.
3. **Enum de estado + transiciones** en `Domain/` si la entidad tiene estados (§2).
4. **DTO** en `Application/Data` (readonly).
5. **Action** `final` en `Application/Actions` con `handle(Data $data, User $actor)`: `DB::transaction`, `lockForUpdate` si hay disputa, reglas de `Domain/Rules`, persistencia, auditoría, evento de dominio. Efectos externos → Job en cola.
6. **FormRequest** (forma) + **Policy** (permiso + credencial profesional si aplica + sede).
7. **Controller** delgado: `authorize` → Action → `Resource`. Errores de dominio → excepción mapeada a ProblemDetails (409/422).
8. **Ruta** en `Http/routes.php` bajo `/api/v1`, middleware `auth:sanctum`, `tenant`, `feature:<modulo>`.
9. **Tests** (Pest):
   - Unit: reglas, VO, transiciones válidas e inválidas.
   - Feature: camino feliz, validación 422, **permiso negativo por rol**, **otro tenant → 404**, auditoría escrita.
   - Concurrencia si hay recurso disputado.
10. Regenerar OpenAPI y marcar la casilla del hito.

## Prohibido
- Lógica en controladores/observers/mutators.
- Cambiar `status` sin la máquina de estados.
- Escribir tablas de otro módulo (usar su `Contracts/` o eventos).
- `withoutGlobalScopes()` fuera de `Core/Tenancy`.
- Editar un registro clínico cerrado (usar adenda — ADR-0004).
- Llamadas HTTP externas dentro de transacciones.

## Checklist de revisión
- [ ] Tenant scope y test de aislamiento.
- [ ] Policy + test negativo.
- [ ] Transiciones probadas.
- [ ] Auditoría en operación sensible.
- [ ] Restricciones en BD además de en código.
- [ ] Unidades explícitas en valores clínicos; fechas `DATETIME(6)` en UTC.
- [ ] Pest arch del módulo pasa.
