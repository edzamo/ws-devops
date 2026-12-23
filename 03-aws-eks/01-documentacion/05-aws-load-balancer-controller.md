# 05 · AWS Load Balancer Controller

> 🧪 **Practica este tema en:** [Lab 1 · Fase 5](../02-laboratorios/lab01-credit-evaluation/README.md) (Ingress `alb` validado sin cluster real).

> **En una frase:** Es un **pod que instalas en tu cluster** y que, cuando creas un `Ingress`, **construye un ALB en AWS** con sus *target groups*; y solo ese pod tiene permiso para hacerlo.
>
> **Analogía:** Contratas a un **gestor de obras** (el controlador). Tú le entregas un plano (Ingress) y él, con una **credencial personal** (rol IAM), pide a AWS construir el balanceador. Ningún otro empleado (pod) tiene esa credencial.

> Nombre antiguo: *ALB Ingress Controller*. Hoy: **AWS Load Balancer Controller**. Mucha gente aún lo llama "ALB controller".

---

## 1. ELB clásico vs ALB

| | Classic/Network LB (`Service LoadBalancer`) | **ALB** (Ingress) |
| --- | --- | --- |
| Capa OSI | 4 (TCP) | **7 (HTTP/HTTPS)** |
| Enruta por host / ruta / cabecera | ❌ | ✅ |
| Balanceadores necesarios | Uno **por Service** | **Uno para muchos servicios** |
| Recomendado hoy | Casos simples o TCP | **Sí**: más moderno y flexible |

## 2. Arquitectura

```mermaid
flowchart TB
    subgraph EKS
        ING[Ingress<br/>ingressClassName: alb]
        SVC[Service NodePort]
        PODS[Pods nginx]
        subgraph kube-system
            CTRL[Pod: aws-load-balancer-controller]
            SA[ServiceAccount<br/>con rol IAM]
        end
    end
    OIDC[(Proveedor OIDC del cluster)]
    ROLE[Rol IAM + política]
    ALB[ALB]
    TG[Target Group<br/>nodos EC2 healthy]

    ING -. observa .-> CTRL
    CTRL --- SA
    SA -- "asume rol vía OIDC" --> OIDC --> ROLE
    CTRL -- "crea/actualiza (API AWS)" --> ALB --> TG --> SVC --> PODS
```

## 3. ¿Por qué IAM + OIDC? (la parte difícil, en simple)

| Enfoque | Cómo | Problema |
| --- | --- | --- |
| **Antes** | Política IAM pegada al rol de **todos los nodos** | Cualquier pod del nodo podría crear balanceadores. |
| **Ahora (IRSA)** | Rol IAM ligado a **un ServiceAccount** vía OIDC | Solo el pod con ese ServiceAccount obtiene permisos. |

El *trust relationship* del rol dice, en cristiano: *"confío en el OIDC de este cluster, pero solo para el ServiceAccount `aws-load-balancer-controller` del namespace `kube-system`"*.

> ⚠️ **Actualizado (2026):** AWS ahora **recomienda EKS Pod Identity** en lugar de IRSA/OIDC (más simple, sin proveedor OIDC; pero **no funciona en Fargate**, ahí sigue IRSA). Además, en **EKS Auto Mode** este controlador ya viene gestionado por AWS y no se instala. Esta sección usa IRSA porque muestra todas las piezas; el concepto es idéntico en Pod Identity. Variante y fuentes en [doc 12](12-clasico-vs-actual.md). Usa siempre la **versión vigente** del controlador y su `iam_policy.json` de la doc oficial.

## 4. Instalación paso a paso (con IRSA)

```mermaid
sequenceDiagram
    actor Tú
    participant IAM
    participant eksctl
    participant CF as CloudFormation
    participant Helm
    participant EKS
    Tú->>IAM: 1. Crear política (iam_policy.json)
    Tú->>eksctl: 2. Asociar proveedor OIDC al cluster
    Tú->>eksctl: 3. create iamserviceaccount (política → rol → ServiceAccount)
    eksctl->>CF: Crea un stack con el rol
    Tú->>Helm: 4. helm install aws-load-balancer-controller
    Helm->>EKS: Despliega 2 pods en kube-system
    Tú->>EKS: 5. Ver logs con stern
```

