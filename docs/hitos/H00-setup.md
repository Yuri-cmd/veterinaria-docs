# H00 — Setup del proyecto

**Objetivo:** repositorio, entornos y CI listos para que cada hito posterior solo agregue dominio.
**Depende de:** D01 ✅ (ADR-0005). **Estado:** ⬜

### Entorno local (sin Docker)
- [x] MySQL 8.0.30 de Laragon activo; `utf8mb4_0900_ai_ci`.
- [ ] `sql_mode` estricto (`STRICT_ALL_TABLES`) verificado en el servidor.
- [ ] Crear BD `vms` y `vms_test`, usuario `vms` con permisos (sin `UPDATE/DELETE` sobre `audit_logs` en producción).
- [x] Usar Redis y Mailpit de Laragon; PHP 8.5 con `pdo_mysql`, `intl`, `gd`. La extensión `redis` no está en ese PHP: se usa el cliente Predis (`REDIS_CLIENT=predis`).

## Tareas

### Repositorio
- [x] Repos separados: `backend/` → Yuri-cmd/veterinaria-back, `frontend/` → Yuri-cmd/veterinaria-front. Git local con commit inicial y remoto configurado; **push pendiente de confirmación**. Monorepo raíz con `git init` (sin commit).
- [x] `.gitattributes` (LF + binarios) en `backend/` y `frontend/`; commits locales, sin push aún.
- [x] `.gitignore`, `.editorconfig` (existen en backend y frontend).
- [ ] Rama `main` protegida en GitHub (PR + CI obligatorio).
- [x] Plantilla de PR con checklist de Definition of Done (05-convenciones), en ambos repos.
- [x] Plantillas de issue: tarea de hito, bug, decisión, en ambos repos.

### Backend
- [x] `backend/` con Laravel 13.48 sobre PHP 8.5.5 de Laragon (`C:\laragon\bin\php\php-8.5.5-nts-Win32-vs17-x64`).
- [x] Conexión MySQL a `vms` (y `vms_test` creada) con `utf8mb4_0900_ai_ci`; migraciones iniciales ejecutadas.
- [x] `timezone => '+00:00'`, `strict => true` y modo `STRICT_ALL_TABLES` en `config/database.php`.
- [x] Versión de MySQL decidida: **8.0** (servidor activo 8.0.30 en Laragon). ADR-0005 actualizado.
- [ ] Nota: MySQL 8.0 llegó a fin de soporte (Oracle, abr-2026). Revisar migración a 8.4 LTS antes de producción (ver D11).
- [x] Redis para caché, colas y sesiones (Predis; verificado: la caché responde sobre Redis).
- [ ] Laravel Horizon: instalado y registrado, pero necesita pcntl/posix (solo Linux). Verificarlo cuando haya entorno Linux (servidor o CI); en local se usa `queue:work`.
- [x] Sanctum en modo SPA (cookie + CSRF): `POST /auth/login`, `POST /auth/logout` y `GET /auth/me` en `app/Modules/Auth`; migración de tokens aplicada.
- [x] Bloqueo progresivo de login por correo+IP (5 fallos → 1 min, luego 5 min, 15 min, 1 h) y respuesta idéntica para cuenta inexistente, contraseña errónea y usuario suspendido (C22, parte staff).
- [x] Usuarios con ULID y estado; hashing Argon2id; fechas `DATETIME(6)` con macro `timestampsUtc()` y prueba que impide `TIMESTAMP`.
- [x] Seeder de usuario de desarrollo solo con `APP_ENV=local`.
- [x] Pest 4.7.8 (plugin Laravel) — pruebas pasan; Larastan 3.16 nivel 6 sin errores; Pint sin cambios.
- [x] Laravel Boost instalado (exigido por `backend/CLAUDE.md`).
- [x] Estructura `app/Core` y `app/Modules` con módulo de ejemplo `Health`.
- [x] Rutas por módulo cargadas automáticamente (`app/Modules/*/Http/routes.php`). Migraciones y ServiceProvider por módulo: pendientes.
- [x] Errores de API en RFC 9457 (`application/problem+json`) y `X-Request-Id` en cada respuesta. 🆕 R17 (7 pruebas de API pasan)
- [x] `/api/v1/health` con BD, caché y almacenamiento (200 ok / 503 degradado). Pendiente: Redis y cola cuando se configuren. `/up` nativo de Laravel.
- [x] Generación OpenAPI (Scramble): documentación en `/docs/api` y exportación con `php artisan scramble:export --path=storage/api/openapi.json`.
- [x] Disco privado local (almacenamiento de Laravel) en uso. Se deja así por ahora, sin S3.
- [ ] Driver S3 para staging/producción: pendiente hasta tener un bucket.
- [x] Interfaz de IA intercambiable Gemini / OpenAI (ADR-0006): AiProvider, AI_DRIVER, reintentos y pruebas. Verificada con una llamada real a Gemini.
- [x] Pest arch: sin funciones de depuración, Core sin dependencias de módulos, controladores con sufijo `Controller`.

