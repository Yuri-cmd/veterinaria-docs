# VMS — Sistema Integral de Gestión Veterinaria

Plataforma SaaS multiempresa y multisede para clínicas, consultorios y hospitales veterinarios.
El **paciente** es el eje central: toda cita, consulta, receta, examen, cirugía u hospitalización se vincula a él con trazabilidad longitudinal.

## Estado

Ver [docs/ROADMAP.md](docs/ROADMAP.md) — tablero de hitos con casillas para marcar avance.

## Estructura del repositorio (objetivo)

```
veterinaria-vms/
├── backend/          # Laravel (API REST versionada /api/v1, colas, auditoría)
├── frontend/         # React + TypeScript (panel clínico, recepción, portal del propietario)
├── docs/             # Especificación, arquitectura, hitos y decisiones (ADR)
├── .claude/skills/   # Skills: laravel-module, react-feature, vms-hito
└── .github/workflows # CI

Entorno local sin Docker: Laragon (PHP 8.3+, Redis, Mailpit, Node) + MySQL 8.0.
```

> `backend/` y `frontend/` se generan en el **Hito 0** (ver [docs/hitos/H00-setup.md](docs/hitos/H00-setup.md)).

## Documentación

| Documento | Contenido |
|---|---|
| [docs/README.md](docs/README.md) | Índice de documentación |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Hitos, progreso y cómo marcar avance |
| [docs/01-alcance-y-principios.md](docs/01-alcance-y-principios.md) | Alcance, exclusiones, reglas transversales, estados |
| [docs/02-arquitectura.md](docs/02-arquitectura.md) | Stack, módulos, multi-tenancy, seguridad |
| [docs/03-modelo-datos.md](docs/03-modelo-datos.md) | Dominios, tablas y relaciones |
| [docs/04-roles-permisos.md](docs/04-roles-permisos.md) | Roles y matriz de permisos |
| [docs/05-convenciones.md](docs/05-convenciones.md) | Código, ramas, commits, Definition of Done |
| [docs/06-criterios-aceptacion.md](docs/06-criterios-aceptacion.md) | Criterios de salida y pruebas críticas |
| [docs/07-pendientes-validacion.md](docs/07-pendientes-validacion.md) | Decisiones abiertas y validaciones clínicas/legales |
| [docs/08-robustez-adiciones.md](docs/08-robustez-adiciones.md) | 🆕 Adiciones de robustez sobre la especificación |
| [docs/09-arquitectura-backend.md](docs/09-arquitectura-backend.md) | Arquitectura limpia Laravel (módulos y capas) |
| [docs/10-arquitectura-frontend.md](docs/10-arquitectura-frontend.md) | React por features + diseño atómico |
| [docs/adr/](docs/adr/) | Decisiones de arquitectura |
| [docs/especificacion/](docs/especificacion/) | Especificación funcional fuente (PDF) |
