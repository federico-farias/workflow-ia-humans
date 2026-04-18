---
name: qa-gate-validator
description: "Use when validating delivery readiness and quality gates. Trigger phrases: revisemos, validemos, QA, release readiness, go-live. Verifies acceptance criteria, business rules, regression risk, and generates a release recommendation with evidence."
---

# Skill: QA Gate Validator

## Objetivo

Validar si un incremento esta listo para liberar con evidencia verificable:
- Cumplimiento funcional.
- Cumplimiento de reglas de negocio.
- Riesgo de regresion.
- Recomendacion de salida.

## Jerarquia Y Compatibilidad

- Esta skill complementa, no reemplaza, a `.github/copilot-instructions.md`.
- Siempre debe respetar `WORKFLOW_MODE`, el artefacto de referencia vigente y las reglas globales de trazabilidad.
- Si existe contradiccion entre esta skill y una instruction del workspace, prevalece la instruction.

## Alcance

Usar esta skill para:
- Revisiones de calidad pre-release.
- Validaciones de sprint increment.
- Auditoria de criterios de aceptacion.

No usar esta skill para:
- Kickoff o discovery.
- Diseno de arquitectura.
- Implementacion de codigo como tarea principal.

## Flujo Operativo

1. Definir alcance de validacion
- Identificar artefacto objetivo: ticket, epica, bloque, fase o release.
- Listar fuentes de verdad: PRD, backlog, criterios de aceptacion, reglas de negocio.

2. Extraer criterios verificables
- Convertir AC y reglas en checklist binaria (pasa/no pasa).
- Marcar criterios no evaluables por falta de evidencia.

3. Ejecutar gates de calidad
- Gate funcional: comportamiento esperado vs AC.
- Gate de reglas de negocio: casos normales y edge cases.
- Gate de regresion: impactos laterales probables y mitigacion.
- Gate de evidencia: pruebas, logs, checklist y artefactos de soporte.

4. Clasificar hallazgos
- Critico: bloquea release.
- Mayor: requiere correccion antes de liberar.
- Menor: puede diferirse con riesgo aceptado.

5. Recomendar decision de salida
- Aprobado.
- Aprobado con riesgos.
- No aprobado.

6. Publicar reporte estandar
Usar el siguiente formato minimo:
- Scope validated
- Passed criteria
- Failed criteria
- Risks and severity
- Release recommendation

## Salidas Esperadas

- Reporte QA con evidencia trazable.
- Lista de riesgos priorizada por severidad.
- Recomendacion de release clara y accionable.

## Checklist De Calidad

- Cada criterio evaluado es medible y testeable.
- No se aprueba con hallazgos criticos abiertos.
- Riesgos documentados con mitigacion u owner.
- Recomendacion final coherente con evidencia.
