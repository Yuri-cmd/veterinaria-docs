# Convenciones de trabajo

## Repositorio y ramas
- Monorepo: `backend/`, `frontend/`, `docs/`.
- Rama principal `main` (siempre desplegable). Trabajo en `feat/H02-agenda-citas`, `fix/...`, `docs/...`.
- PR obligatorio a `main` con CI verde. Un PR = una tarea o grupo pequeño de tareas de un hito.
- El PR marca las casillas `[x]` del hito que cierra.

## Commits (Conventional Commits)
`feat(scheduling): impedir doble reserva de recurso exclusivo`
Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `security`. Scope = módulo.

## Backend (Laravel)
- PHP ≥ 8.3, `declare(strict_types=1)`, Laravel Pint (PSR-12), Larastan nivel ≥ 6.
- Lógica de negocio en **Actions** (`CreateAppointment`, `CloseEncounter`); controladores delgados.
- Validación en `FormRequest`; autorización en `Policy`; salida en `JsonResource`.
- Estados con enums PHP + clase de transiciones; nunca `update(['status' => ...])` directo.
- Operaciones multi-tabla dentro de `DB::transaction`. Bloqueos (`lockForUpdate`) donde haya disputa de recursos (agenda, camas, numeración).
- Fechas: se almacenan en UTC (`DATETIME(6)`, conexión con `time_zone='+00:00'`); se muestran en la zona horaria de la organización.
- Dinero (si aplica a referencias): enteros en céntimos + moneda.
- Unidades clínicas siempre explícitas (`value` + `unit`), nunca números sueltos.
- Prohibido: SQL con concatenación, `Model::unguard()`, consultas sin scope de tenant, `dd()` en commits.

## API
- REST `/api/v1`, JSON, recursos en inglés plural (`/patients/{id}/encounters`).
- Errores en formato RFC 9457 (`application/problem+json`) con `code` estable.
- Paginación por cursor en listas grandes; filtros `filter[...]`, orden `sort=-created_at`.
- `Idempotency-Key` aceptado en POST críticos (crear cita, emitir receta, registrar administración).
- Control de concurrencia: `version` (bloqueo optimista) en registros clínicos editables; `409 Conflict` si cambió.
- OpenAPI generado (Scribe o Scramble) y publicado en CI.

## Frontend (React)
- TypeScript estricto, ESLint + Prettier, Vite.
- TanStack Query para datos de servidor; formularios con React Hook Form + Zod.
- Tipos de API generados desde OpenAPI (no escribirlos a mano).
- Rutas protegidas por permiso devuelto por la API; nunca lógica de permisos "inventada" en cliente.
- Accesibilidad AA: labels, foco, contraste, navegación por teclado (recepción usa teclado mucho).

## Pruebas
| Tipo | Herramienta | Mínimo |
|---|---|---|
| Unitarias / Feature | Pest | Toda Action y endpoint |
| Permisos negativos | Pest (dataset rol × endpoint) | Todo endpoint |
| Fuga entre tenants | Pest | Todo recurso con ID |
| Frontend | Vitest + Testing Library | Componentes con lógica |
| E2E | Playwright | Flujos §35 |
| Concurrencia | Pest + procesos paralelos | Agenda, camas, numeración |

Cobertura objetivo backend ≥ 80 % en `Modules/*/Actions`.

## Definition of Done (por tarea)
- [ ] Código revisado y CI verde (lint, estático, tests).
- [ ] Validaciones en servidor y mensajes claros.
- [ ] Policy aplicada + test negativo por rol.
- [ ] Test de aislamiento de tenant si expone IDs.
- [ ] Auditoría registrada si es operación sensible.
- [ ] Transiciones de estado válidas e inválidas probadas.
- [ ] Migración reversible e índices revisados.
- [ ] OpenAPI actualizado y tipos frontend regenerados.
- [ ] Documentación/casilla del hito actualizada.

## ADR
Toda decisión con impacto estructural → `docs/adr/NNNN-titulo.md` (contexto, decisión, consecuencias, estado).
