# 04 · Kubernetes y Docker en AWS (EKS)

**Objetivo:** entender cómo la app `poc-credit-evaluation` (Angular + 2 microservicios Quarkus + PostgreSQL) pasa de Docker Compose y Minikube a **AWS (EKS, ECR, ALB, Route 53)**, y practicarlo en la VM Linux **sin cuenta ni tarjeta** (emulador Floci + Minikube + OpenTofu).

> **Alcance:** en el roadmap la nube principal es **Azure**; AWS es **conceptual**. Lo aprendido aquí es portable (contenedores, Kubernetes, Helm, IaC, CI/CD). Los nombres cambian: ver el [mapeo EKS/AKS/GKE](../02-kubernetes/01-documentation/26-kubernetes-en-la-nube-eks-aks-gke.md).

## Cómo se estudia

```mermaid
flowchart LR
    D[📖 01-documentacion<br/>15 documentos cortos] -->|cada uno dice<br/>'Practica en…'| L[🧪 02-laboratorios<br/>Lab 1 y Lab 2]
    L -->|'📖 Lee antes'<br/>en cada fase| D
```

1. Abre la fase del laboratorio que toca.
2. Lee los 1-2 documentos de su fila **"📖 Lee antes"** (5-10 min cada uno).
3. Haz la fase: tú escribes los archivos con `TODO`; el tutor (Claude en la VM) te guía con el [prompt](02-laboratorios/PROMPT-ejecutar-laboratorios.md).
4. Verifica ("✅ funcionó si…"), responde las preguntas de revisión y limpia.

Mismo método que [02-kubernetes](../02-kubernetes/02-laboratorios/README.md).

## 📖 01 · Documentación (la teoría, de junior a senior)

Empieza por el [mapa](01-documentacion/00-mapa.md). Cada documento tiene analogía, diagramas UML y un 🧪 ejercicio.

| # | Documento | Se practica en |
| --- | --- | --- |
| 01 | [Entorno AWS](01-documentacion/01-preparar-entorno-aws.md) | Lab 1 · F0 |
| 02 | [Cluster EKS](01-documentacion/02-crear-cluster-eks.md) | Lab 2 · F6 |
| 03 | [Service LoadBalancer](01-documentacion/03-service-loadbalancer-clasico.md) | Lab 1 · F1 |
| 04 | [Helm y stern](01-documentacion/04-helm-y-stern.md) | Lab 1 · F3, F6 |
| 05 | [AWS Load Balancer Controller](01-documentacion/05-aws-load-balancer-controller.md) | Lab 1 · F5 |
| 06 | [External DNS y EBS CSI](01-documentacion/06-external-dns-y-ebs-csi.md) | Lab 1 · F1, F5 |
| 07 | [Autoescalado y Fargate](01-documentacion/07-autoescalado-y-fargate.md) | Lab 1 · F6 |
| 08 | [Operar el cluster (versiones, monitoreo, ECR)](01-documentacion/08-operar-el-cluster.md) | Lab 1 · F2, F6 |
| 09 | [ECS y Fargate](01-documentacion/09-ecs-y-fargate.md) | Lab 2 · F6 |
| 10 | [Helm, RBAC, Kustomize, Terraform, CI/CD](01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) | Lab 1 · F3-F4-F7 · Lab 2 · F1-F5-F8 |
| 11 | [Conceptos de las prácticas en la nube](01-documentacion/11-guia-laboratorios.md) | Referencia |
| 12 | [Clásico vs. actual (verificado dic-2026)](01-documentacion/12-clasico-vs-actual.md) | Aplica a todo |
| 13 | [Decisiones de arquitectura: de Kubernetes a AWS](01-documentacion/13-decisiones-de-arquitectura.md) · **vivo** (crece con cada fase) | Preguntas de revisión de todas las fases |
| 14 | [Glosario por capas](01-documentacion/14-glosario-por-capas.md) (DNS, TLS, ALB, VPC, SG, ECR, IAM, SRE…) | Consulta: léelo sin prisa |

