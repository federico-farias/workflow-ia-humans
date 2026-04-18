# workflow-ia-humans
Definición de workflow de IA + Humanos para el desarrollo de software 

## Modos operativos (tipo .env)

Este repositorio soporta dos modos de operación mediante el archivo `.workflow-mode.env` en la raíz:

- `WORKFLOW_MODE=WORKFLOW_TOOLING`: para diseñar/refinar el workflow.
- `WORKFLOW_MODE=PROJECT_EXECUTION`: para ejecutar proyectos usando el workflow.

Si el archivo no existe, el comportamiento por defecto es `PROJECT_EXECUTION`.

### Cambio rápido de modo

Editar `.workflow-mode.env` y ajustar la variable `WORKFLOW_MODE`.
