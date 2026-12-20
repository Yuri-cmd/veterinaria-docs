---
name: react-feature
description: Crear, extender o revisar código del frontend React del VMS (frontend/src) con arquitectura por features y diseño atómico (atoms, molecules, organisms, templates, pages), TanStack Query, React Hook Form + Zod y permisos. Usar al crear pantallas, componentes, hooks de API o formularios.
---

# Feature React del VMS

Referencia completa: `docs/10-arquitectura-frontend.md`.

## Dónde va cada cosa
| Qué | Ubicación |
|---|---|
| Componente genérico indivisible | `shared/ui/atoms` |
| Combinación pequeña genérica (label+input+error, valor+unidad) | `shared/ui/molecules` |
| Bloque genérico completo (tabla, timeline, calendario) | `shared/ui/organisms` |
| Estructura de página sin datos | `shared/ui/templates` |
| Componente con conocimiento del dominio reutilizado por varias features | `entities/<entidad>/` |
| Pantalla/caso de uso | `features/<modulo>/{api,model,components,pages}` |

Regla de decisión: si el componente menciona paciente, receta, cita, etc. **no** va en `shared/ui`.

## Dependencias permitidas
`app → features → entities → shared`. Una feature solo se importa por su `index.ts`. Nunca `shared` → `features`.

## Receta para una pantalla nueva
1. Regenera tipos: `npm run api:types` (desde OpenAPI del backend). No escribas tipos de API a mano.
2. `features/<m>/api/`: un hook por query/mutation con TanStack Query. Claves jerárquicas (`['appointments', filters]`). Mutations críticas envían `Idempotency-Key`. `onSuccess` invalida queries.
3. `features/<m>/model/`: esquema Zod del formulario y lógica pura de UI.
4. `features/<m>/components/`: organismos de la feature, compuestos con átomos/moléculas existentes. Revisa `shared/ui` antes de crear uno nuevo.
5. `features/<m>/pages/`: página = template + hooks de datos. Sin estilos ad hoc.
6. `routes.tsx` con guarda `<RequirePermission>` / `useFeature`.
7. Errores: 422 → `setError` por campo; 409 → diálogo de conflicto con recarga (R2); 403 → página 403.
8. Tests: componente con Testing Library + MSW; flujo crítico con Playwright.

## Componentes atómicos nuevos
- Props tipadas, `forwardRef`, `className` combinable, variantes con `cva`.
- Accesibles (label, `aria-*`, foco visible, teclado).
- Historia en Storybook.
- Sin llamadas a API ni contexto de negocio.

## Reglas del dominio en la UI
- Valores clínicos con unidad (`QuantityInput`), nunca número suelto.
- Examen por sistemas: opción `no evaluado` explícita; nunca "normal" por defecto.
- Fechas vía `shared/lib/datetime` (zona horaria de la organización); fechas estimadas se muestran como tales.
- Alertas del paciente (`PatientAlertsBanner`) visibles en agenda, admisión, consulta, receta y hospitalización.
- Paciente fallecido: banner y acciones deshabilitadas (R1).
- `<Can>` solo oculta; la API decide.
- Nada de datos clínicos en `localStorage`.

## Checklist de revisión
- [ ] Capa correcta (atómico vs entity vs feature).
- [ ] Sin imports cruzados entre features.
- [ ] Sin `any`; tipos generados.
- [ ] Estado de servidor solo en TanStack Query.
- [ ] Manejo 422/409/403.
- [ ] Accesible y con test.
