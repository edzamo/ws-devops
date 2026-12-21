# Arquitectura de la solución · poc-credit-evaluation en Kubernetes

Diagramas del [lab 04](README.md), vistos como arquitecto de soluciones. El sistema se dibuja en **dos vistas** para que cada una se lea bien:

1. **Red y seguridad:** por dónde entra una petición, qué puertos usa, quién balancea a quién y qué caminos están bloqueados.
2. **Configuración y datos:** qué ConfigMap, Secret o disco usa cada Pod.

> Los diagramas se dibujan a **tamaño real**: si no caben en la pantalla, desplázate hacia la derecha. En VS Code necesitas una extensión de vista previa de Mermaid; GitHub los dibuja solo.

---

## Vista 1 · Red y seguridad: zonas, puertos y quién balancea a quién

Se lee de izquierda a derecha, siguiendo una petición. Hay **tres zonas**:

| Zona | Qué hay | Qué se ve desde Internet |
| --- | --- | --- |
| 🌐 **Pública** | El navegador del cliente | — |
| 🚪 **Entrada** | El Ingress Controller (namespace `ingress-nginx`) | ✅ **Solo el puerto 80: la única puerta** |
| 🔒 **Privada** | Todo el namespace `lab04` | ❌ Nada. Los puertos 8080, 8081 y 5432 **solo existen dentro del clúster** |

**Cómo leer el dibujo:**

| Línea | Significa |
| --- | --- |
| **Verde gruesa, numerada (① ② ③ ④)** | El camino **real** de una evaluación de crédito, en orden. Son los únicos caminos que permiten las NetworkPolicy ([extra-seguridad-red.yaml](extra-seguridad-red.yaml)) |
| Gris fina | El balanceo de un Service hacia sus Pods |
| **Roja entrecortada con ❌** | Un **ataque de ejemplo**, bloqueado. **No** es parte del flujo |

```mermaid
%%{init: {"flowchart": {"useMaxWidth": false, "nodeSpacing": 40, "rankSpacing": 70}}}%%
flowchart LR
    subgraph PUB["🌐 ZONA PÚBLICA · Internet"]
        U(["👤 Cliente<br/>navegador<br/>(aquí corre Angular)"])
    end

    subgraph DMZ["🚪 ZONA DE ENTRADA · ns ingress-nginx"]
        IC(["Ingress Controller<br/>ÚNICO puerto abierto<br/>:80"])
    end

    subgraph NS["🔒 ZONA PRIVADA · namespace lab04 · NetworkPolicy: denegar todo + caminos permitidos"]
        direction LR

        subgraph WEB["Frontend · replicas: 2<br/>solo ENTREGA archivos"]
            direction TB
            SUX["Service mms-ux<br/>ClusterIP<br/>80 ➜ 80"]
            UX1(["Pod mms-ux #1<br/>nginx :80"])
            UX2(["Pod mms-ux #2<br/>nginx :80"])
        end

        subgraph API["API · replicas: 2"]
            direction TB
            SOR["Service ms-orchestrator<br/>ClusterIP<br/>🔒 8080 ➜ 8080"]
            OR1(["Pod orchestrator #1<br/>Quarkus 🔒 :8080"])
            OR2(["Pod orchestrator #2<br/>Quarkus 🔒 :8080"])
        end

        subgraph RISK["Riesgo · replicas: 1"]
            direction TB
            SRK["Service ms-risk-mock<br/>ClusterIP<br/>🔒 8081 ➜ 8081"]
            RK1(["Pod risk-mock<br/>Quarkus 🔒 :8081"])
        end

        subgraph DATA["Datos · StatefulSet · replicas: 1"]
            direction TB
            SPG["Service postgres<br/>headless<br/>🔒 5432"]
            PG0(["Pod postgres-0<br/>🔒 :5432"])
        end

        subgraph ATK["⚠️ EJEMPLO DE ATAQUE · no es parte del flujo"]
            X(["🚫 Pod comprometido<br/>dentro del clúster"])
        end
    end

    U ==>|"HTTP :80<br/>① y ② entran por aquí"| IC
    IC ==>|"① GET /<br/>descarga la página<br/>➜ :80 interno"| SUX
    IC ==>|"② POST /v1<br/>Angular llama a la API<br/>➜ :8080 interno"| SOR
    SUX --> UX1 & UX2
    SOR --> OR1 & OR2
    OR1 & OR2 ==>|"③ HTTP :8081<br/>¿riesgo?"| SRK
    SRK --> RK1
    OR1 & OR2 ==>|"④ JDBC :5432<br/>guarda la evaluación"| SPG
    SPG --> PG0
    X -.-x|"❌ bloqueado"| SOR
    X -.-x|"❌ bloqueado"| SPG

    %% 0-2: entrada · 3-4: balanceo UX · 5-6: balanceo API · 7-8: ③ · 9: balanceo mock · 10-11: ④ · 12: balanceo BD · 13-14: ataque
    linkStyle 0,1,2,7,8,10,11 stroke:#2e7d32,stroke-width:3px
    linkStyle 3,4,5,6,9,12 stroke:#9e9e9e,stroke-width:1px
    linkStyle 13,14 stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4

    classDef pub fill:#fde8e8,stroke:#c0392b
    classDef dmz fill:#fff4d6,stroke:#b7950b
    classDef pod fill:#e6f4ea,stroke:#3c8d5a
    classDef svc fill:#e8f0fe,stroke:#4a6fa5
    classDef bad fill:#fbeaea,stroke:#c0392b,stroke-dasharray: 4 3
    class U pub
    class IC dmz
    class UX1,UX2,OR1,OR2,RK1,PG0 pod
    class SUX,SOR,SRK,SPG svc
    class X bad
```

