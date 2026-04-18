---
name: kickoff-topology-router
description: "Use when starting a new project or onboarding from zero. Trigger phrases: iniciemos proyecto, nuevo proyecto, empecemos. Also use when PROJECT_STATE.md or SYSTEM_STATE.md is missing/empty in PROJECT_EXECUTION mode. Routes topology (monorepo vs multi-repo), creates initial state file, and sets explicit next action."
---

# Skill: Kickoff Topology Router

## Objetivo

Iniciar proyectos desde cero con una ruta determinista:
- Detectar modo operativo.
- Clasificar topologia del repositorio.
- Crear estado inicial correcto.
- Dejar proxima accion explicita para continuar.

## Jerarquia Y Compatibilidad

- Esta skill complementa, no reemplaza, a `.github/copilot-instructions.md`.
- Siempre debe respetar `WORKFLOW_MODE`, la secuencia de fases y las reglas globales del workspace.
- Si existe contradiccion entre esta skill y una instruction del workspace, prevalece la instruction.

## Alcance

Usar esta skill para:
- Kickoff de proyecto.
- Repos sin archivo de estado.
- Reanudacion temprana cuando no hay trazabilidad inicial.

No usar esta skill para:
- Implementacion de features.
- QA de entregables.
- Refinar arquitectura con PRD ya aprobado.

## Flujo Operativo

1. Verificar modo operativo
- Leer `.workflow-mode.env` siguiendo las reglas del workspace.
- Si no existe, asumir `PROJECT_EXECUTION`.
- Si el modo es `WORKFLOW_TOOLING`, no iniciar onboarding de producto. Proponer cambiar a `PROJECT_EXECUTION` si la intencion del usuario es iniciar proyecto.

2. Recolectar contexto inicial (maximo 9 preguntas)
- Nombre del proyecto.
- Problema que resuelve.
- Usuarios principales.
- AS-IS actual o sistema reemplazado.
- Alcance MVP.
- Restricciones tecnicas.
- Topologia esperada (monorepo o multi-repo).
- Si multi-repo, rol de este repo (orquestador o individual).
- Referencia al repo global (si aplica).

3. Clasificar topologia
- A) Monorepo.
- B) Multi-repo orquestador global.
- C) Multi-repo individual.

4. Seleccionar archivo de estado y template
- A) Crear `PROJECT_STATE.md` con `.github/templates/repo-state-template.md`.
- B) Crear `SYSTEM_STATE.md` con `.github/templates/system-state-template.md`.
- C) Crear `PROJECT_STATE.md` con `.github/templates/repo-state-template.md` y completar vinculacion global.

5. Crear estructura documental minima
- Crear carpeta `docs/` si no existe.
- En monorepo o repo individual: preparar `docs/as-is.md` como primer artefacto.
- En orquestador: registrar repos, dependencias cruzadas y gate global siguiente.

6. Inicializar estado
- Fase inicial: `Kickoff`.
- Artefactos en pendiente.
- `PROXIMA_ACCION` concreta y ejecutable.
- Entrada de historial con fecha y resumen de 1 linea.

7. Confirmar salida
- Informar archivo creado/actualizado.
- Mostrar topologia seleccionada.
- Confirmar siguiente paso recomendado.

## Salidas Esperadas

- Estado activo creado y consistente (`PROJECT_STATE.md` o `SYSTEM_STATE.md`).
- Topologia del repo explicita.
- Proxima accion clara para la siguiente sesion.

## Checklist De Calidad

- Modo operativo validado antes de actuar.
- Topologia explicita y consistente con el estado.
- No hay decisiones de negocio inventadas.
- Proxima accion no ambigua.
- Historial actualizado.
