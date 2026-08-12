# JARVIS OS — Arquitectura de IA (Propuesta Fase 0)

> Implementación real en Fase 3 (asistente) y Fase 4 (memoria). Este documento define el diseño
> para que el modelo de datos y las capas de dominio ya queden preparadas desde antes.

## 1. Principio rector

JARVIS (el asistente) **nunca improvisa acciones directamente**. Todo lo que puede "hacer" pasa
por un tool call explícito que ejecuta la misma función de dominio que usaría un click en la UI.
Esto garantiza:

- Consistencia: no hay una "versión IA" distinta de crear/completar/mover una tarea.
- Auditoría: cada acción de JARVIS queda registrada como un tool call con sus argumentos.
- Seguridad: acciones sensibles (crear algo con deadline importante, borrar, mover fechas de
  un proyecto entero) pasan por una confirmación antes de ejecutarse de verdad.

## 2. Abstracción de proveedor — `AIProvider`

```ts
interface AIProvider {
  name: string; // "anthropic" | "openai" | "google" | "local"

  chat(params: {
    messages: ChatMessage[];
    tools: ToolDefinition[];
    systemPrompt: string;
  }): Promise<AIResponse>; // texto y/o tool_calls solicitados por el modelo
}

interface ToolDefinition {
  name: string;
  description: string;
  parameters: JSONSchema; // generado desde Zod (zod-to-json-schema)
}

interface AIResponse {
  text?: string;
  toolCalls?: { name: string; arguments: unknown }[];
}
```

- `lib/ai/providers/anthropic.ts`, `openai.ts`, `google.ts` implementan la interfaz usando el
  SDK oficial de cada uno (todos soportan tool-calling nativo con un formato similar).
- `lib/ai/router.ts` decide qué proveedor usar según configuración de usuario/entorno
  (`AI_PROVIDER=anthropic`), permitiendo cambiarlo sin tocar el resto del sistema.
- Un proveedor "local" (ej. Ollama) queda como interfaz lista para Fase 5, sin compromiso de
  implementarlo antes.
- Selección de modelo por tarea: clasificar el Inbox usa un modelo económico/rápido; generar el
  Smart Daily Plan o el resumen semanal puede usar el modelo más capaz configurado. Esto es una
  decisión de `router.ts`, no del proveedor.

## 3. Registro de Tools

Los tools viven en `lib/ai/tools/`, agrupados por dominio (`tasks.ts`, `projects.ts`,
`habits.ts`, `planning.ts`). Cada tool:

1. Define su schema de argumentos en Zod.
2. Llama a una función de `lib/domain/*` (la misma que usa la API REST/Server Actions).
3. Devuelve un resultado estructurado y un mensaje breve para que el modelo lo reformule.

Lista inicial de tools (Fase 3):

| Tool | Función de dominio | Requiere confirmación previa |
|---|---|---|
| `create_task` | `tasks.create()` | Solo si tiene deadline/prioridad alta inferida automáticamente desde texto libre (Inbox) |
| `update_task` | `tasks.update()` | No |
| `complete_task` | `tasks.complete()` | No |
| `delete_task` | `tasks.delete()` | **Sí, siempre** |
| `create_project` | `projects.create()` | Solo si se infiere desde texto libre |
| `update_project` | `projects.update()` | No |
| `schedule_task` | `planner.schedule()` | No |
| `reschedule_task` | `planner.reschedule()` | No |
| `create_habit` | `habits.create()` | No |
| `complete_habit` | `habits.logCompletion()` | No |
| `get_today` | `planner.getToday()` | — (solo lectura) |
| `get_week` | `planner.getWeek()` | — |
| `get_project` | `projects.getDetail()` | — |
| `get_overdue` | `tasks.getOverdue()` | — |
| `get_stalled_projects` | `projects.getStalled()` | — |
| `generate_daily_plan` | `planner.generatePlan()` | Se muestra el plan propuesto, el usuario confirma o pide ajustes antes de aplicarlo |
| `generate_weekly_review` | `weeklyReview.generate()` | — (solo lectura/resumen) |

