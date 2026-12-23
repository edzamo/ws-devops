# 12 · Forma clásica vs. actual (verificado a dic-2026)

> **En una frase:** Muchos tutoriales y cursos tienen años. Los **conceptos** (pods, Service, Ingress, controladores) siguen igual; lo que cambió son **las herramientas recomendadas y algunos comandos**. Esta página es tu "tabla de traducción" entre lo que verás en material antiguo y lo que hoy conviene hacer.

Fuentes al final. Todo lo marcado ⚠️ lo verifiqué con búsqueda; los comandos exactos **confírmalos en la documentación vigente** antes de ejecutarlos (las versiones cambian cada pocos meses).

---

## 1. Tabla rápida: clásico vs. hoy

| Tema | Forma clásica | Hoy (dic-2026) | ¿Cambia lo que aprendes? |
| --- | --- | --- | --- |
| Permisos de un pod a AWS | **IRSA** (OIDC + `iamserviceaccount`) | ⚠️ AWS **recomienda EKS Pod Identity**. IRSA sigue funcionando y es **obligatorio en Fargate** | Mismo concepto, menos pasos |
| Dar acceso a personas al cluster | ConfigMap `aws-auth` | ⚠️ **Deprecado** → *Access Entries* (Cluster Access Management API) | Sí, otro mecanismo |
| Escalar nodos | **Cluster Autoscaler** | **Karpenter**; o **EKS Auto Mode** (AWS gestiona Karpenter, ALB Controller y EBS CSI) | Sí: decisión de arquitectura |
| Ingress NGINX | `ingress-nginx` + Let's Encrypt | ⚠️ **Retirado en marzo 2026**: sin parches ni seguridad. Recomendado: **Gateway API** | **Sí, importante** |
| Charts de Bitnami | `bitnami/nginx` | ⚠️ Desde ago-2025 el catálogo gratis **se movió** (`bitnamilegacy`, sin actualizaciones) o es de pago | Usa otro chart de ejemplo |
| Helm | v3 | ⚠️ **Helm 4** salió nov-2025. Helm 3: últimas correcciones de seguridad hasta feb-2027 | Comandos casi iguales |
| Costo versiones viejas de EKS | No se mencionaba | ⚠️ Estándar: **0,10 USD/h**; versión fuera de soporte estándar (**extendido**): **0,60 USD/h** | Sí, afecta presupuesto |
| ECS | Task Definition → Service → ALB a mano | ⚠️ **ECS Express Mode** (nov-2025): una acción crea servicio Fargate + ALB HTTPS + autoescalado | Atajo nuevo |
| CodeCommit (repo git de AWS) | Disponible | Se cerró a nuevos clientes en 2024 y ⚠️ **volvió a disponibilidad general** en nov-2025 | Ya puedes usarlo |
| DNS automático | External DNS por Helm | Sigue vigente; también hay **add-on comunitario de EKS** | Mismo concepto |

---

## 2. Detalle de cada cambio

### 2.1 IRSA → Pod Identity

> **Analogía:** IRSA es *montar un sistema de credenciales con una autoridad externa (OIDC)*. Pod Identity es *"AWS ya trae el carnet listo: solo dices qué pod usa qué rol"*.

```mermaid
flowchart LR
    subgraph IRSA["IRSA (clásico)"]
        A1[Crear proveedor OIDC] --> A2[Rol con trust al OIDC<br/>+ ServiceAccount anotado]
    end
    subgraph PI["Pod Identity (actual)"]
        B1[Instalar add-on<br/>eks-pod-identity-agent] --> B2[Rol con trust a pods.eks.amazonaws.com<br/>+ 1 'association']
    end
```

| | IRSA | Pod Identity |
| --- | --- | --- |
| Proveedor OIDC por cluster | Necesario | **No** |
| Funciona en Fargate | ✅ | ❌ (usa IRSA) |
| Reutilizar un rol en varios clusters | Hay que editar el trust cada vez | Más simple |
| Recomendación AWS | Sigue válido | **Preferido** |

Versión Pod Identity del ALB Controller (esquema; confirma flags en la doc de eksctl/AWS):
```sh
eksctl create addon --cluster $CLUSTER --name eks-pod-identity-agent
eksctl create podidentityassociation --cluster $CLUSTER \
  --namespace kube-system --service-account-name aws-load-balancer-controller \
  --permission-policy-arns arn:aws:iam::$ACCOUNT_ID:policy/AWSLoadBalancerControllerIAMPolicy \
  --create-service-account
```
La doc de AWS indica que el controlador se instala con Helm igual que en la forma clásica (`helm install aws-load-balancer-controller eks/aws-load-balancer-controller ...`), y que `helm install` crea los CRDs pero **`helm upgrade` no**.

### 2.2 `aws-auth` → Access Entries

Antes editabas un ConfigMap para decir "este usuario IAM = este grupo de Kubernetes". Ahora se crea una **access entry** por la API de EKS, con políticas administradas (ej. solo lectura) o mapeando a grupos RBAC.
- Para clusters nuevos: usar Access Entries.
- Para existentes: hay **modo de migración**; el cambio a "solo API" **no es reversible** → léelo antes.

### 2.3 Cluster Autoscaler → Karpenter / Auto Mode

| Opción | Qué es | Cuándo |
| --- | --- | --- |
| Cluster Autoscaler | Ajusta el tamaño de los *node groups* | El clásico; aún funciona |
| **Karpenter** | Crea **la instancia exacta** que necesitan los pods pendientes, sin node groups fijos; AWS dice que lanza nodos en < 1 min | Producción moderna |
| **EKS Auto Mode** | AWS gestiona **Karpenter + ALB Controller + EBS CSI** por ti | Menos operación; tiene costo adicional (verifica en precios) |

