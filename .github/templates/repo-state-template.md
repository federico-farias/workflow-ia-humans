# PROJECT_STATE (Repo Local)

> Estado local por repositorio.
> Cada repo mantiene su propio ciclo de fases y bloqueos tecnicos.

---

## 1. Resumen Del Repo

- **Repositorio**: [nombre]
- **Tipo**: frontend-web / mobile / bff / backend / microservicio
- **repo_topology**: monorepo / multirepo
- **repo_role**: global-orchestrator / individual-repo
- **Owner tecnico**: [equipo]
- **Ultima actualizacion**: [YYYY-MM-DD]

### Vinculacion Global (si aplica)

- **Global scope**: local-only / federated
- **Repo orquestador global**: [nombre]
- **URL o ruta del repo global**: [url o path]
- **Archivo de estado global**: SYSTEM_STATE.md
- **Owner de sincronizacion**: [equipo o responsable]

---

## 2. Fases Del Repo (Adaptadas)

### Opcion Frontend/Mobile

```
Discovery UX -> Arquitectura UI -> Implementacion -> QA Funcional/E2E -> Release
```

### Opcion Backend/BFF/Microservicio

```
Discovery Dominio/Contrato -> Arquitectura API/Datos -> Implementacion -> QA Unit/Integration/Contract -> Release
```

- **Fase actual**: [fase]

---

## 3. Artefactos Del Repo

| Artefacto | Estado | Ruta |
|---|---|---|
| AS-IS o contexto local | [✅/⊙/❌] | [ruta] |
| TO-BE local | [✅/⊙/❌] | [ruta] |
| PRD/Spec local | [✅/⊙/❌] | [ruta] |
| Arquitectura local | [✅/⊙/❌] | [ruta] |
| Backlog tickets | [✅/⊙/❌] | [ruta] |

---

## 4. Contratos E Interfaces Externas

| Dependencia externa | Contrato | Version | Estado |
|---|---|---|---|
| [servicio/repo] | [OpenAPI/evento/etc.] | [vX] | [✅/⊙/❌] |

---

## 5. Bloqueos Del Repo

- [ ] [bloqueo tecnico o de dependencia]

---

## 6. Proxima Accion Del Repo

- [instruccion explicita para continuar]

## 7. Sincronizacion Con Estado Global (si federated)

- **Ultima sincronizacion hacia global**: [YYYY-MM-DD HH:mm]
- **Estado enviado**: [resumen de 1-2 lineas]
- **Bloqueos reportados al global**: [si/no + detalle]
