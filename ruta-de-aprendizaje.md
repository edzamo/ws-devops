# 🧭 Ruta de aprendizaje: de contenedor a arquitecto, con analogías de banco

> **Para quién:** quien empieza (junior), quien ya sabe cosas sueltas y quiere unirlas, y quien prepara una entrevista de arquitectura.
>
> **Cómo se lee:** de arriba abajo. Cada **peldaño** es un concepto que se apoya en el anterior y trae cinco cosas: **qué es** en una frase, su **analogía de banco**, la **confusión típica** (errores reales que cometimos aprendiendo), dónde **profundizar** y dónde **practicar** con YAML y comandos.
>
> 🧪 **Documento vivo:** crece con cada fase de los laboratorios. Este es el *hilo conductor*; el detalle vive en cada carpeta y aquí solo se enlaza.

---

## 🏦 La analogía madre

Todo el recorrido usa **un mismo banco**. Si recuerdas el banco, recuerdas la arquitectura.

| Pieza técnica | 🏦 En el banco |
| --- | --- |
| **Imagen** | El manual y el uniforme del cajero: la receta, todavía sin nadie trabajando |
| **Contenedor** | El cajero trabajando, contratado a partir de ese manual |
| **Pod** | La ventanilla: uno o más cajeros que comparten escritorio y destino (si cierra, se van todos) |
| **Nodo** | La sucursal: el edificio donde están las ventanillas |
| **Cluster** | El banco completo, con todas sus sucursales |
| **Control plane** | La gerencia: vigila que haya lo que se ordenó y corrige si falta |
| **Namespace** | Un piso del edificio, con su letrero y su personal |
| **Service** | El letrero "Créditos": el cliente busca el área, no a la persona de la silla 3 |
| **Ingress** | La recepcionista en la puerta: "¿a qué viene?" y lo dirige |
| **ConfigMap** | El tablero de avisos (horarios, tasas): información pública |
| **Secret** | La caja fuerte con las claves |
| **PVC / volumen** | El archivo físico que no se tira aunque cambie el cajero |
| **etcd** | El libro de actas de la gerencia: ahí se anota todo lo ordenado |

```mermaid
flowchart LR
    I[Imagen<br/>manual] -->|se ejecuta| C[Contenedor<br/>cajero]
    C -->|uno o más| P[Pod<br/>ventanilla]
    P -->|corren en| N[Nodo<br/>sucursal]
    N -->|varios forman| K[Cluster<br/>banco]
```

---

## Tramo 1 · Contenedores

### 1 · Imagen y contenedor

