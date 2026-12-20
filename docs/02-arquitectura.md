# Arquitectura

Basado en §33, §36 y la arquitectura de referencia de la especificación. Decisiones formales en [adr/](adr/).

## Stack

| Capa | Tecnología | Nota |
|---|---|---|
| Backend | Laravel (última estable, PHP ≥ 8.3) | Monolito modular por dominios |
| API | REST `/api/v1`, Laravel Sanctum | Contrato OpenAPI generado |
| Frontend | React + TypeScript + Vite | TanStack Query, React Router, UI kit (shadcn/ui) |
| Móvil | Flutter | Opcional, consume la misma API (H06+) |
| BD | MySQL 8.0 (InnoDB, utf8mb4) | Integridad referencial, `JSON` solo para configuración; ver compensaciones en ADR-0005 |
| Caché/colas | Redis + Laravel Queues (Horizon) | Notificaciones, PDFs, reportes, integraciones |
| Tiempo real | Laravel Reverb | Panel de cola, hospitalización, alertas |
| Archivos | Disco `local` privado en desarrollo; S3 en staging/producción | Privado, URLs temporales |
| PDFs | Browsershot o DomPDF | Documentos versionados e inmutables |
| CI/CD | GitHub Actions | Lint, tests, análisis estático |
| Observabilidad | Sentry + logs estructurados | |

> Nota local: el PHP por defecto en PATH es 8.2; usar el de 8.3+ de Laragon para este proyecto.
> Entorno local **sin Docker**: MySQL 8.0 + Redis/Mailpit/Node de Laragon (ADR-0005).
> Detalle de capas: [09-arquitectura-backend.md](09-arquitectura-backend.md) y [10-arquitectura-frontend.md](10-arquitectura-frontend.md).

## Estructura del backend (monolito modular)

```
backend/app/
├── Core/                # Tenancy, Auditoría, Permisos, Estados, Ids, Adendas
├── Modules/
│   ├── Organization/    # organizations, branches, areas, rooms, resources
│   ├── Access/          # users, roles, permissions, scopes
│   ├── Staff/
│   ├── Clients/
│   ├── Patients/
│   ├── Scheduling/      # agenda
│   ├── Admission/       # admisión + triaje
│   ├── Clinical/        # encounters, anamnesis, examen, notas, HC
│   ├── Diagnoses/
│   ├── Treatments/      # recetas, planes, administraciones
│   ├── Preventive/
│   ├── Laboratory/
│   ├── Imaging/
│   ├── Procedures/
│   ├── Surgery/
│   ├── Hospitalization/
│   ├── Emergency/
│   ├── FollowUp/
│   ├── Referrals/
│   ├── Grooming/
│   ├── Boarding/
│   ├── Reproduction/
│   ├── Documents/
│   ├── Communications/
│   ├── Portal/
│   ├── Biosafety/
│   ├── Reports/
│   └── Integrations/
```

Cada módulo: `Models/`, `Actions/` (casos de uso), `Http/Controllers|Requests|Resources/`, `Policies/`, `Events/`, `Enums/`, `routes.php`, `database/migrations/`, `tests/`.
**Regla**: un módulo no escribe tablas de otro; usa sus Actions o eventos.

## Multi-tenancy (§36, prueba crítica #1)

- Base de datos única, columna `organization_id` en toda tabla de negocio (+ `branch_id` donde aplique).
- Trait `BelongsToOrganization` con *global scope* obligatorio y asignación automática al crear.
- Contexto de tenant resuelto por middleware desde el usuario autenticado + sede activa (header `X-Branch-Id` validado).
- Route model binding siempre bajo scope del tenant → manipular IDs devuelve 404.
- Segunda barrera: FKs compuestas `(organization_id, id)` en relaciones críticas (MySQL no tiene RLS).
- Suite de tests de fuga entre tenants ejecutada en CI.

## Identificadores
ULID como PK (`HasUlids`). Códigos legibles por negocio (p. ej. `PAC-000123`) generados por secuencia por organización.

## Auditoría (§31)
- `audit_logs`: usuario, acción, módulo, entidad, id, valores antes/después (sin secretos), motivo, IP, user-agent, sede, organización.
- `access_logs`: lecturas/descargas/exportaciones de expediente.
- Implementación: observer/trait `Auditable` + registro explícito en Actions sensibles.

## Registros clínicos inmutables
- Estado `cerrado` bloquea `update` en Policy y en modelo.
- Correcciones → tabla `addenda` (polimórfica) o `*_versions` con motivo, autor, timestamp.

## Seguridad
TLS, hashing Argon2id, MFA (TOTP) para roles sensibles, rate limiting en login, revocación de sesiones/tokens al dar de baja, secretos en variables de entorno/secret manager, archivos privados con URL firmada temporal.

## Integraciones (§32)
Outbox + colas: cada intercambio con `correlation_id` e `idempotency_key`, reintentos con backoff, cola de errores revisable. Un proveedor caído nunca bloquea el registro clínico.

## Ambientes
local (Laragon + MySQL 8.0) → staging → producción, con BD, buckets y secretos separados.
