# Arquitectura del frontend (React) — features + diseño atómico

Dos ejes combinados:
- **Por funcionalidad (feature-sliced):** el código de negocio se agrupa por módulo (`patients`, `scheduling`, `clinical`...), espejo de los módulos del backend.
- **Diseño atómico** para la UI reutilizable: átomos → moléculas → organismos → plantillas → páginas.

Skill de apoyo: `.claude/skills/react-feature` (genera y revisa features y componentes con esta estructura).

## Estructura

```
frontend/src/
├── app/                      # Arranque: providers, router, QueryClient, i18n, theme, error boundary
│   ├── providers/
│   ├── router/               # rutas por feature, guardas por permiso/feature flag
│   └── main.tsx
├── shared/                   # Sin conocimiento del dominio veterinario
│   ├── ui/                   # DISEÑO ATÓMICO (design system)
│   │   ├── atoms/            # Button, Input, Label, Badge, Icon, Spinner, Avatar
│   │   ├── molecules/        # FormField, SearchBox, DateRangePicker, QuantityInput, StatusBadge
│   │   ├── organisms/        # DataTable, Modal, Drawer, Timeline, CalendarGrid, ConfirmDialog
│   │   └── templates/        # AppShell, ListDetailLayout, WizardLayout, PrintLayout
│   ├── api/                  # cliente HTTP, tipos generados de OpenAPI, manejo ProblemDetails
│   ├── lib/                  # fechas/zona horaria, unidades, formateadores, validadores (DNI, RUC)
│   ├── hooks/                # useDebounce, useHotkeys, useIdleLock (R13)
│   └── auth/                 # sesión, usePermission, useFeature, <Can>
├── entities/                 # Modelos de dominio reutilizables entre features
│   ├── patient/              # PatientCard, PatientAlertsBanner, usePatient, tipos
│   ├── client/
│   └── staff/
├── features/                 # Un caso de uso de UI por carpeta
│   ├── scheduling/
│   │   ├── api/              # queries y mutations (TanStack Query): useAppointments, useScheduleAppointment
│   │   ├── model/            # esquemas Zod, mapeos, lógica de UI pura (estados permitidos)
│   │   ├── components/       # organismos propios: AppointmentForm, AvailabilityGrid
│   │   ├── pages/            # páginas enrutables: AgendaPage, AppointmentDetailPage
│   │   ├── routes.tsx
│   │   └── index.ts          # API pública de la feature (lo único importable desde fuera)
│   ├── clinical/
│   ├── admission/
│   └── ...
└── test/                     # utilidades de test, MSW handlers
```

## Niveles atómicos: qué va en cada uno

| Nivel | Definición | Ejemplo VMS | Puede usar |
|---|---|---|---|
| Átomo | Elemento indivisible, sin lógica de negocio | `Button`, `Input`, `Badge` | nada del proyecto |
| Molécula | Combinación pequeña con una responsabilidad | `FormField` (label+input+error), `QuantityInput` (valor+unidad) | átomos |
| Organismo | Bloque de UI completo y genérico | `DataTable`, `Timeline`, `CalendarGrid` | átomos, moléculas |
| Template | Estructura de página sin datos | `ListDetailLayout`, `PrintLayout` | todo `shared/ui` |
| Página | Template + datos reales de una feature | `AgendaPage` (en `features/*/pages`) | todo |

Organismos **de dominio** (p. ej. `PatientAlertsBanner`, `PrescriptionForm`) viven en `entities/` o `features/`, no en `shared/ui`.

## Reglas de dependencia

```
app → features → entities → shared
```
- `shared` no importa de `entities`/`features`.
- Una feature no importa archivos internos de otra; solo su `index.ts`.
- Se verifican con `eslint-plugin-boundaries` en CI.

## Datos y estado
- **Estado de servidor:** solo TanStack Query (nada de duplicarlo en Redux/Zustand). Claves: `['patients', id]`, `['appointments', {branchId, date}]`.
- **Estado de UI local:** `useState`/`useReducer`; Zustand solo para estado global de UI (sede activa, preferencias).
- **Formularios:** React Hook Form + Zod; los esquemas Zod reflejan las reglas del backend, pero el backend es la verdad (errores 422 se mapean a campos).
- **Tiempo real:** eventos Reverb invalidan queries, no editan la caché a mano.
- **Conflictos (409, R2):** mostrar diff y permitir recargar; nunca reintentar sobrescribiendo.

