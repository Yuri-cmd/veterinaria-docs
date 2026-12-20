# Roles y permisos

Basado en §34. **El backend valida cada operación** (Policy + Gate); el frontend solo refleja lo que la API autoriza (`/api/v1/me/permissions`).

## Modelo

- Permiso = `modulo.recurso.accion` (p. ej. `clinical.encounter.close`).
- Alcance (*scope*) de cada asignación de rol: `organization` → `branch` → (opcional) `area`.
- Un usuario puede tener roles distintos por sede (`user_branch_scopes`).
- **Atribución profesional ≠ rol**: prescribir, diagnosticar, validar resultados y firmar requieren además una credencial profesional vigente (`credentials.status = verificada` y no vencida). Un rol operativo nunca otorga atribuciones profesionales (§27).
- Contexto del paciente: permisos de "caso asignado" para especialistas/derivaciones (acceso al paciente X solo mientras dure la asignación).
- Notas clínicas con marca `restricted` solo visibles con `clinical.note.view_restricted`.

## Roles base (semilla, editables por organización)

| Rol | Acceso principal | Restricción clave |
|---|---|---|
| super_admin (SaaS) | Organizaciones, planes, soporte | Sin acceso clínico salvo *break-glass* auditado y temporal |
| clinic_admin | Organización, sedes, personal, catálogos | Sin atribuciones médicas |
| medical_director | Protocolos, supervisión, validación | Según habilitación |
| veterinarian | Consultas, diagnósticos, recetas, procedimientos | Por sede y credencial vigente |
| specialist | Su especialidad / casos asignados | Por caso o sede |
| nurse_assistant | Monitoreo, tareas, administración indicada | No diagnostica ni prescribe |
| receptionist | Clientes, pacientes, agenda, admisión | Sin notas clínicas por defecto |
| lab_technician | Muestras, procesamiento, resultados | Validación según atribución |
| imaging_technician | Estudios y archivos | No modifica informe interpretativo |
| groomer | Órdenes de estética | Sin acceso clínico |
| boarding_keeper | Reservas, cuidados, bitácora | Solo indicaciones necesarias |
| customer_service | Conversaciones, tareas, encuestas | Mínimo clínico |
| auditor | Lectura de bitácoras | Solo lectura |
| owner (portal) | Sus mascotas y lo liberado | Guard separado (`portal`) |

## Matriz de permisos mínimos (§34)

Leyenda: ✔ permitido · ◐ con condición (credencial/caso/propio) · — denegado

| Permiso | SA | Adm | DirM | Vet | Esp | Enf | Rec | Lab | Img | Groom | Hosp | AtC | Aud |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| clients.* (ver/crear/editar) | — | ✔ | ✔ | ✔ | ◐ | ✔ver | ✔ | ✔ver | ✔ver | ✔ver | ✔ver | ✔ | ✔ver |
| patients.* | — | ✔ | ✔ | ✔ | ◐ | ✔ver | ✔ | ✔ver | ✔ver | ✔ver | ✔ver | ✔ver | ✔ver |
| appointments.* | — | ✔ | ✔ | ✔ | ✔ | ✔ver | ✔ | — | ✔ver | ✔ | ✔ | ✔ | ✔ver |
| admission.triage | — | — | ✔ | ✔ | ✔ | ✔ | ◐ protocolo | — | — | — | — | — | — |
| encounter.view | — | — | ✔ | ✔ | ◐ | ✔ | — | ◐ | ◐ | — | — | — | ✔ |
| encounter.create/edit | — | — | ✔ | ✔ | ◐ | ◐ borrador | — | — | — | — | — | — | — |
| encounter.close / addendum | — | — | ✔ | ◐ | ◐ | — | — | — | — | — | — | — | — |
| diagnosis.validate | — | — | ✔ | ◐ | ◐ | — | — | — | — | — | — | — | — |
| prescription.issue/modify/void | — | — | ◐ | ◐ | ◐ | — | — | — | — | — | — | — | — |
| medication.administer | — | — | ✔ | ✔ | ✔ | ✔ | — | — | — | — | ◐ | — | — |
| lab.request / process / validate | — | — | ✔/✔/◐ | ✔/—/◐ | ✔/—/◐ | ✔/◐/— | — | —/✔/◐ | — | — | — | — | — |
| procedure.create/execute/close | — | — | ✔ | ✔ | ✔ | ◐ execute | — | — | — | — | — | — | — |
| surgery.schedule/execute/cancel | — | ✔sched | ✔ | ◐ | ◐ | — | ✔sched | — | — | — | — | — | — |
| hospitalization.admit/monitor/discharge | — | — | ✔ | ✔ | ✔ | —/✔/— | — | — | — | — | — | — | — |
| record.download/export | — | — | ✔ | ◐ | ◐ | — | — | — | — | — | — | — | ✔ |
| documents.create/sign/void | — | ◐ admin | ✔ | ✔ | ✔ | ◐ | ◐ admin | — | — | ◐ | ◐ | — | — |
| admin.users/roles/catalogs | ✔ | ✔ | ◐ clínicos | — | — | — | — | — | — | — | — | — | — |
| audit.view / privacy.requests | ✔ | ✔ | ◐ | — | — | — | — | — | — | — | — | — | ✔ |

> La matriz definitiva vive en `backend/database/seeders/PermissionMatrixSeeder.php` y se valida con un test que recorre cada endpoint × rol (pruebas negativas, §37).

## Reglas técnicas

1. Cada endpoint declara su permiso; un test de arquitectura falla si una ruta no tiene `authorize`/Policy.
2. Cambios de rol/permiso → `security_events` + revocación de tokens afectados.
3. Baja de colaborador → revocar sesiones/tokens, conservar autoría histórica (§27).
4. *Break-glass*: acceso de emergencia/soporte con motivo obligatorio, duración limitada (p. ej. 60 min), notificación al admin de la clínica y auditoría completa.
