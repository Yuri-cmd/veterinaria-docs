# H01 — Fundación de plataforma

**Spec:** §2, §27 (base), §29, §31, §34. **Edición:** todas. **Depende de:** H00. **Estado:** 🟨 (en curso: núcleo multi-clínica, organizaciones, sedes, roles y permisos hechos)
Es el hito más importante: aquí se fija multi-tenancy, permisos y auditoría. Rehacerlo después es carísimo (§39 riesgos).

## Tareas

### Core
- [x] Trait `BelongsToOrganization` (global scope que falla cerrado sin organización + asignación automática; impide crear en otra organización) y `BelongsToBranch` (limita a las sedes del usuario). `TenantContext` es `scoped`: se reinicia por petición y por job.
- [x] Middleware `ResolveTenant` (alias `tenant`): organización siempre desde el usuario, nunca del cliente; `X-Branch-Id` validado contra `user_branch_scopes`; misma respuesta 403 para sede ajena, inexistente o sin permiso.
- [x] Test de arquitectura: todo modelo en `Modules/*/Models` usa el trait o está en lista blanca justificada; toda ruta de la API exige `auth:sanctum`, `tenant` y `can:` salvo lista justificada.
- [x] ULID como PK base (`HasUlids`).
- [x] Servicio de estados (enum + transiciones permitidas + evento + auditoría). `App\Core\States`: el enum implementa `State` (transiciones y nombre en español); `StateMachine::transition()` valida (409 `invalid_transition` con las permitidas), guarda, deja **una** entrada `status.changed` con el motivo y emite `StateChanged`; acepta la versión vista para el bloqueo optimista.
- [x] Servicio de adendas polimórfico (`addenda`). `App\Core\Records`: `Addenda::add()` con motivo de catálogo, autor y hora del servidor; solo inserción (modelo y triggers de MySQL); en la bitácora del registro queda el motivo, no el texto. Trait `HasAddenda`.
- [x] Bloqueo optimista (`lock_version`) reutilizable. 🆕 R2 `App\Core\Concurrency\HasLockVersion` + `$table->lockVersion()`: `saveWithVersion($vista)` bloquea la fila, compara y responde 409 `stale_record` con la versión vigente y los campos en conflicto (tuyo vs actual).
- [x] Servicio de correlativos `sequences` con `FOR UPDATE`. 🆕 R8 `App\Core\Sequences`: por organización, sede opcional, tipo y año (o serie continua); se pide dentro de la transacción del documento, así un fallo no deja huecos; formato `RX-2026-000123`.
- [x] Núcleo `tasks` + `alerts` (polimórficos, asignación a usuario/rol, vencimiento). 🆕 R7
- [x] Catálogo de motivos (cancelación, anulación, override) en lugar de texto libre. 🆕 R15 `reason_codes` con motivos del sistema (migración) para cancelación de cita, anulación, autorización excepcional, registro tardío y adenda; cada organización agrega los suyos o desactiva uno del sistema. `ReasonCodes::resolve()` exige el detalle cuando el motivo es "Otro"; regla `ValidReasonCode`. Falta la pantalla (va con Administración).

### Organización y administración (§29)
- [x] `organizations` (razón social, RUC validado con dígito verificador, zona horaria, moneda, idioma). Falta: logo.
- [x] `branches` ✔ (con `UNIQUE (organization_id, id)` para FKs compuestas), `areas` (tipo de área) y `resources` (consultorio, quirófano, cama, canil, jaula, equipo…; capacidad, exclusivo sí/no, área opcional). Los consultorios son recursos de tipo `consulting_room`: no hay tabla `rooms` aparte. FKs compuestas con la organización; `lock_version`; API por sede.
- [x] Horario de atención por sede + feriados. 🆕 R15 `branch_hours` (tramos por día, sin cruces), feriados nacionales calculados en `PeruHolidays` (incluye Jueves y Viernes Santo) y días no laborables propios de la clínica o de una sede; `BranchCalendar::day()` / `isOpenAt()` para la agenda.
- [x] Planes/ediciones: `organization_features` + middleware `feature:` + flags en `/me`. 🆕 R5 Ediciones Esencial, Profesional e Integral (`FeatureCatalog`, propuesta a validar por el área comercial) con límites de sedes, usuarios y almacenamiento (`PlanLimits`). Un módulo desactivado queda en solo lectura (`features_read_only` en `/me`). Las clínicas existentes pasaron a Integral. API de plataforma `platform.plans.manage`.
- [ ] Separación configuración global (SaaS) vs por organización.
- [ ] Onboarding: comando `php artisan vms:onboard` ✔ (organización + primera sede + admin + roles base, en una transacción; la contraseña no va por argumento). Falta la pantalla SaaS.

