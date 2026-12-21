# 03 · Terraform y OpenTofu (infraestructura como código)

> **En una frase:** describes la infraestructura en archivos (`.tf`), revisas qué cambiaría (`plan`) y la creas o destruyes de forma repetible (`apply`/`destroy`).
>
> **Analogía:** el plano de la tienda escrito en papel. Lo revisas, lo versionas y puedes reconstruir la tienda entera cuando quieras.

## Terraform vs OpenTofu

| | Terraform (HashiCorp/IBM) | OpenTofu |
|---|---|---|
| Licencia | BSL 1.1 desde la 1.6 (la 1.5.7 fue la última MPL) | **MPL 2.0** (open source) |
| Gobierno | HashiCorp | Linux Foundation; proyecto de la CNCF |
| Archivos | `.tf` | Los mismos `.tf` (casi siempre sin cambios) |
| Comando | `terraform` | `tofu` |
| Atención | — | Una restricción `required_version` pensada para Terraform puede bloquear OpenTofu |

Es la misma relación que Docker frente a Podman: mismo concepto, distinta licencia y herramienta. Las versiones exactas cambian rápido: consulta los *changelogs* oficiales. Fuente: [comparativa de Spacelift](https://spacelift.io/blog/opentofu-vs-terraform).

## Plan de aprendizaje

| # | Tema | Práctica sin pagar |
|---|---|---|
| 1 | Conceptos: providers, resources, variables, outputs, state | Provider `local` y `random` |
| 2 | Ciclo `init` → `plan` → `apply` → `destroy` | Archivos locales |
| 3 | State remoto y bloqueo | S3 emulado (Floci) |
| 4 | Módulos | VPC de ejemplo contra Floci |
| 5 | Mismo código con OpenTofu | `tofu` en vez de `terraform` |
| 6 | Kubernetes y Helm con Terraform (curso, sección 12) | Minikube |
| 7 | Ejemplo en Azure | Azurite / cuenta real con presupuesto |

Instalación y emuladores: ver [emuladores de nube](../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md). Otros repos relacionados: `ws-terraform` (un `intro`) y `platform-infrastructure/10-terraform-iac` (vacío); este es el hogar principal.

## Estado

⬜ Pendiente: apuntes y laboratorios. Se llena después de la revisión del curso (sección 12).
