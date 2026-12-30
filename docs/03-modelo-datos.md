# Modelo de datos

Guía inicial (§33). El diccionario detallado (columnas, tipos, índices) se completa por hito en la sección "Diccionario" al final, antes de crear las migraciones.

**Convenciones**: PK `id` ULID · `organization_id` en toda tabla de negocio · `branch_id` cuando el dato pertenece a una sede · `created_by`/`updated_by` · `timestamps` · `deleted_at` solo en maestros (nunca en eventos clínicos) · nombres de tablas en inglés plural snake_case.

## Dominios y tablas

| Dominio | Tablas | Hito |
|---|---|---|
| Organización | organizations, branches, areas, rooms, facilities, resources | H01 |
| Usuarios y acceso | users, roles, permissions, user_roles, role_permissions, user_branch_scopes, sessions | H01 |
| Auditoría | audit_logs, access_logs, security_events, privacy_requests | H01 |
| Catálogos | species, breeds, specialties, services, catalog_items (genérico versionado) | H01 |
| Personal | staff, veterinarians, credentials, specialties, staff_schedules, staff_absences | H01/H02 |
| Clientes | clients, client_addresses, client_contacts, client_authorizations, client_preferences | H02 |
| Pacientes | patients, patient_owners, patient_identifications, patient_photos, patient_alerts, patient_history_items, patient_weights | H02 |
| Agenda | appointments, appointment_services, schedules, resource_blocks, waiting_list_entries | H02 |
| Mensajería | outbound_messages | H02 (núcleo) / H06 |
| Admisión | admissions, triage_assessments, triage_measurements | H02 |
| Clínica | clinical_records, clinical_encounters, anamneses, physical_examinations, vital_signs, clinical_notes, addenda | H03 |
| Diagnósticos | diagnoses, encounter_diagnoses, patient_diagnoses | H03 |
| Tratamientos | treatment_plans, prescriptions, prescription_items, treatment_administrations, adverse_events, medications | H03 |
| Documentos | documents, document_templates, document_versions, consents, signatures, document_files (PDF archivado) | H03 |
| Preventiva | preventive_products, preventive_protocols, preventive_applications (vacunas y desparasitaciones), preventive_schedules, preventive_reactions | H04 |
| Laboratorio | lab_orders, lab_order_items, lab_samples, lab_results, lab_result_items, lab_providers, lab_tests, lab_reference_ranges | H04 |
| Imágenes | imaging_orders, imaging_studies, imaging_reports, imaging_files | H04 |
| Procedimientos | procedures, procedure_records, procedure_materials | H04 |
| Seguimiento | follow_ups, follow_up_events, reminders | H04 |
| Migración | import_batches, import_records (marca de origen de cada registro importado) | H04 |
| Derivación | referrals, referral_attachments, referral_responses | H04 |
| Cirugía | surgeries, surgical_teams, anesthesia_records, surgery_checklists, recovery_records | H05 |
| Hospitalización | hospitalizations, hospitalization_spaces, patient_observations, nursing_tasks, medication_administration_records, handovers | H05 |
| Emergencia | emergency_cases, emergency_interventions, emergency_transfers | H05 |
| Grooming/hospedaje | grooming_orders, grooming_observations, boarding_reservations, boarding_stays, boarding_logs | H05 |
| Reproducción | reproductive_events, gestations, litters, offspring_relationships | H05 |
| Comunicaciones | integrations, conversations, messages, notification_jobs, delivery_events, message_templates | H06 |
| Bioseguridad | sanitary_events, isolations, staff_incidents, cleaning_logs, waste_logs | H06 |
| Integraciones | external_references, webhook_events, integration_jobs, integration_errors | H07 |
| 🆕 Núcleo transversal | tasks, alerts, sequences, addenda, reason_codes, merge_logs, organization_features, holidays, ubigeos, units | H01 |
| 🆕 Fallecimiento | patient_deaths (causa, tipo, disposición del cuerpo, necropsia) | H02 |
| 🆕 Seguridad medicación | medications, active_ingredients, patient_allergies (por principio activo), dose_limits, controlled_drug_ledger, allergy_overrides, medication_contraindications, contraindication_overrides | H03/H05 |
| 🆕 Presupuestos | estimates, estimate_items | H05 |
| 🆕 Importación | import_batches, import_rows | H04 |

