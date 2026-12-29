# Arquitectura limpia del backend (Laravel)

Monolito **modular** con capas limpias dentro de cada módulo. Objetivo: que la lógica clínica no dependa de HTTP, Eloquent "mágico" ni proveedores externos, y que cada módulo pueda probarse y razonarse solo.
Skill de apoyo: `.claude/skills/laravel-module` (genera y revisa módulos con esta estructura).


## Configuración: global (SaaS) y por clínica
Dos niveles, con una sola regla de resolución: **el valor de la clínica manda; si no lo tiene, se usa el global**.
- **Global (plataforma):** archivos `config/*.php` alimentados por `.env`. Decide la operación del SaaS: proveedor de IA (`config/ai.php`), correo, almacenamiento, límites de sesión y MFA (`config/auth.php`) y el catálogo de planes (`FeatureCatalog`). Se lee **siempre con `config()`**, nunca con `env()` (una prueba de arquitectura lo exige). Solo lo cambia quien despliega.
- **Por clínica:** columnas de `organizations` (`timezone`, `currency`, `locale`, `idle_lock_minutes`, plan y límites) y `organization_features` (módulos contratados). La clínica cambia desde Administración lo que le corresponde; el soporte cambia el plan y los módulos desde Clínicas.
- **Ejemplo:** el bloqueo por inactividad usa `auth.idle_lock_minutes` como valor inicial y cada clínica puede ajustarlo (`IdleLockPolicy`).
- **Ningún dato clínico va en la configuración global.**

## Principios
1. **Dependencias hacia adentro:** `Http → Application → Domain`. `Infrastructure` implementa interfaces del dominio. El dominio no importa nada de `Illuminate\Http`.
2. **Un caso de uso = una Action** (`ScheduleAppointment`, `CloseEncounter`). Es el único lugar donde vive la regla de negocio.
3. **Controladores delgados:** validan (FormRequest), autorizan (Policy), llaman una Action, devuelven Resource. Nada más.
4. **Módulos con fronteras:** un módulo no escribe tablas de otro. Para leer usa el `Contracts/` público del otro módulo; para reaccionar usa eventos.
5. **Pragmatismo con Eloquent:** los modelos Eloquent son la entidad de persistencia (no se duplican en "entidades puras"); pero las reglas van en Actions, Value Objects y State machines, no en controladores ni observers ocultos.
6. **Todo efecto externo pasa por cola** (notificaciones, PDFs, integraciones) usando outbox.

## Estructura

