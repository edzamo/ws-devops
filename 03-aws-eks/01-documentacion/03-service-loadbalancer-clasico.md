# 03 · Service tipo LoadBalancer

> 🧪 **Practica este tema en:** [Lab 1 · Fase 1](../02-laboratorios/lab01-credit-evaluation/README.md) (Service LoadBalancer y `minikube tunnel`).

> **En una frase:** Con un `Service` de tipo `LoadBalancer`, Kubernetes **le pide a AWS un balanceador de carga** y lo conecta a tus pods; es la forma más simple de publicar una app, pero no la preferida.
>
> **Analogía:** Es pedir un **teléfono de recepción** para tu edificio: AWS te instala la línea (ELB), tú solo dices a qué oficinas (pods) debe transferir las llamadas.

---

## 1. Cómo funciona

```mermaid
sequenceDiagram
    actor Dev as Tú
    participant K as kubectl / API de K8s
    participant CCM as Integración con AWS (cloud controller)
    participant AWS as AWS (ELB)
    participant N as Nodos (kube-proxy)
    participant P as Pods
    Dev->>K: kubectl apply -f service.yaml (type: LoadBalancer)
    K->>CCM: "Hay un Service LoadBalancer nuevo"
    CCM->>AWS: Crear ELB + listener 80 → NodePort
    AWS-->>K: DNS del balanceador
    K-->>Dev: EXTERNAL-IP = xxxx.elb.amazonaws.com
    Note over AWS,N: Tráfico: ELB → NodePort de TODOS los nodos
    AWS->>N: petición
    N->>P: kube-proxy reenvía al pod correcto
```

## 2. El YAML (deployment + service)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels: { app: nginx }
  template:
    metadata:
      labels: { app: nginx }      # ← esta etiqueta la usa el Service
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports: [{ containerPort: 80 }]
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc
spec:
  type: LoadBalancer
  selector:
    app: nginx                    # ← "envía tráfico a los pods con esta etiqueta"
  ports:
    - port: 80          # puerto del balanceador
      targetPort: 80    # puerto del contenedor
      protocol: TCP
```

```sh
kubectl apply -f nginx.yaml
kubectl get pods                  # ContainerCreating → Running
kubectl get svc nginx-svc         # espera a que EXTERNAL-IP deje de estar <pending>
```

---

## 3. Comportamientos importantes

| Observación | Qué significa |
| --- | --- |
| El listener 80 del ELB apunta a un puerto raro (ej. `32021`) | Es el **NodePort**. Kubernetes lo elige y lo mapea solo; **no te preocupas**. |
| El ELB registra **todos** los nodos, aunque tengas 1 réplica | Normal: `kube-proxy` reenvía al nodo correcto. Al hacer *troubleshooting* recuerda que verás nodos "sin pod". |
| Escalaste de 2 a 1 réplica y el ELB no cambió | El ELB mira nodos, no pods. |
| Al borrar el Service tarda ~30 s | Kubernetes está eliminando el ELB en AWS; espera. |
| Al recrearlo, **cambia el DNS** del balanceador | **Nunca apuntes tu DNS a mano a un ELB creado por K8s**: cuando se recree, tu registro apunta a nada. |
| DNS tarda unos minutos en propagar | Si da error al abrir la URL, espera y reintenta. |

> **Por qué no es su método favorito:** el ELB clásico es de capa 4 (solo TCP). Cada Service crea **un balanceador entero**, y no puede enrutar por ruta o host. Para eso: [ALB + Ingress](05-aws-load-balancer-controller.md).

---

## 🧪 Ejercicio 3 — Tu primer balanceador

1. Con el cluster creado ([02](02-crear-cluster-eks.md)), aplica el YAML de arriba.
2. Espera el `EXTERNAL-IP` y ábrelo en el navegador.
3. En la consola AWS: **EC2 → Load Balancers** → verás tu ELB. Mira **Listeners** (80 → NodePort) e **Instances** (todos tus nodos *InService*).
4. Escala a 1 réplica y comprueba que el ELB sigue mostrando todos los nodos.
5. **Limpieza:** `kubectl delete -f nginx.yaml` y confirma en la consola que el ELB desapareció.

**✅ Sabes que funcionó si:** ves la página de nginx por el DNS del ELB y, tras borrar, el ELB ya no existe.

## Errores comunes

| Síntoma | Causa | Arreglo |
| --- | --- | --- |
| `EXTERNAL-IP` eternamente `<pending>` | Subnets sin tag o sin permisos | Revisa `kubectl describe svc` (eventos) |
| URL no abre justo tras crearlo | Propagación DNS / health check | Espera 1-3 min |
| ELB sigue cobrando tras borrar el cluster | Borraste el cluster sin borrar el Service | Bórralo manualmente en EC2 → Load Balancers |
