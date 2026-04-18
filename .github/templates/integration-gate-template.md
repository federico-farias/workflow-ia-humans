# INTEGRATION_GATE

> Checklist de salida para release multi-repo.

## Gate Metadata

- **Nombre**: [Release vX.Y - Gate]
- **Fecha**: [YYYY-MM-DD]
- **Responsable global**: [nombre]

---

## 1. Compatibilidad De Contratos

- [ ] Contratos API versionados y publicados
- [ ] No hay breaking changes no comunicados
- [ ] BFF y clientes (web/mobile) validados contra contrato actual

---

## 2. Flujo E2E Critico

- [ ] Login exitoso
- [ ] Flujo core negocio completo (inicio a fin)
- [ ] Manejo de errores y mensajes de negocio correcto

---

## 3. Seguridad Minima

- [ ] Autenticacion/autorizacion por rol validada
- [ ] Secrets fuera de codigo
- [ ] Rate limit y hardening basico activos

---

## 4. Operabilidad

- [ ] Logs trazables por request/correlation id
- [ ] Monitoreo minimo (healthchecks/alerta basica)
- [ ] Runbook de rollback disponible

---

## 5. Decision Del Gate

- **Resultado**: PASS / CONDITIONAL / FAIL
- **Observaciones**: [texto]
- **Acciones requeridas**: [lista corta]
