# JARVIS OS — Arquitectura (Propuesta Fase 0)

> Estado: **propuesta, pendiente de aprobación**. No hay código de aplicación todavía, solo esta documentación.

## 1. Resumen del problema

JARVIS OS es un "Personal Operating System" de un solo usuario que unifica tareas, proyectos,
hábitos, rutinas, planificación diaria y un asistente de IA con tool-calling. El requisito
central del producto no es "gestionar tareas" sino responder, en todo momento: **"¿qué debería
hacer ahora?"**.

Restricciones de diseño clave que condicionan la arquitectura:

- Debe mantenerlo **una sola persona** (vos). Prioridad absoluta: simplicidad y bajo costo de
  mantenimiento sobre "lo más escalable".
- Debe correr en **web, Android y Windows** compartiendo la mayor cantidad de código posible.
- Debe tener una **capa de IA con tool-calling** desacoplada del proveedor (OpenAI/Anthropic/
  Google/local).
- Debe poder evolucionar de "monolito simple" a features más avanzadas (offline, calendar
  sync, notificaciones push) sin reescrituras.

## 2. Stack elegido

| Capa | Elección | Alternativa considerada | Por qué |
|---|---|---|---|
| Lenguaje | TypeScript (estricto) | — | Type-safety end-to-end (DB → API → UI → AI tools), un solo lenguaje para todo el stack. |
| Framework app | **Next.js 14+ (App Router)** | Remix, SvelteKit, Expo+Node separado | Un solo proyecto sirve UI web, API y PWA. Server Actions/Route Handlers eliminan la necesidad de un backend separado. Ecosistema maduro, aburrido-en-el-buen-sentido. |
| UI | React + **Tailwind CSS** + shadcn/ui (Radix) | Chakra, Mantine | Tailwind = velocidad y consistencia visual sin diseñar un sistema desde cero; shadcn/ui da componentes accesibles (dialogs, command palette) sin ser una dependencia pesada — el código vive en el repo, no en `node_modules`. |
| Estado / data-fetching cliente | React Query (TanStack Query) | SWR, Redux | Cache, invalidación y estado "optimista" (marcar tarea completada al instante) con poco boilerplate. Necesario para que la app "se sienta rápida". |
| Base de datos | **PostgreSQL** | SQLite, MongoDB | Relacional porque el dominio es fuertemente relacional (Area→Project→Task→Subtask, dependencias, hábitos). JSON columns disponibles para campos flexibles (ej. AI memory metadata). |
| ORM | **Prisma** | Drizzle | Prisma gana por DX (Prisma Studio para inspeccionar datos personales rápido, migraciones declarativas simples de mantener en solitario). Drizzle es más "SQL-first" pero exige más disciplina manual; para un solo mantenedor, Prisma reduce fricción. |
| Auth | **NextAuth (Auth.js) v5** con Credentials/Email | Clerk, Supabase Auth | Self-hosted, sin dependencia de un servicio de terceros de pago, control total de los datos. Un solo usuario real hoy, pero el modelo de datos soporta multi-usuario a futuro sin refactor. |
| PWA | `next-pwa` / Service Worker manual + Web App Manifest | — | Instalable en Android y Windows/desktop (Chrome/Edge "Install app"), notificaciones push vía Web Push API, base para offline (Fase 4). |
| IA | Capa propia `AIProvider` (interfaz) + SDKs oficiales por proveedor | LangChain | LangChain agrega una capa de abstracción genérica que no necesitamos: el tool-calling nativo de Anthropic/OpenAI ya resuelve el 90% del caso de uso, y una interfaz propia de ~5 métodos es más fácil de mantener y debuggear que una librería con su propio framework de agentes. |
| Validación | Zod | — | Un solo schema sirve para validar inputs de API, inputs de tools de IA y formularios (`react-hook-form` + `zodResolver`). |
| Hosting (MVP) | **Vercel** (app) + **Neon** (Postgres serverless) | Docker self-host (VPS) | Cero-ops, deploy en minutos, tiers gratuitos suficientes para uso personal, HTTPS/dominios resueltos automáticamente. Migración a self-host (Docker Compose) queda documentada como alternativa si en el futuro preferís tener los datos 100% en tu infraestructura — el código no cambia, solo `DATABASE_URL` y el método de deploy. |
| Empaquetado desktop (Fase 5) | **Tauri** | Electron | Tauri reutiliza el mismo frontend web, produce un binario liviano (~10-20MB vs ~150MB de Electron) con notificaciones nativas de Windows, y no requiere reescribir nada de la app — apunta al mismo Next.js empaquetado como export estático o a la app desplegada. |
| Empaquetado mobile (Fase 5, si hiciera falta ir más allá de PWA) | Capacitor (wrapper de la misma PWA) | React Native | Solo si la PWA instalada en Android no alcanza (ej. necesitás notificaciones push nativas más confiables o acceso a APIs de hardware). Capacitor empaqueta el mismo código web; React Native exigiría un segundo front-end y se descarta explícitamente por el requisito de "no tres apps separadas". |

