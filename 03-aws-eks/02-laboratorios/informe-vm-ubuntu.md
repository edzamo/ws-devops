# 🧾 Informe: VM Ubuntu lista para simular AWS

> Resultado de preparar la VM (prompt original retirado en la reestructuración del 2026-12-22) el **2026-12-21**.
> VM: Ubuntu 26.04.1 LTS en UTM (Apple Virtualization), **arm64**, 4 CPU, 11 GiB RAM.

## 1. Herramientas

| Herramienta | Versión | Origen |
|---|---|---|
| Docker Engine + Compose | 29.1.3 / 2.40.3 | Ya existía |
| kubectl | 1.35.12 | Ya existía (snap) |
| Minikube | 1.35.0 (Kubernetes 1.32.0) | Ya existía |
| make | 4.4.1 | `apt` |
| AWS CLI v2 | 2.44.6 | Instalador oficial → `~/.local/bin` |
| OpenTofu | 1.13.12 | Release oficial, SHA256 verificado |
| Terraform | 1.17.3 | releases.hashicorp.com, SHA256 verificado |
| Helm | 4.3.3 | get.helm.sh, SHA256 verificado |
| Kustomize | 5.8.3 | Release oficial, SHA256 verificado |
| stern | 1.35.0 | Release oficial, SHA256 verificado |
| Floci | 2.7.0 (`floci/floci`, arm64) | Docker Hub |

Todo lo nuevo está en `~/.local/bin` (sin `sudo`). `docker run hello-world` funciona sin `sudo`.

## 2. Alcance de Floci por servicio

| Servicio | Resultado | Nota |
|---|---|---|
| S3, SQS, SNS, DynamoDB | ✅ | Crear y listar |
| IAM | ✅ | Usuarios y access keys **del emulador** |
| ECR | ✅ | `docker login` + `docker push` + `list-images` reales |
| EC2 (VPC, subnets, SG) | ✅ | Valida como AWS (subnets reales, AZ) |
| **EKS** | ✅ | **Clúster real (k3s)**: `update-kubeconfig` → `kubectl get nodes` → deployment Running |
| ELBv2 (ALB/NLB) | ✅ | Exige 2 subnets en 2 AZ, igual que AWS |
| Route 53, ACM, Secrets Manager | ✅ | API de control |
| CloudWatch métricas / Logs | ✅ | |
| ECS (cluster, task definition) | ✅ | API de control |
| Auto Scaling | ✅ | Responde a lectura |

**Condiciones para EKS real** (si no, el clúster queda solo como metadatos):
1. Floci necesita el socket de Docker (`/var/run/docker.sock`) y una red compartida (`FLOCI_SERVICES_EKS_DOCKER_NETWORK`).
2. `kubectl` **no acepta** el par `test/test`: hay que crear un usuario IAM y su access key **dentro de Floci** (credencial falsa, solo local).

## 3. OpenTofu vs Terraform

Mismo `main.tf` (bucket S3 + cola SQS, provider `hashicorp/aws` 6.75.0 apuntando a `localhost:4566`):

| Paso | OpenTofu | Terraform |
|---|---|---|
| init | ✅ (firma verificada) | ✅ (firmado por HashiCorp) |
| plan | 2 to add | 2 to add |
| apply + verificación con `aws` | ✅ bucket y cola creados | ✅ bucket y cola creados |
| destroy | ✅ 0 recursos restantes | ✅ 0 recursos restantes |

**Resultado idéntico.**

## 4. Minikube + Helm

- `minikube start --driver=docker --cpus=2 --memory=3072` → nodo `Ready`.
- `helm install web bitnami/nginx` → `Running`; `helm uninstall` OK.
- Addon `ingress` habilitado (controlador NGINX listo, para la lección 103).
- Floci + EKS k3s + Minikube a la vez: quedaron **6,2 GiB de RAM disponibles**. No hace falta alternar.

## 5. Problemas encontrados y solución

| Problema | Solución |
|---|---|
| Disco raíz al 82 % (11 GB libres, mínimo 20) | Segundo disco de UTM (100 GB, **temporal**): partición de 50 GB en `/mnt/lab-data`; Docker usa `data-root: /mnt/lab-data/docker`. Se borraron los datos de Docker y Minikube de labs anteriores: raíz al 48 % |
| Docker 29 guardaba las imágenes en `/var/lib/containerd` (disco raíz) | `"features": {"containerd-snapshotter": false}` en `/etc/docker/daemon.json` → driver `overlay2`, todo en el disco del lab |
| `sudo` pide contraseña | Herramientas en `~/.local/bin`; lo de `sudo` lo ejecutó el usuario |
| EKS solo metadatos y luego `Unauthorized` en `kubectl` | Socket de Docker + red compartida + access key IAM del emulador (ver sección 2) |
| Helm actual es v4 (el curso usa v3) | Los comandos básicos son iguales; si algo difiere, se anota en la lección |

## 6. Qué queda como estudio conceptual (propuesta)

| Tema del curso | Por qué no se replica tal cual |
|---|---|
| `eksctl` (lección 53) | Excluido por el prompt; se usa `aws eks` + Terraform |
| AWS Load Balancer Controller, External DNS (56-57) | El ALB de Floci es de control; el tráfico real se practica con NGINX Ingress en Minikube |
| EBS CSI, Cluster Autoscaler, Fargate (58, 60, 61) | Dependen de infraestructura real de AWS (discos, instancias, Fargate) |
| ECS ejecutando tareas y servicios (76-79) | Se probó la API de control; ejecución real por confirmar en la sección 8 |
| IAM con políticas aplicadas (sección 10) | Floci valida IAM de forma parcial; RBAC se practica en Kubernetes |

## 7. Levantar y apagar el laboratorio

`~/lab-aws/compose.yaml` define Floci (fuera del repo). Floci guarda el estado **en memoria**: al reiniciar, se recrean los recursos.

```bash
# --- Levantar ---
cd ~/lab-aws && docker compose up -d
export AWS_ENDPOINT_URL=http://localhost:4566 AWS_DEFAULT_REGION=us-east-1
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test
minikube start                       # si la lección usa Minikube

# Para EKS: credencial IAM del emulador (test/test no sirve para kubectl)
aws iam create-user --user-name lab-admin
aws iam create-access-key --user-name lab-admin   # exporta su AccessKeyId/SecretAccessKey

# --- Apagar ---
minikube stop
aws eks delete-cluster --name <clúster>           # borra sus contenedores k3s
cd ~/lab-aws && docker compose down
```

## ⚠️ Pendiente al terminar el curso

Retirar el disco temporal de 100 GB:
1. `minikube delete` y `docker compose down`.
2. Borrar `/etc/docker/daemon.json` y reiniciar Docker.
3. Quitar la línea `lab-data` de `/etc/fstab`.
4. `sudo umount /mnt/lab-data`.
5. Quitar el disco en UTM.
