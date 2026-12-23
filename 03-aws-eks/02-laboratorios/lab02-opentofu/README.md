# Lab 2 · Infraestructura como código con OpenTofu

| Nivel | Duración | Requisitos |
| --- | --- | --- |
| Semi-senior → Senior | 4-6 h | Lab 1 hecho (chart y registro) · Floci en `:4566` · Minikube · `tofu` y `terraform` instalados |

> **OpenTofu** = el fork **open source (MPL 2.0, Linux Foundation / CNCF)** de Terraform. Mismos archivos `.tf`, comando `tofu`. Ver [comparativa](../../../04-terraform/README.md).


## Temas que necesitas (lee cada uno justo antes de su fase)

| Fase | 📖 Lee antes | Practicas |
| --- | --- | --- |
| 1 · Fundamentos | [04-terraform/README](../../../04-terraform/README.md) · [10 · Terraform](../../01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) | init/plan/apply/destroy, state |
| 2 · AWS emulada | [01 · Entorno AWS](../../01-documentacion/01-preparar-entorno-aws.md) · [emuladores](../../../01-contenedores/00-fundamentos/02-emuladores-de-nube-en-local.md) | Providers, S3/SQS/ECR/IAM |
| 3 · State remoto | [10 · Terraform](../../01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) | Backend S3, bloqueo |
| 4 · Módulos | [08 · ECR](../../01-documentacion/08-operar-el-cluster.md) | Módulo reutilizable, `for_each` |
| 5 · Helm + K8s | [04 · Helm](../../01-documentacion/04-helm-y-stern.md) · Lab 1 fase 3 | `helm_release`, secretos |
| 6 · EKS y ECS | [02 · Cluster EKS](../../01-documentacion/02-crear-cluster-eks.md) · [09 · ECS](../../01-documentacion/09-ecs-y-fargate.md) · [12 · Clásico vs. actual](../../01-documentacion/12-clasico-vs-actual.md) | Leer el módulo, decidir ECS vs EKS |
| 8 · CI/CD | [10 · CI/CD](../../01-documentacion/10-helm-rbac-kustomize-terraform-cicd.md) · [pipeline DevSecOps](../../../05-devsecops-microservicios/README.md) | `fmt/validate/plan` en pipeline |

## La historia

En el Lab 1 creaste el registro, el chart y las colas **a mano**. Si mañana hay que repetirlo en otro ambiente (o en AWS real), nadie recuerda los comandos. Ahora todo se describe en código: se revisa en un `plan`, se versiona en Git y se destruye con un comando.

```mermaid
flowchart LR
    TF[Código .tf<br/>en Git] --> PLAN[tofu plan<br/>qué cambiaría]
    PLAN --> APPLY[tofu apply]
    APPLY --> FLOCI[(Floci: S3, ECR, IAM, SQS)]
    APPLY --> K8S[(Minikube: Helm + Kubernetes)]
    APPLY --> STATE[(state en S3 emulado)]
```

**Dónde va el código:** `04-terraform/lab-credit-evaluation/` (carpeta nueva, hogar principal de IaC). **No** dentro de `03-aws-eks/`.

```text
04-terraform/lab-credit-evaluation/
├── 01-fundamentos/        # providers local y random
├── 02-aws-emulado/        # S3, ECR, IAM, SQS en Floci
├── 03-state-remoto/       # backend s3 en Floci
├── modules/ecr-repo/      # tu primer módulo
└── 05-kubernetes/         # helm_release de tu chart en Minikube
```

---

## Fase 1 · Fundamentos (sin nube)

Conceptos: *provider, resource, variable, output, state, plan/apply/destroy*.

```hcl
# TODO: provider "local" y "random"
# TODO: resource "random_pet" y "local_file" que escriba un archivo con ese nombre
# TODO: variable con default, output con el nombre del archivo
```
```bash
tofu init && tofu plan && tofu apply
cat terraform.tfstate | head -30   # el state: la "memoria" de OpenTofu
tofu plan                           # sin cambios: idempotencia
# cambia un valor y observa el plan ("~" modificar, "-/+" reemplazar)
tofu destroy
```
**✅ Funcionó si:** puedes explicar qué dice cada símbolo del plan y por qué el segundo `plan` no cambia nada.

---

## Fase 2 · "AWS" emulada: S3, ECR, IAM, SQS

```hcl
provider "aws" {
  region                      = "us-east-1"
  access_key                  = "test"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  s3_use_path_style           = true
  endpoints {                     # TODO: añade los servicios que Floci soporte (s3, sqs, iam, ecr, ...)
    s3 = "http://localhost:4566"
  }
}
```

Recursos a crear (tú escribes los bloques):

