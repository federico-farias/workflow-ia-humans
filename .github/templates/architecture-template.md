# Arquitectura Técnica: [NOMBRE DEL PROYECTO]

> **Versión**: v0.1-draft
> **Fecha**: [fecha]
> **Basado en**: PRD [versión]
> **Arquitecto / Responsable**: [nombre]
> **Estado**: Borrador / En revisión / Aprobado

---

## 1. Resumen de Decisiones Técnicas

> Tabla de decisiones clave. Completar antes de iniciar construcción.

| Decisión | Opción Elegida | Alternativas Evaluadas | Razón |
|---|---|---|---|
| Frontend framework | [ej: React] | [Vue, Angular] | [razón] |
| Backend language | [ej: Node/Express] | [Python/FastAPI] | [razón] |
| Base de datos | [ej: PostgreSQL] | [MySQL, SQLite] | [razón] |
| Autenticación | [ej: JWT + bcrypt] | [OAuth, sesiones] | [razón] |
| Hosting / despliegue | [ej: VPS + Docker] | [Vercel, Railway] | [razón] |
| CI/CD | [ej: GitHub Actions] | [GitLab CI] | [razón] |

---

## 2. Visión General de la Arquitectura

[Descripción en 3-5 líneas de cómo se estructura el sistema: capas, servicios principales, flujo general.]

### Diagrama de Componentes

```
[Cliente Web]
      ↓ HTTPS
[API Gateway / BFF]
      ↓
[Capa de Servicios / Lógica de Negocio]
      ↓
[Base de Datos]
```

---

## 3. Stack Técnico

| Capa | Tecnología | Versión | Notas |
|---|---|---|---|
| Frontend | [framework] | [versión] | [notas] |
| Backend | [lenguaje + framework] | [versión] | [notas] |
| Base de datos | [motor] | [versión] | [notas] |
| Autenticación | [estrategia] | — | [notas] |
| Hosting | [plataforma] | — | [notas] |
| CI/CD | [herramienta] | — | [notas] |
| Monitoreo / Logs | [herramienta] | — | [notas] |

---

## 4. Estructura del Proyecto (Monorepo / Repos)

```
[nombre-repo]/
├── apps/
│   ├── frontend/              # [framework] app
│   └── backend/               # API backend
├── packages/ (si monorepo)
│   └── shared/                # tipos, utils compartidos
├── docs/
├── .github/
└── docker-compose.yml
```

---

## 5. Modelo de Datos

### 5.1 Esquema Conceptual

[Entidades principales con atributos y relaciones.]

### 5.2 Tablas / Colecciones Principales

```sql
-- [TABLA_1]
CREATE TABLE [nombre] (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  [campo_1]   [tipo] NOT NULL,
  [campo_2]   [tipo],
  created_at  TIMESTAMP DEFAULT NOW(),
  updated_at  TIMESTAMP DEFAULT NOW()
);
```

---

## 6. API — Endpoints Principales

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | /api/[recurso] | Requerida | [qué devuelve] |
| POST | /api/[recurso] | Requerida | [qué crea] |
| PUT | /api/[recurso]/:id | Requerida | [qué actualiza] |
| DELETE | /api/[recurso]/:id | Admin | [qué elimina] |

---

## 7. Autenticación y Autorización

- **Estrategia de autenticación**: [JWT / sesiones / OAuth]
- **Expiración de tokens**: [tiempo]
- **Roles y permisos**:

| Rol | Permisos |
|---|---|
| [rol] | [qué puede hacer] |

---

## 8. Seguridad

> Mínimo requerido por OWASP Top 10.

- [ ] Validación de inputs en servidor (no solo cliente)
- [ ] Contraseñas hasheadas con bcrypt (mínimo 12 rounds)
- [ ] HTTPS en producción
- [ ] Headers de seguridad (CORS configurado, CSP, HSTS)
- [ ] Rate limiting en endpoints de autenticación
- [ ] Logs de acceso y errores (sin datos sensibles)
- [ ] Secrets en variables de entorno, nunca en código

---

## 9. Estrategia de Despliegue

### Entornos

| Entorno | Propósito | URL |
|---|---|---|
| Development | Desarrollo local | localhost |
| Staging | QA / validación | [URL] |
| Production | Producción | [URL] |

### Pipeline CI/CD

```
Push → Tests → Build → Deploy a Staging → Aprobación manual → Deploy a Producción
```

---

## 10. Dependencias Técnicas y Riesgos

| Dependencia | Versión | Riesgo | Mitigación |
|---|---|---|---|
| [librería crítica] | [versión] | [bajo/medio/alto] | [cómo mitigar] |

---

## 11. Decisiones Abiertas

- [ ] [ARCH-XX]: [decisión pendiente — qué se necesita saber para resolverla]

---

## 12. Historial

| Versión | Fecha | Cambios |
|---|---|---|
| v0.1 | [fecha] | Estructura inicial |

---

*— Fin de la Arquitectura Técnica —*
