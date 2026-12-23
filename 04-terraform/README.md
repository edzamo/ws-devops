# 04 · Terraform y OpenTofu (infraestructura como código)

> **En una frase:** describes la infraestructura en archivos (`.tf`), revisas qué cambiaría (`plan`) y la creas o destruyes de forma repetible (`apply`/`destroy`).
>
> **Analogía:** el plano de la tienda escrito en papel. Lo revisas, lo versionas y puedes reconstruir la tienda entera cuando quieras.

**Cómo se conecta con el resto:** esta carpeta es la **teoría y el código de IaC**; la práctica guiada es el [Lab 2 · OpenTofu](../03-aws-eks/02-laboratorios/lab02-opentofu/README.md) de `03-aws-eks`, que crea la infraestructura de `poc-credit-evaluation` contra **Floci** (AWS emulada) y **Minikube**. El código de ese laboratorio vive aquí: `04-terraform/lab-credit-evaluation/`.

```mermaid
flowchart LR
    DOC[03-aws-eks/01-documentacion<br/>qué es ECR, IAM, EKS] --> L1[Lab 1<br/>a mano con CLI y Helm]
    L1 --> L2[Lab 2 · OpenTofu<br/>lo mismo como código]
    L2 --> CODE[04-terraform/lab-credit-evaluation/]
    CODE --> FLOCI[(Floci :4566)]
    CODE --> MK[(Minikube)]
    CODE -.mismo código,<br/>otro endpoint.-> AWS[(AWS real)]
    CODE -.otro provider.-> AZ[(Azure)]
```

## ¿Una herramienta para todas las nubes?

Sí: Terraform y OpenTofu funcionan con **providers** (`aws`, `azurerm`, `google`, `kubernetes`, `helm`…). El lenguaje es el mismo; cambia el provider y los nombres de los recursos. Por eso vive en su propia carpeta y no dentro de AWS.

| Herramienta | Nube | Lenguaje | Idea |
|---|---|---|---|
| **Terraform** (HashiCorp/IBM) | Todas | HCL (`.tf`) | El estándar histórico; licencia BSL |
| **OpenTofu** | Todas | HCL (`.tf`) | Fork open source (MPL 2.0, CNCF) con los mismos `.tf` |
| **CloudFormation** (AWS) | Solo AWS | JSON/YAML | La IaC **propia de AWS**; `eksctl` la usa por debajo |
| **AWS CDK** (AWS) | Solo AWS | TypeScript, Java, Python… | Escribes código y genera CloudFormation |
| **Bicep / ARM** (Microsoft) | Solo Azure | Bicep | La IaC propia de Azure |
| **Infrastructure Manager** (Google) | Solo GCP | HCL (Terraform) | Terraform gestionado; reemplaza a Deployment Manager (fin de soporte 2026) |
| **Pulumi** | Todas | Lenguajes generales | Alternativa con código real en vez de HCL |

> **Regla práctica:** si trabajas en una sola nube y quieres lo nativo → CloudFormation/CDK (AWS) o Bicep (Azure). Si quieres **una sola herramienta para todo** (Kubernetes, Helm, DNS, varias nubes) → Terraform/OpenTofu. Para tu contexto (Azure principal, AWS conceptual) tiene más sentido aprender **OpenTofu/Terraform** una vez y cambiar de provider.

## Terraform/OpenTofu + Floci

Floci imita la API de AWS en `http://localhost:4566`. OpenTofu no sabe que no es AWS real: solo cambias el *endpoint*.

```hcl
provider "aws" {
  region                      = "us-east-1"
  access_key                  = "test"      # claves falsas, solo contra el emulador
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  s3_use_path_style           = true
  endpoints {                               # añade los servicios que Floci soporte
    s3  = "http://localhost:4566"
    sqs = "http://localhost:4566"
    iam = "http://localhost:4566"
    ecr = "http://localhost:4566"
  }
}
```

