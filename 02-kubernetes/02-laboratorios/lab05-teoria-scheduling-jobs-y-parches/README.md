# Lab 05 · Teoría guiada: dónde corre cada Pod, tareas que terminan y parches

| Nivel | Modalidad | Temas que necesitas |
| --- | --- | --- |
| Semi-senior → Senior | **Lectura guiada** (60 min). Los YAML están completos y comentados línea por línea; ejecutarlos es opcional | [17 · Multinodo y affinity](../../01-documentation/17-cluster-multinodo-y-affinity.md) · [18 · DaemonSet](../../01-documentation/18-daemonset.md) · [20 · Jobs](../../01-documentation/20-jobs.md) · [21 · CronJobs](../../01-documentation/21-cronjobs.md) · [25 · Edit y patch](../../01-documentation/25-edit-y-patch.md) |

## Por qué este lab es distinto

El lab 04 cubrió casi todo el temario con un sistema real. Quedaban cinco temas que en un solo nodo de Minikube **no se pueden ver bien** (no hay a dónde repartir Pods) o que son tareas de **operación**: respaldos, reportes, agentes y cambios urgentes. Este lab los aplica al **mismo sistema** (poc-credit-evaluation), como si ya estuviera en producción.

Aquí no hay `TODO`: **lee cada YAML de arriba hacia abajo**. Cada línea importante tiene un comentario (`#`) que dice qué hace y por qué. Los cuatro archivos fueron validados contra un clúster real con `--dry-run=server`.

| Parte | Archivo | Tema | La pregunta de negocio |
| --- | --- | --- | --- |
| 1 | [parte1-multinodo-y-affinity.yaml](parte1-multinodo-y-affinity.yaml) | 17 | Si se cae un servidor, ¿sigue atendiendo el banco? |
| 2 | [parte2-daemonset.yaml](parte2-daemonset.yaml) | 18 | ¿Cómo junto los logs de todos los servidores en un solo lugar? |
| 3 | [parte3-job-y-cronjob.yaml](parte3-job-y-cronjob.yaml) | 20 · 21 | ¿Quién saca el reporte y quién respalda la BD cada noche? |
| 4 | [parte4-parche-orquestador.yaml](parte4-parche-orquestador.yaml) | 25 | Cambio urgente por cierre de mes: ¿cómo, y qué riesgo tiene? |

---

## Diagrama · El sistema en 3 nodos

```mermaid
flowchart TB
    subgraph CP["🖥️ multinodo · control plane<br/>taint: control-plane:NoSchedule"]
        L1(["agente-logs"])
    end

    subgraph A["🖥️ multinodo-m02 · zona-a · disco=ssd<br/>taint: dedicado=base-de-datos:NoSchedule"]
        PG(["postgres-0"])
        L2(["agente-logs"])
        PVC[("PVC datos-postgres-0<br/>disco SSD")]
        PG --- PVC
    end

    subgraph B["🖥️ multinodo-m03 · zona-b"]
        O1(["ms-orchestrator #1"])
        O2(["ms-orchestrator #2"])
        R1(["ms-risk-mock #1"])
        R2(["ms-risk-mock #2"])
        L3(["agente-logs"])
        J(["Job / CronJob<br/>(aparecen y terminan)"])
    end

    O1 & O2 -->|"JDBC :5432"| PG
    J -->|"pg_dump / psql :5432"| PG

    classDef ds fill:#fdf2e3,stroke:#c98a2b
    classDef db fill:#e8f0fe,stroke:#4a6fa5
    classDef app fill:#e6f4ea,stroke:#3c8d5a
    class L1,L2,L3 ds
    class PG,PVC db
    class O1,O2,R1,R2,J app
```

**Cómo se leen las reglas en el dibujo:**

