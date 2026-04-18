# PROJECT_STATE (Ejemplo Federado Repo Individual)

> Ejemplo listo para copiar en un repo individual cuando el sistema se gestiona en multi-repo.
> Este archivo vive en el repo local del componente (web, mobile, bff, backend, microservicio).

---

## 1. Resumen Del Repo

- **Repositorio**: repo-web
- **Tipo**: frontend-web
- **Owner tecnico**: Equipo Frontend
- **Ultima actualizacion**: 2026-03-27

### Vinculacion Global (obligatoria en modo federado)

- **Global scope**: federated
- **Repo orquestador global**: sistema-orchestrator
- **URL o ruta del repo global**: git@github.com:org/sistema-orchestrator.git
- **Archivo de estado global**: SYSTEM_STATE.md
- **Owner de sincronizacion**: Tech Lead Frontend

---

## 2. Fases Del Repo

```
Discovery UX -> Arquitectura UI -> Implementacion -> QA Funcional/E2E -> Release
```

- **Fase actual**: Arquitectura UI

---

## 3. Artefactos Del Repo

| Artefacto | Estado | Ruta |
|---|---|---|
| Contexto UX local | ✅ | docs/as-is.md |
| TO-BE local | ⊙ | docs/to-be.md |
| Spec local | ❌ | docs/prd.md |
| Arquitectura local | ⊙ | docs/architecture.md |
| Backlog tickets | ❌ | docs/BACKLOG.md |

---

## 4. Contratos E Interfaces Externas

| Dependencia externa | Contrato | Version | Estado |
|---|---|---|---|
| repo-bff | OpenAPI /v1 | v1.2.0 | ⊙ |
| auth-shared | JWT claims contract | v1.0.0 | ✅ |

---

## 5. Bloqueos Del Repo

- [ ] Ajustar endpoint de validacion de estatus con BFF para flujo critico del dominio.

---

## 6. Proxima Accion Del Repo

- Cerrar arquitectura UI y validar contratos de consumo con BFF antes de iniciar implementacion.

---

## 7. Sincronizacion Con Estado Global

- **Ultima sincronizacion hacia global**: 2026-03-27 17:45
- **Estado enviado**: Arquitectura UI en progreso, bloqueo parcial por contrato de validacion.
- **Bloqueos reportados al global**: si, pendiente endpoint `GET /api/operaciones/validacion` en version estable.

---

## 8. Historial

| Fecha | Cambio |
|---|---|
| 2026-03-27 | Se creo estado inicial federado y se registro vinculacion con repo orquestador global. |
