# H04 — Continuidad clínica

**Spec:** §12 Preventiva, §13 Laboratorio, §14 Imágenes, §15 Procedimientos, §19 Seguimiento, §20 Derivaciones. **Edición:** Practice (12, 19) / Clinic (resto). **Depende de:** H03. **Estado:** 🟡 en curso (Preventiva)

> Para el **MVP piloto** basta con Preventiva + Seguimiento + Importador (R16). El resto puede seguir en paralelo al piloto.

## Tareas

### Medicina preventiva (§12) — MVP
- [x] Catálogo de vacunas y antiparasitarios; protocolos por especie/edad/condición (configurables).
- [x] Registro de aplicación con lote, vencimiento, vía, lugar anatómico, profesional.
- [x] Generación de próximo refuerzo sin duplicados; fecha sugerida vs confirmada.
- [x] Carné de vacunación y certificado PDF. El certificado es un documento (numerado, PDF archivado con huella, anulable): solo lista las vacunas aplicadas en la clínica (no las declaradas por el tutor ni las importadas), no se edita a mano, no se emite si el carné cambió desde el borrador y exige credencial verificada. Se pide desde Vacunas → **Certificado**. *(Pendiente: validar el formato con la autoridad o un asesor antes de usarlo en trámites, por ejemplo viajes.)*

Decisiones: el sistema no trae productos ni periodicidades; los define la dirección médica. Vacunas y desparasitaciones comparten tabla, distinguidas por tipo. El aviso al tutor sale por correo 7 días antes (configurable con `PREVENTIVE_REMINDERS_DAYS_BEFORE`), una sola vez por paciente y fecha, sin nombrar el producto; lo vencido no se avisa solo y la lista de «Vacunas» muestra si se avisó o si hay que llamar. Requiere el programador de tareas (cron) activo en el servidor.
- [x] Lista de pendientes/vencidos por sede.
- [x] Reacciones post-vacunales vinculadas a expediente.

### Seguimiento (§19) — MVP
- [ ] Seguimientos creados desde consulta, cirugía, laboratorio, alta (polimórfico al origen). (hecho desde la consulta y desde la ficha; la API admite el plan de tratamiento; cirugía, laboratorio y alta llegan con sus módulos)
- [x] Tipos configurables; responsable y vencimiento (usa `tasks`).
- [x] Registro de contacto: contactado/no, respuesta del tutor ≠ evaluación profesional.
- [x] Mensaje enviado ≠ control completado. Para darlo por hecho se exige un contacto con respuesta o una evaluación.
- [x] Bandeja de vencidos.

Desde el seguimiento se envía un correo al titular (queda anotado con su estado de entrega y no cuenta como control hecho) y se adjuntan fotos o resultados, que solo ve quien tiene permiso clínico. El correo sale por el mismo proveedor que los recordatorios; WhatsApp solo se anota.

### Importador de datos (🆕 R16) — MVP
- [x] Plantillas CSV/XLSX: clientes, pacientes, vacunas, citas futuras. Lee `.xlsx` (openspout) y CSV, reconoce nombres de columna habituales («DNI», «Mascota», «Canino»…) y trae un ejemplo ficticio en [docs/importacion](../importacion/README.md). *(Falta probar con datos anonimizados de la clínica piloto.)*
- [x] Modo simulación, errores por fila, deduplicación, marca de origen (`import_records`), reversión por lote.

Menú **Importar datos** (solo administración de la clínica). Cada fila usa las mismas reglas que las pantallas; las filas con error o ya registradas se omiten y se informan. Máximo 1000 filas y 1 MB por archivo. Vacunas y citas quedan en la sede activa, y los productos y servicios deben existir antes. La simulación recorre la importación completa dentro de una transacción que se deshace, así que conviene importar fuera del horario de atención. Deshacer conserva lo que ya se usó o modificó.

### Laboratorio (§13)
- [ ] Catálogo de pruebas y parámetros; rangos de referencia por especie/edad/método con fuente.
- [ ] Orden → ítems → muestra (código de barras/QR, etiqueta imprimible). 🆕 R19
- [ ] Recepción/rechazo de muestra con motivo; cadena de custodia.
- [ ] Resultados estructurados con unidad, bandera fuera de rango (sin diagnóstico automático).
- [ ] Resultado parcial/final, corrección con versión; técnico ≠ validador.
- [ ] Laboratorio externo: carga manual de PDF + referencia externa.
- [ ] Resultado crítico → alerta con responsable. (C07)

### Imágenes (§14)
- [ ] Solicitud, estudio (modalidad, región, proyecciones), preparación.
- [ ] Carga de archivos (DICOM/JPG/PDF) a S3 privado, conservando original y metadatos.
- [ ] Informe con validación del informante; comparación con previos.
- [ ] Enlace a visor externo (D07).

### Procedimientos (§15)
- [ ] Catálogo; planificado vs realizado; materiales planificados vs consumidos.
- [ ] Consentimiento cuando corresponda; incidencias con alerta; fotos antes/después.

### Derivaciones (§20)
- [ ] Referencia con especialista/clínica destino (catálogo), motivo estructurado, prioridad.
- [ ] Selección mínima necesaria de documentos; paquete descargable; versión enviada conservada.
- [ ] Respuesta integrada al expediente; alertas de derivaciones sin respuesta.

## Criterios de aceptación
- [x] Flujo §35.D (vacunación) en E2E: `flow-vaccination.spec.ts`, pasos 1 a 6.
- [ ] Flujo §35.E (laboratorio) en E2E. Necesita el módulo de laboratorio; no forma parte del MVP piloto.
- [ ] C07 en verde (también depende del laboratorio).
- [ ] Importación de datos reales anonimizados de la clínica piloto sin errores no explicados.