## Permisos en la UI
`<Can permission="prescription.issue">` y `useFeature('laboratory')` solo **ocultan**; la API decide. Ninguna regla de permiso se calcula en el cliente.

## Ejemplo de feature

```tsx
// features/scheduling/api/useScheduleAppointment.ts
export function useScheduleAppointment() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (input: ScheduleInput) =>
      api.post('/appointments', input, { headers: { 'Idempotency-Key': crypto.randomUUID() } }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['appointments'] }),
  });
}

// features/scheduling/pages/AgendaPage.tsx
export function AgendaPage() {
  const { data, isLoading } = useAppointments(useAgendaFilters());
  return (
    <ListDetailLayout
      header={<AgendaToolbar />}
      list={<CalendarGrid events={data ?? []} loading={isLoading} />}
    />
  );
}
```

## Calidad
- TypeScript `strict`, sin `any` (regla ESLint).
- Accesibilidad AA en átomos (foco, `aria-*`, contraste): si el átomo es accesible, todo lo es.
- Storybook para `shared/ui` (catálogo vivo del design system).
- Tests: átomos/moléculas con Testing Library; features con MSW; flujos con Playwright.
- Fechas siempre a través de `shared/lib/datetime` (zona horaria de la organización).

## Sistema de diseño (tokens)
Los colores, tipografías, escala de texto, radios y espaciados se definen **una sola vez** en `src/index.css`: variables `--vms-*` en `:root` (claro) y `.dark` (oscuro), expuestas a Tailwind v4 con `@theme inline`. Los componentes los usan por nombre: `bg-primary`, `text-on-surface`, `border-outline-variant`, `bg-error-container`, `text-headline-lg`, `p-gutter-lg`... Nunca hexadecimales ni colores de Tailwind sueltos (`teal-700`, `slate-600`). Fuente del diseño: exportación de Stitch (paleta completa claro y oscuro).
- **Paleta (Material 3, "VMS Veterinaria"):** primary `#005E53`, primary-container `#00796B`, secondary `#44655E`, tertiary `#843F29`, surface/background `#F6FAF8`, on-surface `#181D1B`, error `#BA1A1A`, outline `#6E7A76`, outline-variant `#BDC9C5`. El tema oscuro ya tiene todos sus tokens (`.dark`); falta el interruptor en la interfaz.
- **Tipografías (autoalojadas con `@fontsource`, sin pedir nada a Google):** `font-display`/`font-headline` = Alatsi (solo peso 400, sin negrita), `font-title`/`font-body`/`font-label` = Instrument Sans (400/500/600), `font-mono` = Red Hat Mono (códigos y cantidades).
- **Iconos:** Material Symbols Outlined, subconjunto autoalojado (`src/assets/fonts/material-symbols-outlined.woff2`). Se usan con `<Icon name="..." />`; para un icono nuevo hay que regenerar el subconjunto.
- **Escala y medidas:** texto `display-lg`, `headline-lg/md`, `title-lg/md`, `body-lg/md`, `label-lg/md/sm`, `mono-md`; radios `sm` 6, `base` 8, `md` 12, `lg` 16, `xl` 24; espaciados `gutter-xs…xl`. Controles de al menos 44 px de alto.
- **Pendiente:** interruptor de tema oscuro, logo definitivo y fotografía original del panel de marca (hoy `login-hero.jpg` es un recorte provisional), y un token de "advertencia" propio (hoy se usa tertiary).
- **A11y a revisar:** el borde de los campos usa `outline-variant` (contraste bajo, según el diseño) y `on-secondary-container` sobre `secondary-container` tiene poco contraste; validar con la dirección de diseño.
## Menú, sede activa y permisos (H01)
- `src/app/modules.ts` es la **fuente única** de módulos: de ahí salen el menú lateral y las rutas protegidas (`RequirePermission`). Agregar un módulo es agregar una entrada.
- Los permisos vienen de `/auth/me` y se consultan con `can` / `canAny` / `usePermissions` (`shared/auth`). El frontend solo oculta; la API es quien decide.
- La sede activa vive en `shared/branch` (por usuario en `localStorage`) y el cliente HTTP la envía en `X-Branch-Id` salvo en `/auth/*`. Cambiarla invalida las consultas, excepto la sesión.
- Idioma: `index.html` usa `lang="es-PE"`.

