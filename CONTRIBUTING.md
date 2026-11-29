# Guía de Contribución y Estándares Git — Trivux

## 1. Estrategia de Ramas
**Nunca se realizan commits directos sobre `dev`, `pre` ni `master`/`main`.** Todo cambio ingresa mediante Pull Request validado por Jenkins.

* **Aplicaciones (Frontend Angular y Backend Go / Java):**
  * `feature/<ticket>-descripcion` o `fix/<ticket>-descripcion` -> PR hacia `dev`.
  * Promoción controlada por PR: `dev` -> `pre` -> `master` (o `release/*` -> `master`).
  * `master` genera tags inmutables SemVer (`vX.Y.Z`) e imágenes firmadas en Amazon ECR.
* **Módulos Terraform (`terraform-aws-*`) y Jenkins Shared Library:**
  * Trunk-based: `feature/*` -> PR hacia `main`/`master` -> versionado automático SemVer (`vX.Y.Z`).
* **Infraestructura Viva Terraform (`trivux-iac-tf-*`):**
  * Separación estricta por ambiente (`dev`, `pre`, `pro`) validada con `terraform plan` + Checkov en Jenkins antes de aplicar.

## 2. Formato Obligatorio de Commits y PRs (Conventional Commits)
Usamos versionado semántico automatizado desde Jenkins:
* `feat(alcance): nueva funcionalidad` -> incrementa versión **MINOR** (`v1.1.0`)
* `fix(alcance): corrección de error` -> incrementa versión **PATCH** (`v1.0.1`)
* `feat!(alcance): cambio incompatible` -> incrementa versión **MAJOR** (`v2.0.0`)
* Otros prefijos válidos sin release funcional: `chore:`, `docs:`, `refactor:`, `test:`, `ci:`.