```
backend/app/
├── Core/                         # Compartido por todos los módulos (sin dominio clínico)
│   ├── Tenancy/                  # BelongsToOrganization, ResolveTenant, TenantContext
│   ├── Auth/                     # Gates base, break-glass, feature flags (R5)
│   ├── Audit/                    # Auditable, AuditLogger, cadena de hash (R6)
│   ├── States/                   # State (enum), StateMachine, StateChanged
│   ├── Concurrency/              # HasLockVersion, StaleRecord (R2)
│   ├── Records/                  # Addenda, Addendum, HasAddenda
│   ├── Reasons/                  # ReasonCode, ReasonCodes, ValidReasonCode (R15)
│   ├── Clinical/                 # LateEntry (R3, H03)
│   ├── Sequences/                # Sequences, SequenceNumber (R8)
│   ├── Tasks/                    # tasks + alerts (R7)
│   ├── ValueObjects/             # Quantity(value,unit), Weight, PeDocument, Phone(E.164), DateRange
│   ├── Http/                     # ProblemDetails, ApiController base, paginación
│   └── Support/
└── Modules/
    └── Scheduling/               # Ejemplo de módulo
        ├── Domain/
        │   ├── Enums/            # AppointmentStatus
        │   ├── States/           # AppointmentTransitions (permitidas)
        │   ├── ValueObjects/     # TimeSlot
        │   ├── Rules/            # Reglas puras: OverlapPolicy, BufferRule
        │   ├── Events/           # AppointmentConfirmed, AppointmentCancelled
        │   ├── Exceptions/       # SlotUnavailable (mapeada a 409)
        │   └── Contracts/        # Interfaces que el dominio necesita (AvailabilityRepository)
        ├── Application/
        │   ├── Actions/          # ScheduleAppointment, ConfirmAppointment, CancelAppointment
        │   ├── Data/             # DTOs de entrada/salida (spatie/laravel-data o readonly class)
        │   ├── Queries/          # Lecturas complejas: DailyAgendaQuery
        │   └── Listeners/        # Reacciones a eventos de otros módulos
        ├── Infrastructure/
        │   ├── Models/           # Eloquent: Appointment, WaitingListEntry
        │   ├── Repositories/     # Implementaciones de Contracts (solo si hay lógica de consulta real)
        │   ├── Jobs/
        │   └── Providers/        # SchedulingServiceProvider (rutas, bindings, policies, eventos)
        ├── Http/
        │   ├── Controllers/      # AppointmentController
        │   ├── Requests/         # ScheduleAppointmentRequest
        │   ├── Resources/        # AppointmentResource
        │   └── routes.php        # Prefijo /api/v1, middleware feature:scheduling
        ├── Policies/             # AppointmentPolicy
        ├── Contracts/            # API pública del módulo para otros módulos (SchedulingFacade)
        ├── Database/
        │   ├── Migrations/
        │   ├── Factories/
        │   └── Seeders/
        └── Tests/
            ├── Unit/             # Rules, ValueObjects, Transitions
            ├── Feature/          # Endpoints + permisos negativos + tenant
            └── Arch/             # Fronteras del módulo
```

## Flujo de una petición

```
HTTP → Route (auth, tenant, feature:x)
     → FormRequest (forma de los datos)
     → Controller → $this->authorize() (Policy)
     → Action::handle(DTO)
          DB::transaction {
            reglas de dominio (Rules, StateMachine, lockForUpdate)
            persistencia (Models)
            audit + evento de dominio
          }
     → Resource (JSON) | ProblemDetails (error)
Eventos → Listeners/Jobs en cola (notificaciones, PDFs, integraciones)
```

## Ejemplo de Action

```php
final class ScheduleAppointment
{
    public function __construct(
        private AvailabilityChecker $availability,
        private Sequences $sequences,
    ) {}

    public function handle(ScheduleAppointmentData $data, User $actor): Appointment
    {
        return DB::transaction(function () use ($data, $actor) {
            $patient = Patient::query()->lockForUpdate()->findOrFail($data->patientId);
            PatientIsSchedulable::assert($patient);              // R1: no fallecidos
            $this->availability->assertFree($data->slot, $data->resourceIds); // C06

            $appointment = Appointment::create([
                'code'       => $this->sequences->next('APT'),
                'patient_id' => $patient->id,
                'starts_at'  => $data->slot->start,
                'ends_at'    => $data->slot->end,
                'status'     => AppointmentStatus::Requested,
                'created_by' => $actor->id,
            ]);
            $appointment->resources()->attach($data->resourceIds);

            AppointmentScheduled::dispatch($appointment);
            return $appointment;
        });
    }
}
```

## Reglas de dependencia (verificadas con Pest Arch)

```php
arch('dominio no depende de HTTP')
    ->expect('App\Modules\*\Domain')->not->toUse(['Illuminate\Http', 'App\Modules\*\Http']);
arch('controladores no usan modelos de otros módulos')
    ->expect('App\Modules\Scheduling\Http')->not->toUse('App\Modules\Clinical\Infrastructure');
arch('actions son finales')
    ->expect('App\Modules\*\Application\Actions')->classes()->toBeFinal();
```

## Qué NO hacer
- Lógica de negocio en controladores, FormRequests, observers o mutators.
- `Model::update(['status'=>...])` sin pasar por la StateMachine.
- Llamar APIs externas dentro de la transacción o del request (usar cola).
- Repositorios "por si acaso" que solo envuelven `Model::find`. Se crean cuando hay consulta compleja o se necesita una interfaz.
- Helpers globales con lógica de dominio.
- Consultas sin scope de tenant (`withoutGlobalScopes` solo en `Core/Tenancy` y con test).

