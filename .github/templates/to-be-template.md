# TO-BE: [NOMBRE DEL SISTEMA / PROCESO FUTURO]

> **Versión**: v0.1-draft
> **Fecha**: [fecha]
> **Basado en**: AS-IS [versión]
> **Validado por**: [PO / responsable del negocio]
> **Estado**: Borrador / En revisión / Aprobado

---

## 1. Objetivos del Nuevo Sistema

[Qué problemas del AS-IS resuelve este sistema y qué valor entrega.]

- **OBJ-01**: [objetivo medible]
- **OBJ-02**: [objetivo medible]

---

## 2. Actores del Sistema

| Actor | Rol | Permisos Principales |
|---|---|---|
| [rol] | [descripción] | [qué puede hacer] |

---

## 3. Entidades Principales y Estados

> Definir los objetos del dominio que el sistema gestiona.

### 3.1 [ENTIDAD_1]

**Atributos clave**: [campo1, campo2, campo3]

**Ciclo de vida**:
```
[estado_inicial] → [estado_intermedio] → [estado_final]
                ↘ [estado_alternativo] ↗
```

**Estados válidos**:
| Estado | Significado | Transición Posible Desde |
|---|---|---|
| [estado] | [qué significa] | [estado(s) previo(s)] |

---

## 4. Flujos Principales

### Flujo 1: [Nombre del Flujo]

**Actor principal**: [quién lo inicia]
**Precondición**: [qué debe ser verdad para que el flujo pueda comenzar]
**Resultado esperado**: [qué debe ocurrir al terminar]

| Paso | Actor | Acción | Sistema Responde |
|---|---|---|---|
| 1 | [actor] | [acción del usuario] | [respuesta del sistema] |
| 2 | | | |

**Postcondición**: [qué cambió en el sistema]
**Excepciones**: [qué puede fallar y cómo]

---

## 5. Reglas de Negocio

> Las reglas de negocio son invariantes: deben cumplirse en toda circunstancia.

| # | Regla | Alcance | RF Relacionado |
|---|---|---|---|
| RB-01 | [descripción de la regla — sin ambigüedad] | [entidad o flujo] | RF-XX |

---

## 6. Pantallas / Interfaces Mínimas del MVP

> Listado conceptual, no diseño. ¿Qué vistas necesita el usuario para operar?

| Pantalla | Actor | Propósito |
|---|---|---|
| [nombre de vista] | [quien la usa] | [qué puede hacer ahí] |

---

## 7. Integraciones y Fuentes de Datos

| Sistema / Fuente | Tipo de Integración | Datos que Provee o Recibe |
|---|---|---|
| [sistema externo] | [API REST / archivo / manual] | [qué datos] |

---

## 8. GAP Analysis (AS-IS → TO-BE)

| Capacidad | AS-IS | TO-BE | Tipo de Cambio |
|---|---|---|---|
| [área] | [cómo se hace hoy] | [cómo se hará] | Nuevo / Mejora / Elimina |

---

## 9. Supuestos y Decisiones Pendientes

- **SUPUESTO**: [descripción]
- **DECISIÓN PENDIENTE**: [qué se necesita resolver antes de implementar]

---

*— Fin del TO-BE —*
