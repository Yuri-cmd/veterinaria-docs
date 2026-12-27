# H02 — Identidad y operación

**Spec:** §4 Clientes, §5 Pacientes, §6 Agenda, §7 Admisión y triaje, §3 (panel de cola), §27 (horarios). **Edición:** Practice. **Depende de:** H01. **Estado:** ⬜

## Tareas

### Clientes (§4)
- [x] `clients` (persona natural/jurídica, tipo y nro. de documento normalizado), contactos, direcciones con ubigeo. Pantalla **Clientes** (lista, alta en 3 pasos, ficha, edición y desactivar).
- [x] Búsqueda unificada (documento, teléfono, correo, nombre) con `search_text` normalizado + FULLTEXT `ngram`. 🆕 R9 — «jose perez» encuentra «José Pérez» (prueba en la suite `Committed`, porque FULLTEXT solo ve filas confirmadas).
- [x] Detección de posibles duplicados al crear (aviso mientras se escribe y 409 `possible_duplicates` con «Es otro cliente, crear de todos modos») y **fusión controlada y reversible** (`merge_logs`): el cliente fusionado queda en estado `merged` (no se borra), sus pacientes, citas, admisiones, contactos y direcciones pasan al que se conserva, y «Deshacer» devuelve todo. Permiso `clients.client.merge`. 🆕 R9
- [x] Preferencias (canal, horario, opt-in marketing separado de operativo).
- [ ] Responsables alternos y autorizaciones con alcance, evidencia, vigencia (recoger ≠ recibir info ≠ autorizar procedimiento).
- [ ] Registro de verificación de identidad (método, quién, cuándo). 🆕 R14
- [ ] Historial del cliente (mascotas, citas, comunicaciones, consentimientos).
- [ ] Solicitudes de datos personales (ARCO) registrables.

- [x] Buscador global de la barra superior: una sola caja que busca clientes y pacientes activos (mínimo 2 letras, solo lo que la persona puede ver), con teclado (flechas, Enter, Escape), y lleva a la ficha abriendo `/clientes?ficha=ID` o `/pacientes?ficha=ID`. Reutiliza los listados de cada módulo. **Falta:** que también encuentre historias clínicas y citas cuando existan (H03 y agenda).
- [x] Alta rápida de titular **persona o empresa** (RUC) dentro del alta del paciente; cada tipo conserva su número al alternar y el servidor valida el RUC.