**Una evaluación de crédito, en orden:**

1. **① El navegador pide la página** (`GET /`). El Ingress la manda al frontend, y nginx **entrega los archivos** de Angular: HTML y JS. Ahí termina el trabajo del frontend.
2. **② Angular, ya dentro del navegador del cliente, llama a la API** (`POST /v1/credit-evaluations`). Vuelve a entrar **por el puerto 80** y el Ingress, por la ruta `/v1`, la manda al orquestador en el **8080 interno**.
3. **③ El orquestador consulta el riesgo** al mock por el 8081.
4. **④ El orquestador guarda la evaluación** en Postgres por el 5432 y le responde al navegador.

> **Ojo, es un error común:** los Pods `mms-ux` **no** llaman al orquestador. nginx solo sirve archivos. Quien llama a la API es **Angular ejecutándose en el navegador del cliente**, y por eso esa llamada también tiene que pasar por la única puerta, el puerto 80. (En una arquitectura con **BFF**, *Backend for Frontend*, sí sería el servidor del frontend quien llama al backend; no es este caso.)

| Tramo | Quién llama | A quién | Puerto | ¿Visible desde Internet? | Lo resuelve | Lo permite (NetworkPolicy) | Balanceo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Navegador | Ingress Controller | 80 | ✅ **Sí: la única puerta** | Addon `ingress` (en la nube: un balanceador) | — | — |
| 2 | Ingress Controller | Frontend | 80 | ❌ Interno | Regla `/` del Ingress → Service `mms-ux` | `mms-ux-desde-ingress` | Entre **2** Pods |
| 3 | Ingress Controller | API | 8080 | ❌ Interno | Regla `/v1` del Ingress → Service `ms-orchestrator` | `ms-orchestrator` | Entre **2** Pods, solo los READY |
| 4 | Orquestador | Mock de riesgo | 8081 | ❌ Interno | Service `ms-risk-mock` | `ms-orchestrator` + `ms-risk-mock-desde-orquestador` | **1** Pod: punto único de falla |
| 5 | Orquestador | Postgres | 5432 | ❌ Interno | Service headless `postgres` | `ms-orchestrator` + `postgres-solo-orquestador` | Sin balanceo: **1** sola BD |

- **Desde Internet solo existe el puerto 80.** Comprobado: `http://<minikube ip>:8080` no responde, y los cuatro Services son `ClusterIP`.
- **Ojo, la trampa:** que el 8080 sea interno **no** significa que la API sea privada. El navegador llega a ella **por el 80**, con la ruta `/v1`, porque Angular corre en el navegador y necesita llamarla. Eso se protege con **autenticación** y un **API Gateway**, no con la red (ver la sección de seguridad, al final).
- **El Ingress (la regla) no aparece como caja:** es un papel que el Ingress Controller lee. Sus dos reglas son las flechas `ruta /` y `ruta /v1`.
- **Detalle fino:** el Ingress Controller usa el Service para **descubrir** las IPs de los Pods y luego les envía el tráfico **directo**. Por eso las NetworkPolicy permiten tráfico desde los **Pods** del Ingress Controller.
- **Puntos únicos de falla:** el mock de riesgo (1 réplica), Postgres (1 réplica) y el **único nodo**. En producción: 2+ réplicas, BD gestionada con réplica en otra zona y nodos en 3 zonas (ver [lab 05](../lab05-teoria-scheduling-jobs-y-parches/), parte 1).

---

## Vista 2 · Configuración y datos: qué lee cada Pod

Ningún Pod trae su configuración dentro de la imagen: **todo llega desde afuera** al arrancar. Por eso la misma imagen sirve para dev, qa y producción.

