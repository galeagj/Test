# JARVIS OS — Roadmap (Propuesta Fase 0)

Desarrollo por fases, cada una completamente funcional antes de pasar a la siguiente. No se
arranca la Fase 1 hasta aprobar `architecture.md` y `database.md`.

## Fase 0 — Arquitectura (este entregable)

- [x] Analizar requisitos y elegir stack (`architecture.md`).
- [x] Diseñar modelo de datos (`database.md`).
- [x] Diseñar arquitectura de IA (`ai.md`).
- [x] Definir estructura de carpetas inicial.
- [x] Este roadmap.
- [ ] **Tu aprobación antes de seguir.**

## Fase 1 — MVP

Objetivo: gestión completa de áreas/proyectos/tareas + pantalla Today + Inbox, usable en el día
a día, sin IA todavía.

Entregables técnicos:
1. Setup del proyecto Next.js + TypeScript + Tailwind + shadcn/ui.
2. Prisma schema real + primera migración + seed (`Area`, `Project`, `Task`, `Subtask`, `Tag`,
   `User`).
3. Auth (NextAuth, un solo usuario real pero flujo de login funcional).
4. CRUD completo de Areas, Projects, Tasks, Subtasks (API + UI).
5. Priority Engine v1 (fórmula documentada en `architecture.md`), calculado on-read.
6. Pantalla **Today**: top 3-5 tareas recomendadas + lista de "planned for today".
7. Pantalla **Inbox**: captura rápida de texto libre → tarea sin clasificar (sin IA todavía;
   la interpretación automática es Fase 3, en Fase 1 el Inbox es una bandeja simple que después
   asignás a mano a Area/Project).
8. Dashboard básico (cockpit): saludo, focus del día, lista de today, nada de gráficos.
9. UI responsive, dark mode, atajos de teclado básicos (crear tarea, ir a Today, ir a Inbox).
10. Manifest PWA básico (instalable, sin push todavía).

Criterio de "hecho": podés reemplazar tu herramienta actual de tareas por esto para el día a
día, sin hábitos/rutinas/IA.

## Fase 2 — Hábitos, Rutinas y Revisión

1. Entidades `Habit`, `HabitLog`, `Routine`, `RoutineItem` + CRUD y UI.
2. Cálculo de streaks y completion rate.
3. Pantalla Today extendida: sección de hábitos del día.
4. Detección de proyectos estancados (`lastActivityAt` + umbral configurable).
5. Progreso de proyecto (% completado, tareas restantes/atrasadas, próxima tarea).
6. Calendario interno (`CalendarEvent`) — solo eventos manuales, sin integración externa aún.
7. Pantalla **Weekly Review** con datos duros (sin narrativa de IA todavía — eso es Fase 3).

## Fase 3 — JARVIS (asistente de IA)

1. `AIProvider` interface + implementación del proveedor elegido inicialmente (a definir en la
   revisión de esta propuesta, ej. Anthropic).
2. Registro de tools (lista completa en `ai.md`) conectado a la capa de dominio existente.
3. Chat UI (`/jarvis`) con historial de conversación (`AIConversation`/`AIMessage`).
4. Confirmación explícita para acciones sensibles (crear/borrar con impacto, aplicar un plan).
5. Interpretación automática del Inbox (texto libre → tarea estructurada con preview).
6. Smart Daily Plan (algoritmo determinístico + narración por IA, ver `ai.md`).
7. Reprogramación conversacional ("mové el workout a las 19", "hoy no puedo hacer X").
8. Resumen semanal narrado (Weekly Review con texto generado sobre los datos ya calculados).

## Fase 4 — Memoria, Integraciones, Notificaciones, Offline

1. Entidad `Memory` + pantalla **Memory** (ver, editar, eliminar, agregar).
2. Inyección de memoria relevante en el `systemPrompt` de JARVIS.
3. Notificaciones Web Push (deadlines, hábitos del día, tareas atrasadas) con límites anti-spam.
4. Integración de calendario externo — empezar por Google Calendar (OAuth + sync de solo
   lectura para que JARVIS considere eventos externos al planificar); Outlook queda documentado
   como siguiente proveedor con la misma interfaz.
5. Analytics reales (completion rate, overdue rate, consistencia de hábitos, tiempo por área),
   con filtros por día/semana/mes/área/proyecto.
6. Offline: Service Worker + IndexedDB (Dexie) para lectura y mutaciones básicas (completar
   tarea, crear tarea, registrar hábito) con cola de sync — arquitectura ya descrita en
   `architecture.md` §7.

## Fase 5 — Empaquetado y expansión

1. Empaquetado Windows con Tauri (mismo código, sin reescritura).
2. Evaluar si la PWA en Android alcanza o si conviene Capacitor para notificaciones nativas.
3. Explorar interacción por voz (Web Speech API como primer paso, sin comprometerse a nada más
   pesado todavía).
4. Soporte de proveedor de IA local (Ollama) implementando la interfaz `AIProvider` existente.
5. Iterar la fórmula del Priority Score con datos reales de uso.

## Fuera de alcance indefinido (no planificado, se evalúa si surge la necesidad real)

- Multi-usuario/colaboración.
- Funcionalidades específicas por videojuego (se mantiene Gaming como Area/Project genérico,
  sección 19 del pedido original).
- Integraciones más allá de Google/Outlook Calendar.
