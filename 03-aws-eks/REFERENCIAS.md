# Referencias externas

> Material que **no es nuestro**: se consulta, no se copia. Cada entrada dice qué sirve y qué está desactualizado.

## 1. Repositorio del curso original (2022)

[`videocursoscloud/docker_y_kubernetes2022`](https://github.com/videocursoscloud/docker_y_kubernetes2022) · rama `main` · 5 commits · **sin licencia visible** (por defecto: todos los derechos reservados → no copiar archivos a este repo; solo enlazar y tomar ideas).

### Qué contiene

| Carpeta | Contenido |
| --- | --- |
| `05-kubernetes_eks/` | `eksctl`, `alb-ingress-controller`, `external-dns`, `ebs`, `hpa`, `cluster-autoscaler`, `fargate`, `servicioTipoELB`, `stern` (YAML + `comandos.txt`) |
| `13-terraform/terraform/` | 4 capas: `01-vpc`, `02-eks`, `03-k8s-utils`, `04-k8s-resources` |
| `07-ecr`, `08-ecs`, `09-helm`, `11-rbac`, `12-kustomize`, `06-monitorizacion`, `laboratorios/` | Presentes; no se revisaron a fondo |

### Qué sí nos sirve (ideas)

| Idea del repo | Dónde la usamos |
| --- | --- |
| **Terraform en capas con `remote_state`**: red → cluster → utilidades de K8s → recursos de K8s, cada capa con su propio state | [Lab 2 · Fase 5](02-laboratorios/lab02-opentofu/README.md) (opcional) |
| Regla de seguridad en el módulo EKS: abrir **TCP 9443** desde el control plane a los nodos para el *webhook* del AWS Load Balancer Controller | Doc 05: si el controlador falla con errores de webhook, revisa ese puerto |
| Tags de subnets `kubernetes.io/role/elb` y `internal-elb` | Doc 05 y 02: el controlador las usa para descubrir subnets |
| `eksctl` con *Fargate profiles* por namespace y labels | Doc 07 |
| Ejemplo `hpa-example` + carga con `busybox` | Lab 1 · Fase 6 (misma técnica) |
| Política IAM de External DNS (solo Route 53: `ChangeResourceRecordSets`, `ListHostedZones`, `ListResourceRecordSets`) | Doc 06: buen ejemplo de **mínimo privilegio** |
| `Makefile` para ECR | Lab 1 · Fase 2 (lo escribes tú) |

### Qué está desactualizado (no usar tal cual)

| En el repo | Hoy |
| --- | --- |
| Kubernetes **1.22** (Terraform) | Versiones muy posteriores; ver [doc 12](01-documentacion/12-clasico-vs-actual.md) y la página oficial de versiones |
| AWS Load Balancer Controller chart **1.4.4** / app **v2.4.3**; el chart está **copiado dentro del repo** | Instalar desde el repo `eks` de Helm con la versión vigente |
| IRSA con `eksctl create iamserviceaccount` | Pod Identity (preferido); IRSA sigue válido, y obligatorio en Fargate |
| Cluster Autoscaler **v1.22.2**, imagen en `k8s.gcr.io` | Karpenter o EKS Auto Mode; los registros `k8s.gcr.io` están obsoletos (`registry.k8s.io`) |
| EBS CSI desde `ref=master` y política de **v0.9.0** | Add-on gestionado de EKS con versión fijada |
| External DNS desde `bitnami/external-dns` sin versión | El catálogo gratuito de Bitnami cambió (2025): usar el chart de `kubernetes-sigs` o el add-on de EKS |
| HPA `autoscaling/v1` | `autoscaling/v2` |
| Módulo `terraform-aws-modules/eks` **~> 18.0**; módulo VPC sin versión | Fijar versiones recientes (y leer su guía de migración: hay cambios grandes entre mayores) |
| `metrics-server` desde "latest" | Fijar versión |
| Nodos con SSH abierto (`ssh allow: true`) | Evitar; usar SSM Session Manager |
| Cluster con endpoint público y privado | Valorar restringir el acceso público |

### Veredicto

**Solo referencia.** Su valor está en la *estructura* (capas de Terraform, qué piezas necesita un cluster) y no en los comandos ni en las versiones. Nuestros laboratorios usan nuestra app (`poc-credit-evaluation`) y prácticas vigentes, así que no dependemos de este repo.

## 2. Documentación oficial a consultar siempre

| Tema | Fuente |
| --- | --- |
| EKS (versiones, add-ons, acceso) | Documentación de Amazon EKS (userguide y best practices) |
| AWS Load Balancer Controller | Guía de instalación en la documentación de EKS y el repositorio `kubernetes-sigs/aws-load-balancer-controller` |
| Helm | helm.sh/docs |
| OpenTofu | opentofu.org/docs · registro: search.opentofu.org |
| Gateway API | gateway-api.sigs.k8s.io |
