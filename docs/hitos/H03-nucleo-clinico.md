# H03 — Núcleo clínico

**Spec:** §8 Consultas, §9 Historia clínica, §10 Diagnósticos, §11 Recetas y tratamientos, §24 Documentos. **Edición:** Practice. **Depende de:** H02. **Estado:** 🟨 en curso (consulta: núcleo hecho)

## Tareas

### Consulta (§8)
- [x] `clinical_encounters` vinculada a paciente, cliente, admisión/cita, sede, profesional, tipo.
- [x] Anamnesis estructurada; marca dato reportado vs observado.
- [x] Examen general y por sistemas con valores `normal / anormal / no_evaluado` (nunca default "normal"). 
- [x] Formularios configurables por especie/especialidad/tipo (definición JSON validada; datos en columnas/tablas). El examen básico queda fijo y la clínica agrega campos encima; no se siembra ninguno.
- [x] Evaluación: diagnósticos presuntivo/diferencial/confirmado, gravedad, pronóstico.
- [ ] Plan vinculado a órdenes (recetas, procedimientos, futuros lab/imágenes). (hoy: consulta y receta emitida; procedimientos, laboratorio e imágenes llegan con H04/H05)
- [x] Cierre con reglas de completitud; cerrado = inmutable; correcciones por adenda. (C02)
- [x] Bloqueo optimista en edición concurrente. 🆕 R2 (C15)
- [x] `occurred_at` vs `recorded_at` + marca de registro tardío. 🆕 R3 (C19)
- [x] Autoguardado de borrador en servidor. 🆕 R3
- [x] Plantillas/macros por motivo y "copiar desde última consulta". 🆕 R18 (el «todo normal» explícito ya está: botón «Marcar lo no evaluado como normal»)
- [x] Notas restringidas (`restricted`).

### Historia clínica (§9)
- [x] Línea de tiempo longitudinal (vista/consulta sobre eventos, no tabla monolítica). Hoy: consultas con sus diagnósticos, recetas y documentos emitidos; se suma laboratorio cuando exista.
- [x] Filtros por tipo, estado, fecha y diagnóstico (nombre o sinónimo). Incluye el filtro por profesional.
- [x] Resumen: alertas (con alergias y condiciones crónicas), problemas activos, últimos signos vitales y gráfico de peso. La medicación activa sale de las recetas emitidas cuya duración no ha terminado (o sin duración), con su última toma; las anuladas y reemplazadas no cuentan.
- [x] Exportación de las consultas cerradas y las recetas vigentes con motivo + `access_logs` (`export`), por el diálogo de impresión («Guardar como PDF»). El PDF generado en el servidor con hash llega con los documentos (D02).

### Diagnósticos (§10)
- [x] Catálogo con sinónimos, clasificación, aplicabilidad por especie, riesgo/zoonosis.
- [x] `encounter_diagnoses` y `patient_diagnoses` (problemas activos/resueltos) con estado y fecha.
- [x] Desactivar/sustituir, nunca borrar si fue usado.
- [x] Seleccionar diagnóstico nunca genera receta automáticamente.

