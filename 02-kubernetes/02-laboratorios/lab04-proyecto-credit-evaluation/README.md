# Lab 04 · Proyecto: poc-credit-evaluation en Minikube

| Nivel | Duración | Temas que necesitas |
| --- | --- | --- |
| Semi-senior → Senior | 4-6 h, en 5 fases (una sesión por fase está bien) | [10 · Services](../../01-documentation/10-services.md) · [11 · Deployments](../../01-documentation/11-deployments.md) · [12 · Volúmenes](../../01-documentation/12-volumenes.md) · [13 · ConfigMaps](../../01-documentation/13-configmaps.md) · [14 · Secrets](../../01-documentation/14-secrets.md) · [15 · Requests y limits](../../01-documentation/15-requests-y-limits.md) · [16 · StatefulSet](../../01-documentation/16-statefulset.md) · [19 · Probes](../../01-documentation/19-probes.md) · [23](../../01-documentation/23-ingress-controller-nginx.md)-[24 · Ingress](../../01-documentation/24-ingress-rules.md) |

## La historia

El banco ya tiene su sistema de evaluación de crédito empaquetado: tres imágenes en Docker Hub, construidas y escaneadas por el pipeline DevSecOps ([05-devsecops-microservicios](../../../05-devsecops-microservicios/)). Hasta hoy corría con `docker compose` en una sola máquina. Tu trabajo es **llevarlo a Kubernetes como si fuera producción**: con datos que no se pierden, contraseñas fuera de Git, servicios que se curan solos, una sola puerta de entrada y despliegues sin cortar la atención.

Aquí ya no hay ejercicios sueltos: cada pieza nueva aparece **porque el sistema la necesita**.

## El sistema

```text
                        navegador
                            │  http://<minikube ip>/
                     ┌──────▼──────┐
                     │   Ingress   │  "/v1" → API    "/" → frontend
                     └──┬───────┬──┘
              ┌─────────▼─┐   ┌─▼──────────────┐
              │  mms-ux   │   │ ms-orchestrator│ ×2  ── ConfigMap (URLs)
              │ Angular×2 │   │   Quarkus      │     ── Secret (usuario/clave BD)
              └───────────┘   └──┬──────────┬──┘
                       ┌─────────▼──┐  ┌────▼──────┐
                       │ms-risk-mock│  │ postgres-0│ StatefulSet
                       │  Quarkus   │  │           ├── PVC datos-postgres-0 (1 Gi)
                       └────────────┘  └───────────┘
```

> Desde Internet **solo** está abierto el puerto **80** del Ingress. El 8080, el 8081 y el 5432 son **internos**. El detalle está en [ARQUITECTURA.md](ARQUITECTURA.md).

| Componente | Imagen | Puerto | Objetos de Kubernetes |
| --- | --- | --- | --- |
| Base de datos | `postgres:16-alpine` (oficial) | 5432 | Secret, Service headless, StatefulSet + PVC |
| Mock de riesgo | `edzamo13/austro-ms-risk-mock-credit-evaluation` | 8081 | Deployment, Service |
| Orquestador (API) | `edzamo13/austro-ms-orchestrator-credit-evaluation` | 8080 | ConfigMap, Deployment ×2, Service |
| Frontend | `edzamo13/austro-mms-ux-credit-evaluation` | 80 | ConfigMap (nginx), Deployment ×2, Service, Ingress |

### Diagrama 1 · Arquitectura de la solución → [ARQUITECTURA.md](ARQUITECTURA.md)

El diagrama de arquitectura tiene su propio archivo para verlo **a tamaño completo**. Está en dos vistas:

| Vista | Qué responde |
| --- | --- |
| **1 · Red y seguridad** | ¿Por dónde entra el cliente? ¿Qué puertos son públicos y cuáles internos? ¿Quién balancea a quién? ¿Qué caminos bloquean las NetworkPolicy? |
| **2 · Configuración y datos** | ¿Qué ConfigMap, Secret o disco usa cada Pod, y cómo le llega (archivo o variable)? |

