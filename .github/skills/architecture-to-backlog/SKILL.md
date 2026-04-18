---
name: architecture-to-backlog
description: "Use when converting approved architecture into executable backlog and tickets. Trigger phrases: refinar backlog, crear tickets, bajar a tareas, pasar de arquitectura a implementacion. Requires PRD and architecture approved. Produces epics, ticket slices, acceptance criteria, DoD, and dependency ordering."
---

# Skill: Architecture To Backlog

## Objetivo

Transformar arquitectura aprobada en backlog ejecutable y tickets delegables, con trazabilidad a requerimientos y criterios verificables.

## Jerarquia Y Compatibilidad

- Esta skill complementa, no reemplaza, a `.github/copilot-instructions.md`.
- Siempre debe respetar `WORKFLOW_MODE`, el archivo de estado activo y las reglas de avance por fases.
- Si existe contradiccion entre esta skill y una instruction del workspace, prevalece la instruction.

## Prerrequisitos

- `docs/prd.md` aprobado.
- `docs/architecture.md` aprobado.
- RFs, RBs y alcance de MVP definidos.

Si falta algun prerrequisito, detener y pedir completar antes de continuar.

## Alcance

Usar esta skill para:
- Refinar epicas a tickets implementables.
- Definir orden de construccion por dependencias.
- Crear criterios de aceptacion y DoD por ticket.

No usar esta skill para:
- Discovery o definicion de producto inicial.
- Diseno arquitectonico desde cero.
- QA de release.

## Flujo Operativo

1. Inventariar insumos
- Extraer RFs y RBs del PRD.
- Extraer componentes, interfaces y restricciones de arquitectura.
- Identificar alcance MVP y fuera de alcance.

2. Definir bloques de construccion
- Agrupar por capacidades verticales.
- Proponer secuencia por valor y riesgo.
- Marcar dependencias tecnicas y funcionales.

3. Crear epicas trazables
- Cada epica debe mapear a RFs/RBs.
- Prioridad MoSCoW explicita.
- Criterios de salida por epica.

4. Descomponer a tickets delegables
- Tamano pequeno y ejecutable en 1 a 2 dias idealmente.
- Una responsabilidad principal por ticket.
- Dependencias y orden claros.

5. Especificar calidad minima por ticket
- Criterios de aceptacion testables.
- Definition of Done minima:
  - AC satisfechos.
  - Tests agregados/actualizados.
  - Documentacion relevante actualizada.
  - Sin TODOs abiertos sin owner y fecha.

6. Publicar backlog operativo
- Actualizar `docs/BACKLOG.md`.
- Crear tickets siguiendo `.github/templates/ticket-template.md`.
- Registrar riesgos y bloqueos.

## Salidas Esperadas

- Backlog con epicas y tickets listos para ejecucion.
- Trazabilidad explicita RF/RB -> epica -> ticket.
- Orden de implementacion por dependencias.
- Criterios de aceptacion y DoD en cada ticket.

## Checklist De Calidad

- Ningun ticket ambiguo o sin criterio verificable.
- Cada ticket tiene owner sugerido y estimacion inicial.
- Dependencias explicitas y sin ciclos.
- Cobertura de Must Have del MVP garantizada.
