## Descripción del Cambio
<!-- Describe qué resuelve este PR y el contexto técnico -->

- **Ticket Jira:** `TRIVUX-XXX`
- **Componente / Stack:** `[ ] Terraform (IaC)` | `[ ] Jenkins (CI/CD)` | `[ ] Frontend (Angular)` | `[ ] Backend (Go / Java)`
- **Rama destino:** `[ ] dev` | `[ ] pre` | `[ ] master / main`
- **Impacto SemVer:** `[ ] patch (fix)` | `[ ] minor (feat)` | `[ ] major (BREAKING CHANGE)`

## Checklist de Calidad (Shift-Left & Jenkins Quality Gates)
- [ ] El título del PR sigue **Conventional Commits** (`feat:`, `fix:`, `chore:`, `refactor:`, `ci:`).
- [ ] **Seguridad:** Sin secretos quemados, credenciales AWS ni reglas `0.0.0.0/0` no autorizadas.
- [ ] **Si es Código (Angular / Go / Java):** Pruebas unitarias locales pasando, cobertura >= 80% (SonarQube) y dependencias sin CVEs críticos (Trivy).
- [ ] **Si es Terraform (D0/D1/D2 o Módulo):** Ejecutado `terraform fmt`, `terraform validate`, `checkov` y etiquetas obligatorias (`env`, `service`, `version`).

## Evidencia de Pruebas / Plan
<!-- Adjunta salida de tests, captura de UI (Angular) o resumen de terraform plan -->