También trae la sección **"Seguridad: lo que se hizo y lo que falta"**: la deuda de seguridad para la futura POC de arquitectura segura.

En una línea: **desde Internet solo existe el puerto 80** (Ingress). El 8080, el 8081 y el 5432 son internos, y con [extra-seguridad-red.yaml](extra-seguridad-red.yaml) solo el orquestador llega a la base de datos.

### Diagrama 2 · Una evaluación de crédito, paso a paso (diagrama de secuencia UML)

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente (navegador)
    participant I as Ingress (nginx)
    participant UX as mms-ux (nginx)
    participant O as ms-orchestrator
    participant R as ms-risk-mock
    participant DB as postgres-0

    C->>I: GET /
    I->>UX: ruta "/" → Service mms-ux
    UX-->>C: index.html + .js (sub_filter borra "http://localhost:8080")
    Note over C: Angular ahora llama a "/v1/..." en el MISMO dominio: sin CORS

    C->>I: POST /v1/credit-evaluations {cedula, monto, años, salario}
    I->>O: ruta "/v1" → Service ms-orchestrator (a una de las 2 réplicas READY)
    O->>R: consulta el riesgo (RISK_SERVICE_URL)
    R-->>O: score de riesgo
    O->>DB: INSERT evaluación (DB_URL + usuario y clave del Secret)
    DB-->>O: OK
    O-->>C: {"finalStatus": "APROBADO" | "RECHAZADO"}
```

### Diagrama 3 · Las tres probes de un Quarkus (diagrama de estados)

```mermaid
stateDiagram-v2
    [*] --> Arrancando: el Pod se crea
    Arrancando --> Arrancando: startupProbe falla<br/>(hasta 40 × 3 s = 2 min de gracia)
    Arrancando --> Reiniciado: se agota el plazo
    Arrancando --> Listo: startupProbe OK<br/>(/q/health/started)

    Listo --> NoListo: readinessProbe falla<br/>(ej. la BD se cayó)
    NoListo --> Listo: readinessProbe OK otra vez
    note right of NoListo
        Sigue Running, 0 reinicios,
        pero el Service NO le manda tráfico
    end note

    Listo --> Reiniciado: livenessProbe falla<br/>(el proceso se colgó)
    NoListo --> Reiniciado: livenessProbe falla
    Reiniciado --> Arrancando: Kubernetes reinicia el contenedor
```

| Probe | Pregunta | Si falla | Endpoint de Quarkus |
| --- | --- | --- | --- |
| `startupProbe` | ¿Ya terminó de arrancar? | Espera; solo reinicia si se agota el plazo. Mientras tanto, las otras dos no corren | `/q/health/started` |
| `readinessProbe` | ¿Puede atender clientes **ahora**? | **No reinicia**: lo saca del Service | `/q/health/ready` (incluye la BD) |
| `livenessProbe` | ¿Sigue vivo? | **Reinicia** el contenedor | `/q/health/live` (sin la BD) |

Los **digests** de las tres imágenes están en la tabla "Resultado: imágenes publicadas" de [05-devsecops-microservicios/README.md](../../../05-devsecops-microservicios/README.md). Úsalos así: `imagen@sha256:<digest>`.

## Cómo trabajamos este lab

Son **5 fases**. Al terminar cada una, avisa con **"Fase N terminada"**: revisamos tus manifiestos, conversamos lo que viste y recién pasas a la siguiente. No avances con una fase rota: la siguiente se apoya en ella.

> Regla de oro (más que nunca): si algo falla, **diagnostica primero**: `kubectl get pods`, `describe`, `logs`, `get events --sort-by=.lastTimestamp`. En este lab vas a ver errores de verdad.

---

## Fase 0 · Preparar el terreno

```sh
kubectl config current-context                  # minikube
minikube addons enable ingress                  # el Ingress Controller (fase 3)
kubectl create namespace lab04
```

Descarga las imágenes con tiempo, porque son grandes:

```sh
minikube ssh -- docker pull edzamo13/austro-ms-orchestrator-credit-evaluation@sha256:<digest>
# ...y lo mismo con las otras dos
```

Para borrar lo que ya no usas de los labs anteriores: `kubectl delete namespace lab01 lab02 lab03`.

---

## Fase 1 · La bóveda: PostgreSQL con datos que sobreviven

**Problema de negocio:** en Docker Compose, si borrabas el contenedor de Postgres sin volumen, se perdían todas las evaluaciones de crédito. En un banco eso es inaceptable.

### 1.1 La contraseña, fuera de Git

El Secret **no** va en un YAML, porque el repo es público. Lo creas por comando:

```sh
kubectl create secret generic postgres-credenciales -n lab04 \
  --from-literal=POSTGRES_DB=credit_evaluation_db \
  --from-literal=POSTGRES_USER=austro_user \
  --from-literal=POSTGRES_PASSWORD='<inventa-una-clave>'