### Recetas y tratamientos (§11)
- [x] Catálogo de medicamentos (principio activo, forma, concentración, presentación, controlado sí/no). (D09) Sembrado con 25 frecuentes; se administra en Administración → Farmacia (solo dirección médica).
- [x] Receta con peso usado + fecha, profesional con credencial vigente. (C03)
- [x] Posología estructurada con unidades estandarizadas y conversiones centralizadas. 🆕 R4
- [x] Calculadora de dosis como ayuda; guarda cálculo, peso, concentración usados. La receta guarda peso, cálculo y concentración con que se hizo.
- [x] Bloqueo por alergia/contraindicación con override motivado y auditado. 🆕 R4 (C14) Cruza el principio activo con las alergias a medicamentos y con las contraindicaciones por condición crónica que define la clínica.
- [x] Alertas de límite de dosis por especie y de peso desactualizado. 🆕 R4 El máximo por toma y por día lo define la clínica por medicamento y especie (no viene sembrado: es criterio médico); la receta avisa, no bloquea.
- [x] Planes terapéuticos; estados de tratamiento de §2. Pendiente, en curso, suspendido, finalizado y cancelado; «modificado» queda en el historial del plan. Con seguimiento de adherencia, motivo de suspensión y tarea de control para el equipo veterinario.
- [x] Modificar = nueva versión; anular con motivo; correlativo legal. 🆕 R8 (C16)
- [x] Separación prescrito / dispensado / administrado (tablas distintas). (C04) Falta la parte de inventario de la dispensación (H05).
- [x] Registro de reacciones adversas. Desde la receta emitida; avisa en las recetas siguientes del mismo principio activo (sin bloquear) y puede registrarse además como alergia (bloquea sin motivo). No se borran: se anulan.

### Documentos (§24)
- [x] Plantillas versionadas por organización (no se sobrescriben si fueron usadas), con texto propio por sede.
- [x] Generación PDF (D02) con numeración, metadatos, hash SHA-256; copia exacta inmutable. Con dompdf: se archiva al emitir y otra copia al firmar, con la huella del archivo verificada en cada descarga. Anulados y sustituidos se entregan marcados sin tocar lo archivado. En el servidor: `storage/` con permiso de escritura (PDF y caché de fuentes) e incluido en la copia de seguridad.
- [x] Estados borrador/emitido/firmado/anulado/sustituido.
- [x] Firma simple en pantalla con evidencia (fecha, IP, dispositivo, firmante) — no rotulada como "firma digital". (D08)
- [x] Plantillas mínimas (la receta usa su propio módulo): consentimiento consulta, receta, informe, constancia, certificado de defunción, consentimiento de eutanasia. 🆕 R1
- [x] Subida de archivos: MIME real, tamaño, antivirus en cola. 🆕 R10 (C21) En producción falta instalar ClamAV y un worker de cola.
- [x] Formularios de contingencia imprimibles (consulta, triaje). 🆕 R3 Hojas en blanco desde Historias clínicas y Admisión, para imprimirlas por adelantado. Las de medicación (MAR) y hospitalización llegan con H04.

## Criterios de aceptación
- [x] Flujo §35.A completo (1–10) en E2E. `frontend/e2e/flow-general-consultation.spec.ts`. En el paso 8 cubre la receta; las órdenes y los procedimientos llegan con H04/H05 y se suman a la prueba entonces.
- [x] C02, C03, C04, C14, C15, C16, C19, C21 en verde (ver las pruebas en `06-criterios-aceptacion.md`). C21 se probó con el antivirus de desarrollo; falta repetirlo con ClamAV en el servidor.
- [ ] Una receta impresa contiene los campos exigidos por Ley 31151 (validado por asesoría).
- [ ] Un veterinario del piloto registra una consulta típica en tiempo ≤ al papel (medido).