## Desplegables (`Select`)
- `shared/ui/molecules/Select.tsx` reemplaza al `<select>` nativo, cuyo menú no se puede estilizar. Sigue el patrón *combobox* de solo selección: botón con `role="combobox"` y lista `role="listbox"`.
- Teclado: flechas, Inicio/Fin, Enter o Espacio para elegir, Escape para cerrar y letras para saltar a una opción. Se cierra al hacer clic fuera o con Tab.
- Variante `tone="on-primary"` para fondos de marca (barra lateral). Lo usan `BranchSelect` y los filtros de Auditoría.
- En pruebas se opera con `getByRole('combobox', { name })` y luego `getByRole('option', { name })`; `selectOptions` ya no aplica. `QuantityInput` conserva un `<select>` nativo para la unidad.

## Acceso, recuperación y MFA
- `features/auth`: login en dos pasos (`LoginPage` alterna entre `LoginForm` y `MfaChallengeForm` cuando el servidor responde 202 `mfa_required`), `ForgotPasswordPage` y `ResetPasswordPage`. Las cuatro comparten `AuthCard` (panel de marca + tarjeta).
- `postLogin` devuelve `{ status: 'authenticated' | 'mfa_required' }`: la sesión solo se guarda al autenticarse; el segundo paso (`postMfaChallenge`) la deja iniciada.
- `features/security` (`/seguridad`, sin permiso especial: es la cuenta propia): alta en tres pasos (contraseña, QR con clave manual, código), desactivar y regenerar códigos pidiendo contraseña y código. Los códigos de recuperación viven solo en el estado de la página: no se avanza sin confirmar que se guardaron.
- El QR se genera en el navegador (`qrcode`, SVG): el secreto no sale a ningún servicio externo.
- `AppShell` redirige a `/seguridad` cuando `mfa.enrollment_required` es verdadero (solo ocurre con `AUTH_MFA_ENFORCED=true` en el backend).
- Pruebas: `src/test/server.ts` simula la API por ruta (`mockRoutes`). Los E2E de `e2e/account.spec.ts` usan Mailpit (:8025) y generan códigos TOTP reales; terminan con las cuentas de desarrollo como estaban.

## Sesiones activas, PIN y bloqueo de pantalla (H01)
- **El bloqueo vive en el servidor** y viaja en `/auth/me` (`security.locked`). La interfaz lo guarda en la misma consulta de la sesión (`shared/auth/lock.ts`), no en otro estado, para que las pantallas ya suscritas reaccionen.
- **423 `session_locked`:** el cliente HTTP (`shared/api/client.ts`) lo detecta y avisa por `sessionLockSignal`; `AppShell` cubre toda la aplicación con `LockScreen` y no renderiza nada detrás.
- **Temporizador de inactividad** (`app/layout/useIdleLock.ts`): bloquea al cumplirse `security.idle_lock_minutes` sin actividad y, cuando hay actividad, avisa al servidor como mucho una vez por tercio del plazo (`pingSession`) para que no bloquee a quien escribe sin hacer peticiones. Es comodidad; la seguridad la aplica el servidor.
- **`/seguridad`** reúne MFA, sesiones activas y PIN. Las operaciones sensibles piden la contraseña (`PasswordConfirmForm`).


## Bandeja de trabajo (H01)
- `features/inbox`: página `/bandeja` (alertas + tareas pendientes/cerradas) y `InboxBell`, la campana de la barra superior, que consulta `/inbox/summary` cada minuto.
- Cada acción envía el `lock_version` visto; ante un 409 se avisa y se recarga la lista. Cancelar exige motivo.

