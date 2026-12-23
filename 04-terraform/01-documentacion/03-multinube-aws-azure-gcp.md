# 03 · Multinube: AWS, Azure y GCP con la misma herramienta

> **En una frase:** el lenguaje (HCL) y el flujo (`init → plan → apply`) son iguales en todas las nubes; solo cambian el **provider** y los **nombres de los recursos**.
>
> 🧪 **Practica en:** [Lab 2 · Fase 2](../../03-aws-eks/02-laboratorios/lab02-opentofu/README.md) (AWS emulada) y el [ejercicio de traducción](../02-laboratorios/README.md) (Azure y GCP, solo `validate`).

## 1. Qué IaC usar según la nube

| Nube | IaC **nativa** | Estado | Multinube |
| --- | --- | --- | --- |
| **AWS** | CloudFormation (+ CDK) | Vigente. `eksctl` la usa por debajo | Terraform / OpenTofu |
| **Azure** | Bicep (compila a ARM) | Vigente, la recomendada por Microsoft | Terraform / OpenTofu |
| **GCP** | Deployment Manager | ⚠️ **Fin de soporte** (2026; revisa fechas exactas): Google redirige a **Infrastructure Manager**, que ejecuta **Terraform** | Terraform / OpenTofu |

**Lectura:** en GCP la propia nube ya adoptó Terraform como camino oficial. En Azure y AWS lo nativo sigue vigente, pero Terraform/OpenTofu cubre ambas con una sola habilidad. Para tu caso (Azure principal, AWS conceptual) la mejor inversión es **OpenTofu**, y Bicep como complemento si el equipo lo usa.

## 2. Mismo concepto, distinto nombre

| Necesidad | AWS (`aws`) | Azure (`azurerm`) | GCP (`google`) |
| --- | --- | --- | --- |
| Agrupación | *(cuenta/tags)* | `azurerm_resource_group` | *(proyecto)* |
| Red | `aws_vpc`, `aws_subnet` | `azurerm_virtual_network`, `azurerm_subnet` | `google_compute_network`, `google_compute_subnetwork` |
| Registro de imágenes | `aws_ecr_repository` | `azurerm_container_registry` | `google_artifact_registry_repository` |
| Kubernetes | `aws_eks_cluster` | `azurerm_kubernetes_cluster` | `google_container_cluster` |
| Objetos | `aws_s3_bucket` | `azurerm_storage_account` + `azurerm_storage_container` | `google_storage_bucket` |
| Cola | `aws_sqs_queue` | `azurerm_servicebus_queue` | `google_pubsub_topic` |
| Secretos | `aws_secretsmanager_secret` | `azurerm_key_vault` + secreto | `google_secret_manager_secret` |
| Identidad de un pod | Pod Identity / IRSA | Workload Identity | Workload Identity |
| State remoto | Backend `s3` | Backend `azurerm` (Blob) | Backend `gcs` |

```mermaid
flowchart LR
    CODE[Tu código HCL] --> P1[provider aws]
    CODE --> P2[provider azurerm]
    CODE --> P3[provider google]
    P1 --> A[(AWS)]
    P2 --> B[(Azure)]
    P3 --> C[(GCP)]
    CODE --> P4[provider kubernetes + helm] --> K[(Cualquier cluster)]
```

> **Ojo:** **no** existe "un código que sirva para todas las nubes". Cada recurso es del provider de su nube. Lo portable es la habilidad, los módulos propios bien pensados y la parte de Kubernetes/Helm, que es igual en todas.

## 3. Emuladores para practicar

| Nube | Emulador | Cobertura con Terraform |
| --- | --- | --- |
| AWS | **Floci** (o LocalStack) | Buena para S3/SQS/IAM; verificar ECR/EKS |
| Azure | Azurite (Blob/Queue/Table), emuladores de Cosmos/Service Bus | El provider `azurerm` espera la API real de ARM: **no sustituye** a una suscripción. Se practica con `validate` y `plan` sin aplicar |
| GCP | Emuladores de Pub/Sub, Firestore, etc. | Igual: el provider `google` necesita la API real |
| Kubernetes | Minikube | ✅ Completa |
