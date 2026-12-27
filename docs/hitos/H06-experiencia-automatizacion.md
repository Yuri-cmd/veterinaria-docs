# H06 — Experiencia y automatización

**Spec:** §25 Comunicación, §26 Portal, §30 Reportes, §3 Dashboard completo, §28 Bioseguridad. **Edición:** todas. **Depende de:** H03 (mínimo), H05 para datos completos. **Estado:** ⬜

## Tareas

### Comunicaciones (§25)
- [ ] Interfaz `MessagingProvider` intercambiable (WhatsApp Cloud API, correo, SMS). (D06) **Hecho en H02:** la interfaz, el gestor por canal y el proveedor de correo. **Falta:** WhatsApp y SMS.
- [ ] Plantillas versionadas con estado de aprobación del proveedor.
- [ ] Outbox + cola con `idempotency_key`; reintentos con backoff y cola de fallidos. (C09) **Hecho en H02:** tabla `outbound_messages`, clave única por organización, 3 intentos con espera de 5, 30 y 120 minutos, estado «No se pudo enviar». **Falta:** pantalla de mensajes fallidos para reintentar.
- [ ] Webhooks firmados de estado (enviado/entregado/leído/fallido).
- [ ] Disparadores: confirmación de cita, recordatorio (**hecho en H02**, por correo), vacuna, resultado liberado, alta, seguimiento.
- [ ] Horario permitido de envío y respeto de opt-in/opt-out; marketing separado. **Hecho en H02:** horario 08:00–20:00 de la sede y respeto de «no aceptar avisos». **Falta:** marketing separado.
- [x] Supresión automática para pacientes fallecidos/inactivos. 🆕 R1 (C13) — hecha en H02 para los recordatorios de citas.
- [ ] Bandeja de entrada con asignación a agente y vínculo a cliente/paciente.
- [ ] Aviso si número entrante no coincide con cliente registrado; nunca enviar info clínica sin verificación. 🆕 R14
- [ ] Proveedor caído no bloquea registro clínico. (C10)

### Portal del propietario (§26)
- [ ] Guard separado; activación por invitación/verificación; MFA opcional.
- [ ] Protección contra enumeración y fuerza bruta. (C22)
- [ ] Solo mascotas con autorización vigente y documentos **liberados**. (C08)
- [ ] Solicitud/cancelación de citas según política.
- [ ] Descarga de carné, recetas, resultados, certificados (auditada).
- [ ] Mensajes a la clínica; solicitudes de privacidad (ARCO).

### Reportes (§30) y Dashboard (§3)
- [ ] Diccionario de métricas (fórmula, filtros, fuente, frecuencia) en `docs/metricas.md`.
- [ ] Dashboard por rol con drill-down al registro origen.
- [ ] Reportes clínicos, operativos, clientes, servicios; consolidado multisede.
- [ ] Exportación PDF/XLSX/CSV en segundo plano, auditada, con límites.
- [ ] Programación de envío por correo.

### Bioseguridad (§28)
- [ ] Eventos sanitarios, sospecha/confirmación de zoonosis, aislamiento con área.
- [ ] Incidentes de personal (acceso restringido).
- [ ] Registros de limpieza/desinfección y residuos.
- [ ] Notificaciones a autoridad registradas (no automáticas).

## Criterios de aceptación
- [ ] C08, C09, C10, C13, C22 en verde.
- [ ] Un propietario solo ve sus mascotas aunque manipule IDs en la API del portal.
- [ ] Un recordatorio reintentado 3 veces llega una sola vez.