## Administración (H01)
- `features/admin`: `AdminPage` muestra solo las pestañas que el usuario puede ver (Catálogos, Sedes y áreas, Personal); cada panel es un componente propio y las llamadas a la API viven en `api.ts` (TanStack Query).
- Catálogos: las ediciones envían `lock_version`; un 409 se muestra como "otra persona cambió este elemento" y la lista se recarga. Los elementos del sistema no se eliminan y los catálogos no ampliables no ofrecen "Agregar".
- El frontend solo refleja permisos; la API valida cada operación.
- Formularios de sedes: `FacilityForms` (área y recurso) y `HoursEditor` (horario semanal). Los errores 422 se muestran bajo el campo (`errors.ts`), y quien administra pide también los registros inactivos (`include_inactive=1`) para poder reactivarlos.
- Personal: `StaffPanel` (listado Activos/Dados de baja), `StaffForm`, y `StaffDetail` (colegiatura con verificación y baja con motivo). Feriados: `HolidaysPanel` con selector de año; los nacionales no se pueden quitar.
- Personal ↔ usuario: `StaffForm` ofrece «Acceso al sistema» (cuentas activas sin ficha, de `useLinkableUsers`, solo con `staff.staff.manage`); al editar siempre envía `user_id` para poder desvincular (`null`), y al dar de alta solo si se eligió.
- Acceso de soporte (R6): `app/layout/SupportBanner` (franja bajo la barra superior; usa `useSupportGrants` de `features/admin`, que `index.ts` expone para la capa `app`), `SupportAccessList` (Mi clínica → Seguridad) y `features/platform/components/SupportAccessOpener` (abrir un acceso). La franja de la administración consulta `/support-access` cada minuto solo con `admin.organization.manage`.
- Sedes: `BranchListPanel` («Mis sedes») con `BranchForm`; el código interno se genera del nombre y el botón «Nueva sede» se deshabilita al llegar al límite del plan (el servidor también lo rechaza). Cambiar una sede refresca el selector de sede (sesión) y el uso del plan.
- Mi clínica: `ClinicPanels` (Datos, Seguridad, Plan). El plan solo se consulta: cambiarlo es de la plataforma (`features/platform`: `PlatformPage` lista las clínicas y `ClinicPlanEditor` cambia plan y módulos pidiendo confirmación). Una feature no importa de otra, por eso las llamadas de plataforma viven en `features/platform/api.ts` y no en `features/admin`.
- Usuarios y roles: `UsersPanel`/`UserForm` (quien se edita a sí mismo solo cambia su nombre) y `RolesPanel` (permisos agrupados por módulo con `permissionLabels.ts`; el rol de administración es de solo lectura; los perfiles propios se crean con «Nuevo perfil», se renombran y se eliminan —con confirmación y bloqueado mientras alguien lo tenga—; las acciones de un perfil van fuera del `<form>` de permisos para no anidar formularios).

## Diseño para personas no técnicas (Administración)
Las pantallas de administración las usa personal de clínica sin formación técnica; si son complejas, no se usan. Reglas que se aplican en todo el frontend:
- **Una cosa por pantalla.** Administración tiene 3 secciones (Mi clínica, Equipo, Catálogos) con subpestañas (`Tabs`, variante `pill`) que muestran una vista a la vez; el estado de cada subpestaña se recuerda al cambiar de sección. Nunca más de ~4 subpestañas.
- **Nadie escribe códigos internos.** Los códigos de áreas, recursos y elementos de catálogo se generan del nombre (`features/admin/codes.ts`); si chocan, el error aparece bajo «Nombre» con un texto entendible.
- **Jerarquía de botones** (`Button`): `primary` = la acción principal de la zona (una); `secondary` = alternativa con borde (Cancelar); `ghost` y `danger-ghost` (con `size="sm"`) = acciones dentro de filas y tarjetas (Editar, Suspender), solo texto y alineadas a la derecha; `danger` relleno solo para confirmar algo destructivo. En un formulario, Cancelar a la izquierda y la acción principal a la derecha.
- **Formularios alineados:** rejilla con `items-start` (la pista de un campo no desalinea a los vecinos) y el botón de acción a la derecha; los campos cortos (horas, fechas, capacidad) no ocupan todo el ancho. `cn` no resuelve conflictos de Tailwind: para forzar un ancho sobre `Input` usa el modificador `!` al final (`w-28!`).
- **Interruptor en lugar de «Quitar todo»:** `Switch` para abrir o cerrar un día; «Copiar el lunes a martes–viernes» ahorra el trabajo repetitivo.
- **Lenguaje de la clínica,** no del sistema: «Verificación en 2 pasos» (no «MFA»), «Catálogos» con una frase que explica qué son, descripciones bajo cada título.
- **Altas largas en pasos** (`StepForm`, organismo): un paso a la vez, indicador de progreso (`Steps`), «Siguiente» deshabilitado mientras el paso esté incompleto, Enter avanza, solo el último envía y muestra un resumen en lenguaje natural; si el servidor rechaza un dato de un paso anterior (422), el formulario vuelve a ese paso. Se usa en el alta de usuarios (Persona → Rol → Sedes) y de personal (Persona → Puesto). **Editar** sigue siendo una sola página: nadie cambia un dato dando tres pasos.
- **Elegir entre pocas opciones que merecen explicación** → `ChoiceCard` (tarjeta con título y una frase; el nombre accesible es solo el título). Los roles se muestran siempre con su descripción (`roleDescription`).
- **Permisos por nivel, no por casilla:** en Roles se elige un perfil y, por módulo, `Sin acceso · Solo ver · Acceso completo` (`SegmentedControl`); «Personalizado» aparece si la combinación no es ninguna de las tres, y el detalle por permiso queda a un clic. Una opción que no aplica (un módulo sin permisos de consulta no tiene «Solo ver») se muestra deshabilitada para que las columnas no se muevan. «Sin acceso» usa un tono neutro: seleccionado no debe parecer algo concedido.

