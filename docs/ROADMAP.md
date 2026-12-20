# Roadmap por hitos

Orden basado en §39 de la especificación. Cada hito es entregable y demostrable por sí mismo.

**Leyenda de estado:** ⬜ Pendiente · 🟨 En curso · ✅ Terminado · ⛔ Bloqueado

| Hito | Nombre | Módulos (§) | Edición comercial | Estado | Inicio | Fin |
|---|---|---|---|---|---|---|
| [H00](hitos/H00-setup.md) | Setup del proyecto | Infra, CI, esqueleto | — | 🟨 | 2026-12-20 | |
| [H01](hitos/H01-fundacion.md) | Fundación de plataforma | 27, 29, 31, 34 (base) | Todas | ⬜ | | |
| [H02](hitos/H02-identidad-operacion.md) | Identidad y operación | 4, 5, 6, 7, 3 (panel cola) | Practice | ⬜ | | |
| [H03](hitos/H03-nucleo-clinico.md) | Núcleo clínico | 8, 9, 10, 11, 24 | Practice | ⬜ | | |
| [H04](hitos/H04-continuidad-clinica.md) | Continuidad clínica | 12, 13, 14, 15, 19, 20 | Practice / Clinic | ⬜ | | |
| [H05](hitos/H05-operacion-avanzada.md) | Operación avanzada | 16, 17, 18, 21, 22, 23 | Clinic / Hospital | ⬜ | | |
| [H06](hitos/H06-experiencia-automatizacion.md) | Experiencia y automatización | 25, 26, 30, 3, 28 | Todas | ⬜ | | |
| [H07](hitos/H07-integraciones-hardening.md) | Integraciones y hardening | 32, 36, 37 | Todas | ⬜ | | |

## Hito de valor mínimo (MVP piloto)

**H00 + H01 + H02 + H03 + (H04: preventiva, seguimiento e importador)** = edición *Veterinary Practice* usable en una clínica piloto
(flujo §35.A Consulta general y §35.D Vacunación de punta a punta).

Adiciones de robustez no cubiertas por la especificación: [08-robustez-adiciones.md](08-robustez-adiciones.md) (marcadas 🆕 en cada hito).
Decisiones abiertas que bloquean hitos: [07-pendientes-validacion.md](07-pendientes-validacion.md).

## Mapa de dependencias

```mermaid
graph LR
  H00 --> H01 --> H02 --> H03 --> H04 --> H05 --> H06 --> H07
  H03 -. comunicaciones mínimas .-> H06
  H04 -. MVP piloto .-> PILOTO((Piloto))
```

## Progreso global

Actualiza a mano al cerrar cada hito o semanalmente.

```
H00 [          ] 0%
H01 [          ] 0%
H02 [          ] 0%
H03 [          ] 0%
H04 [          ] 0%
H05 [          ] 0%
H06 [          ] 0%
H07 [          ] 0%
```

## Reglas para marcar avance

- Una tarea se marca `[x]` solo cuando cumple la **Definition of Done** de [05-convenciones.md](05-convenciones.md) (código + tests + permisos + auditoría).
- Un hito pasa a ✅ solo si sus **criterios de aceptación** están todos marcados.
- "Existe la pantalla / el CRUD" no es terminado (§37).
- Si algo se posterga, muévelo explícitamente a otro hito con una nota, no lo borres.

## Bitácora

| Fecha | Hito | Nota |
|---|---|---|
| 2026-12-20 | — | Proyecto creado, documentación base y plan de hitos. |
| 2026-12-20 | — | Completados docs 04–08, hitos H00–H07, ADR 0001–0004; añadidas 20 adiciones de robustez (R1–R20) y pruebas C13–C22. |
| 2026-12-20 | — | Arquitecturas limpias backend/frontend (docs 09–10), skills `laravel-module`, `react-feature`, `vms-hito`. BD: MySQL 8.0 sin Docker (ADR-0005). |