**Columnas comunes en eventos clínicos (🆕):** `occurred_at`, `recorded_at`, `is_late_entry`, `lock_version`, `status`, `closed_at`, `closed_by`.

## Relaciones esenciales

```mermaid
erDiagram
    CLIENT ||--o{ PATIENT_OWNER : tiene
    PATIENT ||--o{ PATIENT_OWNER : pertenece
    PATIENT ||--o{ CLINICAL_ENCOUNTER : registra
    CLINICAL_ENCOUNTER ||--o{ ENCOUNTER_DIAGNOSIS : documenta
    CLINICAL_ENCOUNTER ||--o{ PRESCRIPTION : emite
    CLINICAL_ENCOUNTER ||--o{ LAB_ORDER : solicita
    CLINICAL_ENCOUNTER ||--o{ PROCEDURE_RECORD : genera
    PRESCRIPTION ||--o{ PRESCRIPTION_ITEM : contiene
    PRESCRIPTION_ITEM ||--o{ TREATMENT_ADMINISTRATION : administra
    PATIENT ||--o{ VACCINATION_RECORD : recibe
    PATIENT ||--o{ SURGERY : tiene
    PATIENT ||--o{ HOSPITALIZATION : tiene
    PATIENT ||--o{ FOLLOW_UP : tiene
    HOSPITALIZATION ||--o{ PATIENT_OBSERVATION : registra
    HOSPITALIZATION ||--o{ NURSING_TASK : planifica
    HOSPITALIZATION ||--o{ MEDICATION_ADMINISTRATION_RECORD : registra
    LAB_ORDER ||--o{ LAB_SAMPLE : toma
    LAB_SAMPLE ||--o{ LAB_RESULT : produce
```

- Documentos: relación con cliente, paciente y evento de origen (polimórfica `documentable`).
- `patient_owners`: relación, titularidad, permisos (recoger, recibir info, recibir resultados, autorizar procedimientos/hospitalización), vigencia.
- La HC es una **vista longitudinal** sobre los eventos (no un JSON ni una tabla monolítica — decisión de arquitectura §33).

## Diccionario (completar por hito)

<!-- Formato por tabla:
### patients
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
-->

### clients (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| id | ulid | no | PK; único con `organization_id` (para claves foráneas compuestas) |
| organization_id | ulid | no | Tenant; todo acceso va filtrado por clínica |
| kind | enum(person, company) | no | CHECK; una empresa exige RUC válido |
| full_name | string | no | Nombre o razón social |
| trade_name | string | sí | Nombre comercial |
| document_type / document_number | string | no | Catálogo `document_type`; **único por clínica** `(organization_id, document_type, document_number)` |
| name_key | string | no | Nombre normalizado (sin tildes, minúsculas) para detectar duplicados por nombre |
| search_text | text | no | Nombre, documento y contactos normalizados; **FULLTEXT ngram**. Colación `utf8mb4_0900_ai_ci` |
| status | enum(active, inactive) | no | CHECK; un cliente no se borra, se desactiva |
| preferred_channel / preferred_schedule | string | sí | Canal (llamada, WhatsApp, correo, SMS) y horario preferidos |
| operational_opt_in | bool | no | Avisos de citas y resultados (por defecto sí) |
| marketing_opt_in / marketing_opt_in_at | bool / datetime | no / sí | Promociones; **separado** del operativo; la fecha se pone al aceptar y se borra al retirar |
| lock_version | uint | no | Bloqueo optimista (R2): 409 `stale_record` si otra persona editó antes |

### client_contacts (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| id, organization_id, client_id | ulid | no | Clave foránea compuesta `(organization_id, client_id)` |
| type | enum(phone, whatsapp, email) | no | CHECK |
| value | string | no | Como lo escribió el usuario |
| normalized_value | string | no | Teléfono en E.164 (+51…) o correo en minúsculas; sirve para la búsqueda y los duplicados |
| label | string | sí | «Casa», «Trabajo»… |
| is_primary | bool | no | Un principal por tipo |

### client_addresses (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| id, organization_id, client_id | ulid | no | Clave foránea compuesta `(organization_id, client_id)` |
| label | string | sí | «Casa», «Oficina»… |
| line | string | no | Dirección en texto |
| ubigeo_code | char(6) | sí | Debe existir en `ubigeos`; mientras solo estén cargados los departamentos se acepta su prefijo |
| reference | string | sí | Referencia para ubicar el lugar |
| is_primary | bool | no | Una principal por cliente |