## Clientes (H02)
- `features/clients`: `ClientsPage` (búsqueda con espera de 300 ms + filtro Activos/Inactivos + tabla paginada), `ClientForm` (alta en 3 pasos, edición en una página), `ClientDetail` y `DuplicateNotice`.
- **Duplicados:** mientras se escribe, `useDuplicateCheck` muestra «Ya hay clientes parecidos». Si el servidor responde 409 `possible_duplicates`, el aviso se muestra en el último paso con «Es otro cliente, crear de todos modos», que reenvía con `acknowledge_duplicates`.
- **Catálogos compartidos:** `shared/catalogs` (`useCatalog`, `useUbigeoDepartments`) existe para que ninguna feature importe a otra; todo lo que usan dos features va en `shared/`.
- **Errores:** `ApiError.extensions` conserva el cuerpo completo del problema (p. ej. `candidates`).

## Pacientes (H02)
- `features/patients`: `PatientsPage` (búsqueda por nombre, código, microchip o titular + filtro Activos/Fallecidos/Inactivos/Todos), `PatientForm` (alta en 3 pasos: paciente → nacimiento e identificación → titular; edición en una página), `OwnerPicker` (busca clientes y asigna permisos por titular), `PatientDetail` (ficha, peso y fallecimiento).
- **Nacimiento parcial (R20):** el campo cambia según la precisión elegida (fecha exacta, mes, año o «No se sabe»); la edad la calcula el servidor en la zona de la clínica.
- **Fallecimiento:** `DeathPanel` registra el fallecimiento (solo con `patients.patient.update`) y muestra «Revertir» únicamente con `patients.patient.reverse_death`. Un paciente fallecido no se edita ni recibe pesos.
- **Búsqueda de clientes desde otra feature:** `shared/clients` (`useClientLookup`), porque una feature no puede importar a otra.
- **Titular nuevo en el mismo flujo:** si la búsqueda no encuentra al cliente, `OwnerPicker` ofrece «Registrar al titular ahora» (`QuickClientForm`, con `useQuickClient` en `shared/clients`). Si el servidor responde 409 `possible_duplicates`, se ofrece «Usar a …» o «Es otra persona, crear de todos modos». El paciente en curso no se pierde.

## Ventanas modales (formularios y fichas)
- `shared/ui` → organismo `Modal`: diálogo accesible (`role="dialog"`, `aria-modal`), enfoca el primer control, mantiene el foco dentro con Tab, se cierra con Escape, bloquea el desplazamiento de la página y devuelve el foco a quien la abrió. **Pulsar fuera no la cierra**, para no perder lo escrito.
- **Regla:** el alta y la edición de un registro y su ficha se abren en un `Modal`; la lista nunca comparte pantalla con un formulario. Clientes, Pacientes y Administración (personal, usuarios, sedes, áreas y recursos, servicios, bloqueos, feriados y perfiles) ya lo hacen. Se quedan en línea, a propósito, los formularios de una sola fila dentro de una ficha (agregar un ítem a un catálogo, horarios y ausencias del personal), porque abrir una ventana para un campo es más molesto que útil.
- **Documento por tipo (Clientes):** persona y empresa conservan cada uno su documento al alternar; el tipo de documento de una empresa es siempre RUC.

## Buscador global (barra superior)

- Vive en `features/search` y se monta en `Topbar`. Consulta los mismos endpoints de listado de Clientes y Pacientes (`per_page=5`), sin importar código de otras features.
- Solo busca en lo que la persona puede ver (`clients.client.view`, `patients.patient.view`); sin ninguno de los dos permisos no aparece.
- Cada resultado lleva a `/clientes?ficha=ID` o `/pacientes?ficha=ID`. Las páginas leen `?ficha` y abren la ficha en su modal; al cerrarla limpian el parámetro.
- Cuando existan historias clínicas y citas se agregan como un grupo más del mismo desplegable.

## Antecedentes y alergias (Pacientes)