## Base de datos (MySQL 8.0, ADR-0005)
- InnoDB, `utf8mb4_0900_ai_ci`, modo estricto; conexión en UTC (`time_zone='+00:00'`).
- `dateTime('x', 6)` en UTC para todo instante (nunca `timestamp`, límite 2038); `date` para fechas clínicas sin hora; columna `*_precision` (`day|month|year`) cuando es estimada (R20).
- ULID `CHAR(26)`; índices compuestos empezando por `organization_id`.
- Restricciones en BD además de en código: FKs (compuestas `(organization_id, id)` en relaciones críticas), `CHECK (ends_at > starts_at)`, `UNIQUE (organization_id, microchip)`.
- Unicidad condicional → columna generada + UNIQUE (MySQL no tiene índices parciales).
- **Solapamientos** (agenda, camas, quirófanos): no hay restricción de exclusión; patrón obligatorio:

```php
DB::transaction(function () use ($slot, $resourceIds) {
    Resource::whereIn('id', $resourceIds)->orderBy('id')->lockForUpdate()->get(); // serializa por recurso
    $overlap = AppointmentResource::whereIn('resource_id', $resourceIds)
        ->whereHas('appointment', fn ($q) => $q->active()
            ->where('starts_at', '<', $slot->end)->where('ends_at', '>', $slot->start))
        ->exists();
    if ($overlap) throw new SlotUnavailable();   // → 409
    // ... crear cita
});
```
  `orderBy('id')` en el bloqueo evita deadlocks cuando dos transacciones toman varios recursos.
- Búsqueda: columna `search_text` normalizada + índice FULLTEXT `WITH PARSER ngram`.
- Migraciones pequeñas (MySQL no revierte DDL dentro de transacciones).

## Piezas base del Core (H01)
- **Correlativos:** `app(Sequences::class)->next('RX', $branchId)` **dentro** de la transacción del documento. Nunca se calcula un número con `max()+1`.
- **Bloqueo optimista:** la tabla lleva `$table->lockVersion()`, el modelo `HasLockVersion`, el cliente envía `lock_version` y la Action llama `saveWithVersion($request->integer('lock_version'), $request->validated())`. El 409 `stale_record` trae `current_version` y `conflicts`.
- **Estados:** el enum implementa `State`; el estado solo cambia con `StateMachine::transition()` (nunca asignando el atributo en un controlador).
- **Motivos:** todo flujo que pida un motivo usa `ValidReasonCode(ReasonCategory::...)` y `ReasonCodes::resolve()`; nada de texto libre como único motivo.
- **Adendas:** un registro cerrado no se edita: `Addenda::add($registro, $texto, $autor, $motivo)`.
- **Pruebas del Core:** usan `Tests\Support\TestDocument` (tabla que solo existe en el entorno de pruebas).


## Tareas y alertas (R7)
- `App\Core\Tasks\Tasks::open()` y `Alerts::raise()` son la única forma de crear trabajo para una persona o un rol (`Assignee::user()` / `Assignee::role()`). Con `dedupeKey` son idempotentes: un módulo puede llamarlos en cada evento sin duplicar.
- Las tareas pasan por `StateMachine` (open → in_progress → done/cancelled) con `lock_version`: si dos personas del mismo rol actúan a la vez, la segunda recibe 409.
- `Inbox` filtra por usuario, roles y sede activa (o sin sede). La API está en `/api/v1/inbox/*` con permiso `tasks.inbox.view`, que tienen todos los roles base.

