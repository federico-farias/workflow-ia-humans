# PRD: [NOMBRE DEL PROYECTO]

> **Versión**: v0.1-draft
> **Fecha**: [fecha]
> **Basado en**: TO-BE [versión], AS-IS [versión]
> **Product Owner**: [nombre]
> **Estado**: Borrador / En revisión / Aprobado

---

## 1. Resumen Ejecutivo

[3-5 líneas: qué es el sistema, quién lo usa, qué problema resuelve y cuál es el MVP.]

---

## 2. Contexto y Problema

[Por qué se está construyendo esto. Problema actual, costo del problema, solución propuesta.]

---

## 3. Objetivos del Producto

| # | Objetivo | Métrica de Éxito |
|---|---|---|
| OBJ-01 | [objetivo] | [cómo se mide] |

---

## 4. Actores / Usuarios

| Rol | Descripción | Necesidad Principal |
|---|---|---|
| [rol] | [quién es] | [qué necesita del sistema] |

---

## 5. Requerimientos Funcionales

> Formato: RF-XX — Nombre — Descripción — Actores — Criterios de Aceptación — Prioridad MoSCoW

### RF-01: [Nombre del Requerimiento]

- **Descripción**: [Qué debe hacer el sistema]
- **Actores**: [quién lo usa]
- **Criterios de aceptación**:
  - [ ] [condición verificable 1]
  - [ ] [condición verificable 2]
- **Prioridad**: Must / Should / Could / Won't
- **RBs relacionadas**: RB-XX, RB-XX

---

## 6. Requerimientos No Funcionales

| # | Tipo | Requerimiento | Métrica |
|---|---|---|---|
| RNF-01 | Rendimiento | [descripción] | [tiempo de respuesta, uptime, etc.] |
| RNF-02 | Seguridad | [descripción] | [OWASP, cifrado, auth] |
| RNF-03 | Usabilidad | [descripción] | [responsive, accesibilidad] |
| RNF-04 | Privacidad / Datos | [descripción] | [retención, acceso, GDPR/LFPDPPP] |

---

## 7. Reglas de Negocio

| # | Regla | RF Relacionado | Prioridad |
|---|---|---|---|
| RB-01 | [regla sin ambigüedad — siempre verdadera] | RF-XX | Must |

---

## 8. Modelo de Datos Conceptual

> Entidades principales y sus relaciones (sin SQL, solo conceptual).

```
[ENTIDAD_A] 1---N [ENTIDAD_B]
[ENTIDAD_B] N---1 [ENTIDAD_C]
```

**Entidades**:
- **[ENTIDAD_A]**: [atributos clave]
- **[ENTIDAD_B]**: [atributos clave]

---

## 9. Flujos de Usuario Principales

> Referencia al TO-BE. Listar los flujos cubiertos por este PRD.

| Flujo | Actor | Cobertura en PRD |
|---|---|---|
| [nombre] | [actor] | RF-XX, RF-XX |

---

## 10. Priorización MoSCoW

| Categoría | RFs Incluidos |
|---|---|
| Must Have | RF-01, RF-02, RF-03 |
| Should Have | RF-04, RF-05 |
| Could Have | RF-06, RF-07 |
| Won't Have (v1) | RF-08 |

---

## 11. Fuera de Alcance (v1)

- [funcionalidad excluida y por qué]

---

## 12. GAP Analysis

| Capacidad | AS-IS | TO-BE | Implementado en |
|---|---|---|---|
| [área] | [situación actual] | [objetivo] | Fase X / v2 / Fuera de alcance |

---

## 13. Roadmap de Fases

| Fase | Objetivo | RFs Incluidos | Entregable |
|---|---|---|---|
| Fase 0 | [preparación / setup] | — | [entregable] |
| Fase 1 - MVP | [funcionalidad core] | RF-01, RF-02 | [entregable] |
| Fase 2 | [expansión] | RF-03, RF-04 | [entregable] |

---

## 14. Criterios de Aceptación del Producto

> Condiciones globales para considerar que el sistema está listo para producción.

- [ ] [criterio global 1]
- [ ] [criterio global 2]

---

## 15. Historial de Cambios

| Versión | Fecha | Cambios |
|---|---|---|
| v0.1 | [fecha] | Versión inicial |

---

*Ver backlog detallado: `docs/BACKLOG.md`*

---

*— Fin del PRD —*