- Son información clínica: la pestaña «Antecedentes y alergias» de la ficha solo existe con `patients.background.view`; registrar exige `.manage` y confirmar `.confirm`. Las acciones y el interruptor «Ya lo verifiqué» se muestran solo a quien puede usarlos.
- Las alergias van primero. Las vigentes se avisan también en el **Resumen** de la ficha (Alert de error) para que no se pasen por alto.
- Nada se borra: «Marcar resuelto», «Reactivar» y «Fue un error» (con motivo). Lo resuelto y lo corregido se oculta hasta pedirlo («Ver resueltos y corregidos»).
- El formulario va dentro de la propia sección (no abre otra ventana encima de la ficha).
- Átomo nuevo `Textarea` para textos largos.

## Solicitudes de datos personales

- Feature `privacy`, ruta `/privacidad` (menú «Datos personales», permiso `privacy.request.view`). La lista se filtra por abiertas, cerradas o todas; `?cliente=ID` muestra solo las de un cliente y `?solicitud=ID` abre una directamente (lo usa la tarea de la bandeja y el historial del cliente).
- `deadline()` traduce `days_left` a texto y tono (quedan N días hábiles, vence hoy, vencida hace N). El servidor calcula los días hábiles; el frontend no los recalcula.

## Historial del cliente

- La ficha del cliente tiene las pestañas «Datos» e «Historial». `ClientHistoryPanel` pinta lo que llega del servidor; un bloque `null` no se muestra. Las mascotas enlazan a `/pacientes?ficha=ID` con `Link`, sin importar la feature de Pacientes.

## Responsables y verificación de identidad

- La pestaña «Responsables» de la ficha tiene dos paneles: `GuardiansPanel` (alta, edición, término y renovación) y `VerificationPanel` (comprobar y registrar). Los dos viven en `features/patients`; el servidor decide si alguien está autorizado y el frontend solo muestra el resultado, con un aviso aparte cuando el teléfono no coincide.
- Quien necesita elegir a una persona usa `useClientLookup` de `shared/clients`, sin importar la feature de Clientes.

## Alertas del paciente

- El componente es **compartido** (`shared/patients`: `PatientAlertList`, `AlertLevelBadge`, `usePatientAlerts`) para que agenda, admisión, consulta y hospitalización lo usen sin importar la feature de Pacientes. `banner` para fichas y admisión; `chips` para agenda y listas.
- El servidor ya filtra lo clínico según el permiso: el frontend solo pinta lo que recibe y no decide qué ve cada rol.
- Las manuales se administran en la pestaña «Alertas» de la ficha («Avisos del equipo»); las de alergia y condición crónica se muestran como «Alertas automáticas» y se cambian en «Antecedentes y alergias».
- Toda mutación que cambia alergias, antecedentes crónicos o avisos invalida la caché de alertas y del listado, para que la marca no quede desactualizada.

## Series y horario liberado (Agenda)
- **Alcance del cambio:** `SeriesScope` (molécula local) muestra «Solo esta cita» / «Esta y las N siguientes» en Cancelar y Reprogramar solo si hay citas después en la serie (`followingCount` en `series.ts`). La mutación depende del alcance (`cancelSeries`/`rescheduleSeries`), y el botón cambia a «Cancelar la serie» / «Reprogramar la serie».
- **Cierre del detalle:** igual que el resto, con `closeAfter(mutateAsync(...))`: el detalle se vuelve a montar al refrescarse la cita y un `onSuccess` por llamada se perdería.
- **Horario liberado:** `FreedSlotPanel` se abre con `?horario=ID` (se limpia el enlace; sin `scheduling.appointment.manage` no se abre). La bandeja solo enlaza (`/agenda?horario=ID`), sin importar la feature de agenda.

## Admisión y triaje

- La cola (`/admision`) son cuatro columnas (en espera, en triaje, en atención, finalizadas) con tarjetas ordenadas por el servidor; se refresca por **Reverb** (`shared/realtime`: `useRealtimeEvent` escucha el canal privado de la sede y solo invalida la consulta; nunca edita la caché) y, como respaldo, por sondeo cada 15 s (60 s con la conexión viva). La conexión es opcional: sin `VITE_REVERB_APP_KEY` (ver `.env.example`) no se abre y todo sigue funcionando. La sede activa sale de `useActiveBranch()`, no de `session.active_branch_id`.
- Recepción registra la llegada con un clic desde las citas de hoy o buscando al paciente; el frontend no decide quién puede qué: los botones salen de `allowed_next` y de los permisos `admission.admission.manage` / `admission.triage.perform`.
- Lo clínico (signos vitales, hoja de triaje, banderas) solo llega del servidor a quien hace triaje; la pantalla nunca lo pide aparte.
- El ticket térmico (`features/admission/ticket.ts`) es HTML propio con texto escapado y `@page 80mm`; no incluye prioridad ni datos clínicos.
- Las opciones y nombres del triaje vienen de `/admission/scales` (catálogos de la clínica); un código ya desactivado se muestra con `labels`, no como código crudo.
- Una vista que cambia el `lock_version` tras guardar no debe remontarse con él en la `key`: se pierden los `onSuccess` de la mutación (la hoja de triaje se quedaba abierta). La `key` es solo el id.