```mermaid
%%{init: {"flowchart": {"useMaxWidth": false, "nodeSpacing": 40, "rankSpacing": 90}}}%%
flowchart LR
    subgraph CFG["Lo que se configura (fuera de la imagen)"]
        direction TB
        CMUX[/"ConfigMap ux-nginx<br/>clave: default.conf"/]
        CMOR[/"ConfigMap orquestador-config<br/>DB_URL · RISK_SERVICE_URL"/]
        SEC[/"Secret postgres-credenciales<br/>POSTGRES_DB · POSTGRES_USER · POSTGRES_PASSWORD<br/>creado por comando, nunca en Git"/]
    end

    subgraph RUN["Lo que corre"]
        direction TB
        UX(["Pods mms-ux ×2"])
        OR(["Pods ms-orchestrator ×2"])
        RK(["Pod ms-risk-mock ×1<br/>sin ConfigMap: solo QUARKUS_HTTP_PORT=8081<br/>fijo en el YAML"])
        PG(["Pod postgres-0"])
    end

    subgraph DISK["Lo que se guarda"]
        PVC[("PVC datos-postgres-0<br/>1 Gi · ReadWriteOnce<br/>sobrevive si el Pod muere")]
    end

    CMUX -->|"montado como ARCHIVO en<br/>/etc/nginx/conf.d/default.conf"| UX
    CMOR -->|"envFrom: todas sus claves<br/>como variables de entorno"| OR
    SEC -->|"secretKeyRef: POSTGRES_USER ➜ DB_USERNAME<br/>POSTGRES_PASSWORD ➜ DB_PASSWORD"| OR
    SEC -->|"envFrom: las 3 claves"| PG
    PG ---|"montado en<br/>/var/lib/postgresql/data"| PVC

    classDef pod fill:#e6f4ea,stroke:#3c8d5a
    classDef cfg fill:#fdf2e3,stroke:#c98a2b
    classDef disk fill:#e8f0fe,stroke:#4a6fa5
    class UX,OR,RK,PG pod
    class CMUX,CMOR,SEC cfg
    class PVC disk
```

| Objeto | Lo usa | Cómo entra al Pod | Si lo cambias… |
| --- | --- | --- | --- |
| ConfigMap `ux-nginx` | Frontend | Como **archivo** (volumen) | El archivo se actualiza solo, pero nginx debe recargarse: `kubectl rollout restart` |
| ConfigMap `orquestador-config` | Orquestador | Como **variables de entorno** (`envFrom`) | Las variables solo se leen al arrancar: hace falta `rollout restart` |
| Secret `postgres-credenciales` | Orquestador y Postgres | Como **variables de entorno** | Igual que arriba. Y Postgres **solo** usa la clave la primera vez que crea la BD |
| PVC `datos-postgres-0` | Postgres | Como **disco** montado | Los datos sobreviven al Pod, pero **no** al borrado del namespace: Kubernetes no es backup |

---

## Seguridad: lo que se hizo y lo que falta

Este lab es una POC, pero la seguridad se piensa desde el principio. Lo que se aplicó es lo básico que **no** requiere tocar el código.

### ✅ Lo que se hizo

| Control | Cómo | Comprobado |
| --- | --- | --- |
| Una sola puerta hacia afuera | Services `ClusterIP` + un Ingress | `:8080` directo al nodo no responde |
| Contraseña fuera de Git | Secret creado por comando | El repo no tiene ninguna clave |
| Imágenes inmutables | Por digest (`@sha256:...`) | Lo que se escaneó es lo que corre |
| **Red privada dentro del clúster** | [extra-seguridad-red.yaml](extra-seguridad-red.yaml): denegar todo + 5 caminos permitidos | Un Pod intruso ya **no** llega a Postgres ni al backend; la aplicación sigue funcionando y las probes también (0 reinicios) |

> **Requisito de las NetworkPolicy:** un plugin de red que las aplique. El Minikube por defecto las **ignora en silencio**. Para probarlas: `minikube start -p seguro --cni=calico`, desplegar las fases 1-3 y luego `kubectl apply -f extra-seguridad-red.yaml`.

### ⏳ Deuda de seguridad (para la POC de arquitectura segura)

| # | Hallazgo | Riesgo | Cómo se resuelve |
| --- | --- | --- | --- |
| 1 | **La API no pide autenticación** | Cualquiera en Internet puede llamar a `/v1` por el puerto 80 | OAuth2 / OIDC con tokens JWT (Keycloak, Cognito, Entra ID) |
| 2 | **`GET /v1/credit-evaluations` devuelve TODAS las evaluaciones, con cédulas** | Fuga de datos personales. No se puede cerrar en el Ingress: el frontend lo usa para el historial | Cambiar el código: que cada usuario vea solo lo suyo, paginado, y con autenticación |
| 3 | Sin límite de peticiones ni filtro de ataques | Abuso, fuerza bruta, inyecciones | **API Gateway** + **WAF** delante del Ingress (en AWS: API Gateway / ALB + AWS WAF) |
| 4 | Tráfico en HTTP, sin cifrar | Se puede leer en el camino | TLS en el Ingress (cert-manager) o en el balanceador de la nube (ACM) |
| 5 | Imagen de Angular compilada con `production: false` | Build de desarrollo en producción | Compilar con la configuración de producción |
| 6 | nginx del frontend corre como root (hallazgo de Semgrep) | Mayor impacto si alguien escapa del contenedor | Imagen `nginx-unprivileged` + `securityContext.runAsNonRoot` |

Con esta deuda se arma la **POC de arquitectura segura**: API Gateway → Ingress → servicios con JWT, TLS de punta a punta y WAF, primero en local y luego en AWS.

← [Lab 04](README.md)