### Frontend
- [x] `frontend/` con Vite + React + TypeScript; `npm run build` OK.
- [x] ESLint, Vitest, Testing Library y Playwright (E2E del login en Chrome real: 3 pruebas). Pendiente: Prettier y correr el E2E en CI (necesita backend).
- [ ] TanStack Query, React Router, React Hook Form + Zod, shadcn/ui, i18n (es-PE).
- [x] Tipos de la API generados desde OpenAPI (`npm run api:types`).
- [x] Estructura `app/shared/entities/features` y `shared/ui/{atoms,molecules,organisms,templates}` según [10-arquitectura-frontend.md](../10-arquitectura-frontend.md) (organisms/templates aún vacíos).
- [x] `eslint-plugin-boundaries` v7 con reglas `app → features → entities → shared` y features aisladas entre sí (probado: un import cruzado se bloquea). Storybook pendiente.
- [x] Átomos: Button, Input, Badge, Spinner; moléculas: FormField, QuantityInput (valor + unidad). 7 pruebas pasan. Label queda dentro de FormField.
- [x] Enrutado (React Router) con inicio, login, ruta protegida (`RequireAuth`), 403 y 404; login con validación Zod, mensaje de bloqueo y redirección segura. Pendiente: selector de sede y menú por permisos (dependen de roles y sedes, H01).
- [x] Login con el diseño de Stitch (panel de marca + tarjeta, tokens claro/oscuro, Alatsi/Instrument Sans/Red Hat Mono, iconos Material Symbols autoalojados) y "Mantener sesión iniciada" de punta a punta (cookie de 14 días, `AUTH_REMEMBER_MINUTES`). Pendiente: foto y logo definitivos, interruptor de tema oscuro y recuperación de contraseña (H01; hoy el enlace indica pedirla al administrador).

### Infra local y CI
- [x] `.env.example` con MySQL (sin secretos). `phpunit.xml` prueba contra `vms_test`.
- [x] GitHub Actions escritos en cada repo: backend (Pint, Larastan, Pest con MySQL 8.0 de servicio) y frontend (lint, typecheck, test, build). **Pendiente verificar en el primer push.**
- [x] Dependabot en ambos repos (composer/npm semanal, GitHub Actions mensual). Auditoría `composer audit` / `npm audit` en CI: pendiente.
- [ ] Sentry configurado en ambos (DSN por entorno). Backend listo (inactivo sin DSN); falta el frontend.

### Documentación
- [ ] ADR-0001 a ADR-0005 aceptadas.
- [x] `README` con "cómo levantar en local en < 15 min" en backend y frontend.

## Criterios de aceptación
- [ ] Un desarrollador nuevo levanta backend + frontend siguiendo el README.
- [ ] CI corre en un PR y bloquea si falla lint, tipos o tests.
- [x] `/api/v1/health` responde estado de cada dependencia.
- [x] El frontend consume el endpoint de health con tipos generados (feature `system-health`, proxy de Vite hacia el backend).