**Conclusión de arquitectura de plataformas:** un único proyecto Next.js + PWA cubre Web y
Android (instalable) desde el día 1. Windows y "app nativa Android" (si hiciera falta) llegan
en Fase 5 empaquetando la misma PWA con Tauri/Capacitor — **cero reescritura de lógica o UI**.

## 3. Arquitectura general (monolito modular)

No hay microservicios. Es un **monolito modular** dentro de un único proyecto Next.js:

```
┌─────────────────────────────────────────────────────────────┐
│                        Cliente (PWA)                          │
│  React UI · React Query · Service Worker · IndexedDB (Fase 4) │
└───────────────┬─────────────────────────────────────────────┘
                │ HTTPS (Route Handlers / Server Actions)
┌───────────────▼─────────────────────────────────────────────┐
│                       Next.js App (Vercel)                    │
│                                                                 │
│  ┌─────────────┐  ┌───────────────┐  ┌───────────────────┐   │
│  │  API layer   │  │ Domain/Service │  │   AI layer         │   │
│  │ (route       │→ │ layer          │← │ AIProvider (iface) │   │
│  │  handlers)   │  │ (priority      │  │ + tool registry    │   │
│  │              │  │  engine, plan  │  │ + memory service    │   │
│  │              │  │  generator...) │  │                     │   │
│  └──────┬───────┘  └───────┬───────┘  └──────────┬─────────┘   │
│         │                  │                      │             │
│         └──────────────────▼──────────────────────┘             │
│                    Prisma Client (data access)                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                  ┌─────────▼──────────┐
                  │  PostgreSQL (Neon)  │
                  └────────────────────┘
```

Capas:

1. **UI (`app/`)**: páginas y componentes React. "Tonta" — no contiene lógica de negocio, solo
   llama a la API vía hooks de React Query.
2. **API (`app/api/**/route.ts` o Server Actions)**: valida input (Zod), llama a la capa de
   dominio, devuelve DTOs. No contiene lógica de negocio compleja.
3. **Dominio/Servicios (`lib/domain/`)**: la lógica real — cálculo del Priority Score, generación
   del Smart Daily Plan, detección de proyectos estancados, cálculo de streaks de hábitos. Es
   pura TypeScript, testeable sin DB real (recibe repos/datos ya cargados).
4. **Datos (`lib/db/`)**: Prisma Client + repos delgados por entidad.
5. **IA (`lib/ai/`)**: interfaz `AIProvider`, implementaciones por proveedor, registro de tools,
   servicio de memoria. Los "tools" de IA llaman a la **misma capa de dominio** que usa la UI —
   nunca hay lógica duplicada entre "lo que hace un click" y "lo que hace JARVIS por lenguaje
   natural".

