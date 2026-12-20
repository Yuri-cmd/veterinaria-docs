# H07 — Integraciones y hardening

**Spec:** §32 Integraciones, §36 No funcionales, §37 Salida a producción. **Edición:** todas. **Depende de:** H06. **Estado:** ⬜

## Tareas

### Integraciones (§32)
- [ ] `external_references`, `integration_jobs`, `integration_errors`, `webhook_events`.
- [ ] API pública versionada con tokens por integración y scopes; rate limiting.
- [ ] Facturación/POS: emitir servicio prestado; recibir comprobante/estado de pago.
- [ ] Inventario/farmacia: dispensación y consumos; recibir lote/stock/confirmación.
- [ ] Laboratorio externo por API (además de carga manual).
- [ ] Firma digital certificada (D08).
- [ ] Calendarios externos (opcional).
- [ ] Panel de errores de integración con reintento manual.

### Seguridad
- [ ] Auditoría de FKs compuestas `(organization_id, id)` y cobertura total de `TenantIsolationTest`. (ADR-0002)
- [ ] Revisión OWASP ASVS L2 / pentest externo.
- [ ] Cabeceras de seguridad (CSP, HSTS), CORS estricto.
- [ ] Cifrado de columnas sensibles (documentos de identidad, notas restringidas).
- [ ] Rotación de secretos y gestión en secret manager.

### Continuidad (§36)
- [ ] Backups automáticos cifrados con PITR (RPO 15 min) + backups de S3 (versionado).
- [ ] Simulacro de restauración BD + archivos documentado. (C11)
- [ ] Runbook de incidentes (BD caída, S3 caído, proveedor caído, filtración).
- [ ] Plan de contingencia sin internet entregable a clínicas. 🆕 R3

### Datos y privacidad
- [ ] Exportación completa por organización (portabilidad) y baja de clínica. 🆕 R11 (C20)
- [ ] Políticas de retención, eliminación y anonimización configurables. 🆕 R11
- [ ] Traslado de expediente de paciente a otra clínica. 🆕 R11

### Observabilidad y rendimiento
- [ ] Métricas, trazas y alertas (5xx, latencia p95, colas, backups, disco). 🆕 R17
- [ ] SLO y página de estado. 🆕 R17
- [ ] Pruebas de carga (k6) con volumen objetivo: p. ej. 50 sedes, 200 usuarios concurrentes.
- [ ] Revisión de índices y consultas lentas (slow query log + `performance_schema`).

### Operación
- [ ] Ambientes staging y producción separados (BD, buckets, secretos).
- [ ] Despliegue reproducible con migraciones sin downtime.
- [ ] Manuales por rol, material de capacitación, canal de soporte.

## Criterios de aceptación
- [ ] Todas las pruebas C01–C22 en verde.
- [ ] Checklist de go-live de 06-criterios-aceptacion completo.
