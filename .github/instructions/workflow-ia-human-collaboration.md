---
description: "Use when defining or adjusting IA-Humano collaboration governance, delegation boundaries, and operating cadence in this workspace."
name: "IA + Humans Workflow"
---

# IA + Humans Workflow (Compacto)

## Proposito

Este archivo define guardrails de colaboracion IA-Humano para este workspace.
La version extendida del playbook vive en:
- .github/playbooks/workflow-ia-human-collaboration.md

## Politica De Carga De Contexto

- Este archivo es breve por diseno para reducir ruido contextual.
- Evitar instrucciones largas con applyTo global.
- Cargar el playbook largo solo cuando se pida governance, diseno de flujo, o refinamiento operativo.

## Reglas Operativas Base

1. IA propone y estructura; humano decide reglas de negocio y trade-offs.
2. Ninguna ambiguedad pasa de discovery a PRD sin pregunta explicita.
3. Todo requisito debe ser medible y testeable.
4. Dev lidera codigo critico; IA asiste con scaffolding, pruebas y refactor.
5. Cada bloque cierra con validacion PO/QA y actualizacion de decisiones.

## Capas Del Flujo

1. Descubrimiento
2. Sintesis
3. Ejecucion
4. Feedback continuo

## Entregables Minimos

- AS-IS
- TO-BE
- PRD
- DECISIONS
- BACKLOG

## Cuando Usar Este Archivo

- Definir o ajustar fronteras IA vs humano
- Diseñar cadencia de trabajo por fases
- Revisar trazabilidad entre requisitos, codigo y pruebas

Ultima actualizacion: 2026-03-27
