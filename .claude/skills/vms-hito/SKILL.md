---
name: vms-hito
description: Flujo de trabajo para avanzar el VMS por hitos - elegir la siguiente tarea del ROADMAP, implementarla en backend y frontend según las arquitecturas, verificar Definition of Done y marcar casillas. Usar cuando el usuario pida "avanzar", "siguiente tarea", "seguir con el hito" o el estado del proyecto.
---

# Avanzar un hito del VMS

1. Lee `docs/ROADMAP.md`: toma el hito 🟨 en curso (o el primer ⬜ si no hay ninguno; márcalo 🟨 con fecha de inicio).
2. Abre `docs/hitos/HNN-*.md` y elige la primera tarea `- [ ]` cuyas dependencias estén listas. Revisa en `docs/07-pendientes-validacion.md` si una decisión abierta la bloquea; si es así, pregunta al usuario.
3. Lee la sección `§N` del PDF (`docs/especificacion/`) y las adiciones 🆕 relacionadas en `docs/08-robustez-adiciones.md`.
4. Implementa:
   - Backend con el skill `laravel-module`.
   - Frontend con el skill `react-feature`.
5. Verifica la Definition of Done (`docs/05-convenciones.md`): tests, permiso negativo, aislamiento de tenant, auditoría, OpenAPI.
6. Ejecuta `php artisan test` y `npm run test` / `npm run typecheck`; informa resultados reales.
7. Marca `- [x]` en el hito. Si todas las tareas y criterios están marcados → estado ✅ y fecha fin en ROADMAP, actualiza barra de progreso y bitácora.
8. Si se posterga algo, muévelo a otro hito con nota (nunca borrarlo).
9. Decisiones estructurales nuevas → ADR en `docs/adr/`.

Commits: Conventional Commits con scope del módulo; no hacer commit/push salvo que el usuario lo pida.