```sh
export CLUSTER=mi-cluster
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# 1. Política: descarga el JSON de la documentación del controlador (usa la versión vigente)
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json

# 2. Proveedor OIDC (si el cluster no lo tiene)
eksctl utils associate-iam-oidc-provider --cluster $CLUSTER --approve

# 3. ServiceAccount + rol (crea un stack en CloudFormation)
eksctl create iamserviceaccount \
  --cluster $CLUSTER \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --attach-policy-arn arn:aws:iam::$ACCOUNT_ID:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

# 4. Instalar con Helm, reutilizando ese ServiceAccount
helm repo add eks https://aws.github.io/eks-charts && helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=$CLUSTER \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller

# 5. Verificar
kubectl get all -n kube-system | grep load-balancer      # 2 pods Running
stern -n kube-system aws-load-balancer-controller        # logs en vivo
```

> **Por qué `serviceAccount.create=false`:** si Helm creara su propio ServiceAccount, **no tendría el rol IAM** y el controlador fallaría con permisos denegados.

En la consola, el rol creado muestra la política adjunta y un *trust relationship* con el OIDC del cluster.

---

## 5. Publicar una app con Ingress

Tres piezas: **Deployment → Service NodePort → Ingress**.

```yaml
# Service: NodePort (los nodos tienen esos puertos cerrados al público; solo el ALB entra)
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc
spec:
  type: NodePort
  selector: { app: nginx }
  ports: [{ port: 80, targetPort: 80 }]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing      # anotaciones: ver guía oficial
    alb.ingress.kubernetes.io/target-type: instance
spec:
  ingressClassName: alb          # solo este controlador atiende estas reglas
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix     # "/" y todo lo que cuelgue
            backend:
              service:
                name: nginx-svc
                port: { number: 80 }
```

**Qué pasa al aplicar el Ingress:**
1. En los logs de stern aparecen muchos eventos: el controlador crea ALB + Target Group.
2. En EC2 → Load Balancers: estado **provisioning** → tras ~1 min **active**.
3. El Target Group lista tus **nodos**; pasan de *initial* a **healthy**.
4. Abres el DNS del ALB y ves tu web.

**Enrutar por ruta (idea):** varias reglas → `/login` a un Service, `/users` a otro. Un solo ALB reparte entre muchos servicios.

## 6. Comportamientos que conviene saber

| Acción | Resultado |
| --- | --- |
| Borrar el **Deployment** | La web deja de responder, pero ALB y Service **siguen**. Al recrear el Deployment, los nuevos pods se registran solos (~1 min). |
| Borrar el **Ingress** | **Ahí** se borra el ALB. |
| Recrear el Ingress | Nuevo ALB con **DNS distinto** → por eso necesitamos [External DNS](06-external-dns-y-ebs-csi.md). |

## 6-bis. Health checks del ALB

El ALB marca cada target como `healthy` o `unhealthy` con una petición HTTP **directa al pod/nodo** (no usa las reglas del Ingress). Se configura con anotaciones:

```yaml
alb.ingress.kubernetes.io/healthcheck-path: /q/health     # ruta; por defecto "/"
alb.ingress.kubernetes.io/healthcheck-port: traffic-port  # o un puerto concreto
alb.ingress.kubernetes.io/success-codes: "200"            # códigos que cuentan como sano
```
Si la ruta devuelve 3xx/4xx, el target queda `unhealthy` y el ALB responde 503. Para apps Quarkus usa `/q/health`; para estáticos (nginx) `/`. Aplicado a nuestra app: [Lab 1 · Fase 5](../02-laboratorios/lab01-credit-evaluation/README.md).

---

## 🧪 Ejercicio 5 — ALB con Ingress

1. Con cluster listo, haz los pasos 1-4 de instalación. Verifica 2 pods del controlador `Running`.
2. En otra terminal abre `stern -n kube-system aws-load-balancer-controller`.
3. Aplica Deployment (2 réplicas) → Service NodePort → Ingress.
4. Mira en EC2: Load Balancers y Target Groups. Espera a *healthy*.
5. Abre el DNS del ALB.
6. **Prueba de comportamiento:** `kubectl delete -f deployment.yaml`, observa el error; vuelve a aplicar y espera a que se recupere.
7. **Limpieza (en orden):** Ingress → Service → Deployment. Confirma que el ALB desapareció.

**✅ Funcionó si:** ves la web por el DNS del ALB y el ALB se elimina al borrar el Ingress.

## Errores comunes

| Síntoma | Causa probable | Dónde mirar |
| --- | --- | --- |
| Ingress sin `ADDRESS` | Controlador sin permisos / no instalado | `stern` del controlador |
| `AccessDenied` en logs | ServiceAccount sin rol (se creó con Helm) | Reinstalar con `serviceAccount.create=false` |
| Targets `unhealthy` | Security group o ruta de health check incorrecta (ej. `/` en una API que responde 404) | EC2 → Target Groups → *Health checks* |
| Falla al crear OIDC | Ya existe | Es idempotente; ignora o verifica en IAM |