### patients (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| id, organization_id | ulid | no | PK; único con `organization_id` |
| code | string(20) | no | `PAC-000123`, emitido por el numerador (R8); único por clínica |
| name | string(120) | no | Colación `utf8mb4_0900_ai_ci` (búsqueda sin tildes) |
| species | string(60) | no | Catálogo `species`, debe estar activa |
| breed | string(60) | sí | Catálogo `breed`; debe ser hija de la especie |
| sex / reproductive_status | string(30) | sí | Catálogos `sex` y `reproductive_status` |
| birth_date | date | sí | Con precisión mes o año guarda el día 1 (R20) |
| birth_precision | enum(day, month, year, unknown) | no | CHECK; la edad se muestra «aprox.» salvo `day` |
| birth_estimated | bool | no | La fecha es aproximada |
| color, tattoo, notes | string/text | sí | |
| microchip | string(20) | sí | Solo dígitos (9 a 15); **único por clínica** |
| status | enum(active, inactive, deceased) | no | CHECK |
| deceased_at, death_type, death_cause, death_place, death_registered_by | varios | sí | Fallecimiento (R1). `death_type`: natural, euthanasia, accident, unknown |
| lock_version | uint | no | Bloqueo optimista (R2) |

### patient_owners (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| patient_id, client_id | ulid | no | Claves foráneas compuestas con `organization_id`; único `(patient_id, client_id)` |
| is_primary | bool | no | Un titular principal por paciente (lo fija la aplicación) |
| relationship | string(30) | no | owner, family, caretaker, breeder, other |
| can_pick_up, can_receive_info, can_receive_results, can_authorize_procedures | bool | no | Permisos independientes; el titular principal los tiene todos |
| starts_at, ends_at | date | sí | Vigencia del vínculo (`ends_at` inclusive: rige todo ese día) |
| evidence | string(200) | sí | Con qué se respalda la autorización (formato firmado, confirmación del titular…). Obligatorio al agregar un responsable; no se copia a la bitácora |
| granted_by | ulid | sí | Usuario que concedió la autorización |
| ended_at | datetime(6) | sí | Término anticipado: corta la autorización de inmediato y se conserva en el historial; «renovar» lo limpia |

### identity_verifications (H02, R14)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| patient_id | ulid | no | Clave foránea compuesta con `organization_id` |
| client_id | ulid | sí | Quién pidió; nulo si no figura como cliente de la clínica |
| scope | string | no | pick_up, receive_info, receive_results, authorize_procedures |
| channel | string | no | phone, whatsapp, in_person, email |
| method | string | no | document_and_pet, callback, in_person_id, other |
| caller_phone | string(20) | sí | E.164; se muestra enmascarado |
| phone_matches | bool | sí | Si el número coincide con un teléfono o WhatsApp registrado de esa persona |
| outcome, reason | string | no / sí | `verified` o `denied`, con el motivo de la negativa |
| note | string | sí | Texto libre; no va a la bitácora |
| verified_by | ulid | no | Quién comprobó. **Solo se agregan filas**: nunca se editan ni se borran |

### privacy_requests (H02, derechos ARCO)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| client_id | ulid | no | Clave foránea compuesta con `organization_id`; índice `(client_id, received_on)` |
| code | string(20) | no | `SOL-AAAA-NNNNNN`, único por organización |
| type | string | no | access, rectification, cancellation, opposition |
| channel | string | no | in_person, email, letter, web, other |
| received_on, due_on | date | no | `due_on` son los días hábiles del tipo desde `received_on`; se calcula al registrar y no cambia si cambia la configuración |
| requester_name | string(200) | sí | Quién la presenta si no es el propio cliente (no va a la bitácora) |
| detail | text | no | Lo que pide (no va a la bitácora) |
| identity_check | string | no | document_seen, callback, other: cómo se comprobó quién es |
| status | string | no | received → in_review → fulfilled \| rejected \| withdrawn, por `StateMachine`; índice `(organization_id, status, due_on)` |
| resolution, resolved_at, resolved_by | text / datetime(6) / ulid | sí | Obligatoria al atender o rechazar (no va a la bitácora) |
| lock_version | int | no | Bloqueo optimista |