## Catálogos (§29, R15)
- `catalog_items`: sin organización = del sistema (migraciones); una clínica agrega los suyos (solo en especies y razas) o renombra/desactiva uno del sistema, lo que crea su propia fila con el mismo código.
- Los registros guardan el **código**, nunca el id. Al crear un módulo que usa un catálogo, registra la columna: `app(CatalogReferences::class)->register('species', 'patients', 'species_code')`. Así nadie puede borrar un elemento en uso (409 `catalog_item_in_use`).
- Validación en Form Requests con `new InCatalog('breed', $speciesCode)`. Conversión de unidades con `Units::convert()`: nunca texto libre en dosis.
- API: `GET /api/v1/catalogs`, `GET /catalogs/{catalog}?parent=`, `GET /ubigeo?parent=` (todos los roles); alta, edición, activar/desactivar y borrado con `admin.catalogs.manage`.

## Personal y credenciales (§27, C12)
- `App\Modules\Staff`: `staff` (ficha), `staff_specialties` (códigos del catálogo `specialty`) y `credentials` (CMVP).
- Atribución profesional ≠ rol: los módulos clínicos deben exigir `Staff::hasValidProfessionalCredential()` además del permiso para prescribir, diagnosticar o firmar.
- Rutas con `{id}`: se resuelven en el controlador (`Staff::query()->whereKey($id)->firstOrFail()`), no con el enlace automático de rutas, que corre antes de que `tenant` fije la clínica y daría 404 siempre.

## Sedes: áreas, recursos y calendario (H01)
- `areas` y `resources` cuelgan de una sede con FK compuesta `(organization_id, branch_id)`. La agenda (H02) reserva contra `resources`; si `is_exclusive`, una reserva a la vez.
- `BranchCalendar` responde si una sede abre un día y en qué tramos (hora local de la clínica), restando feriados nacionales (`PeruHolidays`, calculados por año) y días no laborables propios (`holidays`). Un feriado extraordinario se registra como día propio.
- Datos de ejemplo en local: `DemoFacilitiesSeeder` (4 áreas, 7 recursos y horario lunes a sábado por sede).

## Planes y módulos contratados (R5, C18)
- Todo módulo contratable protege sus rutas con `feature:<clave>` después de `tenant` (claves en `App\Core\Features\FeatureCatalog::FEATURES`). Sin contrato: 403 `feature_not_contracted`. Desactivado: solo GET (403 `feature_read_only` al escribir). Los datos nunca se borran.
- El núcleo (agenda básica, clientes, pacientes, historia, bandeja, catálogos, personal, auditoría) no lleva `feature:`.
- Antes de crear sedes o usuarios: `app(PlanLimits::class)->assertCanAdd('branches'|'users', $organizationId)`.
- El frontend oculta lo que no está en `features` y muestra en solo lectura lo de `features_read_only`; la API lo impone igual.

## Acceso de emergencia de soporte (R6)
- `Core/Support/SupportAccess`: solo el personal de plataforma (`is_platform_admin`) con permiso `platform.support.break_glass` abre un acceso a **una clínica**, con motivo (≥15 caracteres) y vigencia limitada (60 min por defecto, máx. 120). No se acumulan dos vigentes del mismo soporte (409 `support_access_active`).
- Abrir y revocar deja entrada en `audit_logs` (`support_access.granted|revoked`, con el motivo), un evento de seguridad crítico y una **alerta crítica** a `clinic_admin` en la bandeja.
- Mientras está vigente, `ResolveTenant` fija la clínica del acceso. Los permisos `.view` se conceden en solo lectura; el resto sigue denegado. Cada petición queda en `access_logs` (`support_request`) con el motivo.
- Al vencer o revocarse, el soporte vuelve a quedar sin acceso. `/me` expone `support_access` (`organization_id`, `expires_at`) para mostrar un aviso.
- La administración de la clínica ve los accesos (`GET /support-access`) y puede revocarlos (`POST /support-access/{grant}/revoke`, `admin.organization.manage`).
- Pendiente: aviso visible en el frontend y lista en la pantalla de Seguridad.

