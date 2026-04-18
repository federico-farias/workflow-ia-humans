# Playbook: Orquestacion Multi-Repo

## Objetivo

Coordinar sistemas con multiples repositorios sin perder trazabilidad ni ritmo de entrega.

## Modelo Recomendado: Federado

- Estado global en repo orquestador: `SYSTEM_STATE.md`.
- Estado local en cada repo: `PROJECT_STATE.md`.
- Lo local decide implementacion; lo global decide integracion y release.

## Decision Inicial Del Starter Kit

En kickoff, preguntar y clasificar:

1. ¿Monorepo o multi-repo?
2. Si es multi-repo: ¿este repo es orquestador global o repo individual?

Enrutamiento:

- Monorepo: usar `PROJECT_STATE.md` como estado principal.
- Multi-repo orquestador: usar `SYSTEM_STATE.md` como estado principal.
- Multi-repo individual: usar `PROJECT_STATE.md` local, registrar explícitamente cuál es el repo global y sincronizar con ese estado.

## Contrato Minimo Para Repo Individual

Todo repo individual debe declarar en su `PROJECT_STATE.md`:

- `global_repo_name`
- `global_repo_url_or_path`
- `global_state_file` (normalmente `SYSTEM_STATE.md`)
- `sync_owner`

Sin este contrato no se considera sincronizacion confiable entre estado local y global.

## Estructura Minima Del Repo Orquestador

```
orchestrator/
├── SYSTEM_STATE.md
├── INTEGRATION_GATES/
│   ├── gate-v1.0.md
│   └── gate-v1.1.md
├── DEPENDENCIES.md
└── RELEASE_PLAN.md
```

## Cadencia Operativa

1. Cada repo actualiza su `PROJECT_STATE.md` al cierre de sesion.
2. El orquestador consolida estado en `SYSTEM_STATE.md` (diario o por hito).
3. Antes de release, se ejecuta gate de integracion E2E.

## Regla De Sincronizacion

- Ningun repo marca “listo para produccion” sin gate global PASS.
- Todo cambio de contrato (API/evento) se refleja en estado local y global.

## Fuentes De Verdad

- Local (repo): decisiones tecnicas y avance de tickets.
- Global (orquestador): dependencias cruzadas, riesgos de integracion y estado de release.

## Plantillas Relacionadas

- `.github/templates/system-state-template.md`
- `.github/templates/repo-state-template.md`
- `.github/templates/integration-gate-template.md`