## Hecho en la consulta (primera parte)
- **Abrir:** desde Admisión («Atender en consulta»), desde la ficha del paciente («Iniciar consulta») o como atención no programada. Abrir dos veces la misma admisión devuelve la misma consulta. Al abrirla, la admisión pasa a «En atención».
- **Quién atiende:** solo un usuario vinculado a una ficha de personal activa (Administración → Equipo → Personal). Sin vínculo se explica qué hacer; así cada registro clínico tiene un autor identificable.
- **Pantalla:** cuatro pestañas (motivo y anamnesis, examen físico, evaluación y plan, cierre), con las alertas del paciente arriba. Se guarda sola a los 1,5 s de dejar de escribir; el borrador vive en el servidor.
- **Examen:** 18 ítems (7 generales y 11 por sistemas), todos «no evaluado» al abrir. «Anormal» exige describir el hallazgo para poder cerrar.
- **Cierre:** exige motivo, un dato de anamnesis, un ítem examinado, la evaluación y un resumen. Cerrada, no se edita; se corrige con adendas (motivo, texto, autor y fecha).
- **Concurrencia:** si otra persona guardó antes, la segunda recibe un aviso y no pisa lo guardado.
- **Registro tardío:** si pasan más de 60 minutos entre cuándo ocurrió y cuándo se registra, queda marcado y exige un motivo (`CLINICAL_LATE_AFTER_MINUTES`).
- **Formularios adicionales:** la dirección médica (`clinical.form.manage`) los define en Administración → Catálogos → Formularios de consulta: campos de texto, número con unidad, lista o sí/no, opcionalmente obligatorios. Aplican según especie del paciente, tipo de consulta y especialidad de quien atiende; aparecen en el examen físico y en la historia exportada. Las respuestas guardan la etiqueta y unidad del momento (`encounter_form_values`): cambiar o desactivar un formulario no altera consultas cerradas. No se copian con «copiar de la última consulta» ni con las plantillas.
- **Pendiente de la consulta:** órdenes del plan (recetas, procedimientos).

## Hecho en diagnósticos y signos vitales
- **Catálogo por clínica:** 40 diagnósticos frecuentes con sinónimos, clasificación, especies a las que aplican, zoonosis y riesgo. Cada clínica agrega los suyos (permiso `clinical.diagnosis.manage`, dirección médica); se desactivan o se sustituyen por otro, nunca se borran. Las clínicas nuevas y las existentes reciben la semilla.
- **En la consulta:** pestaña «Evaluación y plan» con «+ Agregar diagnóstico», buscador por nombre o sinónimo (solo los que aplican a la especie del paciente) y certeza presuntivo, diferencial o confirmado. Un diagnóstico principal. Anotar un diagnóstico no genera receta ni orden.
- **Confirmar es una validación profesional:** exige `clinical.diagnosis.validate` (veterinaria, especialistas); enfermería anota presuntivos y diferenciales. Un confirmado abre un problema activo del paciente; quitarlo del borrador cierra el problema que esa consulta abrió.
- **Problemas del paciente:** lista de activos y resueltos con fecha; se marcan resueltos o se reabren (sin duplicar el activo).
- **Signos vitales en la consulta:** pestaña «Examen físico» con «+ Registrar signos vitales», mismos rangos y unidades que el triaje; el peso también entra a la curva de peso. Se ven junto a los del triaje de la misma admisión.
- **Privacidad:** la nota de un diagnóstico no llega a la bitácora de auditoría.
- **Administración del catálogo:** Administración → Catálogos → Diagnósticos (solo dirección médica): buscar, crear, editar, desactivar y sustituir por otro. Reactivar un diagnóstico le quita el sustituto.
- **Pendiente:** clasificación estándar (CIE-vet/VeNom).

## Hecho en la historia clínica del paciente
- **Dónde:** `/historias?historia=ID`, desde «Ver historia clínica» en la ficha del paciente y «Ver historia del paciente» dentro de una consulta. Exige `clinical.encounter.view`; cada consulta queda en `access_logs` (`patient_history`).
- **Resumen:** alertas del paciente, problemas activos, últimos signos vitales y curva de peso (SVG propio, sin dependencias).
- **Línea de tiempo:** las consultas del paciente, la más reciente primero (hasta 100), con tipo, profesional, motivo y diagnósticos. Cada una abre su consulta.
- **Filtros:** tipo, estado, fecha desde y hasta (hora de la clínica) y diagnóstico por nombre o sinónimo.
- **Profesional:** el filtro ofrece solo a quienes atendieron al paciente.
- **Exportar:** «Exportar historia» (permiso `records.record.export`) pide un motivo, lo deja en `access_logs` y abre la impresión con las consultas cerradas (motivo, anamnesis, signos vitales, examen, evaluación, diagnósticos, plan, cierre y adendas). Nunca incluye notas restringidas; el pie dice que no es un documento emitido ni firmado.
- **Documentos y recetas:** los documentos emitidos, firmados o anulados salen en la línea de tiempo (solo para quien puede ver documentos; sin borradores) y la exportación incluye las recetas vigentes.
- **Pendiente:** PDF generado en el servidor con hash y numeración (D02, junto a los documentos) y los eventos de laboratorio.