## Usuarios y roles (H01)
- Módulo `Access`: `GET/POST /users`, `PUT /users/{user}`, `POST /users/{user}/suspend|activate`, `GET /users/options` (`admin.users.manage`) y `GET /roles`, `PUT /roles/{role}` (`admin.roles.manage`).
- El alta no define contraseña: se crea con una aleatoria inutilizable y se envía el enlace para crear la propia (`RequestPasswordReset`).
- Reglas en `AccessRules`: nadie cambia sus propios roles/sedes/estado (403 `self_change`); la clínica conserva un administrador activo (409 `last_admin`); sin sede asignada solo si algún rol ve todas las sedes. Suspender exige motivo, cierra las sesiones y borra los tokens.
- Roles: `clinic_admin` es de solo lectura (403 `role_locked`); los permisos válidos son los del catálogo, nunca los de plataforma. Los cambios los audita el listener de Spatie (`role_changed`/`permissions_changed`).

## Tiempo real (Laravel Reverb)
- `laravel/reverb` con broadcaster `reverb`; las pruebas usan `BROADCAST_CONNECTION=null`. Local: `php artisan reverb:start --host=127.0.0.1 --port=8080` (variables `REVERB_*` en `.env`; `.env.example` trae solo los nombres). Si el servidor se levantó con `artisan serve`, **reinícialo** tras cambiar `.env`: hereda las variables del arranque.
- Los canales privados autorizan en `/api/v1/broadcasting/auth` con la misma sesión de la SPA (`withBroadcasting` con `auth:sanctum`). Cada canal valida clínica, sede y permiso como la API (`AdmissionQueueChannel`); no pasa por `tenant`.
- Un evento viaja **sin datos personales** (solo ids): la pantalla vuelve a pedir la consulta a la API, que sí valida permisos. Se emite después del commit y una sola vez por admisión y transacción (`AdmissionQueueChanged::notify`).
- El tiempo real es un complemento: si Reverb no responde, la operación **no falla** (el error se reporta) y las pantallas siguen refrescándose por sondeo. `client_options` limita la espera a 2 s.
- Escalas del triaje: catálogos del sistema `triage_*` (`TriageScales` conserva los códigos y nombres por defecto); `TriageRequest` valida con `InCatalog`, así que una opción desactivada por la clínica se rechaza.
- `GET|POST broadcasting/auth` figura como ruta exenta en `EndpointIsolationTest`.

## Fusión de duplicados (`app/Modules/Merging`)
- `MergeRecords::mergeClients|mergePatients|undo` bloquea ambos registros **ordenados por id** (sin interbloqueos) y registra todo en `merge_logs` mediante `MergeRecorder` (qué filas se movieron y cuáles se descartaron por duplicadas), de modo que deshacer es exacto.
- Reglas: mismo tipo de cliente; misma especie salvo que el origen sea provisional; nunca pacientes fallecidos; 409 `both_admitted` si los dos tienen una admisión abierta; 409 `already_merged`, `survivor_merged` y `merge_already_undone`.
- El registro fusionado cambia a `merged` (no se borra) y las búsquedas lo ignoran; el cliente que sobrevive recalcula su `search_text`.
- `POST /patients/provisional` crea el paciente de emergencia; `AdmissionFlow::arrive` permite `client_id` nulo solo en ese caso.
- Las rutas están en `EndpointIsolationTest` (fusionar, deshacer, listar, provisional) y `merge_logs` en `huellaDe()`.

## Resumen de emergencia (`GET /patients/{patient}/emergency-summary`)
- `PatientEmergencySummary` arma una sola respuesta: identidad, último peso, titular principal vigente con su teléfono, alertas (`PatientAlerts`), alergias y condiciones crónicas vigentes.
- **Permisos por parte:** exige `patients.patient.view`; lo clínico (`allergies`, `conditions` y las alertas derivadas) solo se incluye con `patients.background.view`, y el teléfono con `clients.client.view`. `clinical_included` le dice a la pantalla qué faltó, para explicarlo.
- **Solo resumen:** el texto libre de la reacción o del detalle nunca se incluye (hay prueba).
- Cada consulta se anota en `access_logs` como `patient_emergency_summary`. La ruta está en `EndpointIsolationTest`.

