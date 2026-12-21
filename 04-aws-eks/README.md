# 04 · Kubernetes y Docker en AWS (revisión del curso)

Revisión del curso **«Kubernetes y Docker en AWS desde cero»**, secciones 4 a 14. El objetivo es primero **entender y documentar** cada lección y, al final, **replicar los ejercicios** en la máquina virtual de laboratorio.

> **Rama:** `feature/revision-aws`

## Cómo trabajamos

1. **Revisión (fase actual):** por cada lección, se pega el resumen que genera la IA de Udemy en [01-resumenes/](01-resumenes/) y se ordena como documentación.
2. **Replicación (fase final):** cuando se avise que el temario está terminado, se vuelve a la máquina virtual y se rehacen los laboratorios.
3. **¿Y el costo de AWS?** Una cuenta real exige tarjeta y deja cobros si algo queda encendido. Alternativa a evaluar: emuladores locales ([emuladores de nube](../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md)) y Minikube. Ojo: **EKS, ALB e IAM no se emulan bien** en la capa gratuita; hay que decidir qué laboratorios se simulan y cuáles solo se estudian.

> 🧭 **¿AWS o Azure?** Decisión previa a la cuenta real: [00-decision-aws-vs-azure.md](00-decision-aws-vs-azure.md)

> 🧰 **Preparar la VM de laboratorio (temporal):** [02-PROMPT-preparar-vm-ubuntu.md](02-PROMPT-preparar-vm-ubuntu.md)

## Temario

Duración total aproximada: **~15 h** · 58 lecciones. Estado: ⬜ pendiente · 🟨 resumen pegado · ✅ documentado.

### Sección 4 · Kubernetes en AWS con EKS (3 h 20 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 48 | Presentación de la lección - EKS | 2 | ⬜ |
| 49 | Introducción y preparación del entorno | 7 | ⬜ |
| 50 | Creación del Control Plane | 19 | ⬜ |
| 51 | Desplegar workers a través de Node Groups | 23 | ⬜ |
| 52 | Desplegar deployment y servicio tipo ELB | 8 | ⬜ |
| 53 | eksctl | 8 | ⬜ |
| 54 | Introducción a HELM | 6 | ⬜ |
| 55 | Salida de logs de varios pods con stern | 4 | ⬜ |
| 56 | AWS Load Balancer Controller | 22 | ⬜ |
| 57 | External DNS | 20 | ⬜ |
| 58 | EBS con EBS CSI Controller | 14 | ⬜ |
| 59 | HPA (Horizontal Pod Autoscaler) | 22 | ⬜ |
| 60 | Cluster Autoscaler | 20 | ⬜ |
| 61 | Fargate en EKS | 25 | ⬜ |

### Sección 5 · Actualización EKS - Junio 2023 (42 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 62 | Crear el cluster - Nuevas opciones | 7 | ⬜ |
| 63 | Release dates y final de soporte en la documentación | 6 | ⬜ |
| 64 | Instalar kubectl y desplegar nodos | 7 | ⬜ |
| 65 | Versiones del API | 10 | ⬜ |
| 66 | Actualizar las versiones del cluster | 13 | ⬜ |

### Sección 6 · Monitorización (37 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 67 | Prometheus y Grafana | 19 | ⬜ |
| 68 | ELK | 17 | ⬜ |

### Sección 7 · ECR (28 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 69 | Presentación de la lección - ECR | 1 | ⬜ |
| 70 | Configurar ECR y subir imágenes | 18 | ⬜ |
| 71 | Makefile | 8 | ⬜ |

### Sección 8 · ECS y Fargate (1 h 28 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 72 | Presentación de la lección - ECS | 1 | ⬜ |
| 73 | Crear imagen | 4 | ⬜ |
| 74 | Crear Cluster | 9 | ⬜ |
| 75 | Task Definition | 9 | ⬜ |
| 76 | Tasks | 8 | ⬜ |
| 77 | Servicios | 10 | ⬜ |
| 78 | Balanceadores de carga | 22 | ⬜ |
| 79 | Replicar todo con Fargate | 15 | ⬜ |
| 80 | Monitorización del cluster y fin de la sección | 10 | ⬜ |

### Sección 9 · Helm (1 h 1 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 81 | Presentación de la lección - Helm | 1 | ⬜ |
| 82 | Introducción e instalar charts | 18 | ⬜ |
| 83 | Parámetros | 11 | ⬜ |
| 84 | Inspeccionar un chart | 15 | ⬜ |
| 85 | Crear un Chart | 8 | ⬜ |
| 86 | Subir el Chart a ECR | 8 | ⬜ |

### Sección 10 · RBAC (31 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 87 | Crear usuario IAM con acceso de solo lectura a un namespace | 21 | ⬜ |
| 88 | Ligar role de IAM a un service account | 10 | ⬜ |

### Sección 11 · Kustomize (14 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 89 | Introducción | 10 | ⬜ |
| 90 | Trabajando con entornos | 4 | ⬜ |

### Sección 12 · Terraform (49 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 91 | Desplegar VPC | 13 | ⬜ |
| 92 | Desplegar Cluster EKS | 14 | ⬜ |
| 93 | Desplegar Helm Charts | 8 | ⬜ |
| 94 | Desplegar recursos Kubernetes con Terraform | 14 | ⬜ |

### Sección 13 · CI/CD (31 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 95 | Continuous Delivery con CodePipeline y CodeBuild | 31 | ⬜ |

### Sección 14 · Laboratorios (1 h 45 min)

| # | Lección | Min | Estado |
|---|---|---|---|
| 96 | Laboratorio 1 - Parte 1 - Crear una imagen docker | 13 | ⬜ |
| 97 | Laboratorio 1 - Parte 2 - Añadir Supervisor | 9 | ⬜ |
| 98 | Laboratorio 1 - Parte 3 - Docker Compose | 8 | ⬜ |
| 99 | Laboratorio 1 - Parte 4 - Añadir Base de datos MySQL | 12 | ⬜ |
| 100 | Laboratorio 2 - Desplegar aplicación en Minikube | 9 | ⬜ |
| 101 | Laboratorio 3 - Parte 1 aplicación en EKS con Load balancer ALB y External DNS | 11 | ⬜ |
| 102 | Laboratorio 3 - Parte 2 aplicación en EKS con Load balancer ALB y SSL | 14 | ⬜ |
| 103 | Laboratorio 4 - aplicación en EKS con nginx ingress y certificado Let's Encrypt | 11 | ⬜ |
| 104 | Laboratorio 5 - ECR | 7 | ⬜ |
| 105 | Laboratorio 6 - Helm | 12 | ⬜ |

## Conexión con lo que ya hicimos

| Tema del curso | Ya visto en este workspace |
|---|---|
| Deployments, Services, Ingress | [02-kubernetes](../02-kubernetes/) (labs 01-05 en Minikube) |
| EKS vs AKS vs GKE (mapeo conceptual) | [26 · Kubernetes en la nube](../02-kubernetes/01-documentation/26-kubernetes-en-la-nube-eks-aks-gke.md) |
| Docker, Compose (lab 1) | [01-contenedores/01-docker](../01-contenedores/01-docker/) |
| CodePipeline y CodeBuild | [05-devsecops-microservicios](../05-devsecops-microservicios/) (orquestador `aws-codepipeline`) |
| Simular AWS sin pagar | [Emuladores de nube](../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md) |