| Lo que ves | La regla que lo causa | Dónde está |
| --- | --- | --- |
| `postgres-0` solo en m02 | `nodeAffinity` obligatoria `disco In [ssd]` + `toleration` del taint | Parte 1 |
| Nadie más (salvo el agente) en m02 | El **taint** `NoSchedule` rechaza a quien no lo tolere | Parte 1 + comando |
| Las apps se apiñan en m03 | m02 está reservado y el control plane tiene su propio taint: **solo queda un nodo**. La anti-affinity es *preferred*, así que no puede cumplirse y se ignora | Parte 1 |
| Un `agente-logs` en **cada** nodo, incluido el reservado | DaemonSet + `tolerations: operator: Exists` | Parte 2 |

> **La lección del dibujo:** con 3 nodos, pero uno de control plane y otro dedicado a la BD, la alta disponibilidad de la API es **falsa**: si cae m03, cae toda la API. Las reglas de spread y anti-affinity **no crean nodos**. Para que sirvan necesitas al menos **2 nodos de aplicación en zonas distintas**. Es la pregunta 1.

---

## Parte 1 · Dónde corre cada Pod (tema 17)

Las reglas del YAML dependen de **etiquetas y taints en los nodos**, que se ponen por comando:

```sh
minikube start -p multinodo --nodes=3 --cpus=2 --memory=2048
kubectl label node multinodo-m02 topology.kubernetes.io/zone=zona-a disco=ssd
kubectl label node multinodo-m03 topology.kubernetes.io/zone=zona-b
kubectl taint node multinodo-m02 dedicado=base-de-datos:NoSchedule
# Simular un clúster real: el control plane NO recibe aplicaciones.
# (En Minikube no trae este taint; en kubeadm sí, y en EKS/AKS/GKE el control plane ni siquiera es un nodo tuyo.)
kubectl taint node multinodo node-role.kubernetes.io/control-plane:NoSchedule
```

Las cuatro herramientas, de la más simple a la más potente:

| Herramienta | Mira las etiquetas de… | Para qué | En el YAML |
| --- | --- | --- | --- |
| `nodeSelector` / `nodeAffinity` | **Nodos** | "Quiero ir a un nodo con SSD" | Postgres |
| `podAffinity` | **Otros Pods** | "Ponme cerca del orquestador" (menos latencia) | Mock de riesgo |
| `podAntiAffinity` | **Otros Pods** | "No pongas dos réplicas mías en el mismo nodo" | Orquestador y mock |
| `topologySpreadConstraints` | **Otros Pods** | "Reparte mis réplicas parejo entre zonas" | Orquestador |
| Taint + toleration | **Nodos** (al revés: el nodo rechaza) | "Este nodo es solo para la BD" | Postgres + comando |

**`required` vs `preferred`:** *required* es obligatoria: si no se puede cumplir, el Pod queda `Pending`. *preferred* es una preferencia que se cumple si se puede. Para réplicas de una app, casi siempre conviene *preferred*: es mejor un Pod mal ubicado que un Pod sin crear.

## Parte 2 · Un Pod en cada nodo (tema 18)

`agente-logs` (Fluent Bit) lee `/var/log` de **su** nodo y lo enviaría a un sistema central. Fíjate en tres decisiones del YAML:
1. **No tiene `replicas`:** el número de Pods = el número de nodos.
2. **`tolerations: operator: Exists`:** corre también en el nodo de la BD y en el control plane. Sin esto, perderías los logs justo de esos nodos.
3. **`hostPath` con `readOnly: true`:** el agente necesita ver el disco del nodo, pero no debe poder alterar los logs (auditoría).

## Parte 3 · Tareas que terminan (temas 20 y 21)

| | Job `reporte-evaluaciones` | CronJob `respaldo-postgres` |
| --- | --- | --- |
| Cuándo corre | Una vez, cuando lo creas | Todos los días a las 02:00 de Ecuador |
| Qué hace | `select final_status, count(*) … group by final_status` | `pg_dump` comprimido al PVC `respaldos` y borra los de más de 7 días |
| Si falla | Reintenta 3 veces (`backoffLimit`) y no pasa de 2 min (`activeDeadlineSeconds`) | Reintenta 2 veces; nunca dos respaldos a la vez (`concurrencyPolicy: Forbid`) |
| Limpieza | `ttlSecondsAfterFinished: 600` | Guarda los 3 últimos exitosos y el último fallido |
| Credenciales | El **mismo** Secret del lab 04, como `PGUSER` / `PGPASSWORD` / `PGDATABASE` | Igual |

