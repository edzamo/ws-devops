# 00 · Mapa: de teoría a ejercicios en AWS EKS

> **En una frase:** Esta guía te lleva de *"tengo una cuenta AWS"* a *"mi app corre en EKS con balanceador, DNS, HTTPS, autoescalado y CI/CD"*. Cada documento de esta carpeta es **un bloque** del camino y termina con un **🧪 ejercicio** que puedes copiar y ejecutar.

> Contenido contrastado con la documentación oficial vigente (dic-2026). Las versiones de herramientas cambian rápido: antes de ejecutar un comando, confirma la versión en la doc oficial.

---

## 1. La gran foto

```mermaid
flowchart LR
    U[Usuario] -->|https://app.midominio.com| R53[Route 53<br/>DNS]
    R53 --> ALB[ALB<br/>Application Load Balancer]
    ALB --> SVC[Service NodePort]
    SVC --> POD1[Pod]
    SVC --> POD2[Pod]
    subgraph EKS[Cluster EKS]
        CP[Control Plane<br/>gestionado por AWS]
        subgraph NG[Node Group / Fargate]
            POD1
            POD2
        end
        LBC[AWS Load Balancer<br/>Controller]
        EDNS[External DNS]
        HPA[HPA + Cluster Autoscaler]
    end
    LBC -.crea y actualiza.-> ALB
    EDNS -.crea registros.-> R53
    POD1 -.-> EBS[(Disco EBS<br/>via CSI)]
    ECR[(ECR<br/>imágenes)] -.pull.-> POD1
```

**Idea clave:** en la nube Kubernetes deja de ser una isla. Unos **controladores** (pods que instalas tú) hablan con la API de AWS y crean balanceadores, registros DNS y discos **por ti**, a partir de YAML.

---

## 2. Orden de estudio y documentos

| # | Documento | Qué sabrás hacer |
| --- | --- | --- |
| 01 | [Preparar el entorno AWS](01-preparar-entorno-aws.md) | Usuario IAM, AWS CLI, verificar identidad |
| 02 | [Crear el cluster EKS](02-crear-cluster-eks.md) | Control plane, node groups, eksctl |
| 03 | [Service LoadBalancer clásico](03-service-loadbalancer-clasico.md) | Exponer un deployment con un ELB |
| 04 | [Helm y stern](04-helm-y-stern.md) | Instalar charts, ver logs de varios pods |
| 05 | [AWS Load Balancer Controller](05-aws-load-balancer-controller.md) | ALB con Ingress, permisos IAM para pods |
| 06 | [External DNS y EBS CSI](06-external-dns-y-ebs-csi.md) | DNS automático, volúmenes persistentes |
| 07 | [Autoescalado y Fargate](07-autoescalado-y-fargate.md) | HPA, Cluster Autoscaler, pods en Fargate |
| 08 | [Operar el cluster](08-operar-el-cluster.md) | Versiones, upgrades, monitoreo, ECR, Makefile |
| 09 | [ECS y Fargate](09-ecs-y-fargate.md) | La alternativa a Kubernetes de AWS |
| 10 | [Helm propio, RBAC, Kustomize, Terraform y CI/CD](10-helm-rbac-kustomize-terraform-cicd.md) | Empaquetar, dar permisos, entornos, IaC, pipeline |
| 11 | [Conceptos de las prácticas](11-guia-laboratorios.md) | Conceptos de las prácticas en la nube: ACM, cert-manager, ALB vs nginx |
| 12 | [Forma clásica vs. actual](12-clasico-vs-actual.md) | Qué dicen los tutoriales antiguos y qué se hace hoy |
| 14 | [Glosario por capas](14-glosario-por-capas.md) | Los términos de infraestructura de afuera hacia adentro (DNS, TLS, ALB, VPC, SG, ECR, IAM, SRE) |
| 13 | [Decisiones de arquitectura](13-decisiones-de-arquitectura.md) | El *por qué* (identidad, contenedores, escalado, probes, secretos, imágenes) y qué se copia igual de Minikube a EKS. Documento vivo |

> ⚠️ **Muchos tutoriales tienen años.** Lee el doc 12 en paralelo: IRSA→Pod Identity, `aws-auth`→Access Entries, Cluster Autoscaler→Karpenter/Auto Mode, `ingress-nginx` retirado, Bitnami movido, Helm 4.

---

## 3. Los 3 conceptos que se repiten en todo EKS

| Concepto | Para qué sirve | Dónde aparece |
| --- | --- | --- |
| **Controlador** (un pod que vigila y actúa) | Traduce YAML de Kubernetes → recursos de AWS | ALB Controller, External DNS, EBS CSI, Cluster Autoscaler |
| **IAM + OIDC (IRSA)** | Da permisos de AWS **solo a un pod concreto**, no a todo el nodo | Todos los controladores de arriba |
| **Helm** | Instala todo eso con un comando | Casi todo lo que instalas en el cluster |

> Si entiendes estos tres, el resto es repetir el mismo patrón con otro servicio.

---

## 4. ⚠️ Costo: léelo antes de hacer ejercicios

Estos recursos **cobran por hora aunque no los uses**. Siempre al terminar: borra en orden inverso (primero Ingress/Services → luego node groups → luego el cluster).

| Recurso | Costo aproximado | Cómo se te puede olvidar |
| --- | --- | --- |
| Control plane EKS | ~0,10 USD/h (~72 USD/mes) | Dejar el cluster creado |
| Nodos EC2 (ej. 2 × t3.medium) | según instancia | Node group vivo |
| NAT Gateway | ~0,045 USD/h + tráfico | Lo crea `eksctl` por defecto |
| ALB / ELB | ~0,02 USD/h cada uno | Borrar el Deployment pero no el Ingress/Service |
| Discos EBS | por GB-mes | Borrar el pod pero no el PVC |

Precios orientativos; confirma en la calculadora de AWS.

**Regla de oro:** `kubectl delete` de los Services/Ingress **antes** de `eksctl delete cluster`, o quedan balanceadores huérfanos cobrando.

---

## 5. Cómo practicar según tu presupuesto

| Opción | Cubre | No cubre |
| --- | --- | --- |
| Minikube (gratis) | Lab 1, 2 y todo YAML de Kubernetes | EKS, ALB, IAM, Route 53 |
| Cuenta AWS real, sesiones cortas | Todo | Cuesta; hay que borrar siempre |
| Solo leer + hacer el YAML sin aplicar | Entender el flujo | Ver cosas funcionar |

Plan sugerido: **leer todo → Minikube para Helm/Kustomize → una sola sesión larga en AWS** con los ejercicios 03, 05, 06 y 07 seguidos, y borrar al final.
