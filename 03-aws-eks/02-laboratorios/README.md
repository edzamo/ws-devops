# 03 · Laboratorios: la app empresarial en una "AWS" local

> **En una frase:** En lugar de los 10 labs del curso (app Python de ejemplo), hacemos **2 laboratorios** con nuestra propia app `poc-credit-evaluation` (Angular + 2 microservicios Quarkus/Java 21 + PostgreSQL), en la **VM Ubuntu**, simulando AWS con **Floci** y **OpenTofu**.

## 1. Por qué no replicamos los labs del curso

| Lab del curso | Qué enseña | Qué hacemos en su lugar |
| --- | --- | --- |
| 1 · P1-P4 (imagen Docker, Supervisor, Compose, MySQL) | Contenerizar una app Python simple | **Ya hecho** con nuestra app: imágenes multi-stage en Docker Hub + Compose ([05-devsecops-microservicios](../../05-devsecops-microservicios/README.md)). Entra como *checkpoint*, no se rehace. *Supervisor* (varios procesos por contenedor) lo tratamos como anti-patrón: un proceso por contenedor. |
| 2 · Minikube | Desplegar en Minikube | **Ya hecho** ([lab 04 de Kubernetes](../../02-kubernetes/02-laboratorios/lab04-proyecto-credit-evaluation/README.md)). Se reutiliza como base. |
| 3 · EKS + ALB + External DNS + SSL | Exponer en AWS real | **Lab 1, fase 5**: manifiestos "listos para EKS" (Ingress ALB, anotaciones de DNS y TLS) validados sin cluster real. |
| 4 · nginx Ingress + Let's Encrypt | Ingress y certificados | `ingress-nginx` fue retirado (mar-2026). Lo mantenemos solo como concepto en Minikube; el camino a producción es el ALB / Gateway API ([doc 12](../01-documentacion/12-clasico-vs-actual.md)). |
| 5 · ECR | Registro privado | **Lab 1, fase 2**: ECR emulado con Floci. |
| 6 · Helm | Empaquetar | **Lab 1, fase 3**: chart propio de `credit-evaluation`. |
| *(no existe en el curso)* | Infraestructura como código | **Lab 2 completo con OpenTofu**. |

## 2. Roadmap

```mermaid
flowchart LR
    V[VM lista<br/>prompt de preparación] --> C0[Checkpoint:<br/>Compose + Minikube<br/>ya hechos]
    C0 --> L1
    subgraph L1["Lab 1 · De imagen a cluster (Docker, Helm, ECR local)"]
        F2[Fase 2<br/>ECR emulado] --> F3[Fase 3<br/>Chart Helm propio] --> F4[Fase 4<br/>Kustomize / entornos] --> F5[Fase 5<br/>Manifiestos listos para EKS] --> F6[Fase 6<br/>HPA + observabilidad] --> F7[Fase 7<br/>RBAC]
    end
    L1 --> L2
    subgraph L2["Lab 2 · OpenTofu"]
        T1[Fundamentos] --> T2[AWS emulado<br/>S3, ECR, IAM] --> T3[State remoto] --> T4[Módulos] --> T5[Helm + Kubernetes<br/>sobre Minikube] --> T6[EKS: solo lectura/plan] --> T8[CI/CD escrito]
    end
```

| Lab | Documento | Duración orientativa | Costo |
| --- | --- | --- | --- |
| 1 | [lab01 · De imagen a cluster](lab01-credit-evaluation/README.md) | 6-8 h (8 fases) | 0 USD |
| 2 | [lab02 · OpenTofu](lab02-opentofu/README.md) | 5-7 h (8 fases) | 0 USD |

## 3. Qué tema practica cada laboratorio

> Regla: **ningún documento queda sin práctica**. Si no se puede simular, se dice "conceptual" y se explica por qué.

| Documento (teoría) | Se practica en | Tipo |
| --- | --- | --- |
| [01 · Entorno AWS](../01-documentacion/01-preparar-entorno-aws.md) | Lab 1 · Fase 0 (credenciales falsas `test/test`, `aws sts get-caller-identity` contra Floci) | 🟢 Simulado |
| [02 · Cluster EKS](../01-documentacion/02-crear-cluster-eks.md) | Lab 2 · Fase 6 (leer el módulo EKS + `tofu validate`) | 🟡 Solo lectura/validación |
| [03 · Service LoadBalancer](../01-documentacion/03-service-loadbalancer-clasico.md) | Lab 1 · Fase 1 (Service y `minikube tunnel`) | 🟢 Real en Minikube |
| [04 · Helm y stern](../01-documentacion/04-helm-y-stern.md) | Lab 1 · Fase 3 (chart propio) y Fase 6 (stern) | 🟢 Real |
| [05 · ALB Controller](../01-documentacion/05-aws-load-balancer-controller.md) | Lab 1 · Fase 5 (Ingress `alb` validado) | 🟡 Solo YAML |
| [06 · External DNS y EBS](../01-documentacion/06-external-dns-y-ebs-csi.md) | Lab 1 · Fase 5 (anotación DNS) y Fase 1 (PVC de Postgres) | 🟡 DNS conceptual · 🟢 PVC real |
| [07 · Autoescalado y Fargate](../01-documentacion/07-autoescalado-y-fargate.md) | Lab 1 · Fase 6 (HPA con metrics-server) | 🟢 HPA real · 🟡 CA y Fargate conceptuales |
| [08 · Operar el cluster](../01-documentacion/08-operar-el-cluster.md) | Lab 1 · Fase 2 (ECR + Makefile) y Fase 6 (Prometheus/Grafana) | 🟢 Real/simulado |
| [09 · ECS y Fargate](../01-documentacion/09-ecs-y-fargate.md) | Lab 2 · Fase 6 (tabla de decisión ECS vs EKS para esta app) | 🟡 Conceptual |
| [10 · Helm, RBAC, Kustomize, Terraform, CI/CD](../01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) | Helm → Lab 1 F3 · Kustomize → F4 · RBAC → F7 · Terraform → Lab 2 F1-F5 · CI/CD → Lab 2 F8 | 🟢 Real (CI/CD: se escribe, no se ejecuta) |
| [11 · Guía de prácticas](../01-documentacion/11-guia-laboratorios.md) | Este documento | — |
| [12 · Clásico vs. actual](../01-documentacion/12-clasico-vs-actual.md) | Se aplica en las fases 5 (ALB, Pod Identity), 7 (Access Entries) y Lab 2 F6 | — |

