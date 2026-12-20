# Adiciones de robustez (🆕 no cubiertas o débiles en la especificación)

La especificación v1.0 es sólida en lo funcional, pero deja abiertos puntos que en producción causan incidentes reales.
Cada adición indica **por qué**, **qué se hace** y **en qué hito** entra. En los archivos de hito aparecen marcadas con 🆕.

## R1 — Ciclo de vida del fallecimiento y eutanasia
**Por qué:** el error más dañino para la reputación de una clínica es enviar un recordatorio de vacuna a la familia de una mascota fallecida. La especificación solo dice "un fallecimiento no borra el expediente".
**Qué:** acción `RegisterPatientDeath` (fecha, causa, tipo: natural/eutanasia/accidente/desconocida, lugar, profesional). Efectos automáticos: cancela citas futuras, cierra seguimientos y recordatorios, suspende tratamientos activos, bloquea nuevas citas/recetas, marca el paciente en toda la UI. Consentimiento de eutanasia, registro de disposición del cuerpo (cremación individual/colectiva, entrega, necropsia) y certificado de defunción. Reversible solo por director médico con motivo (error de registro).
**Hito:** H02 (estado + bloqueos), H03 (documentos), H06 (supresión de mensajes) — prueba C13.

## R2 — Concurrencia y bloqueo optimista
**Por qué:** dos personas editan la misma consulta/hospitalización; la última sobrescribe en silencio.
**Qué:** columna `lock_version` en registros clínicos editables, `409 Conflict` con diff; `lockForUpdate` en agenda, camas y numeradores; anti-solapamiento con fila de bloqueo por recurso (`SELECT ... FOR UPDATE` sobre el recurso + verificación de rango en la misma transacción) y test concurrente bloqueante (ADR-0005).
**Hito:** H01 (base), H02 (agenda), H03 (clínica) — pruebas C06, C15, C16.

## R3 — Contingencia sin conexión y registro tardío
**Por qué:** si se cae internet en la clínica, la atención continúa en papel. Luego se transcribe y la cronología queda falseada.
**Qué:** cada evento clínico tiene `occurred_at` (cuándo pasó) y `recorded_at` (cuándo se registró); si difieren más de X min se marca "registro tardío" con motivo. Formularios imprimibles de contingencia (triaje, consulta, MAR, hoja de hospitalización). Reloj del servidor como verdad (nunca el del navegador). Autoguardado de borradores en servidor cada 30 s (no se guardan datos clínicos en `localStorage`).
**Hito:** H03 — prueba C19.

## R4 — Seguridad de medicación
**Por qué:** la especificación pide mostrar alergias pero no define el control.
**Qué:**
- Alergia/contraindicación por principio activo → **bloqueo** con override obligatorio (motivo + profesional), auditado.
- Límites de dosis por especie (mín/máx por kg) configurables por dirección médica → alerta, no bloqueo.
- Peso usado en la receta con fecha; alerta si el peso tiene más de N días.
- Unidades estandarizadas (mg, mL, UI, mg/kg) con conversiones centralizadas; prohibido texto libre en dosis.
- Medicamentos controlados (estupefacientes/psicotrópicos): marca en catálogo, receta especial, libro de registro de movimientos y doble verificación en administración.
- Reacciones adversas (farmacovigilancia interna) como evento estructurado.
**Hito:** H03 (receta), H05 (MAR, controlados) — prueba C14.

## R5 — Gating de módulos por plan/edición
**Por qué:** §38 define ediciones comerciales pero no cómo se impide usar lo no contratado.
**Qué:** `organization_features` (módulo, activo, límites: sedes, usuarios, almacenamiento). Middleware `feature:laboratory` en rutas + flags en `/me` para el frontend. Desactivar un módulo **no borra datos** y los deja en solo lectura.
**Hito:** H01 — prueba C18.

## R6 — Auditoría inmutable y acceso de soporte
**Por qué:** una bitácora que el admin de BD o la app pueden editar no sirve como evidencia.
**Qué:** `audit_logs` append-only (usuario de BD de la app sin `UPDATE/DELETE` sobre esa tabla), cadena de hash por organización (`hash = sha256(prev_hash + payload)`) con verificación programada; particionado mensual. *Break-glass* para soporte SaaS (ver 04).
**Hito:** H01 — prueba C17.

## R7 — Tareas y alertas como núcleo transversal
**Por qué:** la especificación pide "alertas con responsable y estado" en 10+ módulos; si cada módulo lo implementa distinto, la bandeja de trabajo es inviable.
**Qué:** entidad única `tasks` (polimórfica `subject`, tipo, prioridad, asignado a usuario/rol, vencimiento, estado) y `alerts` (severidad, origen, acuse de recibo). Bandeja de trabajo única por usuario/sede.
**Hito:** H01 (núcleo), usado desde H02.

## R8 — Numeración legal y correlativos
**Por qué:** recetas, consentimientos y certificados necesitan correlativos sin duplicados ni huecos injustificados.
**Qué:** tabla `sequences` por organización/sede/tipo/año con `SELECT ... FOR UPDATE`; un documento anulado conserva su número.
**Hito:** H01 (servicio), H03 (uso) — prueba C16.

