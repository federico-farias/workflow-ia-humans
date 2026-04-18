# workflow-ia-humans
Definición de workflow de IA + Humanos para el desarrollo de software 

## Ciclo de Vida del Software con Este Workflow

El flujo transforma una idea en software validado y en producción, con trazabilidad y ciclos cortos de validación:

```mermaid
graph LR
    A["📋 Idea/Problema<br/>(Negocio)"] -->|AS-IS Validado| B["📊 Especificación<br/>(PRD Aprobado)"]
    B -->|Arquitectura| C["🏗️ Diseño Técnico<br/>(Stack Decidido)"]
    C -->|Tickets Ready| D["💻 Implementación<br/>(Código + Tests)"]
    D -->|Dev Complete| E["✅ QA & Validación<br/>(AC Verificados)"]
    E -->|Gates Pasados| F["🚀 Release<br/>(Software Live)"]
    
    A -.->|IA: Explora| B
    B -.->|Humano: Decide| B
    C -.->|IA: Propone| C
    D -.->|Dev: Ejecuta| D
    E -.->|QA: Valida| E
    F -.->|Ops: Libera| F
```

**Valor que aporta:**
- Cada fase tiene **criterios de salida claros** — no avanzes con ambigüedades.
- **Trazabilidad completa**: idea → decisión → código → prueba → release.
- **Ciclos cortos de validación**: IA propone, humano decide, iteran rápido.
- **Roles explícitos**: IA automatiza; humano valida negocio; dev implementa; QA asegura calidad.

## División de Responsabilidades: IA vs Humano

Esta matriz define quién hace qué para maximizar automatización en IA y liberar a humanos para decisiones de negocio:

| Tipo de Tarea                           | IA                  | Dev Humano  | PO/Humano           | Notas                                                       |
|-----------------------------------------|---------------------|-------------|---------------------|-------------------------------------------------------------|
| Análisis / Exploración                  | ✅ Lidera           | 🔍 Valida    | 🔍 Valida           | IA explora sin restricción, humano confirma contra realidad |
| Identificación de reglas de negocio     | ✅ Extrae           | 🔍 Valida    | 🔄 Decide           | IA identifica patrones, PO confirma qué es vinculante       |
| Arquitectura técnica                    | ✅ Propone opciones | 🔄 Colabora  | 🔄 Decide trade-off | IA presenta alternativas, equipo elige por restricciones    |
| Código scaffolding / boilerplate        | ✅ Genera           | 🔍 Revisa    | —                   | IA genera estructura base, dev refina y personaliza         |
| Código CRUD estándar                    | ✅ Genera           | 🔍 Revisa    | —                   | IA implementa, dev valida contra criterios                  |
| Código crítico (auth, pagos, seguridad) | 🤝 Asiste           | ✅ Lidera    | —                   | Dev toma decisiones clave, IA ayuda con patrones            |
| Generación de tests unitarios           | ✅ Genera casos     | 🔍 Revisa    | —                   | IA propone cobertura, dev valida lógica                     |
| Documentación                           | ✅ Genera borrador  | 🔍 Revisa    | 🔄 Alinea           | IA crea drafts con el contexto, humano valida y ajusta      |
| Refactoring                             | ✅ Propone          | 🔍 Valida    | —                   | IA analiza deuda, dev ejecuta y prueba                      |
| Decisión de UX / Marca                  | ❌ No decide        | 🔍 Participa | ✅ Decide           | Solo humano valida experiencia de usuario                   |
| Validación de reglas críticas           | ❌ No valida        | 🔍 Verifica  | ✅ Aprueba          | PO aprueba, dev verifica en código, IA asiste               |

**Simbología**: ✅ = Lidera/Decide | 🔄 = Colabora | 🔍 = Valida | ❌ = No participa

**Beneficio operativo**: cada ticket usa una "Tipo de Tarea" (ver `.github/templates/ticket-template.md`) que mapea a esta matriz → así sabes de entrada si delegas a IA o requiere humano.

## Modos operativos (tipo .env)

Este repositorio soporta dos modos de operación mediante el archivo `.workflow-mode.env` en la raíz:

- `WORKFLOW_MODE=WORKFLOW_TOOLING`: para diseñar/refinar el workflow.
- `WORKFLOW_MODE=PROJECT_EXECUTION`: para ejecutar proyectos usando el workflow.