### patient_weights (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| patient_id | ulid | no | Clave foránea compuesta; índice `(patient_id, measured_at)` |
| weight_kg | decimal(7,3) | no | Serie de eventos: solo se agregan, no se editan ni se borran |
| measured_at | datetime(6) | no | UTC |
| recorded_by | ulid | sí | Usuario que lo registró |
| note | string(200) | sí | |

### patient_history_items (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| patient_id | ulid | no | Clave foránea compuesta con `organization_id`; índice `(patient_id, status)` |
| kind | string(20) | no | medical, surgical, chronic, behavior, nutrition, other |
| title | string(200) | no | De qué se trata |
| detail | text | sí | Texto libre clínico; **no** viaja a la bitácora de auditoría |
| occurred_on | date | sí | Fecha aproximada; no puede ser futura |
| source | string(20) | no | owner, previous_vet, document, own_clinic |
| status | string(20) | no | active, resolved, entered_in_error. Nada se borra |
| status_reason | string(200) | sí | Obligatorio (mín. 5) al marcar «entered_in_error» |
| confirmed_at, confirmed_by | datetime(6) / ulid | sí | Quién verificó el dato y cuándo. Cambiar el contenido quita la confirmación |
| created_by | ulid | sí | |
| lock_version | int | no | Bloqueo optimista (R2) |

### patient_allergies (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| patient_id | ulid | no | Clave foránea compuesta; índice `(patient_id, status)` |
| category | string(20) | no | drug, food, environmental, other. Solo `drug` alimentará el bloqueo de recetas (R4) |
| substance | string(120) | no | Principio activo o sustancia, como la escribió la persona |
| substance_key | string(120) | no | Nombre normalizado (sin tildes, minúsculas, espacios simples); índice `(organization_id, category, substance_key)` para cruzar con el principio activo en H03/H05 |
| severity | string(20) | no | mild, moderate, severe, life_threatening |
| reaction | text | sí | Texto libre clínico; no viaja a la bitácora |
| source, status, status_reason, confirmed_at, confirmed_by, created_by, lock_version | | | Igual que `patient_history_items`. No puede haber dos alergias **activas** con la misma `(category, substance_key)` por paciente (lo valida la aplicación) |

Permisos: `patients.background.view` (ver), `.manage` (registrar y editar) y `.confirm` (verificar). Los reciben el personal clínico (confirmar: solo profesionales) y el auditor solo consulta; recepción y administración no ven información clínica. Cada consulta queda en `access_logs` (`patient_background`).

### patient_alerts (H02)
| Columna | Tipo | Nulo | Regla / índice |
|---|---|---|---|
| patient_id | ulid | no | Clave foránea compuesta con `organization_id`; índice `(patient_id, status)` |
| kind | string(20) | no | handling_risk (riesgo de manejo), restriction (restricción) |
| severity | string(10) | no | info, warning, critical |
| title | string(120) | no | En pocas palabras: «muerde al manipular», «no entregar sin autorización» |
| detail | string(500) | sí | |
| status, status_reason | string | no / sí | active, resolved, entered_in_error (motivo obligatorio). Nada se borra |
| created_by, lock_version | | | Autor y bloqueo optimista (R2) |

Las alertas de **alergia** y de **condición crónica** no se guardan aquí: se derivan de `patient_allergies` y `patient_history_items` vigentes (así no pueden quedar desactualizadas). `GET /patients/{id}/alerts` las une y las ordena por importancia; lo derivado solo se incluye si quien consulta tiene `patients.background.view`. Permisos: ver las manuales exige ver al paciente; `patients.alert.manage` las administra (clínicos, recepción, peluquería y hospedaje). El listado de pacientes trae `alert_level` (la más alta, según lo que cada quien puede ver). La alerta de medicación activa llega con recetas (H03/H05).

