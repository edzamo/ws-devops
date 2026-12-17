# 02 · Laboratorios de Kubernetes — de junior a senior

La teoría está en [01-documentation](../01-documentation/). Aquí se **practica**: cada laboratorio es un ejercicio corto que construye sobre el anterior, desde un Pod suelto hasta desplegar `poc-credit-evaluation` completo en Minikube.

---

## Cómo trabajamos (alumno y profesor)

1. **Lee el `README.md` del laboratorio**: la historia, el objetivo, los pasos y los temas de la documentación que necesitas.
2. **Escribe tú los manifiestos.** Cada laboratorio trae plantillas `.yaml` con `TODO` para completar. No hay solución publicada: se aprende escribiendo.
3. **Ejecuta los pasos** en Minikube.
4. **Revisión con el profesor:** avisa cuando termines; se revisan tus manifiestos, se conversan las preguntas del README y recién entonces se abre el siguiente laboratorio.

> Regla de oro: si algo falla, **primero diagnostica** (`kubectl get`, `describe`, `logs`, eventos) antes de preguntar. Diagnosticar es la mitad del aprendizaje.

---

## Plan de laboratorios

Son **5 laboratorios**: tres de fundamentos, un proyecto real que junta casi todo y una lectura guiada con los temas que no caben en un solo nodo. El plan original tenía 8; tras el lab 03 se fusionaron los labs 04-08 en el proyecto. La columna "En la nube" dice qué cambia cuando lo mismo corre en EKS, AKS o GKE.

| Lab | Nivel | Ejercicio | Qué practicas | Temas | En la nube (EKS · AKS · GKE) | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| [01](lab01-primer-pod/) | Junior | **Tu primer Pod** | Imperativo vs. declarativo, `describe`, `logs`, `exec`, `port-forward`, Pod efímero, diagnosticar `ImagePullBackOff` | 01-04, 06 | Igual; solo cambia el contexto de `kubectl` | ✅ |
| [02](lab02-labels-y-selectores/) | Junior | **Labels y selectores** | Varios objetos en un YAML, filtrar, Service que elige por labels, el Pod intruso, label vs. annotation | 05, 10, 22 | Igual; los labels alimentan costos y políticas | ✅ |
| [03](lab03-tu-app-en-un-deployment/) | Junior | **Tu app en un Deployment** | Tu imagen `hello world` cargada en Minikube → Deployment de 3 réplicas: matar Pods (autorreparación), escalar, Service + DNS, rolling update v1 → v2 y rollback | 01-docker, 07-08, 10-11 | La imagen viene de ECR / ACR / Artifact Registry | ✅ (Service con balanceo, rolling update y rollback se practican en el lab 04) |
| [04](lab04-proyecto-credit-evaluation/) | Semi-senior → Senior | **Proyecto: poc-credit-evaluation en Minikube** (5 fases) | Postgres con StatefulSet + PVC + Secret fuera de Git; 2 Quarkus desde Docker Hub por digest con ConfigMap, Secret y probes en `/q/health`; Angular + Ingress (y su URL horneada en la imagen); rolling update medido bajo carga, apagado ordenado y rollback; simulacro de incidente | Todos (10-16, 19, 23-24) | BD gestionada (RDS / Azure Database / Cloud SQL), Secrets Manager / Key Vault / Secret Manager, ALB / Application Gateway / GKE Gateway + WAF | ✅ Fases 1-3 · fases 4-5 opcionales, no realizadas |
| [05](lab05-teoria-scheduling-jobs-y-parches/) | Semi-senior → Senior | **Teoría guiada: scheduling, tareas y parches** (lectura, ejecución opcional) | El mismo sistema en 3 nodos: affinity, anti-affinity, spread, taints; DaemonSet de logs; Job de reporte y CronJob de respaldo; parche de urgencia y drift. YAML completos y comentados, validados con `--dry-run=server` | 17, 18, 20, 21, 25 | Node groups / node pools por zona, Fluent Bit → CloudWatch / Azure Monitor, respaldos en S3, GitOps | 📖 Lectura |

**Para profundizar después (opcionales):** HPA con metrics-server, ResourceQuota, Ingress con TLS, Kustomize.

Leyenda: ⬜ pendiente · 🟡 en curso · ✅ aprobado en revisión · 📖 lectura guiada

---

## Estructura de cada laboratorio

```text
labNN-nombre/
├── README.md   ← enunciado: historia, objetivo, pasos y preguntas para conversar
└── *.yaml      ← plantillas con TODO que completas tú
```

Cada laboratorio usa su propio namespace (`lab01`, `lab02`...) para no mezclar ejercicios. Para empezar de cero: `kubectl delete namespace labNN`.

La carpeta [00-practicas-previas](00-practicas-previas/) guarda los manifiestos que escribiste antes de empezar los laboratorios.