## Mensajería saliente (`app/Core/Messaging`, H02 → H06)
- **Interfaz por canal:** `MessagingProvider` (hoy `MailProvider`, por el `Mailer` de Laravel); `MessagingManager` elige el proveedor del canal desde `config/messaging.php`. Cambiar a WhatsApp o SMS es agregar un proveedor, sin tocar a quien envía.
- **Bandeja de salida (`Outbox`):** nadie envía directo. Quien quiere avisar compone el mensaje y lo `queue()`; la clave de idempotencia evita duplicados aunque el comando corra dos veces o se reintente. `dispatchDue()` toma lo vencido con `lockForUpdate`, aplica el horario permitido (`SendWindow`, en la zona de la sede), llama al proveedor y reintenta con espera creciente hasta 3 veces.
- **Guardas antes de enviar:** cada plantilla registra una guarda (`Outbox::guard`) que se vuelve a evaluar en el momento del envío. Si la cita cambió de hora o de estado, o el paciente ya falleció, el mensaje pasa a «Cancelado» con su motivo. Así lo que se encoló ayer no sale si hoy dejó de ser cierto.
- **Quién compone:** el módulo dueño del hecho. `AppointmentReminders` (Scheduling) decide a quién, cuándo y con qué texto; el texto no lleva servicio ni motivo (R14).
- **Planificación:** `vms:reminders:run` cada 5 minutos, `withoutOverlapping` y `onOneServer`. Se apaga con `REMINDERS_ENABLED=false`.
- **Privacidad:** el destinatario se enmascara al mostrarlo (`j***@correo.com`); el cuerpo no se devuelve por la API.

## Series y horario liberado (`Scheduling`)
- **`ChangeAppointmentSeries`:** `cancelFollowing` y `rescheduleFollowing` operan sobre «esta y las siguientes» de un `series_id` (citas con `starts_at >=` la elegida, con `lockForUpdate`), dentro de una sola transacción: todo o nada. Reutilizan `TransitionAppointment` y `BookAppointment::reschedule`, así que aplican las mismas reglas (horario, feriados, solapes, bloqueos) y la cita nueva hereda `series_id`, posición y total de la anterior.
- **Orden al mover:** si las fechas se adelantan se procesan las primeras primero; si se atrasan, las últimas, para que la fecha nueva de una cita nunca choque con la vieja de otra. Un fallo se traduce a 409 `series_conflict` con la fecha y la razón.
- **Las que no se tocan:** solo se cambian las citas cuyo estado permite la transición (cancelar o reprogramar); el resto se cuenta en `untouched`. Si la cita elegida ya no se puede cambiar, 409 `invalid_transition`; si no es de una serie, 409 `not_in_series`.
- **`WaitingListMatcher`:** una sola definición de «a quién le sirve este horario» (sede, servicio, profesional, rango de fechas y franja), usada por la tarea `scheduling.waitlist` y por `GET /scheduling/appointments/{id}/freed-slot`.
- **Resolver la tarea:** `BookFromWaitingList` acepta `freed_from` (la cita cancelada); al agendar resuelve la tarea con `dedupeKey` `waitlist:{id}`. El `subject` de la tarea es la cita cancelada.

## Solicitudes de datos personales (`Privacy`)
- **`SavePrivacyRequest`:** `create` da el código por `Sequences`, calcula `due_on` con `BusinessDays` (lunes a viernes sin feriados de `PeruHolidays`) según el plazo del tipo en `config/privacy.php`, abre la tarea `privacy.request` para el rol `privacy.task_role` con `dedupeKey` `privacy:{id}` y deja `privacy.request_created` en la bitácora. `transition` usa `StateMachine`; atender o rechazar exige una resolución de al menos 10 letras y cierra la tarea.
- **Qué NO hace:** registrar o atender una solicitud no cambia, exporta ni elimina datos del cliente. Eso es R11 (H07); aquí queda la constancia y el plazo.
- **Privacidad de la privacidad:** el modelo excluye de la bitácora `detail`, `resolution` y `requester_name`; el listado y la ficha exigen `privacy.request.view` y cada ficha abierta queda en el registro de accesos.