### Acceso (§34)
- [x] `users`, roles y permisos (spatie/laravel-permission 8 con *teams* = organización, ULID) + `user_branch_scopes` con FK compuesta que impide apuntar a una sede de otra organización. Super admin = `users.is_platform_admin` (solo permisos `platform.*`, sin acceso clínico).
- [x] Roles base y matriz de permisos (`PermissionCatalog`, 12 roles de clínica) sembrados por organización con `SeedOrganizationRoles`; los ◐ condicionales se conceden al rol y los exige cada Policy clínica.
- [x] Login, logout, recuperación de contraseña, bloqueo progresivo, sin enumeración. (C22) Recuperación por correo: respuesta 202 idéntica exista o no la cuenta, enlace de un solo uso con vencimiento, contraseña de 10+ caracteres con letras y números, límite por IP y por correo, y el envío ocurre después de responder para no filtrar por tiempos. Cambiar la contraseña cierra las demás sesiones (Sanctum). Pantallas listas: `/olvide-contrasena` y `/restablecer-contrasena`, probadas con el correo real de Mailpit (el enlace sirve una sola vez).
- [x] MFA TOTP obligatorio para roles sensibles (admin, director médico, super_admin). Hecho: alta con QR/URI y confirmación con código, 10 códigos de recuperación de un solo uso (guardados como huella), desafío en el login con bloqueo tras 5 fallos y código TOTP no reutilizable, baja con contraseña. La obligatoriedad por rol está tras `AUTH_MFA_ENFORCED` (apagada por defecto): activarla solo cuando exista la pantalla de alta en el frontend, porque un administrador sin MFA queda limitado a `/auth/*`. Pantallas listas: paso de verificación en el login (código o código de recuperación) y `/seguridad` (alta con QR, desactivar, regenerar códigos). Si el rol exige MFA y falta activarla, la app lleva a `/seguridad`. Probado de punta a punta con códigos TOTP reales.
- [x] Gestión de sesiones activas y revocación. Hecho: cada dispositivo queda registrado desde que inicia sesión (tabla `user_sessions`, porque las sesiones en Redis no se pueden listar por usuario); `GET /auth/sessions` lista dispositivo (navegador y sistema), IP y última actividad; cerrar una sesión ajena, todas las demás o cambiar el PIN exige la contraseña; cambiar la contraseña cierra todas. `vms:sessions:prune` limpia las vencidas cada día. Pantalla en `/seguridad`.
- [x] Bloqueo por inactividad configurable + PIN. 🆕 R13 Hecho: el bloqueo lo aplica el servidor (423 `session_locked` salvo ver la sesión, desbloquear o salir) y el navegador cubre la pantalla al cumplirse el plazo. Plazo por organización (`PUT /organization/security`, permiso `admin.organization.manage`; 0 = nunca, máximo 480 min, por defecto `AUTH_IDLE_LOCK_MINUTES=15`); consultar `/auth/me` no cuenta como actividad. PIN de 6 números (sin repetidos ni secuencias, 5 fallos = 15 min de bloqueo) que **solo reabre una sesión ya autenticada**: nunca inicia sesión. Botón "Bloquear pantalla" en la barra superior y "Cambiar de usuario" (cierra la sesión). **Alcance:** el cambio rápido entre usuarios solo con PIN en una estación compartida queda para H05, porque exige registrar la estación como de confianza.
- [x] *Break-glass* para soporte SaaS con motivo, expiración y notificación. 🆕 R6
- [x] Endpoint `/api/v1/auth/me` (usuario, organización, sedes, sede activa, roles, permisos, features). `features` queda vacío hasta `organization_features` (R5).

### Personal base (§27)
- [x] `staff`, `credentials` (colegiatura CMVP, estado, fecha de verificación, vencimiento), `specialties`. Módulo `Staff`: ficha con documento validado por catálogo, usuario opcional, especialidades del catálogo `specialty`; la colegiatura solo vale verificada por otra persona (`staff.credential.verify`) y no vencida (`Staff::hasValidProfessionalCredential()`).
- [x] Baja de colaborador: revoca sesiones/tokens, conserva autoría. (C12) `OffboardStaff` suspende el usuario, cierra sus sesiones y tokens, exige motivo y no borra nada; `ResolveTenant` rechaza con 401 a una cuenta suspendida aunque conserve sesión.
- [x] Alerta de credencial por vencer (usa `alerts`). `vms:credentials:check` diario: a 30 días avisa (advertencia) y vencida (crítica) a la administración y al titular, sin duplicar.

