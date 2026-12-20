# H01 — Fundación de plataforma

**Spec:** §2, §27 (base), §29, §31, §34. **Edición:** todas. **Depende de:** H00. **Estado:** 🟨 (en curso: núcleo multi-clínica, organizaciones, sedes, roles y permisos hechos)
Es el hito más importante: aquí se fija multi-tenancy, permisos y auditoría. Rehacerlo después es carísimo (§39 riesgos).

## Tareas

### Core
- [x] Trait `BelongsToOrganization` (global scope que falla cerrado sin organización + asignación automática; impide crear en otra organización) y `BelongsToBranch` (limita a las sedes del usuario). `TenantContext` es `scoped`: se reinicia por petición y por job.
- [x] Middleware `ResolveTenant` (alias `tenant`): organización siempre desde el usuario, nunca del cliente; `X-Branch-Id` validado contra `user_branch_scopes`; misma respuesta 403 para sede ajena, inexistente o sin permiso.
- [x] Test de arquitectura: todo modelo en `Modules/*/Models` usa el trait o está en lista blanca justificada; toda ruta de la API exige `auth:sanctum`, `tenant` y `can:` salvo lista justificada.
- [x] ULID como PK base (`HasUlids`).
- [ ] Servicio de estados (enum + transiciones permitidas + evento + auditoría).
- [ ] Servicio de adendas/versiones polimórfico (`addenda`).
- [ ] Bloqueo optimista (`lock_version`) reutilizable. 🆕 R2
- [ ] Servicio de correlativos `sequences` con `FOR UPDATE`. 🆕 R8
- [ ] Núcleo `tasks` + `alerts` (polimórficos, asignación a usuario/rol, vencimiento). 🆕 R7
- [ ] Catálogo de motivos (cancelación, anulación, override) en lugar de texto libre. 🆕 R15

### Organización y administración (§29)
- [x] `organizations` (razón social, RUC validado con dígito verificador, zona horaria, moneda, idioma). Falta: logo.
- [ ] `branches` ✔ (con `UNIQUE (organization_id, id)` para FKs compuestas). Faltan `areas`, `rooms`, `resources` (tipo, capacidad, exclusivo sí/no).
- [ ] Horario de atención por sede + feriados. 🆕 R15
- [ ] Planes/ediciones: `organization_features` + middleware `feature:` + flags en `/me`. 🆕 R5
- [ ] Separación configuración global (SaaS) vs por organización.
- [ ] Onboarding: comando `php artisan vms:onboard` ✔ (organización + primera sede + admin + roles base, en una transacción; la contraseña no va por argumento). Falta la pantalla SaaS.

### Acceso (§34)
- [x] `users`, roles y permisos (spatie/laravel-permission 8 con *teams* = organización, ULID) + `user_branch_scopes` con FK compuesta que impide apuntar a una sede de otra organización. Super admin = `users.is_platform_admin` (solo permisos `platform.*`, sin acceso clínico).
- [x] Roles base y matriz de permisos (`PermissionCatalog`, 12 roles de clínica) sembrados por organización con `SeedOrganizationRoles`; los ◐ condicionales se conceden al rol y los exige cada Policy clínica.
- [ ] Login, logout, recuperación de contraseña, bloqueo progresivo, sin enumeración. (C22) Hecho en H00: login, logout, bloqueo progresivo y sin enumeración. Falta: recuperación de contraseña.
- [ ] MFA TOTP obligatorio para roles sensibles (admin, director médico, super_admin).
- [ ] Gestión de sesiones activas y revocación.
- [ ] Bloqueo por inactividad configurable + cambio rápido de usuario con PIN. 🆕 R13
- [ ] *Break-glass* para soporte SaaS con motivo, expiración y notificación. 🆕 R6
- [x] Endpoint `/api/v1/auth/me` (usuario, organización, sedes, sede activa, roles, permisos, features). `features` queda vacío hasta `organization_features` (R5).

### Personal base (§27)
- [ ] `staff`, `credentials` (colegiatura CMVP, estado, fecha de verificación, vencimiento), `specialties`.
- [ ] Baja de colaborador: revoca sesiones/tokens, conserva autoría. (C12)
- [ ] Alerta de credencial por vencer (usa `alerts`).

### Auditoría y seguridad (§31)
- [ ] `audit_logs` automático (trait `Auditable`) con antes/después, motivo, IP, UA, sede.
- [ ] Append-only + cadena de hash + job de verificación. 🆕 R6 (C17)
- [ ] `access_logs` (lecturas/descargas/exportaciones sensibles).
- [ ] `security_events` (login fallido, MFA, cambios de permisos).
- [ ] Pantalla de consulta de auditoría con filtros (rol auditor).

### Catálogos (§29)
- [ ] Mecanismo genérico de catálogo versionado con estado (activo/inactivo) y "no borrar si referenciado".
- [ ] Semillas: especies, razas, tipos de documento PE, ubigeo INEI, unidades, vías de administración, sexos/estado reproductivo. 🆕 R15

### Frontend
- [ ] Administración: organización, sedes, áreas, recursos, usuarios, roles, catálogos.
- [ ] Selector de sede activa persistente.
- [ ] Bandeja de tareas/alertas (vacía pero funcional).

## Criterios de aceptación
- [ ] C01 `TenantIsolationTest` cubre todos los endpoints de H01 (hoy cubre `branches` y `/me`; crece con cada endpoint).
- [ ] C12, C17, C18, C22 en verde.
- [x] Usuario con rol en sede A no ve datos de sede B salvo permiso explícito (`admin.branches.all_access`).
- [ ] Cambiar un permiso queda auditado (pendiente: `audit_logs`) y surte efecto sin reiniciar sesión (✔ probado).
- [ ] Ningún catálogo referenciado puede eliminarse (solo desactivarse).