## Hecho en recetas (primera parte)
- **Dónde:** pestaña «Evaluación y plan» de la consulta, sección «Recetas» con «+ Nueva receta». Crear, editar, emitir y descartar exigen `pharmacy.prescription.issue`; modificar, `pharmacy.prescription.modify`; anular, `pharmacy.prescription.void`. Consultar, `clinical.encounter.view`.
- **Borrador y emisión:** el borrador no consume número. Al emitir se asigna el correlativo REC-AAAA-000001 por sede y año, se retoma el último peso del paciente y se recalculan las dosis por kilo. Lo emitido no se edita.
- **Credencial (C03):** emitir exige una credencial profesional verificada y vigente; sin ella, 422 `credential_required`.
- **Posología estructurada:** cantidad, unidad (por kilo o absoluta, de una lista cerrada), vía del catálogo, cada cuántas horas y por cuántos días. Una dosis por kilo sin peso registrado no se puede emitir (`weight_required`). Hasta 15 medicamentos por receta.
- **Alergias (C14):** al emitir se cruza el principio activo con las alergias activas a medicamentos del paciente. Si choca, 422 `safety_block` con la lista de choques; para seguir hay que indicar un motivo (mínimo 10 caracteres) por medicamento, que queda en `allergy_overrides` con quién y cuándo. La receta muestra «Emitida con alergia».
- **Contraindicaciones (R4):** la dirección médica define en Administración → Farmacia → Contraindicaciones qué principio activo no va con qué condición (con otros nombres). Se compara, como palabras completas y sin tildes ni mayúsculas, con los antecedentes **crónicos** activos y los problemas activos (diagnóstico y sinónimos). Al emitir bloquea igual que una alergia, en el mismo diálogo, y queda en `contraindication_overrides`; la calculadora lo avisa antes. No se siembra ninguna regla. Una condición anotada con palabras que la regla no contempla no se detecta.
- **Versiones (C16):** «Modificar» crea un borrador con el mismo contenido; al emitirlo conserva el número y sube la versión, y la anterior pasa a «Reemplazada». Anular exige motivo y conserva el número.
- **Avisos que no bloquean:** peso con más de 30 días (`PHARMACY_STALE_WEIGHT_DAYS`), sin peso para una dosis por kilo, y medicamento controlado.
- **Impresión:** documento A5 con el diálogo de impresión del navegador (sin PDF en servidor; D02 sigue abierto). Una receta anulada se imprime con la marca «RECETA ANULADA».
- **Privacidad:** las indicaciones, el motivo de alergia y el de anulación no llegan a la bitácora de auditoría.
- **Calculadora de dosis:** al escribir la receta muestra cuánto dar por toma, su equivalencia en ml o tabletas cuando la concentración se entiende sin ambigüedad, el total del tratamiento y si pasa el máximo de la especie. Es una ayuda; el servidor recalcula al guardar.
- **Pendiente:** validación de la receta impresa con asesoría (Ley 31151).

