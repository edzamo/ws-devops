# Lab 1 · De imagen a cluster: `poc-credit-evaluation` con ECR local, Helm y manifiestos para EKS

| Nivel | Duración | Requisitos |
| --- | --- | --- |
| Semi-senior → Senior | 4-6 h (una sesión por fase) | VM con las herramientas de los [requisitos](../README.md#6-requisitos-de-la-vm) · Floci levantado |


## Temas que necesitas (lee cada uno justo antes de su fase)

| Fase | 📖 Lee antes | Practicas |
| --- | --- | --- |
| 0 · Checkpoint | [01 · Entorno AWS](../../01-documentacion/01-preparar-entorno-aws.md) · [emuladores](../../../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md) | Compose, credenciales falsas, medir Floci |
| 1 · Minikube | [03 · Service LoadBalancer](../../01-documentacion/03-service-loadbalancer-clasico.md) | Services, `minikube tunnel`, PVC |
| 2 · ECR local | [08 · ECR y Makefile](../../01-documentacion/08-operar-el-cluster.md) | Registro privado, retag, push, Makefile |
| 3 · Helm | [04 · Helm y stern](../../01-documentacion/04-helm-y-stern.md) · [10 · Helm a fondo](../../01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) | Chart propio, upgrade, rollback |
| 4 · Kustomize | [10 · Kustomize](../../01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) | Overlays dev/prod |
| 5 · Para EKS | [05 · ALB Controller](../../01-documentacion/05-aws-load-balancer-controller.md) · [06 · External DNS y EBS](../../01-documentacion/06-external-dns-y-ebs-csi.md) · [12 · Clásico vs. actual](../../01-documentacion/12-clasico-vs-actual.md) | Ingress ALB, DNS, TLS, IRSA/Pod Identity |
| 6 · Operación | [07 · Autoescalado](../../01-documentacion/07-autoescalado-y-fargate.md) · [08 · Monitorización](../../01-documentacion/08-operar-el-cluster.md) · [04 · stern](../../01-documentacion/04-helm-y-stern.md) | HPA, Prometheus/Grafana, logs |
| 7 · RBAC | [10 · RBAC](../../01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) | Usuario de solo lectura |

## La historia

El banco ya tiene la app corriendo con Compose y en Minikube. Ahora el equipo de plataforma pide **dejarla lista para migrar a AWS (EKS)**: imágenes en un registro privado (ECR), despliegue parametrizado por ambiente (Helm) y manifiestos que, en AWS, creen su ALB, DNS y HTTPS. Todo se ensaya **sin gastar un dólar**.

## El sistema (ya conocido)

```mermaid
flowchart LR
    U[Navegador] --> ING[Ingress]
    ING -->|/| UX[mms-ux<br/>Angular + nginx x2]
    ING -->|/v1| OR[ms-orchestrator<br/>Quarkus :8080 x2]
    OR --> RK[ms-risk-mock<br/>Quarkus :8081]
    OR --> PG[(postgres-0<br/>StatefulSet + PVC)]
```

| Componente | Imagen (Docker Hub, por digest) | Puerto |
| --- | --- | --- |
| Frontend | `edzamo13/austro-mms-ux-credit-evaluation` | 80 |
| Orquestador | `edzamo13/austro-ms-orchestrator-credit-evaluation` | 8080 |
| Mock de riesgo | `edzamo13/austro-ms-risk-mock-credit-evaluation` | 8081 |
| Base de datos | `postgres:16-alpine` | 5432 |

---

## Fase 0 · Checkpoint (no se rehace, solo se verifica)

Confirma que lo anterior funciona en **esta** VM antes de construir encima.

```bash
git clone https://github.com/edzamo/poc-credit-evaluation.git ~/lab/poc-credit-evaluation
cd ~/lab/poc-credit-evaluation && docker compose up -d && docker compose ps
curl -s localhost:8080/q/health | head   # orquestador
curl -s localhost:8081/q/health | head   # risk-mock
docker compose down
```

| Pregunta de comprobación | Respuesta esperada |
| --- | --- |
| ¿Por qué los Dockerfiles son *multi-stage*? | La etapa de compilación (Maven/Node) no viaja a producción; la imagen final solo trae el runtime |
| ¿Por qué *no* usamos Supervisor? | Un contenedor = un proceso: el orquestador puede reiniciar, escalar y vigilar cada pieza por separado |
| ¿Qué reemplaza el `healthcheck` de Compose en Kubernetes? | `readinessProbe` y `livenessProbe` sobre `/q/health` |
| ¿Dónde estaba `DB_PASSWORD` en Compose y dónde va en K8s? | Texto plano en `docker-compose.yml` → `Secret` |

### Credenciales falsas: perfiles `floci` y `floci-admin`

Sigue la [sección 4 del doc 01](../../01-documentacion/01-preparar-entorno-aws.md#4-variante-local-el-mismo-flujo-contra-floci-sin-cuenta): levantar Floci con `~/lab-aws/compose.yaml` (versión fija, no `latest`), perfil `floci` (`test/test` = root), usuario IAM `admin-eks` y perfil `floci-admin`.

**✅ Funcionó si:** `AWS_PROFILE=floci-admin aws sts get-caller-identity` devuelve un `Arn` que termina en `user/admin-eks`.

### Medir qué soporta Floci (5 minutos, una sola vez)

Con el perfil ya apuntando al emulador no hace falta `--endpoint-url` en cada comando:

```bash
export AWS_PROFILE=floci-admin
for svc in "s3 ls" "sqs list-queues" "sns list-topics" "iam list-roles" \
           "ecr describe-repositories" "eks list-clusters" \
           "elbv2 describe-load-balancers" "route53 list-hosted-zones" \
           "acm list-certificates" "secretsmanager list-secrets"; do
  printf "%-32s" "$svc"; aws $svc >/dev/null 2>&1 && echo "✅" || echo "❌ (plan B / conceptual)"
done
```

Un ✅ solo prueba que **la API responde a un listado**, no que el servicio funcione de punta a punta. Clasifica cada uno (ver el [informe de la VM](../informe-vm-ubuntu.md#2-alcance-de-floci-por-servicio)):

| Nivel | Servicios (Floci 2.7.0) | Significa |
| --- | --- | --- |
| Real | S3, SQS, SNS, ECR, EKS (k3s) | Guarda datos, recibe imágenes, levanta pods |
| Solo control | ELBv2, Route 53, ACM, Secrets Manager | Crea el registro; no pasa tráfico, no resuelve DNS, no sirve TLS |
| Parcial | IAM | Crea usuarios y políticas; no siempre las hace cumplir como AWS |

Anota el resultado en `RESULTADO.md` del laboratorio (servicio · API · nivel · fase que lo usa · plan B). Revisa el README oficial de Floci por si cambió el puerto o las variables.

**✅ Funcionó si:** el stack levanta, ambos `/q/health` responden `UP`, `floci-admin` es `user/admin-eks` y tienes tu tabla de soporte de Floci.

---

## Fase 1 · Minikube con los manifiestos del lab 04 (checkpoint)

```bash
minikube start --driver=docker --cpus=2 --memory=3072
minikube addons enable ingress
LAB04=~/Documents/ws-devops/02-kubernetes/02-laboratorios/lab04-proyecto-credit-evaluation

# Los manifiestos no traen el Namespace ni el Secret (repo público): se crean por comando
kubectl create namespace lab04
kubectl create secret generic postgres-credenciales -n lab04 \
  --from-literal=POSTGRES_DB=credit_evaluation_db \
  --from-literal=POSTGRES_USER=austro_user \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -base64 18)"   # aleatoria, nunca se imprime

kubectl apply -f $LAB04/fase1-postgres.yaml
kubectl apply -f $LAB04/fase2-backends.yaml
kubectl apply -f $LAB04/fase3-frontend-ingress.yaml
kubectl -n lab04 get pods -w      # Ctrl+C cuando estén todos Running
```
Añade un ejercicio nuevo (doc 03): expón el frontend **también** como `Service type: LoadBalancer` y observa cómo Minikube lo simula:
```bash
# TODO: Service tipo LoadBalancer para mms-ux en el namespace lab04
minikube tunnel            # en otra terminal: asigna EXTERNAL-IP (en EKS lo haría un ELB real)
kubectl -n lab04 get svc -w
```
Compara: ¿qué crearía AWS aquí y cuánto cobraría? ¿Por qué con el Ingress no necesitas un balanceador por servicio?

**✅ Funcionó si:** 6 pods `Running`, la app abre por la IP de Minikube y el Service LoadBalancer recibe `EXTERNAL-IP`. Si ya hiciste el lab 04, solo verifica. Limpieza: `kubectl delete ns lab04`.

---

## Fase 2 · ECR emulado con Floci

**Objetivo:** cambiar "imágenes desde Docker Hub" por "imágenes desde un registro privado propio", como haría la empresa con ECR.

```mermaid
sequenceDiagram
    actor Tú
    participant Hub as Docker Hub
    participant D as Docker local
    participant ECR as ECR emulado (Floci :4566)
    Tú->>Hub: docker pull imagen@sha256:...
    Tú->>ECR: aws ecr create-repository (x3)
    Tú->>D: docker tag imagen → <registro>/credit-evaluation/orchestrator:1.0.1
    Tú->>ECR: aws ecr get-login-password | docker login
    D->>ECR: docker push
    Tú->>ECR: aws ecr list-images (verificar)
```

Pasos (escribe tú los comandos de `tag` y `push` para las 3 imágenes):

```bash
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
EP=http://localhost:4566
aws --endpoint-url $EP ecr create-repository --repository-name credit-evaluation/orchestrator
# TODO: crear los repos de 'risk-mock' y 'ux'
# TODO: obtener la URI del repositorio (describe-repositories) y guardarla en REGISTRY
# TODO: docker pull por digest, docker tag, login, docker push
aws --endpoint-url $EP ecr list-images --repository-name credit-evaluation/orchestrator
```

> **Plan B** (si Floci no soporta ECR o su registro no acepta `docker push`, se sabrá en el informe de la VM):
> `minikube addons enable registry` o `docker run -d -p 5000:5000 --name registro registry:2`. El objetivo pedagógico (retag + push + pull desde un registro propio) es el mismo.

**Makefile (doc 08):** convierte los comandos largos en atajos y escríbelo tú (`make build`, `make login`, `make push`, `make list`):
```makefile
REGISTRY ?= TODO
TAG ?= 1.0.1
# TODO: targets login, tag, push y list para los 3 servicios, con variables (nada de URIs escritas 3 veces)
```

**Conceptos a entender:** repositorio vs imagen vs tag vs digest; por qué en producción se referencia por **digest** (inmutable); política de ciclo de vida; escaneo de imágenes (en AWS: ECR scanning).

**✅ Funcionó si:** `list-images` muestra las 3 imágenes con su tag.
**Limpieza:** `docker rm -f registro` (si usaste el plan B). Floci se conserva para el lab 2.

---

## Fase 3 · Chart de Helm propio

**Objetivo:** un solo chart `credit-evaluation` que instale todo, con valores distintos por ambiente.

```bash
helm create credit-evaluation && cd credit-evaluation
```

Estructura objetivo (decide tú cuántos templates; sin código de plantilla de `helm create` que no uses):

```text
credit-evaluation/
├── Chart.yaml
├── values.yaml            # valores por defecto (local)
├── values-aws.yaml        # TODO: valores "como en EKS" (registro ECR, ingress ALB, réplicas)
└── templates/
    ├── postgres-statefulset.yaml / service.yaml / secret.yaml
    ├── risk-mock-deployment.yaml / service.yaml
    ├── orchestrator-configmap.yaml / deployment.yaml / service.yaml
    └── ux-deployment.yaml / service.yaml / ingress.yaml
```

**Reglas del diseño:**
| Qué parametrizar en `values.yaml` | Por qué |
| --- | --- |
| `image.repository`, `image.digest` de cada servicio | Cambia entre Docker Hub, ECR local y ECR real |
| `replicaCount` | Dev 1 · Prod 2+ |
| `resources.requests/limits` | Requisito de HPA y del scheduler |
| `ingress.enabled`, `ingress.className`, `ingress.annotations`, `ingress.host` | `nginx` en Minikube; `alb` en EKS |
| `db.existingSecret` | **Nunca** una contraseña en `values.yaml` ni en Git |

Ciclo de práctica:
```bash
helm lint .
helm template demo . -f values.yaml | less        # ver el YAML sin instalar
helm install demo . -n credit --create-namespace
helm upgrade demo . -n credit --set orchestrator.replicaCount=3
helm history demo -n credit
helm rollback demo 1 -n credit
helm uninstall demo -n credit
```
> `helm template ... -f values-aws.yaml` debe producir un Ingress con `ingressClassName: alb` **sin tocar un solo template**: esa es la prueba de que el chart está bien parametrizado.

**✅ Funcionó si:** `helm install` deja la app operativa, `upgrade` cambia réplicas y `rollback` vuelve a la revisión anterior.
**Limpieza:** `helm uninstall demo -n credit && kubectl delete ns credit`.

---

## Fase 4 · Entornos: dev y prod con Kustomize (comparación)

**Objetivo:** resolver la misma necesidad (ambientes) con otra herramienta y saber cuándo usar cada una.

```text
kustomize/
├── base/             # TODO: kustomization.yaml + los manifiestos del lab 04
└── overlays/
    ├── dev/          # 1 réplica
    └── prod/         # TODO: 2+ réplicas, requests/limits mayores, otra imagen
```
```bash
kubectl kustomize overlays/prod | less
kubectl apply -k overlays/dev
```

| Cuestionario | Para responder |
| --- | --- |
| ¿Helm o Kustomize para distribuir la app a otros equipos? | Helm (versionado, `values`, rollback) |
| ¿Y para variar tu propia app entre ambientes sin plantillas? | Kustomize (parches sobre YAML puro) |
| ¿Se pueden combinar? | Sí: Kustomize puede inflar un chart Helm |

**✅ Funcionó si:** `dev` y `prod` generan manifiestos distintos desde la misma base.
**Limpieza:** `kubectl delete -k overlays/dev`.

---

## Fase 5 · Manifiestos "listos para EKS" (validados sin AWS)

**Objetivo:** escribir lo que cambiaría en AWS y **validarlo** sin crear ningún recurso.

Crea `values-aws.yaml` y/o `eks/` con:

| Archivo | Contenido (TODO) | Servicio AWS que activaría |
| --- | --- | --- |
| Ingress | `ingressClassName: alb`; anotaciones `scheme: internet-facing`, `target-type: ip` (o `instance`), `listen-ports` HTTP/HTTPS, `certificate-arn`, `ssl-redirect` | ALB + ACM (HTTPS) |
| Ingress | `external-dns.alpha.kubernetes.io/hostname` o `host:` | Route 53 vía External DNS |
| Service del frontend/API | `ClusterIP` (con `target-type: ip`) o `NodePort` (con `instance`) | Target groups |
| ServiceAccount del orquestador | Anotación `eks.amazonaws.com/role-arn` (IRSA) o nada si usas Pod Identity | IAM (acceso a Secrets Manager/S3) |
| Secret | Sustituir por **External Secrets Operator** o CSI Secrets Store (solo el manifiesto de ejemplo) | AWS Secrets Manager |
| Base de datos | Nota de diseño: en AWS iría en **RDS**, no en un StatefulSet | RDS |
| HPA | `autoscaling/v2` sobre CPU del orquestador | Metrics Server + Karpenter/CA |

```bash
helm template demo ./credit-evaluation -f values-aws.yaml | kubectl apply --dry-run=server -f - -n credit
# También: kubeconform / kubectl explain para validar campos
```


### Health checks: usar `/q/health` (el endpoint que ya tenemos)

El ALB solo envía tráfico a los targets **healthy**. Su health check es una petición HTTP que **el propio ALB hace directo al pod** (no pasa por las reglas `/` y `/v1` del listener). Por eso debe apuntar al endpoint de salud real de cada servicio:

| Servicio | Ruta de health check | Origen |
| --- | --- | --- |
| `ms-orchestrator` (Quarkus :8080) | **`/q/health`** | SmallRye Health (el mismo de las probes) |
| `ms-risk-mock` (Quarkus :8081) | `/q/health` | Interno: no se publica en el ALB |
| `mms-ux` (nginx :80) | `/` | Es estático; no tiene `/q/health` |

Como cada backend necesita una ruta distinta, usa **dos Ingress en el mismo grupo** (un solo ALB):

```yaml
# TODO: Ingress 'credit-api'  → path /v1  → Service del orquestador
metadata:
  annotations:
    alb.ingress.kubernetes.io/group.name: credit          # comparten el mismo ALB
    alb.ingress.kubernetes.io/healthcheck-path: /q/health # ← el endpoint de salud
    alb.ingress.kubernetes.io/healthcheck-port: traffic-port
    alb.ingress.kubernetes.io/success-codes: "200"
# TODO: Ingress 'credit-ux'   → path /    → Service del frontend, healthcheck-path: /
```
> Verifica en la guía de anotaciones del controlador de tu versión que las anotaciones de health check aplican por Ingress dentro de un `group.name`. Con `target-type: ip` el ALB comprueba la IP del pod; con `instance`, el NodePort.

En el chart (fase 3) expón la ruta como valor: `ingress.api.healthcheckPath: /q/health`, para no escribirla dos veces (probes + ALB).

**Misma ruta en tres sitios, mismo propósito:**

| Dónde | Qué hace si falla |
| --- | --- |
| `readinessProbe` `/q/health/ready` | El pod sale del Service (no recibe tráfico) |
| `livenessProbe` `/q/health/live` | Kubernetes reinicia el contenedor |
| ALB `healthcheck-path` `/q/health` | El ALB deja de enviarle tráfico (target `unhealthy`) |

> **Límite honesto:** Minikube no tiene el AWS Load Balancer Controller, así que el Ingress `alb` se acepta como objeto pero no crea balanceador. Aquí se valida **sintaxis y diseño**, no el ALB. Revisa los [doc 05](../../01-documentacion/05-aws-load-balancer-controller.md) y [doc 12](../../01-documentacion/12-clasico-vs-actual.md).

**Entregable de la fase (1 página, tu redacción):** tabla "pieza local → servicio AWS → qué cambia en el YAML → riesgo/costo".

**✅ Funcionó si:** el render con `values-aws.yaml` pasa `--dry-run=server`, el health check del API apunta a `/q/health` y puedes explicar cada anotación.

---

## Fase 6 · Operación: HPA, logs y observabilidad

> Para las fases 5-7 necesitas la app instalada: `helm install demo ./credit-evaluation -n credit --create-namespace`.

**Objetivo:** ver en pequeño lo que hace un equipo de plataforma: escalar solo, ver logs de varios pods a la vez y medir.

**6.1 · HPA (doc 07)** — `metrics-server` + requests de CPU en el orquestador:
```bash
minikube addons enable metrics-server
kubectl -n credit top pods
# TODO: HorizontalPodAutoscaler (autoscaling/v2) para el orquestador: min 2, max 5, CPU 50 %
# Genera carga (por ejemplo, un pod busybox haciendo wget en bucle a /v1/...) y mira:
kubectl -n credit get hpa -w
```
**6.2 · Logs de varios pods (doc 04):** `stern -n credit orchestrator` mientras generas tráfico; ¿qué pod atendió cada petición?

**6.3 · Métricas y dashboards (doc 08):**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitor prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl -n monitoring port-forward svc/monitor-grafana 3000:80
```
Abre Grafana: dashboard de CPU/memoria por pod del namespace `credit`. Observa cómo sube al generar carga.

**Entregable:** capturas o notas de (a) réplicas subiendo y bajando, (b) logs de 2 pods en stern, (c) un panel de Grafana.

> **Conceptual (no se simula aquí):** Cluster Autoscaler/Karpenter, que añaden **nodos** cuando los pods no caben (doc 07); en Minikube solo hay un nodo.

**✅ Funcionó si:** el HPA sube réplicas bajo carga y las baja al terminar.
**Limpieza:** `helm uninstall monitor -n monitoring && kubectl delete ns monitoring`.

---

## Fase 7 · RBAC: un usuario de solo lectura

**Objetivo (doc 10):** que alguien pueda *ver* la app pero no tocarla.

```bash
# Usa el namespace 'credit' (reinstala el chart de la fase 3 si lo desinstalaste)
# TODO: ServiceAccount 'auditor'
# TODO: Role (get/list/watch sobre pods, deployments, services, configmaps; NO secrets)
# TODO: RoleBinding que lo una al ServiceAccount
kubectl auth can-i get pods   -n credit --as=system:serviceaccount:credit:auditor   # esperado: yes
kubectl auth can-i delete pods -n credit --as=system:serviceaccount:credit:auditor  # esperado: no
kubectl auth can-i get secrets -n credit --as=system:serviceaccount:credit:auditor  # esperado: no
```

**Traducción a AWS (conceptual, doc 10 y [doc 12](../../01-documentacion/12-clasico-vs-actual.md)):**

| En Minikube | En EKS |
| --- | --- |
| ServiceAccount + Role/RoleBinding | Igual para permisos *dentro* de Kubernetes |
| — | Usuario IAM o rol de SSO → **Access Entry** (antes `aws-auth`) → grupo de Kubernetes |
| Pod con acceso a recursos AWS | Rol IAM por Pod Identity (o IRSA) |

**✅ Funcionó si:** los tres `can-i` dan `yes`, `no`, `no`.

---

## Cierre del Lab 1

- [ ] 3 imágenes en el registro local/ECR emulado
- [ ] Chart con `values.yaml` y `values-aws.yaml`
- [ ] Overlays dev/prod
- [ ] Tabla de traducción a AWS
- [ ] HPA, stern y un dashboard de Grafana funcionando
- [ ] ServiceAccount de solo lectura verificado con `can-i`
- [ ] Preguntas respondidas con tus palabras y revisadas con el profesor

**Limpieza total:** `minikube delete` (o `minikube stop` para conservarlo), `docker compose down -v`. Floci sigue levantado para el [Lab 2](../lab02-opentofu/README.md).

## Preguntas para la revisión

1. ¿Por qué referenciar imágenes por digest y no por `latest`?
2. ¿Qué pasa si el chart lleva la contraseña de la BD en `values.yaml`?
3. ¿Qué cambia entre `target-type: ip` e `instance` en un ALB?
4. ¿Por qué la BD iría a RDS en producción aunque en Minikube use StatefulSet?
5. ¿Qué hace de tu chart un buen candidato a publicarse en ECR (OCI)?
6. ¿Por qué el health check del ALB va a `/q/health` y no a `/v1/...`? ¿Qué pasa si apuntas a una ruta que devuelve 404?
