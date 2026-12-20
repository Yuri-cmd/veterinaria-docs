# ADR-0006 — IA con proveedor intercambiable (Gemini / OpenAI)

- **Estado:** Aceptada
- **Fecha:** 2026-12-20

## Contexto
El sistema usará IA generativa (por ejemplo, resúmenes o ayudas de redacción). Se parte con Gemini, pero no se quiere depender de un solo proveedor: precios, cuotas, disponibilidad y modelos cambian con frecuencia. Durante la integración, el modelo `gemini-2.5-flash` ya había sido retirado para cuentas nuevas y el endpoint dio 503 y timeouts de forma intermitente.

## Decisión
- El código de negocio depende solo de `App\Core\Ai\Contracts\AiProvider` y de los objetos neutrales `AiRequest` y `AiResponse`. Nunca importa clases de Gemini ni de OpenAI.
- Cada proveedor es una implementación (`GeminiProvider`, `OpenAiProvider`). `AiManager` elige cuál usar según `AI_DRIVER`.
- Cambiar de proveedor es cambiar `AI_DRIVER` (y la clave) en el `.env`, sin tocar código. Agregar uno nuevo es una clase más y una línea en `AiManager`.
- Las claves van en `API_KEY_GEMINI` y `API_KEY_OPENAI`, solo en el `.env` real; en `.env.example` quedan vacías.
- Los modelos son configurables (`AI_GEMINI_MODEL`, `AI_OPENAI_MODEL`). Por defecto se usa el alias `gemini-flash-latest`, que no caduca.
- Los fallos transitorios (timeout, 429, 5xx) se reintentan; todo error definitivo sale como `AiProviderException`, sin exponer el cuerpo de la respuesta del proveedor.

## Consecuencias
- Las pruebas simulan la red (`Http::fake`) y no consumen cuota.
- Lo que la IA devuelva es una sugerencia: nunca se escribe en un registro clínico sin que un profesional lo revise y lo confirme (ver ADR-0004).
- Antes de enviar datos a un proveedor externo hay que definir qué datos personales pueden salir (Ley 29733); queda como pendiente de validación legal.