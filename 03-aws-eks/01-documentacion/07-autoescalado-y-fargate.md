# 07 · Autoescalado y Fargate

> 🧪 **Practica este tema en:** [Lab 1 · Fase 6](../02-laboratorios/lab01-credit-evaluation/README.md) (HPA real en Minikube). Cluster Autoscaler y Fargate: conceptuales.

## 1. Dos niveles de escalado

> **Analogía (restaurante):** **HPA** = poner más *camareros* (pods) cuando hay mucha gente. **Cluster Autoscaler** = abrir más *mesas/salas* (nodos) cuando ya no caben más camareros.

```mermaid
flowchart LR
    LOAD[Aumenta la carga CPU] --> MS[Metrics Server mide CPU]
    MS --> HPA[HPA sube réplicas]
    HPA --> PEND{¿Caben en los nodos?}
    PEND -- Sí --> OK[Pods Running]
    PEND -- No: Pending --> CA[Cluster Autoscaler añade nodo EC2]
    CA --> OK
    LOW[Baja la carga] --> HPA2[HPA reduce réplicas] --> CA2[CA elimina nodos vacíos]
```

---

## 2. HPA — Horizontal Pod Autoscaler

Ajusta el **número de réplicas** según una métrica (normalmente CPU).

Requisitos:
1. **Metrics Server** instalado (`kubectl top pods` debe funcionar).
2. El pod debe tener `resources.requests.cpu` (sin request, el % no se calcula).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web-hpa }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: web }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 50 } }
```

```sh
kubectl autoscale deployment web --cpu-percent=50 --min=2 --max=10   # atajo
kubectl get hpa -w
```

### 🧪 Ejercicio 7A
1. Instala Metrics Server. 2. Despliega un app con `requests.cpu: 100m`. 3. Crea el HPA. 4. Genera carga:
```sh
kubectl run carga --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://web; done"
```
5. `kubectl get hpa -w` → las réplicas suben. 6. Borra `carga` → bajan (tarda minutos).

**✅ Funcionó si:** `REPLICAS` sube y baja según la carga.

---

## 3. Cluster Autoscaler

Ajusta el **número de nodos** del Node Group cuando hay pods `Pending` por falta de recursos.

- Corre como pod en `kube-system`, con **rol IAM** (mismo patrón IRSA) para modificar el Auto Scaling Group.
- El Node Group debe tener `minSize` < `maxSize` y los **tags** de autodescubrimiento.
- No elimina nodos con pods que no pueden moverse.

### 🧪 Ejercicio 7B
1. Instala el Cluster Autoscaler (Helm o manifiesto). 2. Escala un deployment a más réplicas de las que caben. 3. Observa pods `Pending` → aparece un nodo nuevo → pasan a `Running`. 4. Reduce réplicas → el nodo sobrante se elimina tras unos minutos.

**✅ Funcionó si:** `kubectl get nodes` crece y luego decrece.

> ⚠️ **Hoy** AWS impulsa **Karpenter** (crea la instancia exacta que piden los pods, sin node groups fijos, en menos de un minuto) y **EKS Auto Mode** (AWS gestiona Karpenter + ALB Controller + EBS CSI). Cluster Autoscaler sigue siendo el clásico: aprenderlo sirve para entender el problema y para clusters existentes. Detalle en [doc 12](12-clasico-vs-actual.md).

```mermaid
flowchart LR
    CA[Cluster Autoscaler<br/>cambia el tamaño de un Node Group] --- K[Karpenter<br/>elige y crea la instancia ideal] --- AM[EKS Auto Mode<br/>AWS lo gestiona todo]
```

---

## 4. Fargate en EKS

> **En una frase:** Pods que corren en **infraestructura sin servidores**: no gestionas nodos EC2.
>
> **Analogía:** En vez de alquilar un coche (nodo), **tomas un taxi por viaje** (pod con su propia micro-VM).

| | Node Group (EC2) | **Fargate** |
| --- | --- | --- |
| Gestionas nodos | Sí | **No** |
| Pagas | Por instancia (esté llena o no) | Por **CPU/memoria de cada pod** |
| Cada pod | Comparte nodo | Micro-VM aislada |
| Limitaciones | Pocas | Sin DaemonSets, sin volúmenes EBS, sin `hostPort` |
| Se activa por | — | **Fargate Profile** (namespace + labels) |

```yaml
# en cluster.yaml de eksctl
fargateProfiles:
  - name: fp-default
    selectors:
      - namespace: fargate-demo
```

Todo pod que se cree en el namespace `fargate-demo` caerá en Fargate automáticamente.

### 🧪 Ejercicio 7C
1. Añade el Fargate Profile. 2. `kubectl create ns fargate-demo` y despliega nginx allí. 3. `kubectl get nodes` → verás nodos `fargate-ip-...` (uno por pod).

**✅ Funcionó si:** el pod corre en un nodo cuyo nombre empieza por `fargate-`.
