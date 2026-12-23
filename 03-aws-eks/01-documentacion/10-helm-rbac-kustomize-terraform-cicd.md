# 10 · Helm propio, RBAC, Kustomize, Terraform y CI/CD

> 🧪 **Practica este tema en:** Helm → [Lab 1 F3](../02-laboratorios/lab01-credit-evaluation/README.md) · Kustomize → F4 · RBAC → F7 · Terraform → [Lab 2 F1-F5](../02-laboratorios/lab02-opentofu/README.md) · CI/CD → Lab 2 F8.

---

## 1. Helm a fondo

En el [doc 04](04-helm-y-stern.md) instalaste charts de otros. Ahora **creas el tuyo**.

```sh
helm install mi-rel bitnami/nginx --set service.type=ClusterIP --set replicaCount=3   # parámetros en línea
helm install mi-rel bitnami/nginx -f mis-valores.yaml                                 # parámetros en archivo
helm show values bitnami/nginx          # inspeccionar qué se puede configurar
helm template mi-rel ./mi-chart         # ver el YAML que generaría (sin instalar)
helm upgrade mi-rel bitnami/nginx --set replicaCount=5
helm rollback mi-rel 1                  # volver a la revisión 1
```

**Crear un chart:**
```sh
helm create mi-chart        # genera la estructura
```
```
mi-chart/
├── Chart.yaml          # nombre y versión
├── values.yaml         # valores por defecto
└── templates/          # YAML con variables: {{ .Values.replicaCount }}
```
**Subir a ECR** (los charts también son artefactos OCI):
```sh
helm package mi-chart
aws ecr create-repository --repository-name mi-chart
aws ecr get-login-password | helm registry login --username AWS --password-stdin <CUENTA>.dkr.ecr.<region>.amazonaws.com
helm push mi-chart-0.1.0.tgz oci://<CUENTA>.dkr.ecr.<region>.amazonaws.com/
```
**🧪 Ejercicio 10A:** `helm create`, cambia `replicaCount` en `values.yaml`, `helm template` para verlo, `helm install` en Minikube, `helm upgrade` y `helm rollback`.

---

## 2. RBAC e IAM

> **Dos mundos de permisos:** **IAM** decide *quién eres en AWS*. **RBAC** decide *qué puedes hacer dentro de Kubernetes*. EKS los une.

```mermaid
flowchart LR
    U[Usuario IAM<br/>dev-lectura] -->|mapeado en| MAP[aws-auth ConfigMap<br/>o Access Entries]
    MAP -->|grupo K8s| RB[RoleBinding]
    RB --> R[Role: get/list/watch<br/>solo en namespace dev]
```

> ⚠️ Muchos tutoriales mapean usuarios con el ConfigMap `aws-auth`, que AWS declara **deprecado**. Hoy se usan **Access Entries** (API de EKS): una entrada por usuario/rol IAM, con políticas administradas o grupos RBAC. La parte de `Role`/`RoleBinding` no cambia. Ver [doc 12](12-clasico-vs-actual.md).

**Usuario solo lectura en un namespace:** crear usuario IAM → mapearlo a un grupo de Kubernetes → `Role` + `RoleBinding` que permitan solo `get/list/watch` en ese namespace.

```yaml
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata: { namespace: dev, name: lector }
rules:
  - apiGroups: ["", "apps"]
    resources: ["pods", "deployments", "services"]
    verbs: ["get", "list", "watch"]
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata: { namespace: dev, name: lector-bind }
subjects: [{ kind: Group, name: lectores, apiGroup: rbac.authorization.k8s.io }]
roleRef: { kind: Role, name: lector, apiGroup: rbac.authorization.k8s.io }
```

**Rol IAM ligado a un ServiceAccount:** es **el mismo mecanismo** que usaste con el [ALB Controller](05-aws-load-balancer-controller.md) (OIDC + rol + ServiceAccount), ahora para **tu propia app** (ej. que un pod lea un bucket S3 sin claves).

**🧪 Ejercicio 10B:** crea el namespace `dev`, el usuario y el Role/RoleBinding; comprueba con `kubectl auth can-i delete pods -n dev --as=<usuario>` → `no`, y `get pods` → `yes`.

---

## 3. Kustomize

> **En una frase:** Personaliza YAML por **entorno** (dev/prod) **sin plantillas**: una *base* + *overlays* con solo las diferencias.

```
app/
├── base/              kustomization.yaml, deployment.yaml, service.yaml
└── overlays/
    ├── dev/           kustomization.yaml  (1 réplica)
    └── prod/          kustomization.yaml  (5 réplicas, otra imagen)
```
```yaml
# overlays/prod/kustomization.yaml
resources: [../../base]
replicas: [{ name: web, count: 5 }]
images:   [{ name: nginx, newTag: "1.27" }]
```
```sh
kubectl kustomize overlays/prod      # ver resultado
kubectl apply -k overlays/prod       # aplicar
```
| Helm | Kustomize |
| --- | --- |
| Plantillas + variables, empaqueta | Parches sobre YAML puro |
| Bueno para distribuir apps | Bueno para variar entornos propios |

**🧪 Ejercicio 10C:** base nginx + overlays `dev` (1 réplica) y `prod` (3 réplicas); aplica ambos en namespaces distintos. Funciona en Minikube.

---

## 4. Terraform

> **En una frase:** Describes tu infraestructura en código (`.tf`) y Terraform la crea, cambia y destruye de forma repetible. Reemplaza al `eksctl`.

```mermaid
flowchart LR
    TF[Terraform] --> VPC[1 · VPC] --> EKS[2 · Cluster EKS] --> HELM[3 · Helm charts] --> K8S[4 · Recursos K8s]
```
Orden recomendado: **VPC → cluster → charts (ALB controller, etc.) → recursos de Kubernetes**, todo con `terraform apply`.

```sh
terraform init      # descarga proveedores
terraform plan      # muestra QUÉ cambiaría
terraform apply     # lo hace
terraform destroy   # limpieza total (¡úsalo siempre al terminar!)
```
Los proveedores `aws`, `helm` y `kubernetes` permiten gestionar las tres capas desde el mismo código. Ver [../04-terraform/](../../04-terraform/README.md).

**🧪 Ejercicio 10D:** `terraform plan` de tu código (sin aplicar) y leer qué recursos crearía y su costo; aplica solo en sesión corta y `destroy` al final.

---

## 5. CI/CD con CodePipeline y CodeBuild

> **En una frase:** Cada `git push` dispara: **construir imagen → subir a ECR → desplegar en EKS** sin intervención.

```mermaid
flowchart LR
    GIT[Repositorio] -->|push| CP[CodePipeline]
    CP --> CB[CodeBuild<br/>docker build + push a ECR]
    CB --> ECR[(ECR)]
    CB --> DEP[kubectl set image / helm upgrade] --> EKS[Cluster EKS]
```

| Pieza | Función |
| --- | --- |
| **CodePipeline** | Orquesta las etapas (fuente → build → deploy) |
| **CodeBuild** | Ejecuta el `buildspec.yml` (tu script de build) |
| Rol IAM de CodeBuild | Debe poder hacer push a ECR **y** estar autorizado en RBAC del cluster |

**🧪 Ejercicio 10E:** pipeline mínimo con un `buildspec.yml` que construya y suba la imagen a ECR; verifica la nueva imagen en ECR tras un push.