## R9 — Búsqueda y deduplicación
**Por qué:** "buscar primero para evitar duplicados" falla con tildes, apellidos mal escritos y teléfonos con formato distinto.
**Qué:** collation `utf8mb4_0900_ai_ci` (ignora tildes), columna `search_text` normalizada con índice FULLTEXT `ngram`; normalización E.164 de teléfonos; documento normalizado (DNI 8 dígitos, CE, RUC 11 con dígito verificador); sugerencia de posibles duplicados al crear; fusión controlada y reversible (`merge_logs`).
**Hito:** H02.

## R10 — Archivos seguros
**Qué:** validación de MIME real (no extensión), límite de tamaño por tipo, escaneo antivirus (ClamAV en cola), eliminación de metadatos EXIF con GPS en fotos de clientes, almacenamiento privado con URL firmada de corta duración, hash SHA-256 para integridad de documentos emitidos.
**Hito:** H03 — prueba C21.

## R11 — Portabilidad, baja de clínica y retención
**Por qué:** una clínica que deja el servicio exige sus datos; la ley exige plazos de conservación y eliminación.
**Qué:** exportación completa por organización (JSON/CSV + archivos + PDFs) en segundo plano; política de retención configurable; anonimización de datos personales del cliente conservando la historia clínica del animal cuando proceda; traslado de expediente de un paciente a otra clínica (paquete PDF + datos estructurados).
**Hito:** H07 — prueba C20.

## R12 — Presupuesto estimado y consentimiento económico
**Por qué:** en clínicas veterinarias el propietario aprueba costo antes de cirugía/hospitalización; es fuente frecuente de reclamos. Facturación queda fuera, pero el presupuesto es parte del consentimiento.
**Qué:** documento "presupuesto estimado" (ítems de servicio con referencia de precio del sistema externo o manual, rango mín–máx, vigencia, firma del responsable) vinculado al consentimiento; alerta cuando lo ejecutado supera el presupuesto aprobado.
**Hito:** H05 (decisión D12).

## R13 — Estaciones compartidas y sesiones
**Por qué:** en recepción y hospitalización varias personas usan la misma PC; se registran acciones con el usuario equivocado.
**Qué:** bloqueo por inactividad configurable, cambio rápido de usuario con PIN personal (re-autenticación ligera para acciones clínicas), sesión siempre visible en la cabecera, firma de acciones críticas con re-confirmación.
**Hito:** H01 (base), H05 (hospitalización).

## R14 — Verificación de identidad antes de dar información
**Por qué:** §18/§25 piden "verificar identidad" sin definir cómo; es la vía típica de fuga de datos por teléfono/WhatsApp.
**Qué:** procedimiento configurable (p. ej. documento + nombre de la mascota + dato adicional), registro de verificación en cada comunicación clínica, alerta si el número no está registrado en el cliente.
**Hito:** H02 (registro), H06 (WhatsApp/portal).

## R15 — Datos maestros y semillas
**Qué:** catálogo de ubigeo INEI (departamento/provincia/distrito), especies y razas (con fuente), tipos de documento peruanos, unidades, vías de administración, motivos de cancelación/anulación (catálogo, no texto libre), feriados nacionales para la agenda.
**Hito:** H01.

## R16 — Migración desde sistemas previos
**Por qué:** §37 exige migración, pero ningún módulo la contempla; sin importador la clínica piloto no arranca.
**Qué:** importador CSV/XLSX por plantilla (clientes, pacientes, vacunas, citas futuras) con modo simulación, reporte de errores por fila, deduplicación, marca `source = migration` y reversión por lote.
**Hito:** H04 (antes del piloto).

## R17 — Observabilidad y SLO
**Qué:** `request_id`/`correlation_id` en logs y respuestas; health checks (`/up`, BD, Redis, cola, S3); métricas de colas (Horizon); alertas por backups fallidos, cola atascada, errores 5xx > umbral; SLO propuesto 99,5 % mensual en horario clínico; página de estado.
**Hito:** H00 (base), H07 (completo).

## R18 — Productividad clínica (usabilidad)
**Por qué:** si la consulta estructurada toma más tiempo que el papel, los veterinarios no la usan (riesgo §39 "campos libres").
**Qué:** plantillas/macros de consulta por motivo frecuente, "copiar desde última consulta" marcado como copiado, atajos de teclado, "examen normal en todos los sistemas" con un clic **explícito** (no por defecto), dictado opcional. Medir tiempo medio de registro en el piloto.
**Hito:** H03.

## R19 — Impresión y etiquetas
**Qué:** tickets térmicos 80 mm (admisión), etiquetas de muestra con código de barras/QR (Code128) para impresoras Zebra/térmicas, pulsera/etiqueta de jaula en hospitalización.
**Hito:** H02 (ticket), H04 (muestras), H05 (jaulas).

## R20 — Zonas horarias y fechas
**Qué:** almacenar UTC; edad del paciente calculada en la zona de la organización; citas guardan zona horaria; fechas parciales (solo año / año-mes) para nacimiento y antecedentes con indicador `estimated`.
**Hito:** H01/H02.
