# 08 · Operar el cluster: versiones, monitoreo y ECR

> 🧪 **Practica este tema en:** [Lab 1 · Fase 2](../02-laboratorios/lab01-credit-evaluation/README.md) (ECR + Makefile) y Fase 6 (Prometheus/Grafana).

---

## 1. Versiones y soporte

> **En una frase:** Kubernetes saca versión nueva cada ~4 meses y EKS **solo da soporte un tiempo limitado**; hay que actualizar a tiempo.

| Tema | Qué recordar |
| --- | --- |
| Fechas de release / fin de soporte | Consúltalos en la documentación de EKS ("Kubernetes versions"). Cada versión: ~14 meses de soporte **estándar** (0,10 USD/h) y luego 12 meses **extendido** (0,60 USD/h, 6× más). Pasado todo eso, AWS puede **actualizar a la fuerza**. |
| Versiones del API | Algunas `apiVersion` se **eliminan** entre versiones (ej. `extensions/v1beta1` Ingress). Antes de actualizar, revisa tus manifiestos. |
| `kubectl` | Su versión debe estar **±1** respecto al cluster. |

**Orden seguro de actualización:**

```mermaid
flowchart LR
    A[1. Revisar APIs deprecadas] --> B[2. Actualizar Control Plane<br/>1 versión menor cada vez]
    B --> C[3. Actualizar add-ons<br/>CoreDNS, kube-proxy, VPC CNI]
    C --> D[4. Actualizar Node Groups]
    D --> E[5. Verificar apps]
```

```sh
eksctl upgrade cluster --name mi-cluster --version 1.xx --approve   # control plane
eksctl upgrade nodegroup --cluster mi-cluster --name workers --kubernetes-version 1.xx
```

⚠️ Solo se sube **de una versión menor en una** (1.28 → 1.29 → 1.30). Y **no se puede bajar**.

### 🧪 Ejercicio 8A (lectura + práctica ligera)
1. Mira la versión: `kubectl version` y `aws eks describe-cluster --name mi-cluster --query cluster.version`.
2. Busca en la doc de EKS la fecha de fin de soporte de esa versión.
3. (Opcional, con cluster) actualiza el control plane una versión menor y comprueba que tus apps siguen vivas.

---

## 2. Monitorización

| Herramienta | Para qué | Idea |
| --- | --- | --- |
| **Prometheus** | Recolecta **métricas** (CPU, memoria, peticiones) | Consulta los pods cada pocos segundos |
| **Grafana** | **Dashboards** sobre Prometheus | Gráficas y alertas |
| **ELK** (Elasticsearch, Logstash/Beats, Kibana) | **Logs** centralizados y buscables | Cada nodo envía sus logs |

```mermaid
flowchart LR
    PODS[Pods / nodos] -- métricas --> PROM[(Prometheus)] --> GRAF[Grafana]
    PODS -- logs --> AGENT[Filebeat/Fluent Bit] --> ES[(Elasticsearch)] --> KIB[Kibana]
```

Se instalan con **Helm** (ej. `kube-prometheus-stack`). Acceso rápido sin exponer: `kubectl port-forward`.

### 🧪 Ejercicio 8B
```sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitor prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl -n monitoring port-forward svc/monitor-grafana 3000:80
```
Abre `localhost:3000` → dashboards de CPU/memoria por pod. **✅** ves gráficas de tu cluster. (Se puede probar también en Minikube.)

---

## 3. ECR y Makefile

> **ECR = el Docker Hub privado de AWS.** Aquí guardas las imágenes que tus pods descargarán.

```mermaid
sequenceDiagram
    actor Dev
    participant Docker
    participant ECR
    participant EKS
    Dev->>Docker: docker build -t app .
    Dev->>ECR: aws ecr get-login-password | docker login
    Dev->>Docker: docker tag app <cuenta>.dkr.ecr.<region>.amazonaws.com/app:1.0
    Docker->>ECR: docker push
    EKS->>ECR: pull de la imagen (nodos con permiso ECR ReadOnly)
```

```sh
aws ecr create-repository --repository-name mi-app
aws ecr get-login-password --region eu-west-2 \
 | docker login --username AWS --password-stdin <CUENTA>.dkr.ecr.eu-west-2.amazonaws.com
docker build -t mi-app .
docker tag mi-app:latest <CUENTA>.dkr.ecr.eu-west-2.amazonaws.com/mi-app:1.0
docker push <CUENTA>.dkr.ecr.eu-west-2.amazonaws.com/mi-app:1.0
```

**Makefile:** guarda esos comandos largos como atajos (`make build`, `make push`) para no teclearlos ni equivocarte.

```makefile
REPO=<CUENTA>.dkr.ecr.eu-west-2.amazonaws.com/mi-app
TAG=1.0
build: ; docker build -t $(REPO):$(TAG) .
login: ; aws ecr get-login-password | docker login --username AWS --password-stdin $(REPO)
push: build login ; docker push $(REPO):$(TAG)
```

### 🧪 Ejercicio 8C
1. Crea el repositorio. 2. `make push`. 3. En ECR comprueba la imagen y el tag. 4. Usa esa imagen en un Deployment de EKS.
**✅** el pod arranca bajando desde ECR. Con Minikube, la subida a ECR funciona igual; solo el *pull* desde el cluster necesita permisos.