| Recurso | Para qué |
| --- | --- |
| `aws_s3_bucket` `credit-evaluation-docs` | Documentos de la evaluación (como en la arquitectura real) |
| `aws_sqs_queue` `evaluaciones` (+ DLQ) | Cola de eventos |
| `aws_ecr_repository` ×3 | Ya los hiciste a mano: ahora en código |
| `aws_iam_policy` + `aws_iam_role` | Réplica de la política "orquestador puede leer el bucket y la cola" (mínimo privilegio) |

```bash
tofu init && tofu plan -out=plan.bin && tofu apply plan.bin
aws --endpoint-url http://localhost:4566 s3 ls
aws --endpoint-url http://localhost:4566 ecr describe-repositories
```
**Health check como código (validar aunque Floci no soporte `elbv2`):** describe el target group del orquestador con la misma ruta que usan las probes y el ALB:
```hcl
resource "aws_lb_target_group" "orchestrator" {
  name        = "credit-orchestrator"
  port        = 8080
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = var.vpc_id
  health_check {
    path    = "/q/health"   # el endpoint de salud de Quarkus
    matcher = "200"
  }
}
```
> En EKS este target group lo crea el AWS Load Balancer Controller desde las anotaciones del Lab 1; escribirlo aquí sirve para entender qué hay detrás y que ambas rutas coincidan.

> **Plan B:** si un servicio no está soportado por Floci (informe de la VM), **déjalo escrito y valídalo con `tofu validate`**, marcándolo "no aplicado".

**Seguridad:** ningún `access_key` real en el código. En AWS real se quitan las claves, el `endpoints` y los `skip_*`; las credenciales vienen del entorno/rol.

**✅ Funcionó si:** los recursos aparecen en el emulador y `tofu plan` posterior dice *No changes*.

---

## Fase 3 · State remoto y bloqueo

**Por qué:** el `terraform.tfstate` local no se comparte ni se bloquea; dos personas aplicando a la vez corrompen el estado.

```hcl
terraform {
  backend "s3" {
    bucket = "tfstate-credit-evaluation"
    key    = "lab/terraform.tfstate"
    region = "us-east-1"
    # TODO: endpoints/credenciales hacia Floci, use_path_style, skip_*
    # TODO: bloqueo: en versiones recientes el backend S3 soporta use_lockfile (verifica en la doc de tu versión de tofu)
  }
}
```
Pasos: crear el bucket del state (con `aws s3 mb`, ya que es el "huevo y la gallina") → `tofu init -migrate-state` → comprobar que el state está en el bucket.

**Pregunta de arquitectura:** ¿por qué el bucket del state **no** debe crearse con el mismo código que usa ese state?
**✅ Funcionó si:** no queda `terraform.tfstate` local y `aws s3 ls s3://tfstate-credit-evaluation/lab/` lo muestra.

---

## Fase 4 · Módulos

Convierte los 3 `aws_ecr_repository` en un **módulo reutilizable**:

```hcl
# modules/ecr-repo/{main.tf,variables.tf,outputs.tf}  ← TODO
module "ecr" {
  source   = "./modules/ecr-repo"
  for_each = toset(["orchestrator", "risk-mock", "ux"])
  name     = "credit-evaluation/${each.key}"
}
```
Añade: escaneo al subir, tags inmutables, política de ciclo de vida (conservar las últimas N imágenes).

| Para reflexionar | |
| --- | --- |
| ¿`count` o `for_each`? | `for_each` si los elementos tienen nombre propio: borrar uno no renumera los demás |
| ¿Cuándo es demasiado un módulo? | Si solo envuelve 1 recurso sin añadir reglas de la empresa |

**✅ Funcionó si:** `tofu plan` crea 3 repos desde un solo bloque y añadir `"audit"` a la lista crea solo uno más.

---

## Fase 5 · Helm y Kubernetes con OpenTofu (sobre Minikube)

```hcl
provider "kubernetes" { config_path = "~/.kube/config"  config_context = "minikube" }
provider "helm" {
  kubernetes { config_path = "~/.kube/config"  config_context = "minikube" }
}

resource "kubernetes_namespace" "credit" { metadata { name = "credit" } }
# TODO: resource "helm_release" "credit" apuntando al chart del Lab 1 (path local), con set { ... } para las imágenes
# TODO: secret de la BD creado por OpenTofu desde una variable "sensitive = true" (nunca en el repo)
```
```bash
tofu apply
kubectl -n credit get pods
tofu destroy        # elimina app y namespace
```
> **Opcional (mentalidad de capas):** en equipos reales la infraestructura se separa en states independientes —`red → cluster → utilidades de Kubernetes → recursos de la app`— y cada capa lee a la anterior con `terraform_remote_state`. Así un error en la app no puede destruir la red. Ver [referencias](../../REFERENCIAS.md).

> **Orden recomendado (el mismo de la nube real):** red/registro → cluster → add-ons (Helm) → app. Aquí el "cluster" es Minikube; en AWS lo crearía un módulo de EKS.