kubectl get secret postgres-credenciales -n lab04 -o yaml    # ¿la clave se ve cifrada?
```

> **En un banco** el Secret tampoco se crea a mano: vive en Secrets Manager, Key Vault o Vault y llega al clúster con External Secrets. Lo que aprendes aquí es el **contrato**: el Pod lee un Secret y no le importa de dónde vino.

### 1.2 El StatefulSet

Completa [fase1-postgres.yaml](fase1-postgres.yaml) y aplícalo:

```sh
kubectl apply -f fase1-postgres.yaml --dry-run=server
kubectl apply -f fase1-postgres.yaml
kubectl get statefulset,pods,pvc,pv -n lab04
```

Fíjate en el nombre del Pod (`postgres-0`, no `postgres-7d9f...`) y en el del PVC (`datos-postgres-0`).

### 1.3 Pruébalo: mata la bóveda

```sh
# Crea una tabla y un dato
kubectl exec -it postgres-0 -n lab04 -- sh -c \
  'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "create table prueba(x int); insert into prueba values (42);"'

kubectl delete pod postgres-0 -n lab04
kubectl get pods -n lab04 -w          # ¿cómo se llama el Pod nuevo?

kubectl exec -it postgres-0 -n lab04 -- sh -c \
  'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "select * from prueba; drop table prueba;"'