## Historial del cliente (`Clients\ClientHistory`)
- Una lectura corta por bloque (mascotas, citas, avisos, consentimientos) en vez de un solo modelo: cada dato sigue viviendo en su módulo y aquí solo se reúne. Las citas respetan la sede de quien consulta (`BelongsToBranch`) y los avisos no devuelven el cuerpo del mensaje.
- El controlador decide qué bloques entrega según el permiso de cada módulo (`patients.patient.view`, `scheduling.appointment.view`); lo no permitido sale como `null`.
- Los consentimientos salen de `audit_logs` (alta y cambios de `operational_opt_in`, `marketing_opt_in` y `preferred_channel`) y del estado actual del cliente.

## Responsables y verificación de identidad (`Patients`)
- **`GuardianAccess::allows(paciente, cliente, alcance, día?)`:** la única regla de «¿puede esta persona hacer esto con este paciente hoy?». El titular principal puede todo; un responsable alterno solo lo que se le autorizó y mientras vige (`starts_at`/`ends_at` inclusive, comparados por fecha en la zona de la clínica, y sin `ended_at`). Quien necesite esa decisión (portal, resultados, admisión) la pide aquí y no la reimplementa.
- **`SaveGuardian` (`add`, `update`, `end`):** exige respaldo y al menos un alcance, rechaza clientes inactivos, pacientes fallecidos y al titular principal, y «terminar» corta de inmediato. La bitácora guarda cliente, alcances y fechas, **no** el texto del respaldo.
- **`RecordIdentityVerification`:** decide con `GuardianAccess`, normaliza el teléfono, calcula `phone_matches` y guarda la fila (append-only) con la negativa y su motivo. Registrar una verificación y consultar el historial tienen permisos distintos.

## Bloqueos de recursos (`Scheduling\ResourceBlock`)
- **Quién los respeta:** `Availability` los resta de las horas libres del recurso elegido y `BookAppointment::assertFree` rechaza la reserva con 409 `resource_blocked` y el motivo. Reprogramar y las series pasan por la misma regla.
- **Sin cancelar citas:** `SaveResourceBlock::create` emite `ResourceBlocked`; `FlagAppointmentsOfBlockedResource` cuenta las citas vivas del recurso en ese tramo y, si hay, abre una tarea `scheduling.reassign` («Reubicar N citas de …») sin repetirla (`dedupeKey` por bloqueo). Es el mismo patrón que las ausencias del personal.
- **Quitar, no borrar:** pasa a `cancelled` con `saveWithVersion` (409 `stale_record`); quitar uno ya quitado responde 409 `invalid_state`.

## Consulta clínica (`app/Modules/Clinical`)
- **Estructura:** `Domain` (`EncounterStatus`, `EncounterKind`, `EncounterForm` con los ítems del examen), `Models`, `Application` (`EncounterFlow`, `ClosingRules`), `Http` (controlador, solicitudes, `EncounterResource`).
- **`EncounterFlow`** concentra los casos de uso: `open` (desde admisión o paciente; idempotente por admisión; mueve la admisión a «En atención»), `save` (borrador con `saveWithVersion`; también el autoguardado), `markAllNormal` (gesto explícito), `close` y `addAddendum`.
- **`ClosingRules::missing()`** devuelve frases listas para mostrar. Las reglas viven en código y se amplían ahí; la pantalla las muestra tal cual.
- **Autor:** `currentStaff()` exige una ficha de personal activa vinculada al usuario (422 `staff_required`).
- **Formulario descrito por la API:** `GET /clinical/encounter-form` entrega los ítems y sus textos; la pantalla no los repite.
- **Prueba de aislamiento:** el administrador no tiene acceso clínico (siempre 403), así que `EndpointIsolationTest` solo lista las rutas; el aislamiento real se prueba con veterinarios de dos clínicas en `tests/Feature/Clinical/EncountersTest.php`.

