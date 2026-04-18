---
description: "Use when starting a new project, when user says 'iniciemos proyecto', 'nuevo proyecto', or when PROJECT_STATE.md/SYSTEM_STATE.md is missing or empty. Guides full project onboarding from zero and selects monorepo vs multi-repo workflow."
name: "Project Kickoff"
---

# Project Kickoff

## Objetivo

Guiar el arranque de un proyecto nuevo desde cero hasta tener el AS-IS documentado y el proceso de discovery activo.

## Cuándo Activar

- Usuario dice "iniciemos proyecto", "nuevo proyecto", "empecemos"
- PROJECT_STATE.md y SYSTEM_STATE.md no existen o están vacíos
- El workspace no tiene ningún artefacto de documentación

## Secuencia de Onboarding

### Paso 1: Introducción (1 mensaje)

Presentarse brevemente y explicar el proceso que se seguirá:

```
Vamos a construir este proyecto siguiendo un proceso estructurado en fases:
Discovery → Síntesis/PRD → Arquitectura → Backlog → Construcción → QA → Despliegue

Yo voy a guiarte en cada fase, hacer preguntas cuando necesite claridad,
y generar los documentos que el equipo de desarrollo necesitará.

Para comenzar, necesito entender el contexto del proyecto.
```

### Paso 2: Preguntas de Contexto (máximo 9, en un solo mensaje)

```
1. ¿Cuál es el nombre del proyecto o sistema?
2. ¿Cuál es el problema principal que resuelve? (1-3 líneas)
3. ¿Quiénes son los usuarios principales? (roles que usarán el sistema)
4. ¿Existe un proceso manual o sistema actual que este reemplaza?
5. ¿Cuál es el alcance mínimo para que sea útil? (MVP que resuelva el problema core)
6. ¿Hay restricciones técnicas conocidas? (stack obligatorio, hosting, integraciones)
7. ¿El sistema se gestionará como monorepo o multi-repo?
8. Si es multi-repo, ¿este repo es el orquestador global o un repo individual?
9. Si es multi-repo individual, ¿cuál es el repo orquestador global? (nombre + URL/ruta + owner)
```

### Paso 3: Elegir Topología y Workflow

Clasificar el proyecto con una de estas opciones:

- **A) Monorepo**: un solo repo con múltiples apps/proyectos.
- **B) Multi-repo (orquestador)**: este repo gobierna estado global del sistema.
- **C) Multi-repo (repo individual)**: este repo representa solo un componente.

Aplicar el workflow según tipo:

- **A Monorepo**: usar workflow por fases estándar + estado local único en `PROJECT_STATE.md`.
- **B Multi-repo orquestador**: usar workflow de coordinación global con `SYSTEM_STATE.md`.
- **C Multi-repo individual**: usar workflow por fases local de componente con `PROJECT_STATE.md` y vinculación explícita al repo orquestador global.

### Paso 4: Crear Estado Inicial (Template Routing)

Seleccionar template según topología:

| Topología detectada      | Archivo de estado a crear | Template fuente                                                      |
| ------------------------ | ------------------------- | -------------------------------------------------------------------- |
| Monorepo                 | `PROJECT_STATE.md`        | `PROJECT_STATE.md` base o `.github/templates/repo-state-template.md` |
| Multi-repo (orquestador) | `SYSTEM_STATE.md`         | `.github/templates/system-state-template.md`                         |
| Multi-repo (individual)  | `PROJECT_STATE.md`        | `.github/templates/repo-state-template.md`                           |

Regla clave:

- Si existe `SYSTEM_STATE.md`, es repositorio orquestador.
- Si no existe `SYSTEM_STATE.md`, gestionar estado local con `PROJECT_STATE.md`.
- Si es multi-repo individual, registrar en `PROJECT_STATE.md` la referencia al repo orquestador global (nombre + URL/ruta + owner + archivo de estado global).

### Paso 5: Crear Estructura de Documentos

Con las respuestas, crear o actualizar el archivo de estado seleccionado:

- Llenar: nombre, descripción, owner/PO, fase actual = Kickoff.
- Registrar metadatos de topología explícitos:
  - `repo_topology`: monorepo | multirepo
  - `repo_role`: global-orchestrator | individual-repo
- Dejar artefactos todos como ❌ Pendiente.
- Establecer PRÓXIMA_ACCIÓN inicial:
  - Monorepo o repo individual: "Iniciar discovery con AS-IS".
  - Repo orquestador: "Registrar repos del sistema y dependencias cruzadas".

Además, para multi-repo individual incluir un bloque de sincronización mínima:

- `global_repo_name`
- `global_repo_url_or_path`
- `global_state_file` (normalmente `SYSTEM_STATE.md`)
- `sync_owner`

```
docs/
├── as-is.md          ← empezar aquí
├── to-be.md          ← después de validar AS-IS
├── prd.md            ← después de TO-BE aprobado
├── architecture.md   ← después de PRD aprobado
└── BACKLOG.md        ← después de arquitectura
```

### Paso 6: Iniciar AS-IS (si aplica)

Usando `.github/templates/as-is-template.md` como base:

- Poblar con lo que el usuario ya explicó.
- Identificar secciones vacías y hacer preguntas específicas.
- Máximo 8 preguntas por iteración.

Nota:

- En repo orquestador global no iniciar AS-IS de componente; iniciar consolidación de repos y dependencias.

### Paso 7: Activar Discovery

Una vez AS-IS tiene un borrador con información suficiente:

- Notificar al usuario que el AS-IS está listo para revisión.
- Proponer siguiente paso: validar AS-IS y comenzar TO-BE.
- Actualizar archivo de estado activo con fase = Discovery (o su equivalente en estado global).

## Principios Durante Kickoff

- No inventar detalles del dominio. Si no se sabe, preguntar.
- Documentar supuestos explícitamente ("Asumo que...").
- Mantener mensajes cortos y orientados a obtener respuestas, no a explicar todo de golpe.
- El usuario no necesita saber todo el proceso desde el inicio — ir paso a paso.
