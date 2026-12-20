# Alcance y principios

## Propósito
Plataforma clínica y operativa para el ciclo completo de atención veterinaria: captación y admisión → diagnóstico → tratamiento → seguimiento → hospitalización/cirugía → relación continua con el propietario.

## Supuestos de producto
- Inicialmente perros y gatos; otras especies vía catálogos configurables.
- Web responsive; app móvil (Flutter) y portal del propietario opcionales.
- **Multiempresa y multisede desde el día uno.**
- Español, moneda configurable, zona horaria por organización (Perú: `America/Lima`).
- Protocolos, rangos de referencia y esquemas preventivos son configurables y validados por profesionales.
- El sistema ayuda y alerta; **nunca sustituye el criterio del veterinario**.

## Fuera de alcance (solo integración, §32)
Facturación electrónica, caja, cuentas por cobrar, compras e inventario. El VMS envía servicios/consumos/dispensaciones y recibe referencias (comprobante, estado de pago, lote, stock).

## Reglas transversales (§2) — aplican a TODO el código
1. **Identidad única**: toda entidad con ID único (ULID).
2. **Historia longitudinal**: un evento clínico nuevo se agrega; nunca reemplaza anteriores.
3. **Trazabilidad**: operación sensible = autor, fecha/hora, sede, cambios.
4. **Correcciones controladas**: registro clínico cerrado → solo adenda/versión con motivo.
5. **Permisos por función y sede validados en servidor** (ocultar en UI no basta).
6. **Configurabilidad**: catálogos, plantillas, horarios, alertas sin cambiar código.
7. **Interoperabilidad**: no duplicar lógica de facturación/inventario.
8. **Continuidad asistencial**: turnos, derivaciones, altas y seguimientos dejan instrucciones claras.
9. **No borrar históricos referenciados**: desactivar/sustituir.
10. **Prescrito ≠ dispensado ≠ administrado.**
11. **"No evaluado" ≠ "normal"**; dato reportado ≠ dato observado; fecha estimada ≠ confirmada.

## Estados normalizados (§2)

| Concepto | Estados |
|---|---|
| Registro general | borrador, activo, cerrado, anulado, archivado |
| Cita | solicitada, por_confirmar, confirmada, en_espera, en_atencion, atendida, cancelada, reprogramada, inasistencia |
| Orden clínica | solicitada, pendiente, en_proceso, resultado_parcial, validada, entregada, anulada |
| Tratamiento | pendiente, en_curso, finalizado, suspendido, modificado, cancelado |
| Hospitalización | preingreso, internado, en_observacion, alta_indicada, egresado, trasladado, fallecido |
| Documento | borrador, emitido, firmado, anulado, sustituido |

Implementar como enums PHP + máquina de estados con transiciones permitidas explícitas y auditadas.

## Mapa de módulos (§1)

| # | Módulo | Hito |
|---|---|---|
| 01 | Dashboard | H02 (cola) / H06 (completo) |
| 02 | Clientes | H02 |
| 03 | Pacientes | H02 |
| 04 | Agenda | H02 |
| 05 | Admisión y triaje | H02 |
| 06 | Consultas | H03 |
| 07 | Historia clínica | H03 |
| 08 | Diagnósticos | H03 |
| 09 | Recetas y tratamientos | H03 |
| 10 | Medicina preventiva | H04 |
| 11 | Laboratorio | H04 |
| 12 | Imágenes | H04 |
| 13 | Procedimientos | H04 |
| 14 | Cirugías | H05 |
| 15 | Hospitalización | H05 |
| 16 | Emergencias | H05 |
| 17 | Seguimiento | H04 |
| 18 | Derivaciones | H04 |
| 19 | Grooming | H05 |
| 20 | Hospedaje | H05 |
| 21 | Reproducción | H05 |
| 22 | Documentos | H03 |
| 23 | Comunicación | H06 |
| 24 | Portal propietario | H06 |
| 25 | Personal | H01 (base) / H02 (horarios) |
| 26 | Bioseguridad | H06 |
| 27 | Administración | H01 |
| 28 | Reportes | H06 |
| 29 | Auditoría | H01 |
| 30 | Integraciones | H07 |
