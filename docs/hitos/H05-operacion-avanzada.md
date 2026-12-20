# H05 — Operación avanzada

**Spec:** §16 Cirugía, §17 Hospitalización, §18 Emergencias, §21 Grooming, §22 Hospedaje, §23 Reproducción. **Edición:** Clinic / Hospital (+ add-ons). **Depende de:** H04. **Estado:** ⬜

## Tareas

### Presupuesto estimado (🆕 R12, decisión D12)
- [ ] Documento de presupuesto (ítems, rango, vigencia, firma del responsable) vinculado a consentimiento.
- [ ] Alerta cuando lo ejecutado supera lo aprobado.

### Cirugía (§16)
- [ ] Programación con sala, equipo humano (roles individuales) y equipos; anti-solapamiento.
- [ ] Evaluación preoperatoria (riesgo ASA configurable) con aprobación.
- [ ] Consentimiento quirúrgico y anestésico correspondiente al procedimiento y responsable.
- [ ] Checklist de seguridad sin omisión injustificada.
- [ ] Ficha anestésica independiente con registros por tiempo.
- [ ] Intraoperatorio, muestras (→ laboratorio), complicaciones.
- [ ] Recuperación y destino; no pasa a "realizada" sin responsables y tiempos.
- [ ] Suspensión con causa; informe quirúrgico; seguimiento postoperatorio.

### Hospitalización (§17)
- [ ] Espacios (jaula/cama) con capacidad, estado de limpieza y compatibilidad. (C05)
- [ ] Ingreso con consentimiento; plan de cuidados y `nursing_tasks` programadas.
- [ ] MAR: programado vs real; pendiente/administrado/omitido/rechazado con motivo. (C04)
- [ ] Dosis atrasadas generan tareas/alertas en tiempo real.
- [ ] Doble verificación para medicamentos controlados + libro de registro. 🆕 R4
- [ ] Observaciones por turno (signos, dolor, ingesta, eliminación).
- [ ] Entrega de turno con confirmación del receptor.
- [ ] Alta con resumen e indicaciones; traslado; fallecimiento (R1).
- [ ] Tablero de hospitalización (Reverb) y etiqueta de jaula. 🆕 R19
- [ ] Cambio rápido de usuario con PIN en estación compartida. 🆕 R13
- [ ] Hoja de MAR de contingencia imprimible. 🆕 R3

### Emergencias (§18)
- [ ] Alta rápida con paciente provisional y campos mínimos.
- [ ] Tiempos de llegada, triaje, primera atención.
- [ ] Cronología de intervenciones; cambios de responsable y prioridad auditados.
- [ ] Fusión controlada con expediente existente.
- [ ] Destino y constancia de comunicación con verificación de identidad. 🆕 R14
- [ ] No desplazar citas en silencio (aviso a recepción).

### Grooming (§21) — add-on
- [ ] Orden, servicio, recepción con lesiones preexistentes y fotos, asignación, ejecución, entrega a persona autorizada.
- [ ] Problema clínico detectado → deriva a consulta.

### Hospedaje (§22) — add-on
- [ ] Reservas con capacidad (sin sobreventa), requisitos (vacunas vigentes), ingreso con pertenencias.
- [ ] Bitácora por turno, incidencias con escalamiento, salida a persona autorizada.
- [ ] Medicación solo con instrucción validada.

### Reproducción (§23) — add-on
- [ ] Eventos reproductivos, gestación (fechas estimadas vs confirmadas), parto, camada.
- [ ] Crías convertibles a pacientes con filiación madre/padre.
- [ ] Permiso específico para información reproductiva.

## Criterios de aceptación
- [ ] Flujos §35.B (hospitalización) y §35.C (cirugía) en E2E.
- [ ] C04 y C05 en verde en hospitalización.
- [ ] Simulación de un turno de 12 h con 10 pacientes internados sin dosis "perdidas" no alertadas.
