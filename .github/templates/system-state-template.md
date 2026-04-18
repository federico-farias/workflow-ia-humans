# SYSTEM_STATE

> Estado global del sistema (multi-repo).
> Este archivo vive en el repo orquestador.

---

## 1. Resumen Del Sistema

- **Nombre del sistema**: [nombre]
- **Objetivo**: [1-3 lineas]
- **PO global**: [nombre]
- **Release objetivo**: [vX.Y]
- **Ultima actualizacion**: [YYYY-MM-DD]

---

## 2. Repositorios Del Sistema

| Repo | Tipo | Owner | Estado | Version objetivo |
|---|---|---|---|---|
| [repo-web] | frontend-web | [equipo] | ⊙ | [vX.Y.Z] |
| [repo-mobile] | mobile | [equipo] | ❌ | [vX.Y.Z] |
| [repo-bff] | bff | [equipo] | ⊙ | [vX.Y.Z] |
| [repo-back] | backend | [equipo] | ✅ | [vX.Y.Z] |

Leyenda: ✅ completo, ⊙ en progreso, ❌ pendiente, 🔒 bloqueado

---

## 3. Fases Globales (Sistema)

```
Discovery Sistema -> Arquitectura Integrada -> Plan Release -> Implementacion Coordinada -> Integracion E2E -> QA Sistema -> Go-Live
```

- **Fase actual**: [fase]
- **Proximo gate**: [nombre del gate]

---

## 4. Dependencias Cruzadas

| De | Hacia | Tipo | Estado | Nota |
|---|---|---|---|---|
| web | bff | contrato API | ⊙ | [pendiente endpoint X] |
| bff | back | contrato API | ✅ | [version estable] |
| mobile | back | auth/token | ❌ | [pendiente ajuste scopes] |

---

## 5. Gates De Integracion

| Gate | Criterio | Estado |
|---|---|---|
| G1 Contratos | OpenAPI/contratos versionados y compatibles | [ ] |
| G2 Seguridad | auth, roles, secretos y hardening basico | [ ] |
| G3 E2E | flujo critico de negocio de punta a punta | [ ] |
| G4 Operacion | observabilidad minima y runbook | [ ] |

---

## 6. Riesgos Globales

| ID | Riesgo | Impacto | Mitigacion | Owner |
|---|---|---|---|---|
| R-01 | [descripcion] | Alto | [accion] | [equipo] |

---

## 7. Proxima Accion Global

- **Accion**: [instruccion explicita para la siguiente sesion]
- **Responsable**: [equipo/rol]
- **Fecha objetivo**: [YYYY-MM-DD]

---

## 8. Historial

| Fecha | Cambio |
|---|---|
| [YYYY-MM-DD] | [resumen de 1 linea] |