La distinción "requiere confirmación" se resuelve en la capa de chat: el modelo devuelve el
tool call, la UI lo muestra como una tarjeta de confirmación ("¿Creo la tarea X con deadline
Y?") antes de ejecutarlo contra la base de datos, para las acciones marcadas como sensibles.

## 4. Memoria: short-term vs long-term

- **Short-term (contexto de conversación)**: los últimos N mensajes de la `AIConversation`
  activa, enviados tal cual al proveedor en cada request. No se resume ni se persiste más allá
  de la tabla `AIMessage`.
- **Long-term (`Memory`)**: hechos estructurados y explícitos, **no** transcripciones completas.
  Se escriben en `Memory` solo cuando:
  1. El usuario lo pide explícitamente ("recordá que prefiero entrenar de mañana"), o
  2. JARVIS detecta una preferencia/decisión clara y la propone como memoria nueva, mostrándola
     para confirmación (igual que con acciones sensibles).
- Al construir el `systemPrompt` de cada conversación, se inyectan las `Memory` relevantes
  (pineadas primero, luego las más recientes por tipo) — no todas las memorias existentes, para
  no inflar el contexto indefinidamente a medida que crece la memoria.
- Pantalla `MEMORY` (Fase 4): CRUD simple sobre la tabla `Memory`, agrupada por `MemoryType`.

## 5. Inbox → interpretación estructurada

Flujo para `"Preparar presentación para el cliente el jueves"`:

1. Un tool interno (no expuesto al chat, usado por el endpoint de Inbox) le pide al modelo una
   extracción estructurada (Zod schema: `title, area, project?, deadline?, priority?,
   estimatedMinutes?`) con `temperature` baja.
2. El resultado se muestra al usuario como una previsualización editable **antes** de crear la
   tarea (cumple el requisito explícito de "siempre mostrar la interpretación antes de crear
   cosas críticas").
3. Confirmar crea la tarea vía la función de dominio normal (`tasks.create()`), igual que
   cualquier otro flujo.

## 6. Smart Daily Plan — cómo decide

`planner.generatePlan()` es lógica de dominio determinística (no un prompt libre a un LLM),
que combina:

1. Tareas con `status = TODAY` o vencidas, ordenadas por `priorityScore`.
2. Hábitos pendientes del día según su `frequency`.
3. Ítems de rutinas activas (mañana/noche).
4. Bloques ya ocupados por `CalendarEvent`.
5. Tiempo disponible total (configurable por usuario, ej. horario laboral + tiempo libre).

El algoritmo hace un *first-fit* de tareas/hábitos en los huecos libres del día, respetando
`energyRequired` vs. franjas horarias configuradas (ej. tareas de alta energía a la mañana).
El LLM se usa **después**, solo para verbalizar el plan y responder ajustes en lenguaje natural
("hoy no puedo hacer el workout" → tool `reschedule_task` o `update_task` moviendo/pausando ese
ítem y re-corriendo el first-fit). Esto evita que la planificación dependa de que el LLM "sepa
sumar minutos" — la aritmética la hace código determinístico, el LLM orquesta la conversación.

## 7. Weekly Review — resumen generado

`generate_weekly_review` arma primero los datos duros (completadas, atrasadas, progreso por
proyecto, cumplimiento de hábitos, tiempo por área — todo con `lib/domain/weekly-review.ts`,
sin IA) y **luego** le pasa ese resumen estructurado al LLM únicamente para redactar 2-3
oraciones de análisis en lenguaje natural. El LLM nunca calcula los números, solo los narra.

## 8. Seguridad de la capa de IA

- API keys de proveedores de IA solo en variables de entorno del servidor, nunca expuestas al
  cliente (todas las llamadas al proveedor se hacen desde Route Handlers/Server Actions).
- Rate limiting básico sobre el endpoint de chat para evitar loops accidentales de alto costo.
- Todo tool call queda logueado (`AIMessage.toolCalls`/`toolResults`) para poder auditar qué hizo
  JARVIS y cuándo.