Si el archivo no existe, el comportamiento por defecto es `PROJECT_EXECUTION`.

### Cambio rápido de modo

Editar `.workflow-mode.env` y ajustar la variable `WORKFLOW_MODE`.

## Ciclo de Vida del Workflow

```mermaid
graph TD
    A["Inicio: Leer .workflow-mode.env"] --> B{¿WORKFLOW_MODE?}
    B -->|WORKFLOW_TOOLING| T["Modo Workflow<br/>(Mejorar instrucciones,<br/>templates, skills)"]
    T --> T1["Revisar copilot-instructions.md<br/>Actualizar skills o templates"]
    T1 --> T2["Actualizar SYSTEM_STATE.md<br/>del metaworkflow"]
    T2 --> T3["Historial de cambios"]
    
    B -->|PROJECT_EXECUTION| P["Modo Proyecto<br/>(Ejecutar por fases)"]
    P --> P1{¿Existe estado?<br/>SYSTEM_STATE.md o PROJECT_STATE.md}
    P1 -->|No| P2["→ kickoff-topology-router<br/>Crear estado inicial"]
    P1 -->|Sí| P3["Leer estado activo<br/>Retomar desde PRÓXIMA_ACCIÓN"]
    
    P2 --> FASES["Fases del Proyecto"]
    P3 --> FASES
    
    FASES --> F1["Kickoff"]
    F1 --> F2["Discovery →<br/>discovery-to-prd"]
    F2 --> F3["Síntesis/PRD"]
    F3 --> F4["Arquitectura"]
    F4 --> F5["Backlog →<br/>architecture-to-backlog"]
    F5 --> F6["Construcción"]
    F6 --> F7["QA →<br/>qa-gate-validator"]
    F7 --> F8["Despliegue"]
    F8 --> F9["Actualizar estado<br/>y cerrar sesión"]
    
    T3 --> FIN["Fin de sesión"]
    F9 --> FIN
```

## Skills del workflow

Este repositorio incluye skills para ejecutar pasos recurrentes del proceso:

Las skills son flujos especializados y on-demand. Las instrucciones del workspace siguen siendo la capa de gobierno principal: si hubiera contradiccion, prevalecen las instructions.

- `.github/skills/kickoff-topology-router/SKILL.md`: onboarding inicial y ruteo por topología de repos.
- `.github/skills/discovery-to-prd/SKILL.md`: refinamiento de requerimientos desde AS-IS hasta PRD aprobable.
- `.github/skills/architecture-to-backlog/SKILL.md`: traducción de arquitectura aprobada a backlog/tickets ejecutables.
- `.github/skills/qa-gate-validator/SKILL.md`: validación de quality gates y recomendación de release.

### Ejemplos de invocación

Usa frases naturales en chat para activar cada skill:

- Kickoff: "iniciemos proyecto" o "nuevo proyecto".
- Discovery a PRD: "levantar requerimientos" o "armar PRD".
- De arquitectura a tickets: "refinar backlog" o "pasar de arquitectura a implementación".
- QA gate: "revisemos" o "validemos release readiness".

### Cuándo usar cada skill

| Necesidad                               | Skill                     | Cuándo usarla                                                                                   | Resultado esperado                                                     |
|-----------------------------------------|---------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| Iniciar un proyecto o repo sin estado   | `kickoff-topology-router` | Cuando no existe `PROJECT_STATE.md` o `SYSTEM_STATE.md`, o el usuario dice "iniciemos proyecto" | Estado inicial creado, topología definida y próxima acción explícita   |
| Refinar requerimientos hasta PRD        | `discovery-to-prd`        | Cuando hay que levantar AS-IS, definir TO-BE o consolidar PRD                                   | `docs/as-is.md`, `docs/to-be.md`, `docs/prd.md` listos para aprobación |
| Bajar arquitectura a trabajo ejecutable | `architecture-to-backlog` | Cuando PRD y arquitectura ya están aprobados y toca crear épicas/tickets                        | Backlog trazable, priorizado y tickets delegables                      |
| Validar calidad y salida a release      | `qa-gate-validator`       | Cuando se necesita revisar criterios de aceptación, riesgos y readiness                         | Reporte QA con hallazgos, severidad y recomendación de release         |
