# 🧰 PROMPT temporal: preparar la VM Ubuntu para simular AWS

> **Archivo temporal.** Sirve para que una sesión de Claude Code **dentro de la VM Ubuntu** deje listo el entorno del laboratorio. Cuando la VM esté lista y verificada, se borra o se gradúa a `03-terraform/` y `04-aws-eks/`.
>
> **Cómo usarlo:** en la VM, `git clone` el repo, `git checkout feature/revision-aws`, abre Claude Code en la carpeta y dile: *«Lee `04-aws-eks/02-PROMPT-preparar-vm-ubuntu.md` y ejecuta lo que indica el bloque PROMPT»*.

---

## 📋 PROMPT (lo que debe leer y ejecutar el agente)

Eres un asistente de DevOps. Vas a preparar **esta máquina Ubuntu** (una VM de laboratorio) para **simular AWS sin cuenta ni tarjeta** y practicar Kubernetes, Helm, Kustomize y Terraform/OpenTofu. Responde en español.

### Reglas (obligatorias)
1. **Nunca uses credenciales reales de AWS ni Azure.** Para el emulador usa solo valores falsos: `AWS_ACCESS_KEY_ID=test`, `AWS_SECRET_ACCESS_KEY=test`, `AWS_DEFAULT_REGION=us-east-1`. No pidas ni guardes claves reales.
2. **Primero inspecciona, luego instala.** Revisa qué ya existe y no reinstales ni cambies versiones sin avisar.
3. **Solo instala lo de la lista.** Si crees que falta algo, pregunta antes.
4. Antes de usar `sudo` para algo que borre, reinicie servicios o toque la configuración de red/firewall, **pregunta**. Instalar paquetes con `apt` está permitido.
5. Usa fuentes oficiales (repositorio apt oficial de Docker, releases oficiales de GitHub, `get.opentofu.org`, etc.). No ejecutes scripts descargados sin leerlos antes (`curl ... | sh` solo después de revisar el script).
6. Todo lo que descargues va en un directorio temporal propio (`mktemp -d`), no dentro del repo.
7. No hagas commit ni push. Al terminar, entrega un informe.

### Paso 0 · Diagnóstico (no instales nada todavía)
Ejecuta y muestra el resultado:
```bash
cat /etc/os-release | head -3; uname -m; nproc; free -h | head -2; df -h / | tail -1
for c in docker kubectl minikube helm kustomize terraform tofu aws stern make jq git curl unzip; do
  printf "%-10s " $c; command -v $c >/dev/null && ($c version 2>/dev/null | head -1 || $c --version 2>/dev/null | head -1) || echo "NO INSTALADO"
done
docker ps 2>&1 | head -2
groups
```
- Anota la **arquitectura** (`x86_64` → `amd64`, `aarch64` → `arm64`): hay que bajar el binario correcto.
- **Requisitos mínimos** para Minikube + Floci: 2 CPU, 4 GB RAM libres, 20 GB de disco. Si no se cumplen, avisa antes de seguir.

### Paso 1 · Qué instalar (solo lo que falte)

| # | Herramienta | Para qué | Notas |
|---|---|---|---|
| 1 | Paquetes base: `git curl wget unzip jq make ca-certificates gnupg` | Utilidades | `apt` |
| 2 | **Docker Engine** + plugin `compose` | Corre Floci y es el *driver* de Minikube | Repositorio oficial de Docker; agregar el usuario al grupo `docker` (avisar que requiere cerrar y abrir sesión) |
| 3 | **Floci** (imagen `floci/floci`) | Emulador local de AWS (S3, SQS, IAM, ECR…) en el puerto `4566` | Solo `docker pull`; se levanta en el Paso 3 |
| 4 | **AWS CLI v2** | Hablarle al emulador con `--endpoint-url` | Instalador oficial de AWS para Linux (zip `amd64` o `arm64`) |
| 5 | **OpenTofu** (`tofu`) | IaC open source (MPL 2.0) | Repositorio/instalador oficial de OpenTofu |
| 6 | **Terraform** (`terraform`) | Para comparar con OpenTofu y seguir el curso | Repositorio apt oficial de HashiCorp (BSL: es solo para aprender) |
| 7 | **kubectl** | Cliente de Kubernetes | Binario oficial de `dl.k8s.io`, versión estable; verifica el checksum |
| 8 | **Minikube** | Clúster local (reemplaza EKS en los labs) | Binario oficial; driver `docker` |
| 9 | **Helm** | Charts (secciones 9 y 12) | Instalador oficial de Helm |
| 10 | **Kustomize** | Sección 11 | `kubectl kustomize` ya viene incluido; instala el binario independiente solo si se necesita |
| 11 | **stern** | Logs de varios pods (lección 55) | Release oficial de GitHub |