### Pacientes (§5)
- [x] `patients` (código por organización, especie obligatoria, raza, sexo, nacimiento exacto o estimado/parcial). 🆕 R20 — código `PAC-000123` con el numerador; especie, raza y sexo validados contra catálogos; nacimiento por día, mes, año o desconocido (edad «aprox.» calculada en la zona de la clínica).
- [x] Alta conjunta: al registrar un paciente cuyo titular aún no existe, se registra al cliente (nombre, documento, teléfono) dentro del mismo flujo sin perder lo escrito; si se parece a uno existente se ofrece usarlo.
- [x] `patient_owners` N:M con titularidad, relación y permisos (recoger, recibir información, recibir resultados, autorizar procedimientos). Falta la pantalla de vigencia (`starts_at`/`ends_at` ya existen).
- [ ] Identificadores: microchip con unicidad por clínica ✔ y tatuaje ✔. **Falta:** fotos múltiples (EXIF limpiado, depende de R10). 🆕 R10
- [x] Antecedentes con fuente y fecha de confirmación; alergias por principio activo (prepara R4). Pestaña «Antecedentes y alergias» en la ficha, con permisos propios, confirmación por un profesional, corrección por error con motivo (nada se borra) y aviso de alergias vigentes en el resumen. **Falta:** cruzar `substance_key` con el principio activo de las recetas y el bloqueo con *override* (R4, H03/H05).
- [x] Alertas del paciente: manuales (riesgo de manejo, restricción) y derivadas de alergias y condiciones crónicas vigentes, con importancia (aviso, atención, importante), pestaña «Alertas» y banner en el resumen de la ficha, marca en el listado y componente compartido `PatientAlertList` / `usePatientAlerts`. **Falta:** montarlo en agenda, admisión, consulta y hospitalización cuando esas pantallas existan (cada una lo trae en su propia tarea) y la alerta de medicación activa (H03/H05).
- [x] `patient_weights` como eventos fechados (no un campo): solo se agregan; un error se corrige con otro pesaje.
- [ ] Estado vital + acción `RegisterPatientDeath` ✔ (estado «fallecido», ficha y pesos bloqueados, reversión solo de dirección médica con motivo, evento `PatientDeceased`). **Falta:** que la agenda y los recordatorios lo escuchen (cancelar citas futuras, bloquear nuevas) cuando existan — C13. 🆕 R1
- [x] Paciente provisional para emergencias (`POST /patients/provisional`: solo especie, color y notas, sin titular) que se admite ya como emergencia (**Emergencia sin dueño** en la llegada) y se **fusiona** después con su expediente real (`patients.patient.merge`, reversible, con motivo). No se fusionan pacientes fallecidos ni dos con admisión abierta.
- [x] Ficha del paciente (datos, titulares con permisos, peso, fallecimiento), **etiqueta de 60 × 40 mm con QR** (R19: clínica, nombre, código y enlace a la ficha; nunca titular ni datos clínicos, y el QR solo abre la ficha a quien inicia sesión) y **resumen de emergencia** (pestaña «Emergencia»: identidad, último peso, a quién llamar con su teléfono, alertas, alergias vigentes y condiciones crónicas). Lo clínico solo llega con `patients.background.view` y el teléfono con `clients.client.view`; el texto libre de reacciones y detalles nunca viaja; cada consulta queda en el registro de accesos.

### Personal: horarios (§27)
- [x] `staff_schedules`, ausencias, vacaciones, guardias. Horario semanal por sede (sin horario propio en una sede, la persona sigue el de la sede), ausencias por días o por horas (vacaciones, licencia, descanso médico, permiso, capacitación) y guardias que suman horas ese día. Una ausencia **no cancela** citas: abre una tarea en la bandeja para reasignarlas. Pantalla en Administración → Equipo → Personal → Detalle. Permiso `staff.schedule.manage`.

### Agenda (§6)
- [x] Servicios agendables con duración, tiempo de preparación (buffer) y tipo de recurso requerido; la clínica los ajusta (permiso `scheduling.service.manage`) y arranca con 7 servicios iniciales. Pantalla **Administración → Agenda → Servicios**: lista con duración, preparación, espacio y estado (incluye los desactivados), alta y edición con control de versión, nombre repetido explicado bajo el campo. Un servicio no se borra, se desactiva: deja de ofrecerse y las citas existentes se conservan.
- [x] Disponibilidad calculada (horario sede ∩ horario profesional − bloqueos − citas). **Hecho:** horario de la sede sin feriados menos las citas que ocupan al profesional o recurso elegidos, con tramos de 15 min (`GET /scheduling/availability`). El horario del profesional, sus ausencias y guardias también se cruzan, al ofrecer horas y al reservar (422 en `staff_id`). **Falta:** bloqueos de recurso (mantenimiento) y la vista Mes.
- [x] Citas con estados de §2 (solicitada, por confirmar, confirmada, en espera, en atención, atendida, cancelada, reprogramada, inasistencia) y transiciones controladas; motivo de lista obligatorio para cancelar, reprogramar o marcar inasistencia (R15). Reprogramar crea la cita nueva y deja la anterior como «Reprogramada».
- [x] La agenda muestra la alerta del paciente en cada cita (marca de importancia) y todas sus alertas al abrir el detalle.
- [x] Anti-solapamiento: la reserva bloquea (`FOR UPDATE`) al paciente, al profesional y al recurso antes de revisar el cruce de rangos (incluye el tiempo de preparación) y también impide dos citas simultáneas del mismo paciente; prueba de concurrencia en `tests/Committed` (C06). 🆕 R2
- [ ] Recurrencia simple (controles periódicos).
- [ ] Lista de espera.
- [ ] Calendario día/semana/mes por profesional, sala y sede (frontend). **Hecho:** vistas Día, Semana y Mes con filtros por profesional y consultorio; el Mes dibuja 6 semanas (lunes a domingo) con hasta 3 citas por día y «+N más», y pulsar un día abre su vista; nueva cita con horas libres, confirmar, cancelar, inasistencia y reprogramar. El botón «Nueva cita» de la barra superior lleva a `/agenda?nueva=1` y abre el formulario (solo con permiso de agendar). **Falta:** arrastrar para reprogramar.
- [x] Bloqueo de citas para paciente fallecido o inactivo; al fallecer se cancelan sus citas futuras con el motivo «Fallecimiento del paciente» (C13, parte de agenda; faltan los recordatorios). 🆕 R1