**Pregunta:** ¿qué ventaja tiene `helm_release` en OpenTofu frente a `helm install` a mano? (estado declarado, `plan` antes de cambiar, un solo flujo para infra y app) ¿y qué riesgo? (dos fuentes de verdad si alguien además usa `helm` directo).
**✅ Funcionó si:** la app queda corriendo desde OpenTofu y `destroy` la limpia por completo.

---

## Fase 6 · EKS: lectura y validación (sin crear nada)

No se crea un cluster EKS real. Se aprende a **leerlo**:
```bash
git clone --depth 1 https://github.com/terraform-aws-modules/terraform-aws-eks.git ~/lab/eks-module   # solo lectura
# TODO: lee variables.tf: cluster_version, vpc_id, subnet_ids, eks_managed_node_groups, access_entries, enable_irsa
# TODO: escribe un main.tf que llame al módulo con los valores de nuestro caso y ejecuta:
tofu init && tofu validate
```
`tofu plan` real contra AWS exigiría credenciales de verdad: **queda fuera del laboratorio**. Anota en una tabla qué valores elegirías (versión de Kubernetes vigente, nodos, Access Entries en lugar de `aws-auth`, Pod Identity) usando el [doc 12](../../01-documentacion/12-clasico-vs-actual.md) y qué costaría (0,10 USD/h el control plane + nodos + NAT).

**Decisión ECS vs EKS para esta app (doc 09):** completa una tabla corta con las 3 mismas opciones (EKS, ECS en Fargate, ECS Express Mode): quién gestiona qué, costo fijo, portabilidad, qué pieza de nuestro sistema se complica en cada una (BD, Ingress, secretos). Concluye con una recomendación en 3 líneas.

**✅ Funcionó si:** `tofu validate` pasa, tu tabla de decisiones tiene justificación para cada valor y la tabla ECS vs EKS termina en una recomendación.

---

## Fase 7 · OpenTofu vs Terraform

Repite las fases 2 y 4 con `terraform`:
```bash
terraform init && terraform plan
```
| Pregunta | Qué observar |
| --- | --- |
| ¿Los `.tf` funcionan iguales? | Sí, casi sin cambios |
| ¿El state es compatible entre ambos? | Depende de la versión; **no mezcles herramientas sobre el mismo state** |
| ¿Qué choca? | `required_version` pensado solo para Terraform; lockfile `.terraform.lock.hcl` con registro distinto |

---

## Fase 8 · CI/CD para infraestructura (se escribe, no se ejecuta)

**Objetivo (doc 10):** que nadie aplique infraestructura "a mano" desde su laptop.

```mermaid
flowchart LR
    PR[Pull Request] --> FMT[tofu fmt -check] --> VAL[tofu validate] --> PLAN[tofu plan<br/>se publica en el PR]
    PLAN --> REV{Revisión humana}
    REV -- aprobado --> APPLY[tofu apply<br/>solo en main, con aprobación]
```

Escribe tú (`.github/workflows/infra.yml` en el repo del laboratorio, solo como archivo; no se sube ni se ejecuta):
```yaml
# TODO: on: pull_request → jobs: fmt, validate, plan
# TODO: job 'apply' con 'environment: prod' (aprobación manual) y solo en la rama main
# TODO: credenciales: NUNCA en el archivo. OIDC hacia el rol de AWS (conceptual) en lugar de claves largas
```
Preguntas: ¿dónde guarda el pipeline el *state*? ¿Quién puede aprobar? ¿Cómo se evita que dos pipelines apliquen a la vez? Compara con las etapas del [pipeline DevSecOps](../../../05-devsecops-microservicios/README.md).

**✅ Funcionó si:** el YAML pasa un linter (`actionlint`, si lo instalas) o lo explicas etapa por etapa.

---

## Cierre del Lab 2

- [ ] Fundamentos con `plan/apply/destroy` y state entendido
- [ ] Recursos en Floci descritos como código
- [ ] State remoto + migración
- [ ] Módulo `ecr-repo` con `for_each`
- [ ] App desplegada vía `helm_release`
- [ ] Tabla de decisiones para EKS + costos
- [ ] Comparación OpenTofu/Terraform
- [ ] Tabla ECS vs EKS con recomendación
- [ ] Workflow de CI/CD para infraestructura escrito

**Limpieza:** `tofu destroy` en cada carpeta (en orden inverso: 05 → 03 → 02), `docker rm -f floci`, `minikube stop`.

## Preguntas para la revisión

1. ¿Qué es el *drift* y cómo lo detecta `tofu plan`?
2. ¿Por qué el state puede contener secretos y cómo se protege?
3. ¿Qué cambia en el código para pasar de Floci a AWS real?
4. ¿Cuándo preferir OpenTofu y cuándo Terraform en una empresa?
5. ¿Dónde pondrías `tofu plan` en un pipeline CI y dónde el `apply`? (ver [05-devsecops-microservicios](../../../05-devsecops-microservicios/README.md))