## 🧪 02 · Laboratorios

Tres piezas: [README](02-laboratorios/README.md) (roadmap y matriz tema→lab) y dos laboratorios con **la app propia**.

| Lab | Qué construyes | Fases | Costo |
| --- | --- | --- | --- |
| [1 · De imagen a cluster](02-laboratorios/lab01-credit-evaluation/README.md) | Registro ECR local, chart de Helm, Kustomize, manifiestos para EKS, HPA, observabilidad y RBAC | 0-7 | 0 USD |
| [2 · OpenTofu](02-laboratorios/lab02-opentofu/README.md) | AWS emulada como código, state remoto, módulos, Helm+K8s, lectura de EKS, CI/CD | 1-8 | 0 USD |

Orden: **Lab 1 → Lab 2**. Entorno: VM Ubuntu con Docker, Floci, Minikube, Helm, stern y OpenTofu (requisitos en el [README de laboratorios](02-laboratorios/README.md#6-requisitos-de-la-vm)).

## Seguimiento

Estado: ⬜ pendiente · 🟨 en curso · ✅ hecho y revisado.

| Bloque | Estado |
| --- | --- |
| Documentación (15 documentos; el 13 es vivo, el 14 es glosario) | 🟨 Escrita; falta tu lectura |
| Terraform/OpenTofu (teoría en [04-terraform](../04-terraform/README.md)) | ✅ Lista; se practica en el Lab 2 |
| Lab 1 · F0 Checkpoint | 🟨 Hecho en la VM (2026-12-23): perfiles + `admin-eks`, Floci 10/10, app por API y navegador. **Falta solo `RESULTADO.md`** |
| Lab 1 · F1 Minikube | ⬜ |
| Lab 1 · F2 ECR local + Makefile | ⬜ |
| Lab 1 · F3 Helm | ⬜ |
| Lab 1 · F4 Kustomize | ⬜ |
| Lab 1 · F5 Manifiestos para EKS | ⬜ |
| Lab 1 · F6 HPA y observabilidad | ⬜ |
| Lab 1 · F7 RBAC | ⬜ |
| Lab 2 · F1-F2 Fundamentos y AWS emulada | ⬜ |
| Lab 2 · F3-F4 State remoto y módulos | ⬜ |
| Lab 2 · F5 Helm + Kubernetes | ⬜ |
| Lab 2 · F6 EKS/ECS (lectura y decisión) | ⬜ |
| Lab 2 · F7-F8 OpenTofu vs Terraform · CI/CD | ⬜ |

> **Lo único pendiente es hacer los laboratorios.** Leer la documentación antes de cada fase es parte del laboratorio; al terminarlos se puede cerrar este bloque del roadmap.

## Qué es conceptual (no se simula)

EKS real, ALB real, Route 53 y ACM, Cluster Autoscaler/Karpenter, Fargate, ECS y el costo real en AWS: se estudian en la documentación y se **escriben/validan** en los labs, pero no se crean sin una cuenta real.

## Referencias externas

[REFERENCIAS.md](REFERENCIAS.md): análisis del repositorio del curso original (2022): qué ideas sirven y qué está desactualizado. Solo consulta.

## Relación con otras carpetas

| Tema | Dónde |
| --- | --- |
| Docker y Compose | [01-contenedores](../01-contenedores/) · [05-devsecops-microservicios](../05-devsecops-microservicios/) |
| Kubernetes en Minikube (lab 04) | [02-kubernetes](../02-kubernetes/) |
| Terraform y OpenTofu (teoría) | [04-terraform](../04-terraform/README.md) (el código del Lab 2 irá en `04-terraform/lab-credit-evaluation/`) |
| Pipeline DevSecOps y CodePipeline | [05-devsecops-microservicios](../05-devsecops-microservicios/) |
| Emuladores de nube | [01-contenedores/00-fundamentos](../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md) |
