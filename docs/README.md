# Documentación del VMS

Fuente de verdad funcional: `especificacion/Especificacion_Sistema_Integral_Gestion_Veterinaria.pdf` (v1.0, 20/12/2026).
Las referencias `§N` en estos documentos apuntan a la sección N de ese PDF.

## Cómo usar esta carpeta

1. Lee [01-alcance-y-principios.md](01-alcance-y-principios.md) y [02-arquitectura.md](02-arquitectura.md) una vez.
2. Abre [ROADMAP.md](ROADMAP.md) y toma el hito en curso.
3. Trabaja las tareas del archivo del hito en [hitos/](hitos/); marca `- [x]` al terminar cada una (en el mismo PR que el código).
4. Cuando todas las casillas y los criterios de aceptación del hito estén marcados, actualiza su estado en el ROADMAP.
5. Toda decisión técnica relevante se registra como ADR en [adr/](adr/).

## Índice

- [ROADMAP.md](ROADMAP.md) — hitos y progreso
- [01-alcance-y-principios.md](01-alcance-y-principios.md)
- [02-arquitectura.md](02-arquitectura.md)
- [03-modelo-datos.md](03-modelo-datos.md)
- [04-roles-permisos.md](04-roles-permisos.md)
- [05-convenciones.md](05-convenciones.md)
- [06-criterios-aceptacion.md](06-criterios-aceptacion.md)
- [07-pendientes-validacion.md](07-pendientes-validacion.md)
- [08-robustez-adiciones.md](08-robustez-adiciones.md) — 🆕 lo que la especificación dejaba flojo
- [09-arquitectura-backend.md](09-arquitectura-backend.md) — Laravel modular limpio
- [10-arquitectura-frontend.md](10-arquitectura-frontend.md) — React features + diseño atómico
- [hitos/](hitos/) — H00 a H07
- [adr/](adr/) — registros de decisiones de arquitectura