## Agenda

- La agenda trabaja en **hora local de la clínica** con fechas `YYYY-MM-DD` y horas `HH:mm` como texto (`features/scheduling/dates.ts`): nunca se convierte entre zonas en el navegador; el servidor guarda UTC.
- Nadie escribe una hora a mano: se elige una de las **horas libres** que calcula el servidor (`/scheduling/availability`). Si otra persona ocupa ese turno mientras tanto, el servidor responde 409 con la explicación y la pantalla vuelve a pedir las horas libres.
- Cancelar, marcar inasistencia y reprogramar piden siempre su **motivo de lista** (`useReasons`); «Otro motivo» exige el detalle.
- Los botones de estado salen de `allowed_next` que envía el servidor: el frontend no conoce las reglas de transición.
- El horario del personal (`StaffSchedulePanel`, dentro del detalle de la persona) reutiliza `HoursEditor` por sede; ausencias y guardias son listas con su formulario, y cancelar no borra. La disponibilidad la calcula el servidor: la agenda no cruza horarios en el navegador.
- La búsqueda de pacientes para otras pantallas es `usePatientLookup` en `shared/patients` (una feature no importa a otra).
- La fusión de duplicados vive en `shared/merge` (`MergeDialog` en dos pasos —elegir al otro registro y confirmar cuál se conserva con su motivo—, `MergeHistory` con «Deshacer» confirmado y `useMergeMutations`), porque la usan Clientes y Pacientes y una feature no importa a otra. Cada pantalla le pasa su propia búsqueda (`useSearch`) y abre el diálogo en un `Modal`.
- La llegada tiene un tercer tipo, **Emergencia sin dueño** (solo con `patients.patient.create`): crea el paciente provisional (`useProvisionalPatient`, dentro de `features/admission`) y lo admite como emergencia. La cola muestra «Sin titular identificado» cuando no hay titular.
- **Impresión:** `shared/print` (`printHtml`, `escapeHtml`) imprime un documento HTML en un iframe oculto; la usan el ticket de admisión (80 mm) y la etiqueta del paciente (60 × 40 mm, `features/patients/label.ts`). Una etiqueta nunca lleva titular ni datos clínicos, porque se pega en lugares visibles.
- **QR:** `QrCode` está en `shared/ui` (se genera en el navegador, sin servicios externos) y lo usan la configuración de la verificación en dos pasos y, para imprimir, la etiqueta. El QR de la etiqueta solo codifica `/pacientes?ficha=ID`: quien lo escanee debe iniciar sesión.
- **Resumen de emergencia:** pestaña «Emergencia» de la ficha (`EmergencySummary`). Muestra lo que el servidor devolvió y, si `clinical_included` es falso, explica que lo clínico exige acceso a la información clínica.
- **Bloqueos de recursos:** `BlocksPanel` (Administración → Agenda → Bloqueos, con `scheduling.resource_block.manage`) lee `GET /scheduling/resource-blocks` (con `?history=1` incluye los quitados) y los recursos de la sede activa de `GET /scheduling/resources`. El alta se abre en un `Modal`; quitar es directo porque se puede volver a crear. Tras cambiar invalida también la agenda, que usa los bloqueos para sus horas libres.
- **Servicios de la agenda:** `ServicesPanel` (Administración → Agenda → Servicios, con `scheduling.service.manage`) lee `GET /scheduling/services?all=1` y reutiliza `FormShell`. Tras guardar invalida también las consultas de la agenda para que ofrezca lo nuevo de inmediato.
- **Acciones repetibles dentro de una ficha** (por ejemplo el peso): un botón «Agregar …» abre un formulario pequeño con **Guardar** y **Cancelar**, y al guardar se cierra. No se dejan campos sueltos permanentemente visibles.
- **Arrastrar citas en el calendario:** `drag.ts` define el tipo de dato `application/x-vms-appointment` y `dragProps` (solo da `draggable` si se puede reprogramar); `DayDropZone` es el día que recibe y se resalta. Soltar no reprograma por su cuenta: `AgendaPage` abre el detalle con `rescheduleTo`, que arranca en el paso «Reprogramar» con el día elegido. Así se conservan la validación de horas libres, el motivo obligatorio y los errores de la API. Un arrastre que no lleva ese tipo (un archivo, un texto) no activa ningún día.
- **Bloqueos en el calendario:** `useCalendarBlocks` pide `GET /scheduling/resource-blocks?from&to` (solo vigentes que tocan el rango) y `blocksByDay` los reparte por día con la parte que le toca a cada uno; `BlockNotice` los dibuja.