**No instalar:** `eksctl` ni plugins de AWS reales (la lección 53 se estudia, no se replica), LocalStack (exige cuenta y token), ni nada que pida credenciales de la nube.

### Paso 2 · Verificación de versiones
Muestra una tabla con cada herramienta y su versión, y confirma que `docker run --rm hello-world` funciona **sin** `sudo` (si no, explica que hace falta reabrir sesión).

### Paso 3 · Levantar Floci y probarlo
1. **Lee primero la documentación actual de Floci**: el proyecto es reciente y cambia (puertos, variables, servicios). Fuente: `https://github.com/floci-io/floci` (README) y su guía *Terraform with Floci*. Ajusta los comandos a lo que diga el README **antes** de ejecutarlos.
2. Levántalo (ajusta si el README indica otra cosa):
   ```bash
   docker run -d --name floci -p 4566:4566 floci/floci:latest
   export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
   aws --endpoint-url http://localhost:4566 s3 mb s3://prueba-lab
   aws --endpoint-url http://localhost:4566 s3 ls
   aws --endpoint-url http://localhost:4566 sqs create-queue --queue-name cola-lab
   aws --endpoint-url http://localhost:4566 iam list-users
   ```
3. **Prueba de alcance** (importante: el curso usa EKS, ALB, Route 53, ECR, IAM). Para cada servicio intenta una operación mínima y anota en una tabla: ✅ funciona · ⚠️ parcial · ❌ no soportado:
   `s3`, `sqs`, `sns`, `iam`, `ecr`, `ec2` (VPC/subnets), `eks`, `elbv2`, `route53`, `acm`, `secretsmanager`, `cloudwatch/logs`, `dynamodb`.

### Paso 4 · Prueba de IaC contra el emulador
En una carpeta temporal fuera del repo crea un `main.tf` que use el provider `aws` apuntando a `http://localhost:4566` (endpoints, `skip_credentials_validation`, `skip_requesting_account_id`, `s3_use_path_style`, credenciales falsas) y cree un bucket S3 y una cola SQS. Ejecuta con **OpenTofu** y luego con **Terraform**: `init` → `plan` → `apply` → verificar con `aws --endpoint-url` → `destroy`. Reporta si ambos dan el mismo resultado.

### Paso 5 · Prueba de Kubernetes local
```bash
minikube start --driver=docker --cpus=2 --memory=3072
kubectl get nodes
helm repo add bitnami https://charts.bitnami.com/bitnami && helm repo update
helm install web bitnami/nginx --set service.type=ClusterIP
kubectl rollout status deploy/web-nginx --timeout=120s
helm uninstall web
minikube addons enable ingress   # lo usaremos en la lección 103 (NGINX Ingress)
minikube stop
```
Si la memoria no alcanza para Floci + Minikube a la vez, dilo y propón alternar (detener uno).

### Paso 6 · Informe final (formato)
1. Tabla de herramientas: versión instalada o ya existente.
2. Tabla de alcance de Floci por servicio (✅ ⚠️ ❌).
3. Resultado de OpenTofu vs Terraform.
4. Resultado de Minikube + Helm.
5. Problemas encontrados y cómo se resolvieron.
6. Lo que **no** se pudo simular y quedará como estudio conceptual (propuesta).
7. Comandos para **levantar y apagar** el laboratorio (un bloque corto).

No hagas commit. Guarda el informe como `04-aws-eks/03-informe-vm-ubuntu.md` en el repo **sin modificar nada más** y avísame para revisarlo.

---

## 🗒️ Notas para quien lo usa (no son parte del prompt)

- **Arquitectura:** si la VM es `arm64`, todo lo anterior tiene binarios `arm64`; la imagen de Floci debe tener variante `arm64` (verificar en Docker Hub).
- **Floci es joven** (2026): las fuentes discrepan en su número de servicios y en el alcance de EKS. El Paso 3 existe para medirlo de verdad en vez de suponerlo.
- **Qué cubre cada herramienta del curso:**

| Sección | Se replica con |
|---|---|
| 4-5 EKS, 8 ECS | Estudio conceptual (Floci solo si el Paso 3 lo soporta) |
| 6 Monitorización | Minikube + Helm (Prometheus/Grafana) |
| 7 ECR | Floci (`ecr`) o un registro local |
| 9 Helm, 11 Kustomize | Minikube |
| 10 RBAC | Minikube (RBAC de Kubernetes); la parte IAM, conceptual |
| 12 Terraform | OpenTofu/Terraform contra Floci y Minikube |
| 13 CI/CD | Conceptual / GitHub Actions |
| 14 Labs | Compose, Minikube, Helm; EKS/ALB conceptual |