> Consecuencia para tus estudios: en un cluster **Auto Mode** **no** instalarías manualmente el ALB Controller ni el EBS CSI ni el autoscaler (docs 05, 06, 07). Aprender la versión manual **sigue sirviendo** porque explica qué hace Auto Mode por dentro y muchos clusters existentes siguen así.

### 2.4 Ingress NGINX retirado (afecta al Lab 4)

- Mantenimiento terminó en **marzo 2026**: ni releases, ni bugfixes, ni parches de seguridad. Lo ya instalado sigue funcionando.
- Kubernetes recomienda migrar a **Gateway API** (`Gateway` + `HTTPRoute`), la evolución de Ingress.
- Las anotaciones `nginx.ingress.kubernetes.io/*` **no se trasladan** a otros controladores.

```mermaid
classDiagram
    class GatewayClass { +controller }
    class Gateway { +listeners 80/443 +tls }
    class HTTPRoute { +hostnames +rules +backendRefs }
    class Service
    GatewayClass "1" <-- "*" Gateway : usa
    Gateway "1" <-- "*" HTTPRoute : se adjunta
    HTTPRoute --> Service : envía tráfico
```

**Cómo estudiar el Lab 4 hoy:** haz el lab para entender *concepto* (Ingress controller + cert-manager + Let's Encrypt), pero **no lo uses en producción**. Para producir: ALB Controller (soporta Gateway API en versiones recientes; verifícalo) u otra implementación (Envoy Gateway, Cilium, NGINX Gateway Fabric, Traefik...).

### 2.5 Bitnami

Desde 28-ago-2025 Bitnami movió las imágenes antiguas a `docker.io/bitnamilegacy` (sin actualizaciones) y dejó en el repo principal un catálogo reducido; los charts que apuntan a `docker.io/bitnami` pueden fallar con `ImagePullBackOff`. En los ejercicios usamos otro chart de ejemplo (**podinfo**) y charts oficiales (`eks/...`, `prometheus-community/...`).

### 2.6 Helm 4

Salió el 12-nov-2025. Los charts de Helm 3 siguen funcionando y los comandos básicos (`repo add`, `install`, `upgrade`, `rollback`, `uninstall`) son los mismos. Novedades: *server-side apply*, plugins renovados (Wasm), mejor caché. Rompe sobre todo **scripts de CI y post-renderers**. Si instalas hoy, instala Helm 4.

### 2.7 Soporte de versiones de EKS y su costo

- Cada versión: **~14 meses** de soporte estándar + **12 meses** de soporte extendido.
- Estándar **0,10 USD/h**; extendido **0,60 USD/h** (6× más). Subir de versión devuelve la tarifa normal.
- Disponibles en 2026: al menos 1.34 y 1.35 anunciadas (oct-2025 y ene-2026). **Mira la página oficial "Kubernetes versions"** para la lista de hoy.
- Regla práctica: **no dejes un cluster de práctica olvidado**: además de cobrar, sube la tarifa cuando su versión caduca.

### 2.8 ECS Express Mode

Un solo flujo (consola/CLI/Terraform) crea: servicio ECS en Fargate, URL única, ALB con HTTPS, autoescalado, red y monitoreo. **El modo no cuesta extra**; pagas Fargate y ALB. Es el camino más corto para "tengo una imagen en ECR y quiero una URL". Sigue siendo útil aprender Task Definition/Service/ALB (doc 09) porque Express Mode los crea por debajo.

### 2.9 CodeCommit

Cerrado a nuevos clientes en 2024 y reabierto en nov-2025. Para CI/CD puedes usar CodeCommit **o** GitHub mediante CodeConnections.

---

## 3. Cómo usar esto al estudiar

1. Aprende el **concepto** (sigue vigente).
2. Cuando un material diga **IRSA / aws-auth / Cluster Autoscaler / ingress-nginx / Bitnami**, vuelve a esta tabla.
3. En los ejercicios, preferimos la opción actual y dejamos la clásica como "variante".

## Fuentes

- [Ingress NGINX Retirement (kubernetes.io)](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Ingress NGINX: statement from Steering and Security Committees](https://www.kubernetes.io/blog/2026/01/29/ingress-nginx-statement/)
- [EKS cluster access management (best practices)](https://docs.aws.amazon.com/eks/latest/best-practices/cluster-access-management.html)
- [Grant workloads access to AWS: IRSA / Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html)
- [Install AWS Load Balancer Controller with Helm](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html)
- [EKS Auto Mode (best practices)](https://docs.aws.amazon.com/eks/latest/best-practices/automode.html)
- [Karpenter y Cluster Autoscaler en EKS](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)
- [Extended support pricing (AWS blog)](https://aws.amazon.com/blogs/containers/amazon-eks-extended-support-for-kubernetes-versions-pricing)
- [EKS Kubernetes versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- [Helm 4 released](https://helm.sh/blog/helm-4-released) · [Helm 3 end of life](https://helm.sh/blog/helm-v3-end-of-life)
- [Bitnami changes (Docker blog)](https://www.docker.com/blog/broadcoms-new-bitnami-restrictions-migrate-easily-with-docker/)
- [ECS Express Mode](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html)
- [CodeCommit returns to GA](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability)
- [ExternalDNS en EKS (workshop)](https://eksworkshop.com/docs/fundamentals/exposing/ingress/external-dns)