## Consulta clínica (`features/clinical`)
- **Módulo:** «Historias clínicas» (`/historias`). La lista muestra las consultas en curso, cerradas o todas. `?consulta=ID` abre el editor; `?admision=ID` y `?paciente=ID` abren (o retoman) la consulta y redirigen. Las otras features solo enlazan a esas direcciones, sin importar nada de `clinical`.
- **Editor** (`ConsultationEditor`): cuatro pestañas, alertas del paciente arriba y estado de guardado visible («Todo guardado», «Guardando…», «Cambios sin guardar»).
- **Autoguardado:** los cambios se acumulan en un parche (`fields` + `exam`) y se envían a los 1,5 s con la `lock_version` vista; lo ya guardado se descuenta del parche (`subtract`). Nada clínico se guarda en el navegador.
- **Conflicto (409):** el editor se bloquea y ofrece «Recargar la consulta»; lo escrito después del último guardado no se conserva, para no pisar el trabajo de otra persona.
- **Cerrada:** los campos quedan deshabilitados y la pestaña «Cierre» muestra el resumen y las adendas, con «Agregar una adenda» para quien tiene `clinical.addendum.create`.
- **`SegmentedControl`** gana el tono `danger` (para «Anormal»).
- **Entradas:** «Atender en consulta» en el detalle de la admisión (`clinical.encounter.edit`) e «Iniciar consulta» en la ficha del paciente (la página pasa `onConsult`, para que la ficha siga sin depender del enrutador).

### Diagnósticos y signos vitales
- `DiagnosisPanel` (pestaña «Evaluación y plan») muestra los diagnósticos con su certeza, zoonosis y riesgo, y un «+ Agregar diagnóstico» que abre un `Modal` con buscador por nombre o sinónimo; «Confirmado» solo se ofrece con `clinical.diagnosis.validate`. Debajo, los problemas activos del paciente con «Marcar resuelto».
- `VitalsPanel` (pestaña «Examen físico») lista las tomas del triaje y de la consulta y abre un `Modal` con los siete signos; el formulario envía solo lo medido.

### Recetas
- `PrescriptionPanel` (pestaña «Evaluación y plan», dentro de `features/clinical` porque una feature no importa otra) lista las recetas de la consulta con sus acciones según estado y permiso. `PrescriptionForm` es el modal del borrador: buscador de medicamentos, dosis, unidad y vía con el `Select` propio.
- Emitir con alergia: la respuesta `allergy_block` se lee con `allergyConflicts(error)` y abre un diálogo que pide un motivo por medicamento; al confirmar se reenvía con `overrides`.
- `prescriptionsApi.ts` tiene los hooks (`usePrescriptions`, `useMedicationSearch`, `usePrescriptionMutations`) y las etiquetas de unidades. `prescriptionPrint.ts` arma el HTML A5 (escapa todo el texto libre) que se imprime con `shared/print`.

### Entregas y tomas
- `TreatmentSection` se muestra dentro de cada receta emitida: lista las entregas y las tomas por separado, con las anuladas tachadas. «Registrar entrega» y «Registrar toma» abren un `Modal` y dependen de `pharmacy.dispensation.record` y `clinical.medication.administer`.
- La toma precarga la dosis y la vía recetadas; omitida o rechazada piden motivo y ocultan la dosis. El aviso `dose_above_prescribed` de la respuesta se muestra sin bloquear.

### Historia clínica del paciente
- `PatientHistoryView` (`/historias?historia=ID`) junta alertas (`shared/patients`), problemas activos, últimos signos vitales, `WeightChart` (SVG) y una línea de tiempo con filtros. Otras pantallas llegan por URL (`?historia=`), sin importar la feature.
- `ExportHistoryForm` pide el motivo y `historyPrint.ts` arma el documento HTML (escapa todo el texto libre) que se imprime con `shared/print`; el PDF lo produce el diálogo de impresión del navegador mientras no exista el generador del servidor (D02).
