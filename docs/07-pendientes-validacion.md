# Decisiones abiertas y validaciones pendientes

Lista viva. Cada ítem tiene dueño y hito que bloquea. Al resolver, registrar la decisión (y ADR si es técnica).

## Decisiones de producto/técnicas

| # | Pregunta | Propuesta por defecto | Bloquea | Estado |
|---|---|---|---|---|
| D01 | ¿Laragon o Docker para entorno local? ¿MySQL o PostgreSQL? | MySQL 8.0 de Laragon, sin Docker — ADR-0005 | H00 | ✅ Resuelta |
| D02 | Generador de PDF | DomPDF (PHP puro, sin instalar nada más en el servidor) | H03 | Decidida: DomPDF, aprobada por el usuario |
| D03 | Multi-tenancy: ¿columna + scope o esquema por tenant? | Columna `organization_id` + global scope + FKs compuestas — ver ADR-0002 | H01 | Propuesta |
| D04 | IDs | ULID — ver ADR-0003 | H01 | Propuesta |
| D05 | Panel interno: React SPA o Filament para administración | React para todo lo operativo; evaluar Filament solo para backoffice SaaS | H01 | Abierta |
| D06 | Proveedor WhatsApp (Meta Cloud API directo vs BSP) | Meta Cloud API detrás de interfaz `MessagingProvider` | H06 | Abierta |
| D07 | Visor DICOM | OHIF/Orthanc externo integrado por enlace; no construir visor | H04 | Abierta |
| D08 | Firma: simple vs digital certificada (RENIEC/Indecopi) | Firma simple con evidencia en MVP; certificada como integración H07 | H03 | Abierta |
| D09 | Catálogo de medicamentos | Catálogo propio por organización + semilla base; sin vademécum comercial en MVP | H03 | Abierta |
| D10 | RPO / RTO | RPO 15 min (WAL/PITR), RTO 4 h | H07 | Propuesta |
| D11 | Hosting | AWS (RDS/Aurora MySQL 8.0, ElastiCache, S3, ECS/Fargate o EC2) región `us-east-1` o `sa-east-1` | H07 | Abierta |
| D12 | ¿Precios/presupuestos dentro del VMS? | Solo "presupuesto estimado" como documento firmado (ver 08 §R12); cobro fuera | H05 | Abierta |
| D13 | Modo sin conexión | No offline-first; plan de contingencia + registro tardío (ver 08 §R3) | H03 | Propuesta |

## Validaciones clínicas (dirección médica)
- [ ] Escalas de triaje y prioridad (§7).
- [ ] Escalas de dolor por especie (p. ej. Glasgow CMPS, Feline Grimace) — licencias de uso.
- [ ] Formularios de examen por sistemas por especie (§8).
- [ ] Protocolos de vacunación y desparasitación por especie/edad (§12).
- [ ] Rangos de referencia de laboratorio con fuente (§13).
- [ ] Límites de dosis y reglas de calculadora (§11) — la calculadora es ayuda, no decisión.
- [ ] Checklist quirúrgico y ficha anestésica (§16).
- [ ] Catálogo inicial de diagnósticos (posible base: VeNom Codes — verificar licencia).
- [ ] Lista de enfermedades zoonóticas / de notificación (SENASA) (§28).

## Validaciones legales (Perú)
- [ ] Plazos ARCO en `config/privacy.php` (20 días hábiles para acceso y 10 para rectificación, cancelación y oposición): confirmar contra el reglamento vigente, si corresponde prórroga y qué debe contener la respuesta. Hoy no hay prórroga.
- [ ] Ley 29733 y su reglamento vigente: banco de datos, encargados, transferencias internacionales (hosting fuera de Perú), aviso de privacidad, ARCO.
- [ ] Ley 31151: campos obligatorios de receta veterinaria; medicamentos controlados.
- [ ] Código Deontológico CMVP: historia clínica, consentimiento, eutanasia.
- [ ] Plazo de conservación de historia clínica veterinaria.
- [ ] Validez de firma electrónica simple para consentimientos (Ley 27269).
- [ ] Normativa SENASA / DIGESA sobre zoonosis, residuos biocontaminados y notificaciones.
- [ ] Términos de servicio SaaS y contrato de encargo de tratamiento con cada clínica.
- [ ] Facturación: confirmar que el sistema externo emite comprobantes SUNAT (fuera de alcance).
