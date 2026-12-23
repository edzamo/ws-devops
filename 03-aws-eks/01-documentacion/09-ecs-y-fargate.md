# 09 · ECS y Fargate

> 🧪 **Practica este tema en:** [Lab 2 · Fase 6](../02-laboratorios/lab02-opentofu/README.md) (tabla de decisión ECS vs EKS para nuestra app). Práctica real: solo con cuenta AWS.

> ECS es el orquestador **propio de AWS**: hace lo mismo que Kubernetes pero con otro vocabulario y mucho más simple.

> **Analogía:** Kubernetes es una **cocina profesional configurable**; ECS es un **food truck de AWS**: menos opciones, arranca antes, pero solo funciona en AWS.

## 1. Vocabulario: ECS ↔ Kubernetes

| ECS | Equivale en Kubernetes | Qué es |
| --- | --- | --- |
| **Cluster** | Cluster | Agrupación lógica de recursos |
| **Task Definition** | Pod spec / plantilla | "Receta": imagen, CPU, memoria, puertos, variables |
| **Task** | Pod | Una ejecución de la receta |
| **Service** | Deployment + Service | Mantiene **N tasks** vivas y las conecta a un balanceador |
| **ALB + Target Group** | Ingress / Service LB | Reparte tráfico a las tasks |
| **Capacity: EC2 o Fargate** | Node Group o Fargate | Dónde corren |

```mermaid
classDiagram
    class Cluster
    class TaskDefinition {
        +imagen
        +cpu / memoria
        +puertos
        +variables
    }
    class Service {
        +desiredCount
        +loadBalancer
    }
    class Task
    class ALB
    Cluster "1" *-- "*" Service
    Service --> TaskDefinition : usa
    Service "1" o-- "*" Task : mantiene
    Task ..> TaskDefinition : instancia de
    ALB --> Task : reparte tráfico
```

## 2. Flujo de trabajo

1. **Crear imagen**: tu app Docker, subida a ECR.
2. **Crear cluster**.
3. **Task Definition**: imagen + recursos + puertos.
4. **Tasks**: lanzar una a mano (*run task*) para probar; se acaba y no se reinicia.
5. **Servicio**: garantiza `desiredCount`; si una task muere, la recrea.
6. **Balanceador**: ALB + Target Group + health check; el servicio registra las tasks solo.
7. **Fargate**: repetir todo con tipo de lanzamiento *Fargate*: sin EC2 que administrar.
8. **Monitorización**: métricas en CloudWatch, logs con driver `awslogs`.

> ⚠️ **Novedad (nov-2025): ECS Express Mode.** Con una sola acción crea servicio en Fargate + ALB con HTTPS + URL + autoescalado + monitoreo. No cobra extra (pagas Fargate y ALB). Hacerlo a mano sigue siendo útil porque Express Mode crea esas mismas piezas por debajo. Ver [doc 12](12-clasico-vs-actual.md).

## 3. ¿ECS o EKS?

| Criterio | ECS | EKS |
| --- | --- | --- |
| Curva de aprendizaje | Baja | Alta |
| Portabilidad (multi-nube) | ❌ | ✅ |
| Ecosistema (Helm, operadores) | Limitado | Enorme |
| Costo fijo del control plane | **0** | ~0,10 USD/h |
| Ideal para | Equipos pequeños solo en AWS | Plataformas, multi-nube, estándar de mercado |

## 🧪 Ejercicio 9 — Mismo nginx en ECS Fargate
1. Crea cluster ECS (*Fargate*).
2. Task Definition: imagen `nginx`, 0.25 vCPU / 512 MB, puerto 80.
3. Service con `desiredCount: 2` en subnets públicas + ALB.
4. Abre el DNS del ALB. Detén una task y comprueba que el servicio **la recrea**.
5. Limpieza: borra Service → cluster → ALB/Target Group.

**✅ Funcionó si:** el servicio mantiene 2 tasks vivas tras detener una.