```

¿Sigue el 42? **Avisa: "Fase 1 terminada".**

---

## Fase 2 · Los backends: Quarkus configurado desde afuera

**Problema de negocio:** la misma imagen tiene que correr en dev, qa y producción. Si las URLs y las claves estuvieran dentro de la imagen, habría que construir una imagen por entorno, y la imagen que se escaneó ya no sería la que llega a producción.

### Lo que el orquestador espera

Extracto de su `application.properties`. La sintaxis `${VARIABLE:valor-por-defecto}` significa "usa esta variable de entorno; si no existe, el valor por defecto":

```properties
quarkus.datasource.username=${DB_USERNAME:austro_user}
quarkus.datasource.password=${DB_PASSWORD:austro_pass}
quarkus.datasource.jdbc.url=${DB_URL:jdbc:postgresql://localhost:5433/credit_evaluation_db}
quarkus.rest-client.risk-service.url=${RISK_SERVICE_URL:http://localhost:8081}
quarkus.flyway.migrate-at-start=true          # crea las tablas al arrancar
```

Los valores por defecto apuntan a `localhost`, que era correcto en tu laptop con Compose. **En Kubernetes, `localhost` es el propio Pod.** Ahí no hay ningún Postgres.

### 2.1 Completa y aplica

Completa [fase2-backends.yaml](fase2-backends.yaml):

```sh
kubectl apply -f fase2-backends.yaml --dry-run=server
kubectl apply -f fase2-backends.yaml
kubectl get pods -n lab04 -w                     # Java tarda unos 10-20 s en estar READY
kubectl logs -n lab04 deploy/ms-orchestrator     # busca "Flyway" y "started in"
```

### 2.2 Prueba la API desde adentro del clúster

Hazte pasar por otra aplicación del banco. La cédula `1111111116` es **de prueba**: cumple el algoritmo módulo 10 que valida la API.

```sh
kubectl run cliente --rm -it --restart=Never --image=curlimages/curl:8.11.1 -n lab04 -- sh -c '
  curl -s -X POST http://ms-orchestrator:8080/v1/credit-evaluations \
    -H "Content-Type: application/json" \
    -d "{\"cedula\":\"1111111116\",\"requestedAmount\":5000,\"years\":3,\"salary\":1200}"; echo
  curl -s http://ms-orchestrator:8080/v1/credit-evaluations; echo'
```

Obtienes un JSON con `finalStatus`. Ese es el camino completo: orquestador → mock de riesgo → Postgres.

### 2.3 Apaga la bóveda: ¿qué hacen las probes?

La `readinessProbe` de Quarkus (`/q/health/ready`) incluye la conexión a la BD; la `livenessProbe` (`/q/health/live`) no. Veamos qué significa eso:

```sh
kubectl scale statefulset/postgres -n lab04 --replicas=0      # "se cae" la BD
kubectl get pods -n lab04 -l app=ms-orchestrator -w           # espera ~30 s y observa READY y RESTARTS
```

En otra terminal:

```sh
kubectl get endpointslices -n lab04 -l kubernetes.io/service-name=ms-orchestrator \
  -o custom-columns=PODS:.endpoints[*].targetRef.name,READY:.endpoints[*].conditions.ready
kubectl describe pod -l app=ms-orchestrator -n lab04 | grep -A3 "Readiness probe failed" | head -5
```

Ahora levanta la BD de nuevo y observa, **sin tocar el orquestador**:

```sh
kubectl scale statefulset/postgres -n lab04 --replicas=1
```

¿Cuántas veces se reinició el orquestador? ¿Volvió a `1/1` solo?

**Avisa: "Fase 2 terminada".**

---

## Fase 3 · La puerta del banco: frontend + Ingress

**Problema de negocio:** los clientes entran por **una sola dirección**. No vamos a publicar cada microservicio con su propio puerto.

### El problema escondido

Al compilarse, la imagen de Angular quedó con la URL de la API fija:

```js
apiBaseUrl: "http://localhost:8080"     // dentro de chunk-*.js
```

Para el navegador del cliente, `localhost` es **su propia computadora**. La llamada fallaría en cualquier entorno que no sea la laptop del desarrollador. Esto se llama **configuración horneada en la imagen**, y es el mismo antipatrón de la fase 2, pero en el frontend.

| Solución | Cómo | Cuándo |
| --- | --- | --- |
| **Parche operativo (este lab)** | Un ConfigMap reemplaza la configuración de nginx y reescribe la URL al vuelo. El Ingress manda `/v1` al orquestador | Cuando no puedes reconstruir la imagen hoy |
| **Arreglo de raíz (la deuda técnica)** | Angular usa rutas relativas (`/v1/...`) o lee un `config.json` que se monta en tiempo de ejecución | Siempre, en el código. Regístralo como deuda |

Que las dos cosas salgan del mismo dominio tiene otra ventaja: **desaparece el problema de CORS**. El orquestador solo acepta `http://localhost:4200` como origen cruzado, pero ahora el navegador ve todo como un mismo sitio.

### 3.1 Completa y aplica

Completa [fase3-frontend-ingress.yaml](fase3-frontend-ingress.yaml):

```sh
kubectl apply -f fase3-frontend-ingress.yaml --dry-run=server
kubectl apply -f fase3-frontend-ingress.yaml
kubectl get ingress -n lab04                    # espera a que tenga ADDRESS
minikube ip
```

### 3.2 Pruébalo como cliente

1. Abre `http://<minikube ip>/` en el navegador y haz una evaluación con la cédula `1111111116`.
2. Comprueba que la URL quedó reescrita:

```sh
IP=$(minikube ip)
curl -s http://$IP/chunk-4KCJQPTY.js | grep -o 'apiBaseUrl:"[^"]*"'   # ¿qué URL quedó?
curl -s http://$IP/v1/credit-evaluations                             # la API por la misma puerta
```

> ¿Cómo se sabe que es `chunk-4KCJQPTY.js`? Angular parte el código en *chunks* y los carga a medida que se necesitan, así que no todos aparecen en el `index.html`. Se encontró buscando dentro de la imagen: `grep -l localhost:8080 /usr/share/nginx/html/*.js`. Hazlo tú con `kubectl exec` en un Pod de `mms-ux`: ¿por qué **ahí** sí aparece `localhost:8080`?

**Avisa: "Fase 3 terminada".**

---

## Fase 4 · Operar: actualizar sin cerrar la sucursal

> **Opcional.** La sección de Minikube se cerró el 2026-12-17 con las fases 1-3. Esta fase y la 5 quedan como práctica extra: el rolling update y el rollback se retoman en EKS.

**Problema de negocio:** el negocio pide "cero caídas al desplegar". Vamos a medirlo, no a suponerlo.

Aquí entra lo que quedó pendiente del lab 03: rolling update y rollback, ahora con una aplicación de verdad.

### 4.1 Mide un despliegue

Abre **dos terminales**.

```sh
# Terminal 1: un cliente que llama a la API 4 veces por segundo, durante 30 s
IP=$(minikube ip)
for i in $(seq 1 120); do curl -s -o /dev/null -m 5 -w '%{http_code}\n' http://$IP/v1/credit-evaluations; sleep 0.25; done | sort | uniq -c
```

```sh
# Terminal 2: mientras tanto, reemplaza todas las réplicas del orquestador
kubectl rollout restart deploy/ms-orchestrator -n lab04
kubectl rollout status deploy/ms-orchestrator -n lab04
```

Al terminar, la terminal 1 cuenta las respuestas por código. ¿Todas `200`? Repítelo 2 o 3 veces. Si aparece algún `502` o `000`, no es mala suerte: **es una carrera**, y la explicación está en la pregunta 6.

### 4.2 Arréglalo con un apagado ordenado

En `fase2-backends.yaml`, donde dice `TODO (fase 4)`, agrega al contenedor del orquestador:

```yaml
          lifecycle:
            preStop:
              sleep:
                seconds: 5        # antes de apagarse, espera a que el Ingress deje de mandarle tráfico
```

Aplica y repite la medición del 4.1.

### 4.3 Un despliegue que sale mal

Simula una versión con la configuración equivocada: una BD que no existe.

```sh
kubectl set env deploy/ms-orchestrator -n lab04 DB_URL=jdbc:postgresql://postgres-viejo:5432/credit_evaluation_db
kubectl rollout status deploy/ms-orchestrator -n lab04 --timeout=60s
kubectl get pods -n lab04 -l app=ms-orchestrator
curl -s -o /dev/null -w '%{http_code}\n' http://$(minikube ip)/v1/credit-evaluations
```

¿En qué estado quedó el Pod nuevo? ¿Cuántos Pods viejos siguen vivos? ¿El cliente recibió errores?

Vuelve atrás:

```sh
kubectl rollout undo deploy/ms-orchestrator -n lab04
kubectl rollout history deploy/ms-orchestrator -n lab04
```

> `set env` es un cambio **imperativo**: tu YAML no se enteró. Aquí está bien porque lo deshiciste, pero en un banco ese cambio habría sido *drift* (tema 25).

**Avisa: "Fase 4 terminada".**

---

## Fase 5 · Simulacro de incidente

> **Opcional** (ver la nota de la fase 4).

No hay nada que preparar. Con todo funcionando, el profesor rompe **algo** en tu namespace, sin decirte qué, y te reporta el síntoma como lo haría un usuario del banco: "la página de créditos no funciona".

Tu trabajo:

1. Encontrar la **causa raíz** usando solo `kubectl` (y el navegador).
2. Contar **en qué orden** buscaste y por qué.
3. Proponer la **corrección** y cómo **evitar** que vuelva a pasar.

Lo que se evalúa es el **método**, no la velocidad.

---

## Preguntas para conversar en clase

1. **Fase 1:** ¿por qué Postgres va en un StatefulSet y no en un Deployment? ¿Qué pasaría si subes `replicas: 3`: tendrías una BD con alta disponibilidad?
2. **Fase 1:** borraste el Pod y los datos sobrevivieron. ¿Y si borras el **namespace**? ¿Y el clúster entero? ¿Qué es lo que **sí** protege los datos de un banco? (pista: tema 12, "Kubernetes no es backup").
3. **Fase 1:** `kubectl get secret -o yaml` mostró la clave en base64. ¿Eso es cifrado? ¿Quién puede leerla?
4. **Fase 2:** las 2 réplicas del orquestador arrancaron a la vez y las dos corren Flyway contra la misma BD. ¿Por qué no se rompió? ¿Te parece buena práctica migrar la BD al arrancar la app en producción?
5. **Fase 2:** en el 2.3 el orquestador quedó `Running` pero `0/1`, y el Service dejó de mandarle tráfico. ¿Por qué eso es **bueno**? ¿Qué habría pasado si la **liveness** también revisara la BD? (pista: las 2 réplicas reiniciándose en bucle, con Java tardando en arrancar cada vez, mientras la BD se recupera).
6. **Fase 4:** explica la carrera del 4.1. Cuando Kubernetes apaga un Pod, ¿quién se entera primero: el contenedor o el Ingress? ¿Por qué el `preStop` la resuelve?
7. **Fase 4:** en el 4.3 la versión rota nunca recibió tráfico. ¿Qué piezas de lo que configuraste lo hicieron posible? ¿Qué habría pasado con `replicas: 1` y sin readiness?
8. **Fase 3:** el ConfigMap de nginx es un parche. Redacta en dos líneas la **deuda técnica** que le abrirías al equipo de frontend.
9. **Pregunta de arquitecto:** para llevar esto a EKS, AKS o GKE, ¿qué cambiarías? Piensa en la BD (¿StatefulSet o servicio gestionado?), el Secret, el Ingress, el disco y el registro de imágenes. Usa el [tema 26](../../01-documentation/26-kubernetes-en-la-nube-eks-aks-gke.md).

---

## En la nube (EKS · AKS · GKE)

| En este lab | En producción en la nube |
| --- | --- |
| Postgres en StatefulSet + PVC de Minikube | Lo usual en banca: **BD gestionada** (RDS / Azure Database for PostgreSQL / Cloud SQL) fuera del clúster, con respaldos y réplicas del proveedor |
| Secret creado con `kubectl` | Secrets Manager / Key Vault / Secret Manager + External Secrets + identidad del Pod |
| Addon `ingress` de Minikube | AWS Load Balancer Controller (ALB) / Application Gateway for Containers / GKE Gateway, con WAF delante |
| Imágenes de Docker Hub | ECR / ACR / Artifact Registry, escaneadas y firmadas |
| PVC `standard` (disco local) | EBS / Azure Disk / Persistent Disk, zonales |

---

## Cierre

Avisa con **"Lab 04 terminado"** y conversamos las preguntas. Luego:

```sh
kubectl delete namespace lab04        # borra también el PVC: los datos se van con él
```

Siguiente: **simular AWS en local** (LocalStack o Floci) para el pipeline del proyecto 05, o los temas opcionales de Kubernetes (Helm/Kustomize, GitOps, HPA, NetworkPolicy).