- **Qué es:** la **imagen** es un paquete inmutable (app + dependencias + sistema base); el **contenedor** es esa imagen en ejecución, aislada, con **un proceso principal**.
- 🏦 El manual del cajero (imagen) y el cajero trabajando (contenedor). Del mismo manual salen muchos cajeros idénticos.
- ⚠️ **Confusión típica:** "meto varios procesos en un contenedor con Supervisor". No: **un proceso por contenedor**; si necesitas dos, son dos contenedores.
- 📖 [Docker · inicio](01-contenedores/01-docker/01-documentation/01.-init.md) · [Decisiones §2](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 [Dockerfiles](01-contenedores/01-docker/02-dockerfiles/)

### 2 · Construir bien la imagen: multi-stage, JRE, no root, digest

- **Qué es:** se compila en una etapa con herramientas (JDK, Maven) y se copia solo el resultado a una imagen mínima (**JRE** = *Runtime*), con usuario sin privilegios. En producción se fija la versión exacta por **digest** (`@sha256:...`).
- 🏦 El cajero llega a la ventanilla con su credencial y su calculadora, no con la fábrica donde la armaron.
- ⚠️ **Confusión típica:** "multi-stage es para que sea compatible con AWS". No: es para que la imagen sea **más pequeña y con menos superficie de ataque**.
- 📖 [Decisiones §6](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 Las imágenes de `poc-credit-evaluation` (Lab 1 · F0)

### 3 · Dependencias reproducibles: el *lockfile*

- **Qué es:** `package-lock.json` (o equivalente) congela la versión **exacta** y el hash de cada dependencia, incluidas las transitivas.
- 🏦 La lista de proveedores aprobados con número de lote: si un proveedor cambia el producto, lo notas.
- ⚠️ **Confusión típica:** ignorarlo en `.gitignore`. Rompe `npm ci` y abre la puerta a ataques de cadena de suministro. (*lock*, candado; no "log").
- 📖 [Decisiones §6b](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md) (incluye la tabla para entrevista)
- 🧪 Hallazgo real del Lab 1 · F0: `mms-ux` no construye por falta del lockfile

### 4 · Compose: varios contenedores en una máquina

- **Qué es:** un archivo que levanta toda la app (frontend, backends, base) en **una sola máquina**, con orden de arranque (`depends_on`).
- 🏦 Una sucursal pequeña que se abre con una sola llave.
- ⚠️ **Confusión típica:** pensar que Compose escala o se autorrepara como Kubernetes. Es para desarrollo y POC.
- 📖 [Docker Compose](01-contenedores/01-docker/01-documentation/07.-%20docker_compose.md)
- 🧪 [Ejemplos Compose](01-contenedores/01-docker/03-docker-compose/) · Lab 1 · F0 (la app completa con Compose)

---

## Tramo 2 · Kubernetes (Minikube)

### 5 · Pod

- **Qué es:** la unidad mínima de Kubernetes: **uno o más contenedores** que comparten red, almacenamiento y **destino**.
- 🏦 La ventanilla: si cierran la ventanilla, se van todos los que estaban en ella.
- ⚠️ **Confusión típica:** "un pod = un contenedor". Casi siempre, pero puede tener *sidecars* (logs, proxy) e *init containers*.
- 📖 [Pods](02-kubernetes/01-documentation/04-pods.md) · [Decisiones §2](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 [Lab 01 · primer pod](02-kubernetes/02-laboratorios/lab01-primer-pod/)

### 6 · Nodo y cluster

- **Qué es:** el **nodo** es la máquina (física o virtual) donde corren los pods; el **cluster** es el conjunto de nodos más el *control plane*.
- 🏦 La sucursal y el banco. En Minikube tienes **una sola sucursal** (`minikube`) con todas las ventanillas.
- ⚠️ **Confusión típica:** "levanté los nodos de la app". No: levantaste **pods**; el nodo ya existía.
- 💡 **Visto en el lab, la gerencia también son pods:** `kubectl get pods -A` (todos los namespaces) muestra en `kube-system` el *control plane* corriendo como pods: `kube-apiserver` (la puerta), `etcd` (el libro de actas, donde viven los Secrets), `kube-scheduler` (decide en qué nodo va cada pod), `kube-controller-manager` (el bucle de reconciliación que recreó el orquestador) y `coredns` (el DNS de los nombres de Service). En **EKS** esos pods **no los ves**: AWS opera el control plane por ti, y es parte de lo que pagas.
- 🧰 **Comandos para ver qué hay:** `kubectl get ns` (pisos) · `kubectl get pods -n lab04` (un piso) · `kubectl get pods -A` (todo el edificio) · `kubectl get all -n lab04` (pods + Services + Deployments + StatefulSets) · `-o wide` (agrega IP y nodo).
- 📖 [Minikube](02-kubernetes/01-documentation/01-minikube-presentacion-y-cluster-local.md) · [Multinodo y affinity](02-kubernetes/01-documentation/17-cluster-multinodo-y-affinity.md)
- 🧪 `kubectl get nodes` · [Lab 05 · scheduling](02-kubernetes/02-laboratorios/lab05-teoria-scheduling-jobs-y-parches/)

### 7 · Labels y selectores: cómo se encuentran las piezas

- **Qué es:** etiquetas clave-valor (`app: mms-ux`) que permiten a un Service o un Deployment **encontrar** sus pods.
- 🏦 El gafete del cajero dice "Créditos": el letrero del área busca gafetes, no nombres ni sillas.
- ⚠️ **Confusión típica:** pensar que un Service "es dueño" de sus pods. No: los busca por etiqueta; dos Services pueden apuntar a los mismos pods.
- 📖 [Metadata, labels y selectores](02-kubernetes/01-documentation/05-metadata-labels-selectores.md)
- 🧪 [Lab 02 · labels y selectores](02-kubernetes/02-laboratorios/lab02-labels-y-selectores/)

### 8 · Réplicas → alta disponibilidad

- **Qué es:** un **Deployment** mantiene `replicas: N` pods idénticos **atendiendo a la vez**; si uno muere, crea otro.
- 🏦 Dos cajeros atendiendo al mismo tiempo, no uno de reserva en la bodega. Si uno se enferma, el otro ya está atendiendo y gerencia contrata al reemplazo.
- ⚠️ **Confusión típica:** "réplicas = escalabilidad". No: un número **fijo** de réplicas da **disponibilidad**. Escalar es que el número **cambie solo** (peldaño 10).
- 💡 **Visto en el lab, el bucle de reconciliación:** al borrar un pod del orquestador, el controlador compara **lo deseado** (2) con **lo real** (1) y crea uno nuevo, con **otro nombre y otra IP**. Mientras tanto, el Service sigue enviando tráfico al pod que quedó. Kubernetes no "revive" el pod borrado: crea uno nuevo. 🏦 Gerencia revisa la planilla cada pocos segundos: "deben ser 2 cajeros, hay 1, contrata otro".
- 📖 [ReplicaSet](02-kubernetes/01-documentation/08-replicaset.md) · [Deployments](02-kubernetes/01-documentation/11-deployments.md)
- 🧪 [Lab 03 · tu app en un Deployment](02-kubernetes/02-laboratorios/lab03-tu-app-en-un-deployment/) · lab 04: `mms-ux` ×2, `ms-orchestrator` ×2

### 9 · Resiliencia: probes y autorreparación

- **Qué es:** la **resiliencia** es aguantar fallos; la disponibilidad es *una forma* de lograrla. Las **probes** le dicen a Kubernetes si el pod arrancó (*startup*), si puede recibir tráfico (*readiness*) y si sigue vivo (*liveness*).
- 🏦 *Readiness* = "esta ventanilla aún no abre, no mandes clientes". *Liveness* = "el cajero se desmayó, reemplázalo".
- ⚠️ **Confusión típica:** poner la base de datos en *liveness*. Si la base cae, Kubernetes reinicia **todos** los pods sin arreglar nada. Las dependencias van en *readiness*.
- 💡 **Visto en el lab:** Kubernetes **no ordena el arranque** entre pods. El orquestador se reinició 4 veces hasta que Postgres estuvo listo: reintenta hasta converger.
- 📖 [Probes](02-kubernetes/01-documentation/19-probes.md) · [Decisiones §4](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 Lab 1 · F0 (`/q/health/ready` incluye la BD, `/q/health/live` no) · Lab 1 · F1

### 10 · Escalabilidad: más pods y más nodos

- **Qué es:** dos niveles. **HPA** agrega **pods** cuando sube la CPU o la carga. **Cluster Autoscaler / Karpenter** agrega **nodos** cuando los pods ya no caben.
- 🏦 HPA = abrir más ventanillas en la misma sucursal. Karpenter = abrir otra sucursal cuando ya no caben más ventanillas.
- ⚠️ **Confusión típica:** "si estoy saturado, abro otro nodo". Primero se abren **pods**; el nodo nuevo llega solo si no hay espacio. Y requiere `requests` bien puestos.
- 📖 [Requests y limits](02-kubernetes/01-documentation/15-requests-y-limits.md) · [Autoescalado y Fargate](03-aws-eks/01-documentacion/07-autoescalado-y-fargate.md) · [Decisiones §3](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 Lab 1 · F6 (HPA) *(pendiente)*

### 11 · Service y DNS: nombres, no IPs

- **Qué es:** el **Service** da una IP **estable** y un **nombre DNS** (`ms-orchestrator.lab04.svc.cluster.local`) delante de pods cuya IP cambia cada vez que se recrean.
- 🏦 El cliente pregunta por "Créditos", no por "el cajero de la silla 3". El letrero sigue ahí aunque cambien las personas.
- ⚠️ **Confusión típica:** conectar una app a la IP de un pod. Esa IP es **efímera**.
- **Los tipos de Service van uno dentro del otro:** `ClusterIP` (solo dentro del cluster) ⊂ `NodePort` (abre un puerto 30000-32767 en **cada nodo**) ⊂ `LoadBalancer` (además pide a la nube un balanceador que apunta a esos NodePorts). 🏦 Extensión interna ⊂ número directo en cada sucursal ⊂ número 1-800 público que reparte entre sucursales.
- 💡 **Visto en el lab:** al crear `mms-ux-lb`, Kubernetes asignó solo el NodePort `30821` y dejó `EXTERNAL-IP <pending>` hasta que alguien hizo de "nube" (`minikube tunnel`). `kubectl get endpoints mms-ux-lb` mostró las **2 IPs de los pods** de mms-ux: el Service los encontró por la etiqueta.
- 💡 **Visto en el lab, `minikube tunnel` hace de "nube":** pide `sudo` porque agrega una **ruta de red** en tu máquina (`10.96.0.0/12 -> 192.168.67.2`: "para llegar a las IPs de Services, pasa por el nodo de Minikube") y le asigna una `EXTERNAL-IP` al Service (`10.106.146.246`, respondió `200`). Su salida (`Status… no errors`) **no es un error**: es su panel de estado, y debe quedarse abierto; si lo cierras, la IP deja de funcionar. En EKS ese papel lo hace el **AWS Load Balancer Controller**, que crea un NLB real con un DNS público.
- 🔎 **¿Dónde está el balanceador? No es un pod.** `kubectl get pods` no lo muestra, porque un Service es una **regla**, no un proceso. Se ve con `kubectl get svc` y `kubectl get endpointslices`. Lo guarda **etcd**, y lo ejecuta **`kube-proxy`** (un pod en `kube-system`, uno por nodo) escribiendo reglas `iptables` en cada nodo. En el lab se vio la regla real: `-d 10.106.146.246 ... "lab04/mms-ux-lb:http cluster IP"`. 🏦 El letrero "Créditos" no es una persona: es una flecha pintada en el piso, y el conserje (`kube-proxy`) la repinta en cada sucursal cada vez que cambian los cajeros.
- 💡 **Visto en el lab:** al cerrar `minikube tunnel`, el `EXTERNAL-IP` volvió a `<pending>`. Los pods siguieron `Running` y el Ingress siguió funcionando: solo se perdió la **entrada externa**.

```mermaid
flowchart TB
    subgraph VM["Tu VM (hace de 'internet')"]
        B[curl / navegador]
        T["minikube tunnel<br/>(hace de nube: ruta + EXTERNAL-IP)"]
    end
    subgraph K["Cluster Minikube · 1 nodo"]
        subgraph KS["kube-system"]
            KP["kube-proxy<br/>escribe reglas iptables"]
            E[("etcd<br/>guarda los Services")]
        end
        subgraph NS["namespace lab04"]
            ING["Ingress credit-evaluation<br/>(vía ingress-nginx)"]
            LB["Service mms-ux-lb · LoadBalancer<br/>EXTERNAL-IP · NodePort 30821 · ClusterIP"]
            CIP["Service mms-ux · ClusterIP"]
            P1["pod mms-ux #1"]
            P2["pod mms-ux #2"]
        end
    end
    B -->|"http://EXTERNAL-IP"| T --> LB
    B -->|"http://minikube-ip/"| ING --> CIP
    LB -->|"selector app=mms-ux"| P1 & P2
    CIP -->|"selector app=mms-ux"| P1 & P2
    E -.lee.-> KP -.programa.-> LB
```

**Dos puertas, las mismas ventanillas:** el Ingress (por `mms-ux`) y el LoadBalancer (`mms-ux-lb`) llegan a **los mismos 2 pods**, porque ambos Services usan el mismo `selector`. Ningún Service "es dueño" de los pods.

**En EKS cambia una sola caja:** el balanceador deja de ser `minikube tunnel` y pasa a ser un **NLB real fuera del cluster**, dentro de tu VPC, creado por el AWS Load Balancer Controller, con un DNS `xxxx.elb.amazonaws.com` y cobro por hora. El resto del diagrama es idéntico.

- 📖 [Services](02-kubernetes/01-documentation/10-services.md) · [Service LoadBalancer en AWS](03-aws-eks/01-documentacion/03-service-loadbalancer-clasico.md)
- 🧪 lab 04 · Lab 1 · F1 (un segundo Service `LoadBalancer` sobre los mismos pods)

### 12 · Namespace (y NetworkPolicy)

- **Qué es:** un espacio lógico que aísla **nombres y permisos** (`lab04`).
- 🏦 Un piso del edificio con su letrero y su personal. Pero **sin tarjeta de acceso** en la puerta, cualquiera del edificio entra.
- ⚠️ **Confusión típica:** "el namespace aísla la red". No: por defecto un pod de otro namespace **sí** puede hablar con tu base. Esa puerta la cierra la **NetworkPolicy**.
- 📖 [Namespaces](02-kubernetes/01-documentation/09-namespaces.md)
- 🧪 lab 04 · [`extra-seguridad-red.yaml`](02-kubernetes/02-laboratorios/lab04-proyecto-credit-evaluation/extra-seguridad-red.yaml)

### 13 · Ingress: la recepcionista

- **Qué es:** **una sola** entrada HTTP que reparte por ruta (`/v1` → orquestador, `/` → frontend). Funciona con un **Ingress Controller** (en Minikube, un pod NGINX).
- 🏦 La recepcionista: un solo mostrador que dirige a cada cliente a su piso, en vez de una puerta a la calle por cada oficina.
- ⚠️ **Confusión típica:** el Ingress solo es una regla. Sin controller no hace nada; y si el controller recién arranca, su *webhook* puede rechazar el Ingress (nos pasó en el Lab 1 · F1).
- 📖 [Ingress controller](02-kubernetes/01-documentation/23-ingress-controller-nginx.md) · [Ingress rules](02-kubernetes/01-documentation/24-ingress-rules.md)
- 🧪 lab 04 · `fase3-frontend-ingress.yaml`

### 14 · ConfigMap y Secret: configuración vs claves

- **Qué es:** ambos son objetos clave-valor de la API de Kubernetes, guardados en **etcd** (la base de datos interna): `kubectl → API server → etcd`. El **ConfigMap** es para datos **no sensibles** (URLs, *flags*); el **Secret**, para claves.
- 🏦 ConfigMap = el tablero de avisos. Secret = la caja fuerte.
- ⚠️ **Confusiones típicas:**
  - Hablar de un "API secret". El **Secret** es un tipo de objeto, igual que un Pod.
  - Poner contraseñas en un ConfigMap.
  - Creer que **base64 es cifrado**. Es **codificación**: cualquiera la revierte con `base64 -d`, sin llave. En español, **cifrar = encriptar**.
- 📖 [ConfigMaps](02-kubernetes/01-documentation/13-configmaps.md) · [Secrets](02-kubernetes/01-documentation/14-secrets.md) · [Decisiones §5](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md) (tabla codificar / cifrar / hashear)
- 🧪 lab 04: `secret/postgres-credenciales` (creado por comando, con clave aleatoria de `openssl rand`) y `configmap/orquestador-config`

### 15 · Stateless vs stateful: por qué la base es distinta

- **Qué es:** las apps **sin estado** (frontend, orquestador) se replican libremente con un Deployment. La base de datos **tiene estado**: usa **StatefulSet** (nombre fijo `postgres-0`) y **PVC** (disco propio).
- 🏦 Los cajeros son intercambiables; el **libro mayor** no: hay uno solo oficial.
- ⚠️ **Confusión típica 1:** `replicas: 3` en la base. Serían 3 bases distintas con datos desincronizados.
- ⚠️ **Confusión típica 2:** "es StatefulSet porque solo necesita una instancia". No es por el número: un StatefulSet **sí** puede tener varias réplicas (`postgres-0`, `postgres-1`…). Lo elegimos porque da **identidad estable** (mismo nombre siempre), **un disco propio por pod** que lo acompaña si se recrea, y **arranque/parada en orden**. Con un Deployment de 1 réplica, una actualización crea el pod nuevo **antes** de matar el viejo: dos Postgres sobre el mismo disco, y eso es corrupción o un pod atascado. La replicación entre copias la hace **la base de datos** (o un operador), no Kubernetes.
- 🔬 **Precisión (el "anclado en dos instancias"):** con un disco `ReadWriteOnce`, si el pod nuevo cae en **otro nodo** no puede montar el disco y queda atascado (`Multi-Attach error`): la base **se cae** durante la actualización. Si cae en el **mismo nodo**, los dos lo montan y **dos procesos Postgres escriben los mismos archivos**: corrupción. Existe el parche `strategy: Recreate` (primero mata, luego crea), pero sigue sin dar identidad estable ni un disco por réplica: por eso la respuesta correcta es StatefulSet o, en producción, RDS.
- 📖 [StatefulSet](02-kubernetes/01-documentation/16-statefulset.md) · [Volúmenes](02-kubernetes/01-documentation/12-volumenes.md) · [Decisiones §10](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 lab 04 · `fase1-postgres.yaml` (PVC `datos-postgres-0`)

---

## Tramo 3 · Kubernetes en AWS (Floci + Minikube)

### 16 · Identidad: IAM, ARN, root vs usuario vs rol

- **Qué es:** en AWS toda acción la hace **alguien** (usuario, rol) con **permisos** (políticas JSON). El **ARN** es su nombre único.
- 🏦 El gafete con foto y la lista de puertas que abre. *Root* es la llave maestra: no se usa a diario.
- ⚠️ **Confusión típica:** IAM y RBAC son el mismo permiso. No: IAM = AWS, RBAC = Kubernetes; se conectan con Access Entries y Pod Identity.
- 📖 [Preparar entorno AWS](03-aws-eks/01-documentacion/01-preparar-entorno-aws.md) · [Decisiones §1](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 Lab 1 · F0 (perfiles `floci` / `floci-admin`, usuario `admin-eks`)

### 17 · El frontend se ejecuta en el navegador

- **Qué es:** el pod de `mms-ux` (nginx) solo **entrega** los archivos de Angular; el código corre en el **navegador** del cliente y desde ahí llama a la API.
- 🏦 La sucursal entrega el formulario; el cliente lo llena en su casa y lo envía.
- ⚠️ **Confusión típica:** "Angular corre en el pod". De ahí el error de `apiBaseUrl: http://localhost:8080`, que en el navegador de otro usuario apunta a **su** computadora.
- 📖 [Decisiones §8](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 Lab 1 · F0 (hallazgo real)

### 18 · Recorrido de una petición: DNS → ALB → pod

- **Qué es:** Route 53 resuelve el nombre → el **ALB** (fuera del cluster) termina TLS y evalúa reglas → reparte a los pods.
- 🏦 Guardia de la entrada: revisa a cada cliente (SG, WAF, reglas); no es una puerta abierta.
- ⚠️ **Confusión típica:** "el balanceador abre la puerta y todo está permitido". No: es un **proxy** con dos conexiones que decide petición por petición.
- 📖 [Decisiones §9](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md) · [AWS Load Balancer Controller](03-aws-eks/01-documentacion/05-aws-load-balancer-controller.md) · [Glosario por capas](03-aws-eks/01-documentacion/14-glosario-por-capas.md)
- 🧪 Lab 1 · F1 (Service `LoadBalancer`) · F5 (Ingress para ALB) *(pendiente)*

### 19 · La base de datos en producción

- **Qué es:** en la nube se usa una base **gestionada** (RDS / Aurora) con **una primaria que escribe** y una **standby síncrona** en otra zona (Multi-AZ). Hay failover si cae la primaria.
- 🏦 Un libro mayor oficial y una copia notariada al instante en otra ciudad.
- ⚠️ **Confusión típica:** "la réplica de lectura me da alta disponibilidad". No: es asíncrona y sirve para descargar lecturas.
- 📖 [Decisiones §10](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 Lab 2 (declarar RDS con OpenTofu) *(pendiente)*

### 20 · Secretos de verdad: RBAC + KMS + gestor externo

- **Qué es:** tres capas complementarias. **RBAC** decide quién lee. **KMS** cifra etcd en disco (AES-256). **Secrets Manager** guarda y **rota** la clave fuera del cluster.
- 🏦 Quién tiene la llave de la bóveda · bóveda blindada · claves maestras en la central.
- ⚠️ **Confusión típica:** "con KMS ya nadie ve la clave". KMS protege el **disco**; la API entrega el Secret descifrado a quien tenga permiso.
- 🎓 **Detalle de senior:** no solo `get secrets` es peligroso. Quien puede **crear pods** en el namespace también puede leer cualquier Secret de ese namespace: le basta con montarlo en un pod suyo. Por eso RBAC revisa también `create pods`.
- **Ejemplos de cifrado real:** AES-256 (KMS, discos), TLS (en tránsito), RSA/ECDSA (firmas), SOPS o Sealed Secrets (secretos cifrados en Git). Para contraseñas de usuarios se **hashea** (bcrypt, Argon2), no se cifra.
- **Cada nube tiene su baúl:** AWS Secrets Manager · Azure Key Vault · GCP Secret Manager · HashiCorp Vault.
- 📖 [Decisiones §5](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 Lab 1 · F7 (RBAC) *(pendiente)*

---

## Tramo 4 · Infraestructura como código

### 21 · Qué crea cada capa

- **Qué es:** **Terraform / OpenTofu** crea la infraestructura (VPC, EKS, ECR, IAM, RDS). **Helm / Kustomize / GitOps** despliegan la app. El **ALB** lo crea el controller a partir del Ingress.
- 🏦 La constructora levanta el edificio; el gerente acomoda las ventanillas cada día.
- ⚠️ **Confusión típica:** crear pods con Terraform. Ata cada despliegue a un `apply` y desincroniza el *state*.
- 💡 **Visto en el lab:** Floci guarda todo en memoria. Al reiniciar la VM perdimos el usuario `admin-eks` y lo recreamos a mano dos veces. Lo que se repite se vuelve **código**.
- 📖 [Terraform: conceptos y flujo](04-terraform/01-documentacion/01-conceptos-y-flujo.md) · [Decisiones §9](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md)
- 🧪 [Lab 2 · OpenTofu](03-aws-eks/02-laboratorios/lab02-opentofu/README.md) *(pendiente)*

---

## Tramo 5 · DevSecOps

### 22 · Seguridad dentro del pipeline

- **Qué es:** los controles (SAST, SCA, SBOM, DAST, *quality gates*) van **dentro** del pipeline, no al final.
- 🏦 El control de calidad en la línea de producción, no una auditoría al cerrar el año.
- 📖 [05-devsecops-microservicios](05-devsecops-microservicios/) (conceptos clave en el [README principal](README.md#-conceptos-clave-de-devsecops))

---

## 🥊 Para defenderte en una discusión con DevOps / DevSecOps

No necesitas ser DevOps senior para sostener estas posturas: basta con saber **el porqué**. Cada fila es una afirmación que vas a escuchar, tu respuesta en una línea y el argumento de fondo.

| Te dicen… | Tú respondes | Por qué (peldaño) |
| --- | --- | --- |
| "Pongamos la base en un Deployment con 1 réplica, es más simple" | Un StatefulSet o, mejor, RDS | En el *rolling update* el Deployment crea el pod nuevo antes de matar el viejo: o la base se cae (`Multi-Attach`) o dos Postgres escriben el mismo disco. *(15)* |
| "Tenemos 2 réplicas, ya escala" | Eso es disponibilidad, no escalabilidad | Escalar es que el número cambie con la carga: HPA para pods, Karpenter para nodos, y con `requests` bien definidos. *(8, 10)* |
| "Los Secrets ya están protegidos, están en base64" | base64 es codificación, no cifrado | Se revierte sin llave. Hace falta RBAC + cifrado KMS en etcd + gestor externo con rotación. *(14, 20)* |
| "Activamos KMS, nadie puede leer las claves" | KMS protege el disco, no la API | Quien tenga permiso RBAC recibe el Secret descifrado. *(20)* |
| "Al equipo solo le damos `create pods`, no `get secrets`" | Es lo mismo en la práctica | Quien crea pods en el namespace monta cualquier Secret de ese namespace y lo lee. *(20)* |
| "Cada equipo en su namespace, ya están aislados" | Aislados en nombres y permisos, no en red | Sin NetworkPolicy, cualquier pod del cluster llega a tu base. *(12)* |
| "Pongamos la conexión a la base en el *liveness*" | Va en *readiness* | Si la base cae, el *liveness* reinicia todos los pods sin arreglar nada (reinicio en cascada). *(9)* |
| "El `package-lock.json` estorba, que vaya al `.gitignore`" | Se versiona siempre | Sin él no hay `npm ci`, ni build reproducible, ni defensa ante la cadena de suministro (PCI DSS 6.3.2, SLSA). *(3)* |
| "Un Service `LoadBalancer` por microservicio" | Un Ingress / ALB para todos | Cada `LoadBalancer` es un balanceador que se cobra por hora; el Ingress reparte por ruta con uno solo. *(11, 13)* |
| "El ALB ya filtra, detrás todo está permitido" | El ALB es un proxy que decide, no una puerta abierta | Hace falta SG, WAF y reglas, y también controles dentro del cluster (este-oeste). *(18)* |
| "Creemos los pods y el ALB con Terraform" | Terraform para infraestructura, Helm/GitOps para la app | Mezclarlos ata cada despliegue a un `apply` y desincroniza el *state*; el ALB lo crea el controller. *(21)* |
| "La URL de la API está en el frontend, funciona en mi máquina" | El frontend corre en el navegador del cliente | `localhost` apunta a la computadora del usuario. Se usa una URL relativa con ruteo por path. *(17)* |

> 🧠 **Regla para cualquier discusión:** pregunta *"¿qué pasa cuando falla?"* y *"¿quién puede leer esto?"*. Casi todas las decisiones de esta tabla salen de esas dos preguntas.

## 🎓 Qué dominar en cada nivel

| Nivel | Debe poder… | Peldaños |
| --- | --- | --- |
| **Junior** | Construir una imagen, levantar pods y Services, leer `kubectl get/describe/logs` | 1-7, 11 |
| **Semi-senior** | Diseñar réplicas, probes, ConfigMaps/Secrets, Ingress y StatefulSets; diagnosticar reinicios | 8-15 |
| **Senior** | Llevarlo a AWS: IAM, ALB, escalado de pods y nodos, secretos en capas, IaC | 16-21 |
| **Arquitecto** | Justificar cada decisión frente a riesgo, costo y cumplimiento (PCI DSS, supply chain), y separar capas | Todos + las ❓ de [Decisiones](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md) |

## ✅ Autoevaluación (si respondes sin mirar, dominas el tramo)

1. ¿Qué diferencia hay entre un pod y un nodo? *(5-6)*
2. ¿Dos réplicas fijas te dan escalabilidad? *(8, 10)*
3. ¿Por qué no se conecta una app a la IP de un pod? *(11)*
4. ¿El namespace bloquea el tráfico entre equipos? *(12)*
5. ¿base64 es cifrado? ¿Dónde se guarda un Secret? *(14)*
6. ¿Por qué la base no se escala con `replicas: 3`? *(15, 19)*
7. ¿Con KMS activado, quién puede ver la clave? *(20)*

---

## Registro

| Fecha | Qué se agregó |
| --- | --- |
| 2026-12-23 | Creación: 22 peldaños en 5 tramos, a partir de Lab 1 · F0-F1 (repaso de lo hecho en Minikube) |
| 2026-12-23 | Lab 1 · F1: bucle de reconciliación (8), por qué StatefulSet no es "por tener 1 réplica" (15), `create pods` ⇒ leer Secrets (20), tipos de Service anidados y NodePort automático (11) |
| 2026-12-23 | Sección 🥊 *Para defenderte en una discusión con DevOps / DevSecOps* (12 posturas) · precisión del peldaño 15: `Multi-Attach` vs dos Postgres en el mismo disco, `strategy: Recreate` |
| 2026-12-23 | Peldaño 11: qué hace `minikube tunnel` (ruta + EXTERNAL-IP) y su equivalente en EKS |
| 2026-12-23 | Peldaño 6: el control plane visible en `kube-system` (y oculto en EKS) + comandos para listar |
| 2026-12-23 | Peldaño 11: diagrama "dos puertas, las mismas ventanillas" (Ingress + LoadBalancer → mismos pods), el Service como regla (`kube-proxy` + iptables), el túnel cerrado ⇒ `<pending>` |
