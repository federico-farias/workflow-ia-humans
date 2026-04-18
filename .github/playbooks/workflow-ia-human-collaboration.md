# Workflow: Colaboracion IA + Desarrolladores Humanos

## 1. Vision General

El objetivo es crear un flujo de trabajo donde:
- IA maneja automatizacion, analisis, scaffolding, refactoring, testing.
- Humanos (PO, Devs, QA) toman decisiones de negocio, validan calidad y experiencia.
- Documentacion centralizada es la fuente de verdad unica.
- Ciclos cortos de validacion evitan retrabajo masivo.
- Claridad de entregables desde el inicio (DoD, criterios de aceptacion).

## 2. Estructura De Capas (3+1)

### Capa 1: Descubrimiento (IA Lidera, Humano Valida)

Objetivo: Entender el problema, explorar soluciones, identificar supuestos.

Responsabilidades IA:
- Explorar el dominio sin restriccion (preguntas, analisis, brainstorm, storytelling).
- Proponer estructuras iniciales (flujos, estados, reglas, modelos).
- Documentar hallazgos y supuestos iniciales.
- Listar preguntas explicitas para el humano (sin asumir respuestas).

Responsabilidades Humano:
- Validar contra realidad operativa.
- Responder preguntas de dominio/negocio.
- Aportar contexto que IA no puede asumir.
- Priorizar variables de exploracion.

Artefacto:
- AS-IS.
- Documento de contexto compartido (supuestos, vocabulario comun).

Duracion: 1-3 iteraciones, 1-2 dias.

### Capa 2: Sintesis (IA Estructura, Humano Decide)

Objetivo: Convertir exploracion en decisiones y especificacion.

Responsabilidades IA:
- Identificar brechas entre AS-IS y TO-BE.
- Crear GAP analysis con acciones asociadas.
- Listar decisiones pendientes de forma explicita.
- Proponer RF, RNF, reglas, datos y estados.
- Validar coherencia interna.

Responsabilidades Humano:
- Responder preguntas de negocio.
- Validar que sintesis refleja intencion real.
- Hacer trade-offs explicitos.
- Aprobar TO-BE y PRD.

Artefacto:
- TO-BE.
- PRD.
- DECISIONS.md.
- GAP analysis.

Duracion: 2-4 iteraciones, 2-3 dias.

### Capa 3: Ejecucion (IA Prepara, Devs Construyen, Humano Valida)

Objetivo: Codigo funcional, probado, documentado, en produccion.

#### Fase 3.1: Preparacion Del Backlog (IA, 1 dia)

IA crea:
- Descomposicion de PRD en bloques de construccion con orden.
- Tickets accionables por Dev.
- Definicion de listo (DoD) por bloque.
- Criterios de aceptacion tecnica.
- Matriz de dependencias.

Artefacto:
- BACKLOG.md o tickets en Jira/GitHub Issues.

#### Fase 3.2: Construccion (Dev Humano, IA Asiste, 4-6 semanas)

Dev construye:
- Codigo del ticket actual.
- Pruebas unitarias y de integracion.
- Documentacion.

IA asiste:
- Scaffolding inicial.
- Patrones de codigo recomendados.
- Casos de prueba edge.
- Refactoring.
- Documentacion.

Bloques recomendados:
1. Seguridad (auth, usuarios, permisos, auditoria)
2. Catalogos (alumnos, calendario, parametros)
3. Cobro (pago dia, anticipado, credito, liquidacion, cancelacion)
4. Entrega (validacion, registro, incidencias)
5. Cierre y reporteria

#### Fase 3.3: Validacion (Humano, IA Asiste, 1 semana)

PO valida:
- Funcionalidad vs criterios de aceptacion.
- Reglas de negocio implementadas.

QA valida:
- Cobertura de pruebas.
- Edge cases.
- Performance y documentacion.

IA asiste:
- Casos de prueba adicionales.
- Analisis de cobertura.
- Deteccion de reglas incumplidas.

### Capa +1: Feedback Loop

Despues de cada bloque:
- Dev reporta avances y bloqueos.
- Humano valida vs reglas de negocio.
- IA ajusta instrucciones/scaffolding para el siguiente bloque.
- Se actualiza documentacion.

Frecuencia: diaria (stand-up) y retro por bloque.

## 3. Matriz De Decisiones: IA vs Humano

| Tipo de tarea                | IA              | Dev Humano | PO/Humano        |
|------------------------------|:---------------:|:----------:|:----------------:|
| Analisis / Exploracion       | Propone         | Valida     | Decide           |
| Reglas de negocio            | Propone         | Implementa | Decide           |
| Arquitectura tecnica         | Propone         | Colabora   | Decide trade-off |
| Codigo CRUD/helper           | Scaffolding     | Implementa | Revisa           |
| Codigo critico               | Asiste          | Lidera     | Valida           |
| Testing unitario/integracion | Genera casos    | Ejecuta    | Acepta           |
| UAT                          | Asiste          | Documenta  | Valida           |
| Documentacion                | Genera borrador | Revisa     | Alinea           |
| Refactoring / deuda tecnica  | Propone         | Ejecuta    | Prioriza         |

## 4. Instrucciones Operativas Para IA

- En descubrimiento: preguntar antes de asumir.
- En sintesis: consolidar decisiones y cerrar ambiguedades.
- En backlog: crear tickets accionables con AC y DoD.
- En construccion: asistir sin imponer.
- En validacion: checklist contra PRD y reglas.

## 5. Herramientas Recomendadas

- Docs: Markdown en docs/ con versionado Git.
- Tickets: GitHub Issues o Jira.
- Comunicacion: canal async + resumenes periodicos.
- Codigo: CI/CD, linting, hooks pre-commit.
- IA governance: instructions, skills, agents.

## 6. Estructura Base Recomendada

.github/instructions/
- core-collaboration.instructions.md
- product-discovery.instructions.md
- development-execution.instructions.md
- qa-validation.instructions.md
- workflow-ia-human-collaboration.md

docs/projects/[PROYECTO]/
- AS-IS.md
- TO-BE.md
- PRD.md
- DECISIONS.md
- ARCHITECTURE.md
- BACKLOG.md

## 7. Metricas De Exito

- Idea a feature lista: < 2 sprints.
- Cobertura pruebas: >= 80%.
- Retrabajo por ambiguedad: < 5%.
- Trazabilidad completa RF -> codigo -> pruebas.

## 8. Checklist De Arranque

- Documentar AS-IS.
- Definir stakeholders y PO.
- Preparar instrucciones del workspace.
- Ejecutar discovery y sintesis.
- Aprobar PRD.
- Generar backlog accionable.

## 9. Troubleshooting Rapido

- Si Dev no entiende ticket: refinar ticket y AC.
- Si falla en produccion: mapear contra reglas y AC.
- Si IA mete ruido: ajustar instrucciones y alcance.

## 10. Resumen

IA explora y propone; humano decide y valida; Dev construye con asistencia IA. Se trabaja por bloques con feedback continuo y documentacion como fuente de verdad.

Ultima actualizacion: 2026-03-27