Para probar el CronJob sin esperar a las 02:00:

```sh
kubectl create job respaldo-manual --from=cronjob/respaldo-postgres -n lab05
kubectl logs -n lab05 job/respaldo-manual
```

## Parte 4 · Un parche de urgencia (tema 25)

```sh
# 1. Ver qué pasaría, sin aplicarlo
kubectl patch deployment ms-orchestrator -n lab04 --patch-file parte4-parche-orquestador.yaml --dry-run=server -o yaml | less

# 2. Las otras formas de hacer lo mismo
kubectl edit deployment ms-orchestrator -n lab04                                  # abre el editor (solo emergencias)
kubectl patch deployment ms-orchestrator -n lab04 -p '{"spec":{"replicas":4}}'    # strategic merge en una línea
kubectl patch cronjob respaldo-postgres -n lab05 --type=merge -p '{"spec":{"suspend":true}}'   # pausar el respaldo

# 3. Detectar el drift: ¿el clúster difiere de Git?
kubectl diff -f ../lab04-proyecto-credit-evaluation/fase2-backends.yaml
```

Lee el final del archivo del parche: ahí se explica por qué un parche que **no se lleva a Git** se pierde en el próximo despliegue.

---

## Preguntas para conversar en clase

1. **Parte 1:** mira el diagrama. ¿Por qué la API sigue sin alta disponibilidad aunque el clúster tiene 3 nodos y reglas de anti-affinity? ¿Cuántos nodos y en qué zonas pedirías para producción?
2. **Parte 1:** si la anti-affinity del orquestador fuera `required` y solo hubiera 1 nodo de aplicaciones, ¿qué pasaría con la réplica 2? ¿Y en un rolling update?
3. **Parte 1:** Postgres tiene `nodeAffinity` **y** una toleration. ¿Qué pasaría si quitas la affinity y dejas solo la toleration? ¿Y al revés?
4. **Parte 2:** el agente pide 64 Mi. ¿Cuánto consume en total en un clúster de 50 nodos? ¿Por qué los recursos de un DaemonSet se revisan con más cuidado que los de un Deployment?
5. **Parte 3:** el respaldo se guarda en un PVC del mismo clúster. ¿Qué escenario lo deja inútil? ¿Dónde lo guardarías en AWS?
6. **Parte 3:** ¿por qué un Job debe ser **idempotente** (que ejecutarlo dos veces dé el mismo resultado)? Pista: Kubernetes garantiza "al menos una vez", no "exactamente una vez".
7. **Parte 4:** el parche subió las réplicas a 4. Mañana alguien hace `kubectl apply -f fase2-backends.yaml`. ¿Qué pasa? ¿Cómo lo evita GitOps?

## En la nube (EKS · AKS · GKE)

| En este lab | En producción en la nube |
| --- | --- |
| Zonas simuladas con `kubectl label node` | Los nodos ya traen `topology.kubernetes.io/zone` real (ej. `us-east-1a`) |
| Nodo dedicado con taint a mano | **Node groups / node pools** dedicados, con taints y labels definidos en Terraform |
| Fluent Bit escribiendo en ningún lado | Fluent Bit → **CloudWatch Logs** / **Azure Monitor** / **Cloud Logging** (en EKS hay un add-on gestionado) |
| `pg_dump` a un PVC | BD gestionada (RDS / Azure Database / Cloud SQL) con respaldos automáticos y *point-in-time recovery*, o `pg_dump` a **S3** con Object Lock |
| `kubectl patch` a mano | GitOps (Argo CD / Flux) y Kustomize overlays por entorno |

← [Plan de laboratorios](../README.md)
