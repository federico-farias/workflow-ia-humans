---
description: "Use when defining or reviewing the technical architecture of a project, when user asks about stack decisions, database design, API design, deployment strategy, or when moving from PRD to implementation. Requires an approved PRD."
name: "Architecture"
---

# Arquitectura Técnica

## Objetivo

Guiar las decisiones técnicas que convierten el PRD en un plan de construcción concreto.
Sin arquitectura aprobada, no se puede refinar el backlog a tickets delegables.

## Prerrequisitos

- PRD aprobado (`docs/prd.md` o equivalente)
- TO-BE validado por el PO
- Stack técnico no decidido o a confirmar

## Secuencia de Trabajo

### Paso 1: Recopilar Restricciones

Antes de proponer arquitectura, preguntar:

1. ¿Hay equipo técnico ya formado con preferencias de stack?
2. ¿Hay restricciones de hosting (costo, región, proveedor)?
3. ¿Hay integraciones con sistemas existentes?
4. ¿Cuál es el volumen esperado (usuarios concurrentes, datos)?
5. ¿Hay plazo o presupuesto que afecten las decisiones técnicas?

### Paso 2: Proponer Stack con Justificación

Para cada capa, ofrecer 2-3 opciones con pros/contras:

| Capa     | Opción A | Opción B | Recomendación |
| -------- | -------- | -------- | ------------- |
| Frontend | [opción] | [opción] | [por qué]     |
| Backend  | [opción] | [opción] | [por qué]     |
| DB       | [opción] | [opción] | [por qué]     |
| Hosting  | [opción] | [opción] | [por qué]     |

Esperar decisión del humano antes de continuar. No asumir stack.

### Paso 3: Definir Estructura del Proyecto

Con stack decidido:

- Proponer estructura de carpetas (monorepo vs repos separados)
- Definir convenciones de nombrado
- Establecer entornos (dev / staging / prod)

### Paso 4: Diseñar Modelo de Datos

Con tablas principales del PRD:

- Crear esquema SQL o schema conceptual
- Validar que cubre todos los RFs y RBs
- Identificar índices necesarios para los flujos principales

### Paso 5: Definir API Principal

Para cada RF que implique CRUD o flujo:

- Listar endpoints necesarios (método, ruta, auth requerida)
- Identificar endpoints de alto riesgo (requieren validación extra)

### Paso 6: Documentar en architecture-template.md

Usar `.github/templates/architecture-template.md` como base.
Al terminar, actualizar PROJECT_STATE.md:

- `architecture.md` → ✅ Completo
- Mover fase a "Backlog Refinement"
- PRÓXIMA_ACCIÓN = refinar épicas del backlog a tickets delegables

## Reglas de Arquitectura Segura (OWASP)

Verificar siempre en el diseño:

- Autenticación y autorización definidas explícitamente (no "lo vemos después")
- Datos sensibles identificados y estrategia de cifrado definida
- Inputs validados en servidor, no solo cliente
- Secrets en variables de entorno, nunca en código fuente
- HTTPS obligatorio en staging y producción

## Salidas Esperadas

- `docs/architecture.md` completado y aprobado
- Decisiones técnicas registradas (stack, DB, API, despliegue)
- PROJECT_STATE.md actualizado con decisiones abiertas cerradas