### appointment_services y appointments (H02, agenda)
| Tabla / columna | Regla |
|---|---|
| `appointment_services` | `name` único por clínica; `duration_minutes` 5–480; `buffer_minutes` 0–120 (limpieza o preparación después de cada cita); `resource_type` opcional (si lo tiene, solo se reservan recursos de ese tipo). Se desactiva, no se borra |
| `appointments.starts_at / ends_at` | UTC. La clínica escribe y ve hora local (`organizations.timezone`) |
| `appointments.blocks_until` | `ends_at` + buffer del servicio al reservar: hasta ahí quedan ocupados el profesional y el recurso. Índices por `(staff_id, starts_at)` y `(resource_id, starts_at)` |
| `appointments.status` | requested, pending, confirmed, waiting, in_service, done, cancelled, rescheduled, no_show (`AppointmentStatus`). Solo cuentan para el calendario los estados que bloquean (`requested`…`in_service`) |
| `appointments.status_reason` | Motivo (lista, R15) de cancelar, reprogramar o inasistencia, con el detalle si lo exige |
| `appointments.rescheduled_from_id` | La cita nueva apunta a la que reemplaza |
| `appointments.code` | `CIT-AAAA-000001`, correlativo por sede y año |
| `appointments.series_id / series_position / series_total` | Recurrencia simple: las citas de una serie (controles periódicos) comparten `series_id` y guardan su lugar («cita 2 de 6»). Cada una es una cita normal e independiente: se confirma, cancela o reprograma sola. `series_total` es lo planeado, aunque alguna fecha se haya saltado |
| `resource_blocks` | Tramo en que un recurso de la sede no se puede reservar: `resource_id`, `starts_at` / `ends_at` (UTC; se capturan en hora de la sede), `reason` (hasta 160 caracteres, lo ve quien intenta agendar), `status` (`active` \| `cancelled`) y `cancelled_at`. Máximo 90 días y no puede terminar en el pasado. No se borra: se quita. Índices por recurso y por sede para la disponibilidad |
| `outbound_messages` | Bandeja de salida de mensajes al tutor, por canal (hoy `email`). `template` + `idempotency_key` (única por organización: nunca dos veces el mismo aviso), destinatario, asunto y texto ya compuestos, `status` (`MessageStatus`: queued → sent \| failed \| cancelled; o suppressed si nunca se intentó), `attempts`, `next_attempt_at` (espera de 5, 30 y 120 min), `last_error`, `suppression_reason` (paciente fallecido o inactivo, tutor de baja o sin aceptar avisos, sin correo, sin proveedor), `is_manual` y a qué cita corresponde (`subject_type` + `subject_id`). Nunca se borra |
| `waiting_list_entries` | Lista de espera por sede: paciente, titular (el principal al agregar), servicio, profesional opcional, `preferred_from` / `preferred_to` (rango de fechas que le sirve), `time_of_day` (any, morning, afternoon), `priority` (normal, urgent), nota y `status` (`WaitingListStatus`: waiting → booked \| cancelled, por `StateMachine`). Al agendar guarda `appointment_id`. Un paciente no repite el mismo servicio mientras espera (409 `already_waiting`). No se borra: se agenda o se retira con una nota |
| Auditoría | No guarda `visit_reason` ni `notes` (texto libre) |

### admissions, vital_signs, triage_assessments y admission_priority_changes (H02, admisión y triaje)

| Campo | Regla |
|---|---|
| `admissions.code` | `ADM-AAAA-000001`, correlativo por sede y año. `appointment_id` es único: una cita se recibe una sola vez |
| `admissions.status` | waiting, in_triage, waiting_care, in_care, done, cancelled (`AdmissionStatus`). Se cambia solo con `StateMachine`; cancelar exige motivo de lista (`admission_cancellation`) |
| `admissions.priority` | critical, emergency, urgent, priority, scheduled. Cada cambio deja una fila en `admission_priority_changes` (de, a, nota, quién, cuándo) |
| `admissions.destination*` | Destino (wait, consult, emergency, hospitalization, referral) con quién lo decidió y cuándo. Hospitalización y derivación permiten finalizar sin atender |
| `vital_signs` | Unidades fijas: kg, °C, lpm, rpm, mmHg, %. Hora y autor. Con peso, también crea un `patient_weights`. Reutilizable por la consulta y la hospitalización |
| `triage_assessments` | Escalas (conciencia, hidratación, mucosas, llenado capilar, movilidad, respiración), dolor 0–10, banderas y observación; quién evaluó y cuándo. No diagnostica |
| Efecto en la cita | Llegada → «en espera»; iniciar atención → «en atención»; finalizar → «atendida» |
| Privacidad | Signos vitales, triaje y banderas solo con `admission.triage.perform`. La auditoría no guarda `visit_reason` ni `destination_note` |
| Permisos | `admission.admission.view` (cola), `.manage` (llegada y cancelar), `admission.triage.perform` (triaje, destino, atención). Cada consulta de una admisión queda en el registro de accesos |

### staff_schedule_blocks, staff_absences y staff_on_call (H02, horarios del personal)