## Hecho en entregas y tomas (C04)
- **Tres hechos, tres registros:** lo recetado (receta), lo entregado (`medication_dispensations`) y lo efectivamente administrado (`medication_administrations`) se guardan en tablas distintas. Emitir una receta no crea ninguno de los otros dos, y entregar un medicamento no lo marca como administrado (hay prueba).
- **Dónde:** dentro de cada receta emitida, la sección «Entregas y tomas» con «Registrar entrega» y «Registrar toma». Solo se registra sobre recetas emitidas y vigentes; con la receta anulada, reemplazada o en borrador se rechaza (`prescription_not_active`).
- **Entrega:** cantidad y unidad, nota opcional; la hora la pone el servidor y queda quién la registró. Exige `pharmacy.dispensation.record` (dirección médica, veterinaria, especialistas y enfermería).
- **Toma:** administrada (dosis, unidad y vía, con la dosis recetada precargada), omitida o rechazada (con motivo obligatorio y sin dosis). La hora real se puede indicar y no puede estar en el futuro. Exige `clinical.medication.administer`. Si la dosis dada supera en más de 10 % la calculada para la toma, avisa sin bloquear.
- **Correcciones:** los registros no se borran. Una toma equivocada se anula con motivo y queda tachada con quién y por qué. No se registran tomas a pacientes fallecidos.
- **Quién ve qué:** recepción y administración no ven ni registran nada de esto. Cada consulta del historial de tratamiento queda en `access_logs`.
- **Privacidad:** notas y motivos (entrega, omisión, anulación) no llegan a la bitácora de auditoría.
- **Pendiente:** descontar del inventario al entregar (H05), tomas programadas con alertas de retraso (MAR de hospitalización, H04). Una entrega mal registrada se anula con motivo y queda tachada, igual que una toma.

## Hecho en documentos y consentimientos (primera parte)
- **Plantillas:** cinco por clínica (atención, eutanasia, informe, constancia, defunción). Editar el texto crea una versión; los documentos ya hechos no cambian. Permiso `documents.template.manage`.
- **Documento:** borrador editable → emitido (número DOC-AAAA-000001, texto fijado y SHA-256) → firmado; se anula con motivo o se sustituye. Los campos `{{…}}` sin dato impiden emitir.
- **Firma:** solo el titular o un responsable vigente con permiso de autorizar; guarda fecha, IP, navegador, firmante y la huella del texto firmado. No es firma digital.
- **Impresión:** desde el navegador.
- **Por sede:** «Por sede» en Documentos (permiso `documents.template.manage`) da a una sede su propio texto; las demás siguen con el general. Se puede volver al general. La numeración de versiones es una sola por plantilla, así cada documento apunta a un texto exacto.
- **Pendiente:** PDF en servidor y copia archivada (D02).

## Hecho en archivos adjuntos
- **Dónde:** en la historia del paciente y dentro de cada consulta (solo los de esa consulta).
- **Tipos:** JPG, PNG, WebP (15 MB), PDF (20 MB) y DICOM (50 MB). Manda el contenido real, no la extensión. Las fotos se reescriben sin EXIF/GPS.
- **Antivirus:** `FILES_SCANNER=clamav` en producción. El modo `basic` de desarrollo solo reconoce EICAR y PDF con código, y en producción deja todo «En revisión».
- **Acceso:** disco privado; se descarga con sesión y permiso clínico, con constancia. No se borran: se anulan con motivo. No se usan URL firmadas: la sesión es más estricta.
- **Al desplegar:** instalar ClamAV, poner `FILES_SCAN_CONNECTION=redis` con worker, ajustar `upload_max_filesize`/`post_max_size`/`client_max_body_size` a 55 MB o más e incluir `storage/app/private` en las copias de seguridad.

## Hecho en plantillas de consulta y «copiar»
- **Plantillas:** las crea el personal clínico desde una consulta (motivo, anamnesis, evaluación y plan; nunca examen ni diagnósticos) y las comparte la clínica. Solo llenan campos vacíos. Las quita quien la creó o la dirección médica.
- **Copiar de la última consulta cerrada:** anamnesis, evaluación y plan a los campos vacíos. Lo copiado queda señalado hasta que se cambie, también después de cerrar. No copia examen, diagnósticos, signos ni nota restringida.
- **Pendiente:** atajos de teclado, dictado y medir el tiempo de registro en el piloto.

