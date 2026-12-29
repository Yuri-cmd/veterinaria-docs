# Criterios de aceptación y salida a producción

Basado en §37. **Una pantalla o un CRUD no equivale a funcionalidad terminada.**

## Criterios por módulo
Un módulo está terminado cuando cumple todos:

| Control | Criterio |
|---|---|
| Flujo completo | Se ejecuta de inicio a fin sin registros paralelos ni pasos manuales no documentados |
| Validaciones | Obligatorios, estados, reglas, límites y relaciones validados en servidor |
| Permisos | Cada rol solo hace lo autorizado; pruebas negativas incluidas |
| Auditoría | Acciones críticas registran usuario, fecha/hora, entidad y motivo |
| Documentos | PDFs legibles, numerados, versionados, con evidencia de firma |
| Reportes | Filtros, fórmulas, exportación y restricciones por sede/rol |
| Notificaciones | Plantillas, disparadores, sin duplicidad, reintentos, estado de entrega |
| Pruebas | Unitarias, integración, API, E2E, seguridad, concurrencia, regresión |
| Recuperación | Backup/restauración probados; RPO/RTO documentados |
| Operación | Monitoreo, logs, alertas, soporte, manuales, capacitación |
| Datos | Migración, deduplicación, integridad, respaldo de importados |
| Privacidad | Avisos, consentimientos, derechos ARCO, retención, contratos con encargados |

## Pruebas críticas de lanzamiento (§37) — automatizadas

| # | Prueba | Hito donde se implementa | Test |
|---|---|---|---|
| C01 | No se accede a datos de otra organización manipulando IDs/API | H01 (base) + cada hito | `TenantIsolationTest` |
| C02 | Consulta cerrada no se edita sin adenda visible y auditable | H03 | `Clinical/EncountersTest` |
| C03 | Rol no autorizado no emite receta | H03 | `Pharmacy/PrescriptionsTest` |
| C04 | Medicación prescrita no se marca administrada automáticamente | H03/H05 | `Pharmacy/TreatmentTest` (parte de H03; hospitalización en H05) |
| C05 | No se asigna cama/consultorio ocupado de capacidad exclusiva | H02/H05 | `ResourceCapacityTest` |
| C06 | No hay citas simultáneas para recurso incompatible (incl. concurrencia) | H02 | `AppointmentOverlapTest` |
| C07 | Resultados de laboratorio vinculados a paciente, orden y muestra correctos | H04 | `LabTraceabilityTest` |
| C08 | Responsable alterno no accede a info sin autorización | H02/H06 | `GuardiansTest` y `IdentityVerificationTest` (alcance, vigencia y término inmediato; falta la parte de portal del H06) |
| C09 | Notificaciones fallidas se reintentan sin duplicar | H06 | `NotificationIdempotencyTest` |
| C10 | Caída de proveedor externo no bloquea registro clínico | H06/H07 | `ProviderOutageTest` |
| C11 | Restauración de backup recupera BD y archivos | H07 | Simulacro documentado |
| C12 | Baja de colaborador revoca accesos sin borrar autoría | H01 | `StaffOffboardingTest` |

## Pruebas críticas adicionales (🆕 robustez, ver 08)

| # | Prueba | Hito |
|---|---|---|
| C13 | Paciente fallecido no recibe recordatorios ni se le agenda | H02/H06 |
| C14 | Alergia registrada bloquea prescripción del principio activo salvo override con motivo | H03 |
| C15 | Dos usuarios editando el mismo registro clínico → el segundo recibe 409, no sobrescribe | H03 |
| C16 | Numeración correlativa (recetas, documentos) sin duplicados bajo concurrencia | H03 |
| C17 | Bitácora de auditoría no puede modificarse ni borrarse desde la app (cadena de hash válida) | H01 |
| C18 | Módulo no contratado en el plan devuelve 403 en API aunque se llame directo | H01 |
| C19 | Registro tardío conserva `occurred_at` ≠ `recorded_at` y se marca como tardío | H03 |
| C20 | Exportación completa de datos de una organización (portabilidad) es íntegra | H07 |
| C21 | Archivos subidos con tipo falso/malware son rechazados | H03 |
| C22 | Login: bloqueo progresivo y sin enumeración de usuarios (staff y portal) | H01/H06 |

Pruebas de los adicionales del H03: C14 en `Pharmacy/PrescriptionsTest`, C15 y C19 en `Clinical/EncountersTest`, C16 en `Committed/SequenceConcurrencyTest` (dos conexiones reales) y C21 en `Documents/AttachmentsTest`.

## Checklist de salida a producción (go-live por clínica)
- [ ] Todas las pruebas C01–C22 verdes en CI.
- [ ] Pentest externo o revisión OWASP ASVS nivel 2 sin hallazgos altos abiertos.
- [ ] Simulacro de restauración ejecutado y documentado (tiempo real vs RTO).
- [ ] Monitoreo y alertas activos (errores, latencia, colas, disco, backups).
- [ ] Plantillas legales (consentimientos, receta, privacidad) validadas por dirección médica y asesoría legal.
- [ ] Banco de datos personales inscrito ante la ANPD (Ley 29733) si corresponde.
- [ ] Migración de datos de la clínica validada con muestra firmada por la clínica.
- [ ] Usuarios capacitados; manual y canal de soporte publicados.
- [ ] Plan de contingencia (sin internet) entregado e impreso.