| Campo | Regla |
|---|---|
| `staff_schedule_blocks` | Tramos semanales `(staff_id, branch_id, weekday 1-7, starts_at, ends_at)`. **Sin tramos en una sede = sin restricción propia**: rige el horario de la sede. Guardar reemplaza todos los tramos de esa persona en esa sede |
| `staff_absences` | `kind` (vacation, leave, sick, permission, training, other), `starts_on`/`ends_on`; solo `permission` lleva `starts_time`/`ends_time` y es de un solo día. `status` active/cancelled con motivo. No se borran |
| `staff_on_call` | Guardia: sede, día y tramo que se **suma** al horario semanal ese día (sin solaparse con otra guardia activa de la misma persona). `status` active/cancelled |
| Efecto en la agenda | `StaffAvailability` filtra las horas libres y `BookAppointment` rechaza (422 en `staff_id`) lo que cae fuera de jornada o en una ausencia |
| Evento | Registrar una ausencia emite `StaffAbsenceRegistered`; `FlagAppointmentsOfAbsentStaff` abre la tarea `scheduling.reassign` (alta prioridad, rol administración, sin repetirse) si hay citas vigentes en el período. Nunca cancela citas |
| Permiso | `staff.schedule.manage` (administración y dirección médica); consultar exige `staff.staff.view`. Una persona dada de baja no admite cambios (409) |

Motivos de inasistencia: categoría `appointment_no_show` (`reason_codes`). Permisos: `scheduling.appointment.view/manage`, `scheduling.service.manage`, `scheduling.resource_block.manage`.

### merge_logs y campos de fusión (H02, R9)

| Campo | Regla |
|---|---|
| `merge_logs` | Una fila por fusión: `entity` (client o patient), `survivor_id`, `merged_id`, `reason` (5–300), `moved_json` (filas movidas por tabla), `removed_json` (duplicados descartados, con su contenido), `merged_snapshot_json`, quién la hizo y, si se deshizo, `undone_at` y `undone_by`. Es lo que permite **deshacer** sin perder nada |
| `clients.merged_into_id` / `patients.merged_into_id` | A qué registro se fusionó. El estado pasa a `merged` y deja de aparecer en listas y búsquedas; no se borra |
| `patients.is_provisional` | Paciente de emergencia sin titular. Se nombra «Provisional PAC-…» y se fusiona con su expediente real |
| `admissions.client_id` | Ahora admite nulo, solo para un paciente provisional sin titular. Al fusionarlo toma el titular principal del paciente que sobrevive |
| Permisos | `clients.client.merge` (administración, dirección médica) y `patients.patient.merge` (también veterinarios y especialistas) |

### clinical_encounters, encounter_exam_items y encounter_addenda (H03, consulta)
| Campo | Regla |
|---|---|
| `clinical_encounters.code` | `CON-AAAA-000001`, correlativo por sede y año. `admission_id` es único: una admisión tiene una sola consulta |
| `clinical_encounters.status` | draft (en curso) o closed (`EncounterStatus`). Cerrada es inmutable; se cambia solo con `StateMachine` |
| `staff_id` | Quien atiende: ficha de personal vinculada al usuario. Obligatorio; sin ella no se abre la consulta |
| `occurred_at` / `recorded_at` | Cuándo ocurrió y cuándo se registró (reloj del servidor). `is_late` + `late_reason` si pasan de `clinical.late_after_minutes` (R3, C19) |
| `an_*` | Anamnesis: texto de lo que cuenta quien trae al paciente (inicio, evolución, síntomas, alimentación, agua, eliminación, comportamiento, exposición, medicamentos previos) |
| `restricted_note` | Solo la ve y la escribe quien tiene `clinical.note.view_restricted` |
| `lock_version` | Bloqueo optimista: el segundo en guardar recibe 409 (R2, C15) |
| `encounter_exam_items` | Una fila por ítem (`section` general/system, `item`). `status`: normal, abnormal o not_evaluated; nunca nace «normal». `source`: reported u observed |
| `encounter_addenda` | La única forma de corregir una consulta cerrada: motivo, texto, autor y fecha. No se edita ni se borra |
| Bitácora | El texto clínico libre (motivo, anamnesis, evaluación, plan, notas, hallazgos, adendas) se excluye de `audit_logs`; quién y cuándo sí se registran. Cada consulta consultada deja una fila en `access_logs` |