| Paso a AWS real | Qué cambia |
|---|---|
| Credenciales | Se quitan las claves; vienen de un rol/OIDC |
| `endpoints` y `skip_*` | Se eliminan |
| Servicios no soportados por Floci | Ahora sí se pueden aplicar (con costo) |

> Floci es joven: confirma en su README qué servicios soporta y si cubre CloudFormation. Lo que no soporte se **valida** (`tofu validate`) pero no se aplica. Ver [emuladores de nube](../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md).

## Terraform vs OpenTofu

| | Terraform (HashiCorp/IBM) | OpenTofu |
|---|---|---|
| Licencia | BSL 1.1 desde la 1.6 (la 1.5.7 fue la última MPL) | **MPL 2.0** (open source) |
| Gobierno | HashiCorp | Linux Foundation; proyecto de la CNCF |
| Archivos | `.tf` | Los mismos `.tf` (casi siempre sin cambios) |
| Comando | `terraform` | `tofu` |
| Atención | — | Una restricción `required_version` pensada para Terraform puede bloquear OpenTofu |

Es la misma relación que Docker frente a Podman: mismo concepto, distinta licencia y herramienta. Las versiones exactas cambian rápido: consulta los *changelogs* oficiales. Fuente: [comparativa de Spacelift](https://spacelift.io/blog/opentofu-vs-terraform).

## Contenido de esta carpeta

| | Qué | Documento |
|---|---|---|
| 📖 01 | Conceptos y flujo: provider, state, módulos, plan/apply; qué cubre y qué no | [01-conceptos-y-flujo](01-documentacion/01-conceptos-y-flujo.md) |
| 📖 02 | OpenTofu vs Terraform y cómo instalarlos en Linux | [02-opentofu-vs-terraform-e-instalacion](01-documentacion/02-opentofu-vs-terraform-e-instalacion.md) |
| 📖 03 | AWS, Azure y GCP con la misma herramienta; IaC nativa de cada nube | [03-multinube-aws-azure-gcp](01-documentacion/03-multinube-aws-azure-gcp.md) |
| 🧪 | Laboratorios: Lab 2 de `03-aws-eks` + ejercicio de traducción a Azure/GCP | [02-laboratorios](02-laboratorios/README.md) |

## Plan de aprendizaje → laboratorio

| # | Tema | Práctica sin pagar | Fase del [Lab 2](../03-aws-eks/02-laboratorios/lab02-opentofu/README.md) |
|---|---|---|---|
| 1 | Providers, resources, variables, outputs, state | Providers `local` y `random` | F1 |
| 2 | Ciclo `init` → `plan` → `apply` → `destroy` | Archivos locales | F1 |
| 3 | AWS como código: S3, SQS, ECR, IAM | Floci | F2 |
| 4 | State remoto y bloqueo | S3 emulado (Floci) | F3 |
| 5 | Módulos y `for_each` | Repos ECR de la app | F4 |
| 6 | Kubernetes y Helm con Terraform | Minikube | F5 |
| 7 | Leer el módulo de EKS y decidir ECS vs EKS | `tofu validate` | F6 |
| 8 | Mismo código con Terraform | `terraform` en vez de `tofu` | F7 |
| 9 | IaC en un pipeline (`fmt`/`validate`/`plan`) | Workflow escrito | F8 |
| 10 | Ejemplo en Azure | Azurite / cuenta real con presupuesto | Después del Lab 2 |

## Estado

| Bloque | Estado |
|---|---|
| Teoría y documentación | ✅ Lista |
| Lab 2 · OpenTofu (fases 1-8) | ⬜ Pendiente: se hace en la VM |
| Ejercicio Azure/GCP (`validate`) | ⬜ Pendiente |

Otros repos relacionados: `ws-terraform` (un `intro`) y `platform-infrastructure/10-terraform-iac` (vacío); este es el hogar principal.
