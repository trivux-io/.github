# Trivux — Gobernanza Git y Estándares de Ingeniería (`.github`)

Repositorio central de salud comunitaria y estándares globales para los repositorios de la organización **Trivux (`trivux-io`)**.

## Propósito

Los archivos alojados en este repositorio aplican de forma predeterminada a todos los proyectos de infraestructura como código (IaC), librerías CI/CD, frontend y backend de la organización.

## Estructura del Repositorio

| Archivo | Descripción |
| :--- | :--- |
| [`PULL_REQUEST_TEMPLATE.md`](./PULL_REQUEST_TEMPLATE.md) | Plantilla obligatoria para Pull Requests (trazabilidad, SemVer y Quality Gates). |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Estrategia de ramas, flujo de revisión por PR y convención de commits (*Conventional Commits*). |
| [`SECURITY.md`](./SECURITY.md) | Lineamientos generales de seguridad en código y reporte responsable. |

## Principios Base

- **Cero commits directos** en ramas protegidas (`dev`, `pre`, `master`/`main`).
- **Conventional Commits** obligatorios para versionamiento semántico automatizado (`SemVer`).
- **Shift-Left Security:** validación estática, cobertura de pruebas y escaneo de dependencias antes de cada fusión.