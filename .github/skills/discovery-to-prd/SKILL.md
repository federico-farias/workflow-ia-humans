---
name: discovery-to-prd
description: "Use when gathering, refining, and documenting product requirements from AS-IS to TO-BE to PRD. Trigger phrases: discovery, levantar requerimientos, refinar requerimientos, armar PRD, pasar de as-is a to-be. Produces validated artifacts, explicit assumptions, measurable requirements, and MVP prioritization."
---

# Skill: Discovery To PRD

## Objetivo

Guiar discovery de producto de forma estructurada desde contexto operativo actual hasta un PRD aprobable y testeable.

## Jerarquia Y Compatibilidad

- Esta skill complementa, no reemplaza, a `.github/copilot-instructions.md`.
- Siempre debe respetar `WORKFLOW_MODE`, la fuente de verdad documental y la secuencia del workflow.
- Si existe contradiccion entre esta skill y una instruction del workspace, prevalece la instruction.

## Prerrequisitos

- Contexto minimo del problema y usuarios principales.
- Modo operativo compatible con ejecucion de proyecto (`PROJECT_EXECUTION`). En `WORKFLOW_TOOLING`, usar esta skill solo para disenar o refinar el workflow, no para avanzar un proyecto real.

Si falta contexto critico, detener y preguntar antes de asumir.

## Alcance

Usar esta skill para:
- Levantar y validar AS-IS.
- Definir TO-BE consistente y orientado a valor.
- Consolidar PRD con RF, RNF, RB y criterios de aceptacion.

No usar esta skill para:
- Diseno tecnico detallado de arquitectura.
- Implementacion de codigo.
- QA final de release.

## Flujo Operativo

1. Alinear problema y objetivos
- Identificar problema principal, usuarios, restricciones y alcance MVP.
- Explicitar supuestos iniciales y riesgos de informacion faltante.

2. Construir AS-IS
- Documentar actores, flujos actuales, datos, excepciones y volumen.
- Validar con el humano que el AS-IS refleja realidad operativa.
- Mantener preguntas abiertas maximo 8 por iteracion.

3. Diseñar TO-BE
- Definir flujos futuros, estados de dominio y reglas de negocio.
- Traducir mejoras esperadas en comportamientos verificables.
- Confirmar consistencia interna antes de pasar a PRD.

4. Consolidar PRD
- RF con criterios de aceptacion testeables.
- RNF medibles (seguridad, rendimiento, privacidad, usabilidad).
- Reglas de negocio numeradas y trazables.
- Modelo de datos conceptual y cobertura de flujos.

5. Priorizar MVP
- Aplicar MoSCoW sobre RF.
- Identificar fuera de alcance v1.
- Definir roadmap inicial por fases.

6. Publicar artefactos
- `docs/as-is.md`
- `docs/to-be.md`
- `docs/prd.md`

7. Cerrar con decision
- Solicitar aprobacion explicita del PRD.
- Registrar decisiones abiertas pendientes para arquitectura.

## Salidas Esperadas

- AS-IS validado por negocio.
- TO-BE coherente y sin contradicciones.
- PRD trazable, medible y listo para arquitectura.
- Lista de decisiones pendientes explicita.

## Checklist De Calidad

- Ningun RF sin criterio de aceptacion verificable.
- Ninguna regla critica de negocio sin numerar.
- RNF expresados con metrica y umbral.
- Supuestos no confirmados marcados como tales.
- No pasar a arquitectura sin aprobacion del PRD.