### Diagnósticos y signos vitales de la consulta
- `DiagnosisFlow` agrega, cambia y quita diagnósticos del borrador, valida que el diagnóstico esté activo y aplique a la especie, y abre o cierra los problemas del paciente. Confirmar exige `clinical.diagnosis.validate` (403 `diagnosis_validation_required`).
- `EncounterFlow::recordVitals` guarda los signos vitales con `encounter_id` y, si hay peso, también en `patient_weights`. `EncounterResource` devuelve `diagnoses` y `vitals` (los de la consulta más los del triaje de su admisión).
- `DefaultDiagnoses` siembra el catálogo (`OnboardOrganization` y una migración para las clínicas existentes).
- Rutas bajo `/api/v1/clinical`: `diagnoses` (lista, alta, edición), `diagnosis-options`, `encounters/{id}/diagnoses`, `encounters/{id}/vitals`, `patients/{id}/problems` y `problems/{id}/resolve|reopen`.

### Recetas (módulo `Pharmacy`)
- `PrescriptionFlow` concentra las reglas: `createDraft`/`updateDraft`/`discardDraft`, `issue`, `revise`, `void` y `warnings`. Emitir corre en una transacción con la receta bloqueada: valida la credencial del profesional (`Credential::isValid`), retoma el peso, recalcula las dosis por kilo con `Dosage`, cruza con las alergias y asigna el correlativo con `Sequences` solo si es una receta nueva (una versión conserva el número).
- El cruce usa `active_ingredient_key` contra `patient_allergies.substance_key` (solo categoría medicamento y estado activo): coincidencia exacta o parcial desde 4 caracteres. El choque devuelve `ApiProblem` 422 `allergy_block` con `extensions.conflicts`.
- `Dosage` define las unidades permitidas (por kilo y absolutas) con los códigos del catálogo `unit`; las vías son las de `administration_route`. `DefaultMedications` siembra el catálogo (`OnboardOrganization` y una migración para las clínicas existentes).
- Rutas bajo `/api/v1/pharmacy`: `medications`, `dosage-options`, `prescriptions` (lista por paciente, detalle, alta, edición, descarte) y `prescriptions/{id}/issue|revise|void`. Las lecturas exigen `clinical.encounter.view`.
- `config/pharmacy.php`: `stale_weight_days` (30).

### Entregas y tomas (C04)
- `TreatmentFlow` registra `dispense` y `administer` solo sobre recetas emitidas (`prescription_not_active` si no), valida que la línea sea de esa receta, pone la hora del servidor a las entregas y acepta una hora real no futura (margen de 5 minutos) en las tomas. `void` anula una toma con motivo sin borrarla. `history` devuelve entregas y tomas con el nombre de quien las registró.
- La advertencia `dose_above_prescribed` se calcula contra `prescription_items.calculation` cuando la unidad coincide, con tolerancia del 10 %; no bloquea.
- Rutas bajo `/api/v1/pharmacy`: `prescriptions/{id}/treatment`, `prescriptions/{id}/dispensations`, `prescriptions/{id}/administrations` y `administrations/{id}/void`.
- Las claves foráneas compuestas llevan nombre explícito (`meddisp_*_fk`, `medadm_*_fk`): el nombre automático supera los 64 caracteres de MySQL.

### Historia clínica del paciente
- `PatientHistoryController` (`GET /api/v1/clinical/patients/{id}/history`) devuelve resumen (paciente, últimos signos vitales, 30 pesajes) y la línea de tiempo de consultas con filtros `kind`, `status`, `from`, `to` y `diagnosis`. Las fechas se interpretan con la hora de la clínica (`ClinicTime`). Registra la consulta en `access_logs` como `patient_history`.
- `POST /api/v1/clinical/patients/{id}/history/export` (`records.record.export`) exige `reason`, devuelve las consultas cerradas con todo su detalle (sin notas restringidas) y registra `access_logs` con `action=export` y el motivo. Sin consultas cerradas responde 422 `nothing_to_export` y no deja constancia. La respuesta incluye `staff_options` para el filtro por profesional (`staff_id`).
