# Política de Seguridad — Trivux

## Reglas Estrictas en Repositorios
1. **Cero Secretos en Git:** Está estrictamente prohibido subir llaves de AWS, archivos `.env`, certificados `.pem`/`.key` o archivos `.tfstate`. Todas las integraciones usan roles IAM dinámicos / OIDC y AWS Secrets Manager.
2. **Escaneo Automatizado:** Todo Pull Request es auditado en Jenkins mediante **SonarQube**, **Trivy** (SCA/Contenedores/SBOM) y **Checkov** (Terraform IaC).
3. **Reporte Interno:** Cualquier hallazgo de seguridad o exposición accidental de credenciales debe notificarse de inmediato al equipo `@trivux-io/security` para rotación inmediata.