### Admisión y triaje (§7)
- [x] Admisión desde cita de hoy o sin cita (`admissions`, `ADM-AAAA-000001`); un paciente no puede tener dos admisiones abiertas; al recibir una cita esta pasa a «en espera», al iniciar la atención a «en atención» y al finalizar a «atendida». **Falta:** paciente provisional para emergencias (llega con la fusión de pacientes).
- [x] La admisión y el triaje muestran las alertas del paciente de forma visible (`PatientAlertList` en variante `banner` en el detalle y la marca en cada tarjeta de la cola).
- [x] Signos vitales con unidad, hora y autor (`vital_signs` reutilizable en H03). Unidades fijas (kg, °C, lpm, rpm, mmHg, %) con rangos que descartan errores de digitación; el peso entra también a la curva del paciente.
- [x] Triaje con escalas, banderas clínicas y prioridad (crítico, emergencia, urgente, prioritario, programado) con historial de cambios (`triage_assessments`, `admission_priority_changes`). Cada escala y las señales de alerta son **catálogos del sistema** (`triage_consciousness`, `triage_hydration`, `triage_mucous`, `triage_capillary_refill`, `triage_mobility`, `triage_breathing`, `triage_flag`): cada clínica renombra o desactiva opciones desde Administración → Catálogos y no puede inventar opciones nuevas; los códigos no cambian y los triajes antiguos conservan el nombre (`labels` de `/admission/scales`).
- [x] Destino (espera, consulta, emergencia, hospitalización, derivación) con quién y cuándo; hospitalización y derivación permiten finalizar sin pasar por la consulta de la sede. Cancelar exige un motivo de lista (`admission_cancellation`).
- [x] Ticket de admisión imprimible (térmica 80 mm, R19): botón **Imprimir ticket** en el detalle de la admisión. Lleva clínica, sede, código de la cola, paciente, tutor, hora, motivo y cita; **nunca** prioridad de triaje ni datos clínicos. Se imprime desde un iframe oculto (sin ventanas emergentes) con `@page { size: 80mm auto }`.

### Panel de cola (§3 parcial)
- [x] Panel de cola por sede: en espera, en triaje, en atención y finalizadas, ordenado por prioridad y llegada (pantalla **Admisión**). **Tiempo real con Reverb:** cada cambio de una admisión emite `AdmissionQueueChanged` por el canal privado `admission.queue.{organización}.{sede}` (solo con quien puede ver la cola de esa sede) y la pantalla vuelve a pedir la cola; sin Reverb sigue refrescándose cada 15 s (cada 60 s si la conexión está viva). El aviso no lleva datos personales y, si Reverb se cae, la admisión no falla.
- [x] No mostrar datos clínicos a roles sin permiso: signos vitales, hoja de triaje y banderas solo con `admission.triage.perform`; la cola y el detalle sin eso muestran solo quién espera y su prioridad.

## Criterios de aceptación
- [ ] Flujo §35.A pasos 1–5 de punta a punta en E2E (Playwright).
- [ ] C05, C06, C08, C13 en verde.
- [ ] Buscar "jose perez" encuentra "José Pérez"; crear duplicado obvio muestra advertencia.
- [ ] Dos recepcionistas reservando el mismo hueco a la vez: solo una tiene éxito.