Esta separación es la que permite que, cuando pidas "mové el workout a las 19", la IA ejecute
literalmente la misma función `rescheduleTask()` que usaría un drag-and-drop en la UI.

## 4. Motor de prioridad (Priority Score)

Prioridad manual (P0–P3) es un input, no el resultado. El sistema calcula un score 0–100 por
tarea, recalculado cada vez que se lee la lista de "Today" (no se persiste como verdad
absoluta, se cachea).

```
PriorityScore =
    0.35 * ImportanceScore      // P0=100, P1=75, P2=50, P3=25
  + 0.30 * UrgencyScore         // según proximidad de deadline
  + 0.15 * OverdueBoost         // crece con días de atraso, cap en 100
  + 0.10 * DependencyBoost      // +boost si bloquea otras tareas de alta prioridad
  + 0.10 * ProjectWeight        // prioridad/importancia del proyecto padre

UrgencyScore =
    100                                    si no hay deadline           → 0
    100                                    si deadline es hoy o pasado  → 100
    100 * clamp((7 - días_hasta_deadline) / 7, 0, 1)   en otro caso

OverdueBoost = min(100, días_de_atraso * 15)

DependencyBoost = 40 si bloquea ≥1 tarea con ImportanceScore ≥ 75, si no 0

ProjectWeight = ImportanceScore del proyecto (misma escala P0–P3)
```

`EstimatedEffort` (duración) **no** entra en el score principal — una tarea importante y larga
no debe "perder" contra una corta y trivial. Se usa solo como criterio de **desempate** y como
input del Smart Daily Plan (para encajar tareas en el tiempo disponible del día).

Los pesos (`0.35, 0.30, 0.15, 0.10, 0.10`) viven en una constante versionada
(`lib/domain/priority.ts`) para poder ajustarlos sin tocar el resto del sistema, y quedan
documentados como v1 — se espera iterarlos con uso real.

## 5. Estructura de carpetas propuesta

```
jarvis-os/
├── docs/
│   ├── architecture.md
│   ├── database.md
│   ├── roadmap.md
│   └── ai.md
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── public/
│   ├── manifest.json          # PWA manifest
│   └── icons/
├── src/
│   ├── app/                                    # Next.js App Router
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── (app)/                              # rutas autenticadas
│   │   │   ├── today/                          # pantalla principal
│   │   │   ├── inbox/
│   │   │   ├── projects/[id]/
│   │   │   ├── areas/[id]/
│   │   │   ├── habits/
│   │   │   ├── routines/
│   │   │   ├── weekly-review/
│   │   │   ├── memory/
│   │   │   ├── analytics/
│   │   │   └── jarvis/                         # chat con el asistente
│   │   ├── api/
│   │   │   ├── tasks/
│   │   │   ├── projects/
│   │   │   ├── areas/
│   │   │   ├── habits/
│   │   │   ├── routines/
│   │   │   ├── ai/chat/
│   │   │   └── auth/[...nextauth]/
│   │   ├── manifest.ts
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/                                 # shadcn/ui primitives
│   │   ├── tasks/
│   │   ├── projects/
│   │   ├── habits/
│   │   ├── planner/
│   │   └── jarvis/                             # chat UI, command palette
│   ├── lib/
│   │   ├── domain/
│   │   │   ├── priority.ts                     # Priority Score engine
│   │   │   ├── planner.ts                      # Smart Daily Plan
│   │   │   ├── habits.ts                       # streaks, completion rate
│   │   │   ├── projects.ts                     # progress, stalled detection
│   │   │   └── weekly-review.ts
│   │   ├── ai/
│   │   │   ├── provider.ts                     # interfaz AIProvider
│   │   │   ├── providers/
│   │   │   │   ├── anthropic.ts
│   │   │   │   ├── openai.ts
│   │   │   │   └── google.ts
│   │   │   ├── tools/                          # un archivo por tool o grupo
│   │   │   ├── memory.ts
│   │   │   └── router.ts                       # selector de proveedor activo
│   │   ├── db/
│   │   │   ├── client.ts                       # Prisma singleton
│   │   │   └── repos/
│   │   ├── validation/                         # esquemas Zod compartidos
│   │   └── auth.ts
│   ├── hooks/                                  # React Query hooks
│   └── types/
├── tests/
│   ├── domain/
│   └── ai/
├── .env.example
├── next.config.js
├── tailwind.config.ts
└── package.json
```

