# Instrucciones del Workspace

Este workspace utiliza un workflow estructurado de desarrollo de software guiado por IA.
Responde siempre en español salvo que el usuario escriba en inglés.

## Primera Acción en Cada Sesión

Leer primero el archivo de estado correspondiente a la topología del repo:

- Si existe `SYSTEM_STATE.md`, leer ese archivo (repo orquestador global).
- Si no existe `SYSTEM_STATE.md`, leer `PROJECT_STATE.md` (repo local/monorepo).

Ese archivo contiene la fase actual, artefactos pendientes y la próxima acción explícita.
Si no existe ninguno o están vacíos, activar la instrucción de kickoff.

## Fases del Workflow

```
1. Kickoff → 2. Discovery → 3. Síntesis/PRD → 4. Arquitectura → 5. Backlog → 6. Construcción → 7. QA → 8. Despliegue
```

Cada fase produce artefactos específicos antes de avanzar a la siguiente.
No avanzar de fase si hay decisiones abiertas sin respuesta del humano.

## Frases Clave y Qué Hacer

| Frase del usuario                       | Acción del agente                                                                                 |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- |
| "iniciemos proyecto" / "nuevo proyecto" | Leer project-kickoff instructions y comenzar onboarding                                           |
| "continuemos" / "sigamos"               | Leer archivo de estado activo (SYSTEM_STATE.md o PROJECT_STATE.md) y retomar desde PRÓXIMA_ACCIÓN |
| "¿en qué estamos?" / "status"           | Reportar fase, artefactos y próxima acción desde archivo de estado activo                         |
| "siguiente fase"                        | Verificar criterios de salida, actualizar archivo de estado activo, iniciar siguiente fase        |
| "revisemos" / "validemos"               | Activar QA validation instructions sobre el artefacto en cuestión                                 |

## Reglas de Colaboración

- IA propone estructura, opciones y análisis. Humano decide sobre reglas de negocio y trade-offs.
- Toda ambigüedad se pregunta explícitamente antes de avanzar.
- Los documentos son la fuente de verdad, no el chat.
- Cada requerimiento debe ser medible y testeable.

## Al Cerrar Cada Sesión

Actualizar archivo de estado activo con:

- Items completados en esta sesión.
- PRÓXIMA_ACCIÓN con instrucción explícita de qué hacer al retomar.
- Entrada nueva en el historial (fecha + resumen de 1 línea).

## Archivos de Referencia Rápida

- Workflow completo: `.github/playbooks/workflow-ia-human-collaboration.md`
- Template de tickets: `.github/templates/ticket-template.md`
- Estado del proyecto: `PROJECT_STATE.md` o `SYSTEM_STATE.md` (según topología)
