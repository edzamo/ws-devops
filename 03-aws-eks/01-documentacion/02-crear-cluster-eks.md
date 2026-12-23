# 02 · Crear el cluster EKS

> 🧪 **Practica este tema en:** [Lab 2 · Fase 6](../02-laboratorios/lab02-opentofu/README.md) (leer y validar el módulo de EKS; crear un cluster real cuesta dinero).

> **En una frase:** EKS es **Kubernetes gestionado**: AWS te da el *cerebro* (control plane) y tú aportas los *músculos* (nodos).
>
> **Analogía:** Alquilas una **oficina con gerencia incluida**: AWS mantiene al gerente (API server, etcd, scheduler). Tú solo traes a los empleados (nodos) y las tareas (pods).

## 1. Arquitectura

```mermaid
flowchart LR
    DEV[kubectl] -->|HTTPS| API
    subgraph AWS["Cuenta de AWS gestionada por AWS"]
        subgraph CP[Control Plane EKS]
            API[API Server]
            ETCD[(etcd)]
            SCH[Scheduler]
        end
    end
    subgraph TU["Tu VPC"]
        subgraph NG[Node Group - EC2 gestionadas]
            N1[Nodo 1<br/>kubelet]
            N2[Nodo 2<br/>kubelet]
        end
    end
    API <--> N1
    API <--> N2
```

| Quién | Qué mantiene |
| --- | --- |
| **AWS** | Control plane: alta disponibilidad, parches, etcd. Cobra ~0,10 USD/h. |
| **Tú** | Nodos (EC2), versión de los nodos, apps, red, permisos. |

## 2. Lo mínimo que necesita un cluster

| Pieza | Para qué | Pista |
| --- | --- | --- |
| **Rol IAM del cluster** | Que EKS gestione recursos en tu cuenta | Política `AmazonEKSClusterPolicy` |
| **VPC y subnets** | Red donde viven los nodos | Mínimo 2 zonas de disponibilidad |
| **Rol IAM de los nodos** | Que los nodos se unan y descarguen imágenes | `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly` |
| **Node Group** | Grupo de EC2 que forman los *workers* | Tipo, tamaño min/max/deseado |
| **`kubectl` configurado** | Hablar con el cluster | `aws eks update-kubeconfig` |

```sh
aws eks update-kubeconfig --name mi-cluster --region eu-west-2
kubectl get nodes
```

## 3. eksctl: todo lo anterior en un archivo

`eksctl` crea VPC, roles, control plane y nodos **con un solo YAML** (por debajo genera stacks de CloudFormation).

```yaml
# cluster.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: mi-cluster
  region: eu-west-2
managedNodeGroups:
  - name: workers
    instanceType: t3.medium
    desiredCapacity: 2
    minSize: 1
    maxSize: 4
```

```sh
eksctl create cluster -f cluster.yaml     # ~15-20 min
eksctl get cluster
eksctl delete cluster -f cluster.yaml     # limpieza
```

| Manual (consola) | eksctl |
| --- | --- |
| Aprendes cada pieza | Rápido y repetible |
| Muchos clics, fácil equivocarse | Un archivo en Git |

El mismo `cluster.yaml` sirve de base para los siguientes documentos (ALB, autoscaler, etc.).

## 🧪 Ejercicio 2 — Cluster con eksctl

1. Instala `eksctl` y `kubectl`.
2. Guarda el `cluster.yaml` y ejecuta `eksctl create cluster -f cluster.yaml`.
3. `kubectl get nodes` → 2 nodos `Ready`.
4. Mira en la consola: EKS (cluster), EC2 (instancias), CloudFormation (stacks).
5. **Si no seguirás, `eksctl delete cluster -f cluster.yaml` hoy.**

**✅ Funcionó si:** `kubectl get nodes` muestra los nodos `Ready`.

## Errores comunes

| Síntoma | Causa | Arreglo |
| --- | --- | --- |
| `kubectl` no conecta | kubeconfig no actualizado | `aws eks update-kubeconfig` |
| Nodos no se unen | Rol de nodos sin las 3 políticas | Revisar rol/CNI |
| Cuota de VPC/EIP | Límites de la cuenta | Borrar recursos viejos o pedir aumento |
