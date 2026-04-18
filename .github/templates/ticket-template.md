# Ticket Template — Proyectos del Monorepo

Plantilla estandar para definir trabajo en cualquier proyecto.
Existe en dos niveles: **Epica** (bloque de trabajo) y **Ticket** (unidad delegable).

La diferencia clave: una epica requiere refinamiento antes de poder delegarse.
Un ticket bien formado puede asignarse directamente a un agente IA o a un Dev humano sin preguntas adicionales.

---

## Nivel 1: Epica (Bloque de Trabajo)

Usa este formato cuando el trabajo aun no tiene suficiente contexto tecnico para delegarse.
Las epicas se refinan a tickets despues de tener el documento de arquitectura aprobado.

```markdown
### EPICA-[BLOQUE]-[N]: [Nombre descriptivo]

**Estado**: [ ] Pendiente refinamiento | [ ] En refinamiento | [ ] Refinada en tickets

**Vinculacion**:
- RFs cubiertos: RF-XX, RF-YY
- RNFs relevantes: RNF-XX
- Reglas de negocio: RB-XX

**Descripcion**:
Que capacidad se construye y que problema operativo resuelve (2-4 lineas).

**Criterios de salida de la epica** (que hace que esta epica este "lista para refinar"):
- [ ] Decision de arquitectura tecnica tomada (stack, entidades, endpoints)
- [ ] Dependencias con otras epicas identificadas
- [ ] DoD acordado con PO/QA

**Prerequisitos**:
- Lista de epicas o decisiones que deben existir antes de refinar esta.

**Estimacion aproximada**: S / M / L / XL
**Quien refina**: IA con supervision Dev | Dev con supervision PO
```

---

## Nivel 2: Ticket Delegable

Usa este formato cuando el ticket ya tiene contexto tecnico completo.
Si todos los campos estan llenos sin ambiguedad, el ticket puede delegarse a un agente.

```markdown
### TICKET-[RF]-[N]: [Nombre descriptivo en imperativo]

**Estado**: [ ] Listo para delegacion | [ ] En progreso | [ ] En revision | [ ] Cerrado

**Tipo de Tarea**: [ ] Análisis | [ ] Arquitectura | [ ] Scaffolding | [ ] CRUD estándar | [ ] Código crítico | [ ] Testing | [ ] Documentación | [ ] Refactoring | [ ] Otro
_(Ver README: División de Responsabilidades IA vs Humano para saber quién ejecuta)_

**Quien ejecuta**: [ ] Agente IA | [ ] Dev Humano | [ ] Ambos (pair)
**Razon** (si Dev Humano): _Crítico de seguridad / requiere judgment / decisión de negocio_

**Vinculacion**:
- RF: RF-XX — [Nombre del requerimiento]
- RNF: RNF-XX (si aplica)
- Reglas de negocio: RB-XX, RB-YY

**Descripcion**:
Que construir exactamente y por que (3-5 lineas orientadas a resultado, no a proceso).

**Contexto tecnico** (obligatorio para delegacion a agente):
- Entidades involucradas: [Alumno, Pago, ...]
- Endpoint / metodo: [POST /api/pagos, GET /api/alumnos/:id, ...]
- Tipos de datos esperados: [{ alumno_id: uuid, monto: decimal, ... }]
- Validaciones requeridas: [lista de validaciones de negocio y tecnicas]
- Casos de error a manejar: [lista]

**Criterios de aceptacion** (verificables true/false, no subjetivos):
- [ ] CA-1: [condicion especifica y medible]
- [ ] CA-2: [condicion especifica y medible]
- [ ] CA-3: [condicion especifica y medible]

**Definicion de listo (DoD)**:
- [ ] Tests unitarios con cobertura >= 80% en la logica de negocio del ticket.
- [ ] Caso feliz + al menos 2 casos de error cubiertos en tests.
- [ ] Reglas de negocio RB-XX validadas en backend Y en UI (si aplica).
- [ ] Evento de auditoria registrado (si el ticket modifica datos criticos).
- [ ] PR con descripcion que referencia este ticket y lista cambios.

**Dependencias**:
- Bloqueado por: TICKET-XX (debe existir antes)
- Desbloquea: TICKET-YY (permite empezar este despues)

**Notas para el agente** (contexto que no es obvio desde el PRD):
- [Cualquier detalle operativo, excepcion, o decision previa relevante]
```

---

## Regla de Oro: Cuando Delegar a Agente vs Dev Humano

| Condicion | Asignar a |
|---|---|
| Logica CRUD estandar con reglas claras | Agente IA |
| Generacion de scaffolding, boilerplate, tipos | Agente IA |
| Generacion de casos de prueba | Agente IA |
| Refactoring con patron claro | Agente IA |
| Auth, tokens, manejo de sesion | Dev Humano (agente asiste) |
| Logica de pago o transaccion financiera | Dev Humano (agente asiste) |
| Decision de trade-off arquitectonico | Dev Humano + PO |
| Validacion de regla de negocio ambigua | Primero PO, luego agente implementa |

---

## Checklist de Calidad del Ticket Antes de Delegar

Antes de asignar un ticket a un agente, verificar:

- [ ] El campo "Contexto tecnico" esta completamente lleno.
- [ ] Todos los criterios de aceptacion son true/false (no "funciona bien" o "se ve correcto").
- [ ] Las reglas de negocio RB-XX estan listadas y el agente puede verificarlas contra el PRD.
- [ ] Las dependencias con otros tickets estan resueltas (los tickets previos estan cerrados).
- [ ] El campo "Quien ejecuta" esta definido.

Si falta alguno de los anteriores, el ticket NO esta listo para delegacion: refinarlo primero.

---

_Plantilla version 1.0 — 2026-03-27_
_Aplica a todos los proyectos del monorepo._