## 6. Notificaciones (arquitectura, no implementación aún)

- **Web/PWA/Android**: Web Push API (VAPID keys) + Service Worker. Un único mecanismo cubre
  navegador de escritorio y PWA instalada en Android.
- **Windows nativo** (post-Tauri, Fase 5): Tauri expone notificaciones nativas del SO
  reutilizando el mismo evento de dominio (`NotificationEvent`) que dispara el Web Push — la
  capa de dominio no sabe ni le importa el canal de entrega.
- Reglas anti-spam desde el día 1 del diseño: máximo N notificaciones/día, agrupamiento
  ("3 tareas vencen hoy" en vez de 3 notificaciones), silenciar fuera de horario configurable.

## 7. Offline (arquitectura, implementación en Fase 4)

- Service Worker con estrategia *stale-while-revalidate* para lectura.
- IndexedDB (via Dexie.js) como cache local de tareas/hábitos de los últimos N días.
- Mutaciones offline (completar tarea, crear tarea) se encolan en IndexedDB con un `localId` y
  se sincronizan por una cola de sync (`/api/sync`) al recuperar conexión, con resolución de
  conflictos "last-write-wins" por `updatedAt` (suficiente para un solo usuario en un solo
  dispositivo activo a la vez).
- Esto se documenta ahora para que el schema de datos (ids, `updatedAt`, soft state) sea
  compatible desde el día 1, aunque no se implemente hasta Fase 4.

## 8. Riesgos y decisiones técnicas a validar

| Riesgo / decisión | Detalle | Mitigación propuesta |
|---|---|---|
| Alcance del asistente de IA | Tool-calling mal diseñado puede volverse frágil o hacer acciones no deseadas | Toda acción "destructiva" o ambigua (crear tarea con deadline importante, borrar algo) pasa por una confirmación explícita antes de ejecutar (ver sección Inbox/IA del pedido original). |
| Costo de API de IA | Uso conversacional diario puede generar costo variable | Empezar con un modelo económico (ej. Claude Haiku / GPT-4o-mini) para clasificación del Inbox y reservar el modelo más capaz solo para planificación/resúmenes semanales. |
| Un solo desarrollador/mantenedor | Cualquier complejidad extra es deuda técnica directa | Se prioriza Next.js + Prisma + Postgres precisamente por ser stack "aburrido" con enorme documentación y comunidad. |
| Multi-dispositivo con offline | Conflictos de sincronización | Fase 4, resolución simple last-write-wins; si en el futuro se usa desde 2+ dispositivos simultáneamente se puede revisar. |
| Vendor lock-in de IA | Pedido explícito de no atarse a un proveedor | Interfaz `AIProvider` desde el día 1 (Fase 3), aunque el MVP solo implemente un proveedor. |
| Vendor lock-in de hosting | Vercel + Neon son cómodos pero de terceros | Next.js y Postgres son portables por diseño; migrar a self-host (Docker) es un cambio de configuración, no de código. |

## 9. Qué NO se construye en el MVP (explícitamente fuera de alcance)

- Multi-usuario real (colaboración, compartir proyectos).
- Integraciones de calendario externas (Google/Outlook) — solo se deja el modelo de datos listo.
- App nativa de Android/Windows — se usa PWA.
- Offline completo — se deja preparado en el modelo de datos, se implementa en Fase 4.
- Notificaciones push — arquitectura documentada, implementación en Fase 4.
- Funcionalidades específicas de PoE2 u otros juegos — Gaming es un Area/Project genérico.
