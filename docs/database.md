# JARVIS OS — Modelo de Datos (Propuesta Fase 0)

> Prisma schema ilustrativo para revisión. Se crea el proyecto Prisma real (`prisma/schema.prisma`
> + migraciones + seed) recién en Fase 1, una vez aprobada esta propuesta.

## Principios de diseño

- Todo pertenece, directa o indirectamente, a un `User` (preparado para multi-usuario futuro
  aunque hoy exista uno solo).
- `Area` es el único nivel obligatorio de clasificación de alto nivel. `Project` es opcional
  para una `Task` (podés tener tareas sueltas dentro de un Area, ej. "Familia").
- `Habit` es una entidad propia, **no** una `Task` recurrente — evita duplicar el modelo de
  completion/streak de una tarea normal.
- Todas las entidades mutables tienen `createdAt`/`updatedAt` (necesario para sync offline
  futuro y para detección de "stalled projects").
- Enums en vez de strings libres para estado/prioridad — necesario para que el Priority Engine
  y las tools de IA sean confiables.

## Diagrama de entidades (relaciones principales)

```
User 1──* Area 1──* Project 1──* Task 1──* Subtask
                         │           │
                         │           ├──* TaskDependency (self-relation many-to-many)
                         │           ├──* TimeEntry
                         │           └──* Tag (many-to-many via TaskTag)
                         │
                         ├──* Milestone
                         └──* Goal

User 1──* Habit 1──* HabitLog
User 1──* Routine 1──* RoutineItem (→ Task o Habit, polimórfico controlado)
User 1──* CalendarEvent
User 1──* Memory
User 1──* AIConversation 1──* AIMessage
```

## Entidades

### User
```
id            String   @id @default(cuid())
email         String   @unique
passwordHash  String?              // null si usa magic link / OAuth
name          String
timezone      String   @default("America/Argentina/Buenos_Aires")
preferences   Json     @default("{}")   // horario de trabajo, energía por franja, etc.
createdAt     DateTime @default(now())
updatedAt     DateTime @updatedAt
```

### Area
```
id          String   @id @default(cuid())
userId      String
name        String              // "Work", "Consulting", "Health", "Music", "Gaming"...
color       String              // para UI
icon        String?
isArchived  Boolean  @default(false)
order       Int      @default(0)
createdAt   DateTime @default(now())
updatedAt   DateTime @updatedAt

projects    Project[]
tasks       Task[]              // tareas sueltas del área, sin proyecto
habits      Habit[]
```

### Project
```
id            String        @id @default(cuid())
userId        String
areaId        String
name          String
description   String?
goal          String?
status        ProjectStatus @default(ACTIVE)   // ACTIVE, PAUSED, COMPLETED, ARCHIVED
priority      Priority      @default(P2)
deadline      DateTime?
lastActivityAt DateTime?    // se actualiza al completar tareas → detección de stalled
order         Int           @default(0)
createdAt     DateTime      @default(now())
updatedAt     DateTime      @updatedAt

tasks         Task[]
milestones    Milestone[]
```

### Milestone
```
id          String   @id @default(cuid())
projectId   String
title       String
dueDate     DateTime?
completedAt DateTime?
order       Int      @default(0)
```

### Goal
```
id          String    @id @default(cuid())
userId      String
areaId      String?
projectId   String?
title       String
targetDate  DateTime?
status      GoalStatus @default(ACTIVE)   // ACTIVE, ACHIEVED, ABANDONED
createdAt   DateTime  @default(now())
```
> `Goal` es intencionalmente liviano en el MVP (sección 27: no sobre-diseñar) — cubre pedidos
> como "quiero terminar este proyecto en 3 semanas" sin duplicar todo lo que ya hace `Project`.

### Task
```
id                String       @id @default(cuid())
userId            String
areaId            String                       // denormalizado para queries de "Today" rápidas
projectId         String?
parentTaskId      String?                      // para dependencias jerárquicas simples, opcional
title             String
description       String?
status            TaskStatus   @default(INBOX)  // INBOX, PLANNED, TODAY, IN_PROGRESS, WAITING, COMPLETED, ARCHIVED
priority          Priority     @default(P2)     // P0..P3, manual
priorityScore     Float?                        // calculado, cacheado (ver architecture.md)
scheduledDate     DateTime?                     // fecha planificada
scheduledStartTime DateTime?                    // hora dentro del día, para el planner
deadline          DateTime?
estimatedMinutes  Int?
energyRequired    Energy?                       // LOW, MEDIUM, HIGH
recurrenceRule    String?                       // RRULE (iCal) para recurrencia
completedAt       DateTime?
notes             String?
createdAt         DateTime     @default(now())
updatedAt         DateTime     @updatedAt

subtasks          Subtask[]
tags              TaskTag[]
timeEntries       TimeEntry[]
blockedBy         TaskDependency[] @relation("BlockedTask")
blocks            TaskDependency[] @relation("BlockingTask")
```

### TaskDependency
```
id            String @id @default(cuid())
blockingTaskId String            // esta tarea debe completarse primero
blockedTaskId  String            // esta tarea depende de la anterior
@@unique([blockingTaskId, blockedTaskId])
```