### medications, prescriptions, prescription_items y allergy_overrides (H03, recetas)
| Campo | Regla |
|---|---|
| `medications` | Catálogo por clínica: `name`, `active_ingredient` y su forma normalizada `active_ingredient_key` (la que se cruza con las alergias), `form`, `concentration`, `presentation`, `is_controlled`, `is_active`. Único por nombre, forma y concentración |
| `prescriptions` | `code` (REC-AAAA-000001) se asigna al emitir y es nulo en el borrador; `version` y `replaces_id` encadenan las modificaciones; `status` draft, issued, superseded o void; `weight_kg`, `weight_measured_at` y `weight_source` guardan el peso usado; `staff_id` es quien prescribe. Único por clínica, código y versión. `lock_version` |
| `prescription_items` | Una línea por medicamento: `dose_amount` y `dose_unit` (lista cerrada), `route` (catálogo), `frequency_hours`, `duration_days`, `quantity`, `instructions` y `calculation` (peso, dosis por toma y unidad) |
| `allergy_overrides` | Quien prescribió pese a una alergia: receta, alergia, medicamento, motivo y usuario. Solo se agregan |
| `medication_contraindications` | Principio activo que no va con una condición crónica: condición, otros nombres e indicación. Lo define la clínica |
| `contraindication_overrides` | Quien prescribió pese a una contraindicación: receta, medicamento, regla, condición, antecedente, motivo y usuario. Solo se agregan |
| Permisos | `pharmacy.prescription.issue`, `.modify`, `.void` y `pharmacy.medication.manage` (dirección médica) |
| Bitácora | `instructions` y `void_reason` de la receta, `instructions` de la línea y `reason` del override se excluyen de `audit_logs` |

### medication_dispensations y medication_administrations (H03, entregas y tomas)
| Campo | Regla |
|---|---|
| `medication_dispensations` | Entrega de un medicamento recetado: `prescription_id`, `prescription_item_id`, `quantity`, `quantity_unit`, `dispensed_at` (hora del servidor), `dispensed_by`, `note`. Solo se agrega |
| `medication_administrations` | Toma dada o no dada: `status` given, omitted o refused; `administered_at` (hora real, no futura); `dose_amount`, `dose_unit` y `route` solo si fue administrada; `reason` si no; `administered_by`. Un error se anula con `voided_at`, `voided_by` y `void_reason` sin perder el registro |
| Separación (C04) | Ninguna de las dos se crea al emitir la receta ni una a partir de la otra |
| Permisos | Entregar: `pharmacy.dispensation.record`. Administrar y anular una toma: `clinical.medication.administer`. Ver: `clinical.encounter.view` |
| Bitácora | `note`, `reason` y `void_reason` se excluyen de `audit_logs` |

### diagnoses, encounter_diagnoses y patient_diagnoses (H03, diagnósticos)
| Campo | Regla |
|---|---|
| `diagnoses` | Catálogo por clínica: nombre único (sin distinguir mayúsculas), `synonyms`, `classification`, `species` (vacío = todas), `is_zoonotic`, `risk`. `is_active` y `replaced_by`: se desactiva o sustituye, nunca se borra |
| `encounter_diagnoses` | Diagnóstico anotado en una consulta: `type` presumptive, differential o confirmed; `is_primary` (uno por consulta); `note`. Único por consulta y diagnóstico. Solo se cambia con la consulta en borrador |
| `patient_diagnoses` | Problema del paciente: `status` active o resolved, `onset_date`, `resolved_on`, `source_encounter_id`. Solo un activo por diagnóstico y paciente |
| `vital_signs.encounter_id` | Signos vitales tomados en la consulta (los del triaje usan `admission_id`) |
| Permisos | Confirmar y resolver: `clinical.diagnosis.validate`. Administrar el catálogo: `clinical.diagnosis.manage` |
| Bitácora | `encounter_diagnoses.note` se excluye de `audit_logs` |

### clinical_forms y encounter_form_values (H03, campos adicionales)

| Tabla | Contenido |
|---|---|
| `clinical_forms` | Formulario de la clínica: nombre, especies, tipos de consulta, especialidad y definición de campos (JSON validado). No se borra: se desactiva |
| `encounter_form_values` | Una fila por respuesta: consulta, formulario, campo, etiqueta, tipo, unidad y valor. El valor no va a la bitácora |
