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
| Agenda | appointments, appointment_services, schedules, availability_blocks, waiting_lists | H02 |
| Admisión | admissions, triage_assessments, triage_measurements | H02 |
| Clínica | clinical_records, clinical_encounters, anamneses, physical_examinations, vital_signs, clinical_notes, addenda | H03 |
| Diagnósticos | diagnoses, encounter_diagnoses, patient_diagnoses | H03 |
| Tratamientos | treatment_plans, prescriptions, prescription_items, treatment_administrations, adverse_events, medications | H03 |
| Documentos | documents, document_templates, document_versions, consents, signatures | H03 |
| Preventiva | vaccines, vaccination_records, deworming_records, preventive_protocols | H04 |
| Laboratorio | lab_orders, lab_order_items, lab_samples, lab_results, lab_result_items, lab_providers, lab_tests, lab_reference_ranges | H04 |
| Imágenes | imaging_orders, imaging_studies, imaging_reports, imaging_files | H04 |
| Procedimientos | procedures, procedure_records, procedure_materials | H04 |
| Seguimiento | follow_ups, follow_up_events, reminders | H04 |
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
| 🆕 Seguridad medicación | medications, active_ingredients, patient_allergies (por principio activo), dose_limits, controlled_drug_ledger, allergy_overrides | H03/H05 |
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