### Subtask
```
id          String   @id @default(cuid())
taskId      String
title       String
completed   Boolean  @default(false)
order       Int      @default(0)
```

### Tag / TaskTag
```
Tag:      id, userId, name, color
TaskTag:  taskId, tagId   (tabla de unión)
```

### Habit
```
id              String   @id @default(cuid())
userId          String
areaId          String
name            String              // "Exercise", "Meditation", "Guitar"...
frequency       HabitFrequency       // DAILY, WEEKLY, X_TIMES_PER_WEEK, CUSTOM_DAYS
targetDaysOfWeek Int[]               // [1,3,5] si aplica
targetPerWeek    Int?                // si frequency = X_TIMES_PER_WEEK
targetDurationMinutes Int?
currentStreak    Int      @default(0)
bestStreak       Int      @default(0)
isArchived       Boolean  @default(false)
createdAt        DateTime @default(now())

logs             HabitLog[]
```

### HabitLog
```
id          String   @id @default(cuid())
habitId     String
date        DateTime               // día (sin hora) al que corresponde el log
completed   Boolean  @default(true)
durationMinutes Int?
note        String?
createdAt   DateTime @default(now())
@@unique([habitId, date])
```

### Routine / RoutineItem
```
Routine:
  id, userId, name ("Morning Routine"), timeOfDay (MORNING/AFTERNOON/EVENING/CUSTOM),
  order, isActive

RoutineItem:
  id, routineId, order,
  refType (TASK_TEMPLATE | HABIT),   // qué representa este ítem
  habitId String?                    // si refType = HABIT
  title String?, estimatedMinutes Int?   // si refType = TASK_TEMPLATE (genera una Task al "activar" la rutina)
```
> Una rutina no ejecuta tareas por sí sola: al "iniciar" la rutina del día, el sistema
> instancia las `Task` correspondientes a sus `TASK_TEMPLATE` items (si no existen ya para hoy)
> y marca los `HABIT` items como hábitos a registrar. Esto evita modelar un tercer concepto de
> "unidad de trabajo" además de Task y Habit.

### Tag, CalendarEvent
```
CalendarEvent:
  id, userId, title, startAt, endAt, source (INTERNAL | GOOGLE | OUTLOOK),
  externalId String?,   // id en el proveedor externo, null si es interno
  taskId String?,       // opcional: vínculo a una Task planificada como evento
  createdAt, updatedAt
```

### Memory
```
id          String       @id @default(cuid())
userId      String
type        MemoryType                 // PREFERENCE, GOAL, PROJECT_CONTEXT, RULE, DECISION
content     String                     // texto de la memoria, en lenguaje natural
sourceConversationId String?           // de qué conversación con JARVIS surgió, si aplica
isPinned    Boolean      @default(false)
createdAt   DateTime     @default(now())
updatedAt   DateTime     @updatedAt
```

### AIConversation / AIMessage
```
AIConversation:
  id, userId, title, createdAt, updatedAt

AIMessage:
  id, conversationId, role (USER | ASSISTANT | TOOL),
  content String,
  toolCalls Json?,      // qué tools se invocaron y con qué args
  toolResults Json?,
  createdAt
```

### TimeEntry
```
id          String   @id @default(cuid())
userId      String
taskId      String?
areaId      String              // denormalizado para reportes de "tiempo por área"
startedAt   DateTime
endedAt     DateTime?
durationMinutes Int?            // calculado al cerrar, o ingresado manualmente
source      TimeEntrySource     // TIMER | MANUAL | HABIT_LOG
```

## Enums

```
enum Priority       { P0 P1 P2 P3 }
enum TaskStatus     { INBOX PLANNED TODAY IN_PROGRESS WAITING COMPLETED ARCHIVED }
enum ProjectStatus  { ACTIVE PAUSED COMPLETED ARCHIVED }
enum GoalStatus      { ACTIVE ACHIEVED ABANDONED }
enum Energy          { LOW MEDIUM HIGH }
enum HabitFrequency  { DAILY WEEKLY X_TIMES_PER_WEEK CUSTOM_DAYS }
enum MemoryType      { PREFERENCE GOAL PROJECT_CONTEXT RULE DECISION }
enum TimeEntrySource { TIMER MANUAL HABIT_LOG }
```

## Índices relevantes (rendimiento de "Today" y planner)

- `Task(userId, status, scheduledDate)` — query principal de la pantalla Today.
- `Task(userId, deadline)` — detección de atrasadas.
- `Project(userId, lastActivityAt)` — detección de proyectos estancados.
- `HabitLog(habitId, date)` — ya cubierto por el `@@unique`, sirve también como índice.

## Seed data (Fase 1)

El seed inicial crea, para tu usuario:
- Areas: Work, Consulting, Health, Learning, Music, Gaming, Personal.
- 1-2 proyectos de ejemplo por área (los que mencionaste: Outbound Strategy, Guitar Practice,
  Path of Exile 2, etc.) para no arrancar con una pantalla vacía.
- Hábitos: Exercise, Meditation, Reading, Guitar, Bass, Walking.
- Una Morning Routine y una Evening Routine de ejemplo, editables.