### Auditoría y seguridad (§31)
- [x] `audit_logs` automático (trait `Auditable` en Organization, Branch y User) con antes/después, motivo, IP, UA, sede y request id. La contraseña y tokens nunca se guardan; un cambio que solo toca la contraseña no genera registro.
- [x] Append-only + cadena de hash + job de verificación. 🆕 R6 (C17). Triggers de MySQL rechazan UPDATE/DELETE en `audit_logs`, `security_events` y `access_logs`; una cadena por organización (+ `platform`) con cabeza en `audit_chain_heads` que detecta recortes; `vms:audit:verify` programado cada hora y evento crítico si se rompe. Pendiente en producción: usuario de BD de la app sin UPDATE/DELETE/TRUNCATE y particionado mensual.
- [x] `access_logs` (servicio `AccessLogger` listo; lo invocan los módulos clínicos al exponer datos sensibles, desde H02/H03).
- [x] `security_events` ✔ (login correcto/fallido/bloqueado, cierre de sesión, cambios de roles y permisos, cadena rota; el correo se guarda como huella). Incluye los eventos de MFA y de recuperación de contraseña (sin secretos ni códigos).
- [x] Consulta de auditoría: API (`GET /api/v1/audit/logs` y `/audit/security-events`, filtros y paginación por cursor, permiso `audit.log.view`) y pantalla `/auditoria` con filtro por usuario.

### Catálogos (§29)
- [x] Mecanismo genérico de catálogo versionado con estado (activo/inactivo) y "no borrar si referenciado". `App\Core\Catalogs`: `catalog_items` del sistema + propios de cada clínica (el propio manda), `lock_version`, auditoría, `CatalogReferences` y regla `InCatalog`.
- [x] Semillas: especies, razas, tipos de documento PE, ubigeo INEI, unidades, vías de administración, sexos/estado reproductivo. 🆕 R15 (ubigeo: 25 departamentos; provincias y distritos con `vms:ubigeo:import` desde el CSV oficial del INEI; razas: lista inicial a validar por dirección médica)

### Frontend
- [x] Pantalla de auditoría (`/auditoria`): pestañas Cambios y Seguridad, filtros por fechas, acción/tipo y severidad, paginación por cursor, horas en la zona de la organización y nombre del usuario. Solo lectura. Incluye filtro por usuario (`GET /audit/actors`) y roles y estados en español. Los códigos de permisos se muestran tal cual (son técnicos).
- [x] Recuperación de contraseña y MFA: pantallas de acceso y `/seguridad` (ver tareas de backend arriba).
- [ ] Administración (`/administracion`, pestañas según permisos). Hecho: Catálogos (consulta para todos; con `admin.catalogs.manage` agrega especies/razas propias, renombra, activa/desactiva y elimina los propios; 409 si otra persona cambió el elemento); Sedes y áreas (con `admin.branches.manage`: áreas, recursos y horario semanal); Feriados (nacionales calculados + días no laborables propios); Personal (alta/edición, colegiatura CMVP con verificación, baja con motivo, C12); **Usuarios** (con `admin.users.manage`: alta por invitación —sin contraseña, la persona recibe un enlace para crear la suya—, roles y sedes, suspensión con motivo que cierra sesiones y borra tokens, reactivación; nadie cambia sus propios roles, sedes ni estado y la clínica conserva siempre un administrador activo) y **Roles** (con `admin.roles.manage`: permisos de cada rol agrupados por módulo; `clinic_admin` es de solo lectura; no se conceden permisos de plataforma; cambios auditados y con efecto inmediato). Errores de validación bajo cada campo y aviso de 409. **Falta:** alta y edición de las sedes mismas (sin API: hoy solo las crea `vms:onboard`), roles personalizados (crear/borrar roles), pantallas de organización y planes (la API ya existe) y vincular una persona del personal con un usuario.
- [x] Selector de sede activa persistente (por usuario en `localStorage`, se envía como `X-Branch-Id`; al cambiar se invalidan las consultas).
- [x] Menú lateral filtrado por permisos (`app/modules.ts` es la fuente única de menú y guardas de ruta) y página 403.
- [x] Dashboard según el diseño de Stitch, con datos de demostración marcados y bloques por permiso. Se reemplaza por datos reales en H02+.
- Usuarios de desarrollo (`APP_ENV=local`, clave `secreto-123`): `dev@vms.test` (admin), `vet@vms.test`, `recepcion@vms.test`, `laboratorio@vms.test`, `auditor@vms.test`.
- [x] Bandeja de tareas/alertas (`/bandeja`, campana con contador en la barra superior).

## Criterios de aceptación
- [x] C01 aislamiento entre clínicas en todos los endpoints de H01: `tests/Feature/Tenancy/EndpointIsolationTest.php` (identificadores de otra clínica → 404/422/403, listados sin datos ajenos, escrituras propias que no tocan filas ajenas, acceso de soporte acotado a su clínica y en solo lectura). Incluye un **guardián**: cada ruta de `/api/v1` debe estar en alguna tabla de la prueba o declarada exenta con su razón, así que un endpoint nuevo sin cobertura hace fallar el CI.
- [x] C12, C17, C18, C22 en verde (C12 ✔ `StaffOffboardingTest`, C17 ✔, C18 ✔ `PlansTest`, C22 ✔).
- [x] Usuario con rol en sede A no ve datos de sede B salvo permiso explícito (`admin.branches.all_access`).
- [x] Cambiar un permiso queda auditado y surte efecto sin reiniciar sesión (probado).
- [x] Ningún catálogo referenciado puede eliminarse (solo desactivarse).