## 4. Qué es real y qué es simulado

| Pieza | En la VM | En AWS real | Diferencia |
| --- | --- | --- | --- |
| S3, SQS, IAM, ECR | **Floci** (emulador, puerto 4566) | Servicios reales | Misma API; algunos detalles no se emulan |
| Kubernetes | **Minikube** | EKS | EKS añade control plane gestionado, IAM, ALB |
| Balanceador | Ingress de Minikube | **ALB** + AWS Load Balancer Controller | Solo se **valida el YAML**; no se crea un ALB |
| DNS / HTTPS | `/etc/hosts` o `nip.io` | Route 53 + External DNS + ACM | Conceptual |
| IaC | **OpenTofu** (y comparación con Terraform) | Igual | Mismo código; cambia el *endpoint* |

> **Regla de honestidad:** Floci es un proyecto joven. La cobertura de `ecr`, `eks`, `elbv2` o `route53` **se mide en la Fase 0 del Lab 1** (comprobación rápida de Floci). Cada fase tiene un **plan B** si algo no está soportado. Lo que no se pueda simular se marca "conceptual", no se inventa.

## 5. Reglas del laboratorio

1. **Cero credenciales reales.** Solo `test/test` contra el emulador. Nunca claves de AWS en la VM.
2. **Escribe tú los manifiestos y archivos `.tf`.** Aquí hay esqueletos con `TODO`, no soluciones (mismo método del lab de Kubernetes).
3. **Cada fase termina con una verificación** ("✅ funcionó si…") y una **limpieza**.
4. Si algo falla: primero diagnostica (`describe`, `logs`, `tofu plan`) y luego pregunta.
5. Sin `commit` ni `push` desde la VM salvo que se pida.

## 6. Requisitos de la VM

| Herramienta | Para qué | Verifica con |
| --- | --- | --- |
| Docker Engine + Compose | Imágenes, Compose y Floci | `docker compose version` |
| **Floci** (`floci/floci`, puerto 4566) | AWS emulada (S3, SQS, IAM, ECR…) | `docker ps` |
| AWS CLI v2 | Hablar con el emulador (`--endpoint-url`) | `aws --version` |
| Minikube + kubectl | Cluster local (reemplaza EKS) | `minikube status` |
| Helm 4 (o 3) · stern | Charts y logs de varios pods | `helm version` · `stern --version` |
| **OpenTofu** (`tofu`) y Terraform | IaC (lab 2) | `tofu version` |
| make · jq · git | Utilidades | — |

Mínimo recomendado: 2 CPU, 4 GB de RAM libres, 20 GB de disco. Si no alcanza para Floci y Minikube a la vez, alterna: apaga uno mientras usas el otro.

Estado real de esta VM (versiones, alcance de Floci, cómo levantar/apagar, problemas resueltos y retiro del disco temporal): [informe-vm-ubuntu.md](informe-vm-ubuntu.md).

## 7. Cómo arrancar

1. Abre Claude Code en la VM (rama `feature/revision-aws`) y usa el [prompt de ejecución](PROMPT-ejecutar-laboratorios.md): te guía como tutor, fase por fase.
2. Orden: **Lab 1 → Lab 2**.
3. Antes de cada fase lee los documentos de su fila "📖 Lee antes" (son cortos): cada uno termina con un 🧪 ejercicio que esa fase pone en práctica.

## 8. Documentación de apoyo

| Para… | Lee |
| --- | --- |
| Entender cada servicio de AWS que se simula | [../01-documentacion/](../01-documentacion/00-mapa.md) |
| Ver el sistema y su seguridad | [arquitectura.md](../../02-kubernetes/02-laboratorios/lab04-proyecto-credit-evaluation/arquitectura.md) |
| Emuladores de nube | [emuladores](../../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md) |
| Terraform vs OpenTofu | [04-terraform/README.md](../../04-terraform/README.md) |
