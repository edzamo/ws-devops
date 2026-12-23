# 13 · Decisiones de arquitectura: de Kubernetes a AWS con `poc-credit-evaluation`

> 🧪 **Documento vivo.** Se alimenta de las preguntas de revisión de cada fase del [Lab 1](../02-laboratorios/lab01-credit-evaluation/README.md) y del [Lab 2](../02-laboratorios/lab02-opentofu/README.md). Cada sección termina con **preguntas de arquitecto** (respuesta en el desplegable) para autoevaluarte.
>
> **En una frase:** lo que aprendiste en Minikube se copia casi igual a EKS; lo que cambia es **quién eres** (IAM), **por dónde entra el tráfico** (ALB), **dónde viven imágenes, discos y secretos** (ECR, EBS, Secrets Manager).

**¿Un término no te suena?** Ver el [glosario por capas](14-glosario-por-capas.md). **¿Quieres el camino completo, de contenedor a arquitecto?** Ver la [ruta de aprendizaje](../../ruta-de-aprendizaje.md).

**La app de referencia:** Angular (nginx) + `ms-orchestrator` (Quarkus :8080) + `ms-risk-mock` (Quarkus :8081) + PostgreSQL 16. Ver la [arquitectura en Kubernetes](../../02-kubernetes/02-laboratorios/lab04-proyecto-credit-evaluation/arquitectura.md).

---

## 1. Identidad en AWS: ¿quién soy y qué puedo hacer?

Toda petición a AWS responde dos preguntas: **¿quién soy?** (credenciales) y **¿a dónde voy?** (región + endpoint).

### Cómo se lee un ARN

```text
arn : aws : iam :        : 000000000000 : user/admin-eks
 │     │     │      │          │              └─ recurso (tipo/nombre)
 │     │     │      │          └─ Account ID (12 dígitos: la "cuenta" o tenant)
 │     │     │      └─ región (vacía: IAM es global; en ECR sería us-east-1)
 │     │     └─ servicio
 │     └─ partición (aws, aws-cn, aws-us-gov)
 └─ Amazon Resource Name: el "número de cédula" de cualquier cosa en AWS
```

| Concepto | Qué es | Analogía bancaria |
| --- | --- | --- |
| **Cuenta** (Account ID) | Frontera de facturación y de seguridad. Un banco tiene varias: dev, qa, prod, seguridad | Cada sucursal con su bóveda |
| **root** | Dueño de la cuenta; puede todo y no se limita | Llave maestra: a la caja fuerte |
| **Usuario IAM** | Identidad de una persona o sistema, con claves fijas | Empleado con credencial |
| **Rol IAM** | Identidad **sin claves fijas** que se "asume" y entrega credenciales temporales | Gafete de visitante que vence |
| **Política** | Documento JSON: qué acciones, sobre qué recursos | El reglamento de lo que puede firmar cada cargo |
| `sts get-caller-identity` | "¿Quién soy?" | Mirar tu credencial antes de entrar a la bóveda |

### Una política en JSON (mínimo privilegio para que un nodo baje imágenes de ECR)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ecr:GetAuthorizationToken", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": ["ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer", "ecr:BatchCheckLayerAvailability"],
      "Resource": "arn:aws:ecr:us-east-1:111122223333:repository/credit-evaluation/*"
    }
  ]
}
```

`Effect` (permitir/denegar) · `Action` (`servicio:operación`) · `Resource` (ARN, con comodín). Lo que no está permitido está **denegado por defecto**. `AdministratorAccess` (`"Action": "*"`) sirve para aprender, nunca para una carga de trabajo.

### Kubernetes ↔ AWS: dos sistemas de permisos

```mermaid
flowchart LR
    subgraph AWS["AWS IAM (la nube)"]
        U[Usuario / rol IAM] -->|Access Entry| C
        R[Rol IAM del pod] -->|Pod Identity| P
    end
    subgraph K8S["Kubernetes RBAC (el cluster)"]
        C[Grupo / usuario K8s] -->|RoleBinding| ROLE[Role: get/list pods]
        P[ServiceAccount del pod]
    end
    P -->|credenciales temporales| S3[(S3 / Secrets Manager / ECR)]
```

- **Personas → cluster:** IAM dice *quién eres*; RBAC dice *qué puedes hacer dentro*. Se conectan con **Access Entries** (antes: el ConfigMap `aws-auth`).
- **Pods → servicios AWS:** **EKS Pod Identity** (antes: IRSA) da al pod un rol IAM **sin claves dentro del contenedor**.

<details><summary>❓ Preguntas de arquitecto</summary>

1. **Con un perfil `prod` de claves reales, ¿qué ejecutas antes de un `delete` y qué miras?**
   `aws sts get-caller-identity --profile prod` y `aws configure get region --profile prod`. Miras que el `Account` sea el de prod, que el `Arn` sea tu usuario o rol (nunca `:root`) y que la región sea la correcta. Usa `--profile` explícito, `--dry-run` donde exista y, en IaC, lee el `plan` antes del `apply`.
2. **¿Por qué en un banco se prefieren roles a usuarios con claves?** Las claves fijas se filtran (chat, log, repo) y viven hasta que alguien las rota. Los roles entregan credenciales temporales que vencen solas.
3. **Una clave real aparece pegada en un ticket. ¿Qué haces?** Se considera filtrada: `aws iam update-access-key --status Inactive`, se crea una nueva y se revisa CloudTrail por uso indebido.

</details>

Practicado en: [doc 01 §4](01-preparar-entorno-aws.md#4-variante-local-el-mismo-flujo-contra-floci-sin-cuenta) · Lab 1 Fase 0 (perfiles `floci` y `floci-admin`, usuario `admin-eks`).

---

## 2. Contenedores e independencia

**Regla:** un **proceso principal por contenedor**. Kubernetes vigila el **PID 1** del contenedor: si muere, lo reinicia.

| Situación | Supervisor (3 procesos en 1) | Un proceso por contenedor |
| --- | --- | --- |
| Se cae `ms-risk-mock` | Supervisor (PID 1) sigue vivo → Kubernetes **no se entera** | El contenedor muere → Kubernetes lo reinicia |
| Orquestador ×2, mock ×1 | Imposible: escalan juntos | `replicas` por Deployment |
| Desplegar solo el mock | Redespliegas todo | *Rolling update* de ese Deployment |
| Logs | Mezclados | `kubectl logs` por servicio |

### El Pod: varios contenedores, **un solo destino**

Un Pod puede tener varios contenedores que **comparten red (localhost), volúmenes y ciclo de vida**: se programan juntos en el mismo nodo y, si el Pod muere, mueren todos.

```mermaid
flowchart TB
    subgraph POD["Pod ms-orchestrator (mismo nodo, misma IP)"]
        INIT[initContainer<br/>espera a Postgres] -.termina antes.-> APP
        APP[app Quarkus :8080]
        SC[sidecar<br/>proxy mTLS / logs]
        APP <-->|localhost| SC
    end
```

| ¿Juntos en un Pod? | Ejemplo |
| --- | --- |
| ✅ Sí: ayudan al principal y deben vivir y morir con él | Sidecar de *service mesh*, recolector de logs, `initContainer` de migración |
| ❌ No: escalan, fallan o se despliegan por separado | Frontend, orquestador y mock; la base de datos |

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿Por qué no Supervisor?** Oculta las caídas al orquestador (PID 1 sigue vivo) e impide escalar, desplegar y observar cada pieza por separado.
2. **¿Pondrías Postgres en el mismo Pod que el orquestador "para que esté cerca"?** No: escalar el orquestador duplicaría la base de datos, y reiniciar uno reinicia el otro. La cercanía la da el Service (DNS interno), no el Pod.
3. **¿Qué se pierde si muere un Pod con un sidecar?** Todo el Pod: app y sidecar. Por eso la resiliencia se logra con **réplicas** del Pod, no metiendo más contenedores dentro.

</details>

---

## 3. Escalado y eficiencia: por qué Kubernetes

```mermaid
flowchart LR
    LOAD[Más solicitudes<br/>de crédito] --> HPA[HPA: más réplicas<br/>del orquestador]
    HPA -->|Pods Pending| KARP[Karpenter / Cluster Autoscaler:<br/>más nodos EC2]
    HPA -.-> DB[(Postgres)]
    DB -->|cuello de botella| RDS[Réplicas de lectura,<br/>caché, RDS/Aurora]
```

| Capa | Qué escala | En Minikube | En AWS |
| --- | --- | --- | --- |
| Pods | Réplicas por servicio, según CPU/memoria o eventos | HPA + metrics-server | HPA, KEDA |
| Nodos | Máquinas donde caben los Pods | Fijo (1 nodo) | Karpenter, Cluster Autoscaler, Fargate, Auto Mode |
| Datos | Lecturas, conexiones | StatefulSet (1) | RDS/Aurora gestionado |

**Eficiencia:** varias apps comparten nodos (*bin packing*) gracias a `requests`/`limits`. Sin `requests` el *scheduler* no sabe cuánto ocupa cada Pod, y el HPA no puede calcular porcentajes.

<details><summary>❓ Preguntas de arquitecto</summary>

1. **El HPA sube a 10 réplicas pero la latencia no mejora. ¿Dónde miras?** En la dependencia compartida: casi siempre la base de datos (conexiones, bloqueos). Escalar la app no escala la BD.
2. **¿Por qué el orquestador escala y `postgres-0` no?** El orquestador no tiene estado (*stateless*); Postgres sí. Los datos se escalan con réplicas de lectura o un servicio gestionado, no con `replicas: 3`.

</details>

---

## 4. Salud: startup, readiness y liveness

| Probe | Pregunta | Si falla… | Quarkus |
| --- | --- | --- | --- |
| `startupProbe` | ¿Terminó de arrancar? | Espera; las otras dos no se evalúan todavía | `/q/health/started` |
| `readinessProbe` | ¿Puede recibir tráfico **ahora**? | **Lo saca del Service** (sin reiniciar) | `/q/health/ready` |
| `livenessProbe` | ¿Está vivo o colgado? | **Reinicia el contenedor** | `/q/health/live` |

> 🏦 **Regla:** liveness solo mira **su propio proceso**; las dependencias (BD, otros servicios) van en **readiness**. Evidencia del lab 04: con Postgres apagado, el orquestador quedó `0/1 Running` con **0 reinicios**. Evidencia en Compose (Lab 1 · F0): `/q/health/ready` trae `Database connections health check`; `/q/health/live` devuelve `checks: []`.

En Compose, el `healthcheck` + `depends_on: condition: service_healthy` solo ordena el arranque. En Kubernetes las probes siguen actuando durante toda la vida del Pod.

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿Qué pasa si pones el chequeo de la BD en liveness?** Cuando la BD cae, Kubernetes reinicia todos los orquestadores en bucle por un problema que no es suyo: falla en cascada y más carga al volver la BD.
2. **¿Cuál de `/q/health/ready` y `/q/health/live` incluye la BD?** `ready`: si no hay BD, el Pod no debe recibir tráfico, pero tampoco reiniciarse.

</details>

---

## 5. Secretos: de Compose a Secrets Manager

```mermaid
flowchart LR
    C["Compose<br/>DB_PASSWORD en texto plano ❌"] --> K["Kubernetes Secret<br/>(base64 ≠ cifrado)"]
    K --> SM[(AWS Secrets Manager)]
    SM -->|External Secrets Operator<br/>o Secrets Store CSI| KS[Secret en el cluster]
    KS -->|env| POD[ms-orchestrator]
    POD -.permiso por Pod Identity.-> SM
```

| Nivel | Dónde | Cuidado |
| --- | --- | --- |
| Compose | `docker-compose.yml` | En Git: filtrado |
| Kubernetes | `Secret` creado con `kubectl`, nunca en Git | base64 no cifra: activa cifrado en reposo (KMS) y RBAC |
| AWS | Secrets Manager (o SSM Parameter Store) | Rotación centralizada; el Pod lee con su rol, sin claves |

### Dónde vive un Secret de Kubernetes

```text
kubectl ──▶ API server (la puerta de Kubernetes) ──▶ etcd (su base de datos interna)
            "Secret" es un TIPO de objeto,           ahí se guarda junto a Pods,
             como Pod, Service o ConfigMap           Services, ConfigMaps…
```

No existe un "API secret": el Secret es un **objeto** de la API, igual que un ConfigMap. La diferencia está en el trato: el Secret admite cifrado en reposo y RBAC propio; el **ConfigMap es para configuración no sensible** (URLs, *flags*) y nunca debe llevar claves.

### Codificar ≠ cifrar ≠ hashear

En español **cifrar = encriptar** (son sinónimos). base64 **no es ninguno de los dos**: es una *codificación*.

| Operación | ¿Necesita llave? | ¿Se revierte? | Ejemplos | 🏦 Banco |
| --- | --- | --- | --- | --- |
| **Codificar** | No | Sí, **cualquiera** (`base64 -d`) | base64, URL-encoding, hex | Escribir el número de cuenta en letras: parece otro, pero cualquiera lo lee |
| **Cifrar** (simétrico) | Sí, una sola llave | Solo con la llave | **AES-256** (KMS, discos EBS/RDS, etcd) | Sobre con candado; la misma llave abre y cierra |
| **Cifrar** (asimétrico) | Par de llaves pública/privada | Solo con la privada | **RSA**, ECDSA (TLS, firmas, SSH) | Buzón: todos depositan (pública), solo el banco abre (privada) |
| **Hashear** | No | **No**, es de una vía | **bcrypt / Argon2** (contraseñas), SHA-256 (digest de imagen) | La huella dactilar: identifica, pero no reconstruye a la persona |

Comprobación en el lab (con el usuario, nunca con la contraseña):

```bash
kubectl -n lab04 get secret postgres-credenciales -o jsonpath='{.data.POSTGRES_USER}' | base64 -d; echo
# → austro_user   (revertido sin llave)
```

**Otro detalle del lab:** `openssl rand -base64 18` **genera** 18 bytes aleatorios (la clave nueva) y solo los *muestra* en base64 para que sean imprimibles. No "esconde" una clave existente; Kubernetes no genera contraseñas, guarda lo que le envías.

### Las tres capas de protección (complementarias)

| Capa | Riesgo que cubre | En EKS / AWS |
| --- | --- | --- |
| **RBAC** | Quién puede pedir el Secret a la API | Roles de K8s + Access Entries (Lab 1 · F7) |
| **Cifrado en reposo (KMS)** | Que una copia robada del disco de etcd no sirva | *Envelope encryption* de Secrets con una llave KMS |
| **Gestor externo** | Que el secreto no nazca en el cluster ni en Git, y que rote | Secrets Manager + External Secrets Operator + Pod Identity |

⚠️ KMS cifra **en disco**, pero la API entrega el Secret **descifrado** a quien tenga permiso. Sin RBAC, KMS no te salva. 🏦 RBAC = quién tiene la llave de la bóveda · KMS = si se roban la bóveda, solo se llevan metal · Secrets Manager = las claves maestras están en la central y se cambian periódicamente.

**Cada nube tiene su baúl:** AWS Secrets Manager / SSM Parameter Store · Azure Key Vault · GCP Secret Manager · HashiCorp Vault (cualquier nube y on-premise). Para guardar secretos *cifrados en Git* (GitOps): SOPS o Sealed Secrets.

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿Basta con un `Secret` de Kubernetes en un banco?** No: hay que cifrarlo en reposo (KMS), restringirlo con RBAC y, mejor, tomarlo de Secrets Manager para rotarlo y auditarlo en un solo lugar.
2. **¿base64 es cifrado?** No, es codificación: se revierte sin llave. Cifrar exige una llave (AES, RSA).
3. **¿Puedo poner la contraseña de la BD en un ConfigMap?** No: el ConfigMap no tiene cifrado en reposo ni el RBAC específico de los Secrets, y suele imprimirse en logs y `describe`.
4. **Si tengo KMS activado, ¿quien hace `kubectl get secret` ve la clave?** Sí, si RBAC se lo permite: KMS protege el disco, no la API.
5. **¿Solo `get secrets` da acceso a las claves?** No: quien puede `create pods` en el namespace puede montar cualquier Secret de ese namespace en su pod y leerlo. RBAC debe tratar ambos permisos como sensibles.

</details>

---

## 6. Imágenes: multi-stage, JDK vs JRE, no root

| Etapa | Base | Lleva | Viaja a producción |
| --- | --- | --- | --- |
| `builder` | `maven:3.9-eclipse-temurin-21` (**JDK** = construir) | Maven, compilador, código fuente, dependencias | ❌ |
| final | `eclipse-temurin:21-jre-alpine` (**JRE** = *Runtime*, ejecutar) | Solo `quarkus-app/` compilado + usuario `appuser` | ✅ (~234 MB) |

No tiene que ver con la nube: la misma imagen corre en AWS, Azure o la laptop. Gana en **seguridad** (sin compilador ni código: menos CVE en el escaneo de ECR/Trivy) y en **velocidad** (*pull* más rápido cuando escala el HPA o entra un nodo nuevo).

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿Qué no viaja a la imagen final y por qué importa?** JDK, Maven, código y caché: menos superficie de ataque y menos peso.
2. **¿Por qué el `adduser appuser`?** Si alguien compromete la app, no es root dentro del contenedor (mismo principio que no usar root en AWS).

</details>

---

## 6b. Dependencias reproducibles: el *lockfile*

**Hallazgo real (Lab 1 · F0):** `mms-ux` no se construye en un clon nuevo porque el Dockerfile usa `npm ci` y el `.gitignore` del repo excluye `package-lock.json`.

| Archivo | Qué dice | Ejemplo |
| --- | --- | --- |
| **Manifiesto** (`package.json`) | Lo que **aceptas**: rangos | `"@angular/core": "^21.2.19"` = cualquier `21.x.y` ≥ 21.2.19 |
| **Lockfile** (`package-lock.json`) | Lo que **se instaló de verdad**: versión exacta + hash de **todas** las dependencias, también las transitivas | `21.2.19` + `sha512-…` |

| Comando | Sin lockfile | Con lockfile |
| --- | --- | --- |
| `npm install` | Resuelve los rangos **hoy**: dos builds del mismo commit pueden traer versiones distintas | Lo respeta (y puede actualizarlo) |
| `npm ci` | **Falla a propósito** | Instala exactamente lo anotado y verifica hashes: build reproducible |

| Ecosistema | Manifiesto | Lockfile |
| --- | --- | --- |
| Node | `package.json` | `package-lock.json` · `yarn.lock` · `pnpm-lock.yaml` |
| Python | `pyproject.toml` / `requirements.in` | `uv.lock` · `poetry.lock` · `requirements.txt` **generado** con `==` y `--hash` (`pip-compile`) |
| Java (Maven) | `pom.xml` | No tiene lockfile nativo: se fijan versiones exactas en el `pom` (y el BOM de Quarkus) |
| Imágenes | `FROM node:20-alpine` (etiqueta móvil) | `FROM node:20-alpine@sha256:…` (digest) |

```mermaid
flowchart LR
    LF[Lockfile en Git<br/>versiones + hashes] --> B[npm ci en el build]
    B --> IMG[Imagen por digest]
    IMG --> SBOM[SBOM<br/>lista de componentes]
    SBOM --> SCAN[Escaneo de CVE<br/>Trivy / ECR Inspector]
    SCAN --> SIGN[Firma<br/>cosign]
    SIGN --> ECR[(ECR)]
    BOT[Renovate / Dependabot] -.PR que actualiza el lockfile.-> LF
```

> 🏦 Es la **cadena de suministro de software**: lockfile → build reproducible → SBOM → escaneo → firma → registro. Ante un auditor ("¿qué versión de cada librería corre en producción?" o "¿están afectados por la CVE de hoy?"), el lockfile y el SBOM son la respuesta.

### Por qué existe: el problema de los rangos y las dependencias transitivas

Tu `package.json` de Angular declara ~20 librerías; el `package-lock.json` anota **cientos** (las dependencias de tus dependencias). Con `^21.2.19`, si mañana sale `21.2.20`, `npm install` la trae sola. Casi siempre es inofensivo; a veces rompe el build, y a veces es **malicioso**: hubo paquetes populares de npm (por ejemplo `event-stream` en 2018, `ua-parser-js` en 2021, `chalk` y `debug` en 2025) publicados con código malicioso tras robarle la cuenta al mantenedor. Con lockfile, esa versión nueva **no entra** hasta que alguien la revise en un PR.

| Sin lockfile | Con lockfile |
| --- | --- |
| "Funciona en mi máquina" y falla en el pipeline | Laptop, pipeline e imagen instalan lo mismo |
| Una versión maliciosa recién publicada entra en el próximo build | Solo entra por un PR revisable (el diff del lockfile) |
| El escáner (SCA) adivina versiones a partir de rangos | `npm audit`, Snyk, Dependabot, Trivy leen versiones exactas |
| Rollback a un commit viejo puede traer librerías nuevas | El commit viejo reconstruye la imagen vieja |

### ¿Quién lo pide en un ambiente productivo?

| Quién | Qué pide en realidad |
| --- | --- |
| **El propio pipeline** | `npm ci` lo exige; sin él, el build falla (lo que vimos) |
| **Seguridad de aplicaciones (AppSec)** | Escaneo de componentes (SCA) y respuesta rápida a CVE: "¿quién usa la librería X versión Y?" |
| **Auditoría interna/externa** | Trazabilidad: que lo desplegado sea reproducible desde el código fuente versionado |
| **Normativa y marcos** | PCI DSS 4.0 (req. 6.3.2: inventario de componentes de terceros), NIST SSDF (SP 800-218), SLSA, ISO 27001 (gestión de cambios y vulnerabilidades); el regulador bancario local suele heredar estos marcos |
| **Clientes y contratos** | Cada vez más se pide un **SBOM** con cada entrega; se genera a partir del lockfile y de la imagen |

Nadie pide "el archivo" por su nombre: piden **inventario, reproducibilidad y respuesta a vulnerabilidades**, y el lockfile es la base de las tres.

### Por qué a veces aparece en `.gitignore` (y por qué está mal en una app)

- Se copió un `.gitignore` genérico o pensado para **librerías** que se publican en npm (al consumidor no le llega tu lockfile).
- Alguien quiso evitar **conflictos de merge** en el lockfile. La solución correcta es resolverlos regenerándolo con `npm install` sobre la rama actualizada, no ignorarlo.
- En una **aplicación** que se despliega (este caso) se versiona **siempre**.

### Qué hacer (checklist)

1. Quitar `package-lock.json` del `.gitignore`.
2. Generarlo con **la misma versión de Node que el Dockerfile** (`node:20`) y commitearlo.
3. Fijar Node también: `"engines"` en `package.json` y/o `.nvmrc`; en el Dockerfile, imagen base por digest.
4. `npm ci` en el Dockerfile y en CI (nunca `npm install`).
5. En el pipeline: `npm audit --audit-level=high` o Trivy, y generar un SBOM (`syft`).
6. Actualizaciones con **Renovate/Dependabot**: un PR por cambio, con tests y escaneo; revisar el diff del lockfile.
7. Ante un conflicto en el lockfile: nunca borrarlo y regenerarlo a ciegas desde cero (eso actualiza todo de golpe).

### 🎤 Para una entrevista

| Te preguntan | Respuesta corta |
| --- | --- |
| ¿Diferencia entre `package.json` y `package-lock.json`? | El primero declara rangos aceptables; el segundo fija versiones exactas y hashes de todo el árbol |
| ¿`npm install` o `npm ci` en CI? | `npm ci`: reproducible, rápido, falla si el lockfile no coincide |
| ¿Se commitea el lockfile? | En aplicaciones, siempre |
| ¿Cómo te proteges de un paquete comprometido? | Lockfile + revisión de PR de dependencias + SCA + registro interno o proxy (CodeArtifact, Nexus, Artifactory) + SBOM para saber dónde está |
| ¿Qué es un SBOM y para qué sirve? | Inventario de componentes de un software; responde en minutos "¿estamos afectados por esta CVE?" |

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿Por qué `npm ci` y no `npm install` en un Dockerfile?** Porque instala exactamente lo del lockfile y falla si falta o no coincide: el mismo commit da siempre la misma imagen.
2. **¿Ignorar el lockfile en `.gitignore` es correcto?** En una aplicación, no: se versiona. Solo algunas librerías publicadas lo omiten, y ni así es lo habitual hoy.
3. **Si se fijan versiones, ¿cómo se actualiza por seguridad?** Con un bot (Renovate/Dependabot) que abre un PR cambiando el lockfile; el pipeline lo prueba y escanea antes del merge.
4. **¿`requirements.txt` es un lockfile?** Solo si está **generado** con versiones exactas (`==`) y hashes; uno escrito a mano con `>=` es un manifiesto.

</details>

---

## 7. Minikube → EKS: qué se copia igual y qué cambia

| Pieza de la app | En Minikube (lab 04) | En EKS | ¿Cambia el YAML? |
| --- | --- | --- | --- |
| Deployments (orquestador, mock, ux), probes, ConfigMap | Igual | Igual | ✅ Copiar y pegar |
| Imagen | Docker Hub por digest | **ECR** (`<cuenta>.dkr.ecr.<región>.amazonaws.com/...`) | 🟨 Solo el `image:` |
| Entrada | Ingress NGINX (addon) | **ALB** vía AWS Load Balancer Controller (`ingressClassName: alb` + anotaciones), o Gateway API | 🟨 Clase y anotaciones |
| `Service type: LoadBalancer` | `minikube tunnel` | Un **NLB** real por Service (cuesta) | ⚠️ Preferir un solo ALB |
| DNS y TLS | `/etc/hosts`, sin TLS | **Route 53** (External DNS) + **ACM** | 🟨 Anotaciones |
| PVC de Postgres | `standard` (hostPath) | **EBS** (`gp3`, EBS CSI) — o mejor **RDS** fuera del cluster | 🟨 `storageClassName` |
| Secret | `kubectl create secret` | Secrets Manager + External Secrets | 🟨 Nuevo recurso |
| Identidad del Pod | Ninguna | **Pod Identity** (rol IAM) | 🟨 ServiceAccount |
| Acceso de personas | `kubeconfig` de admin | **Access Entries** + RBAC | 🟨 Nuevo |
| Escalado de nodos | No aplica | Karpenter / Auto Mode | 🟨 Nuevo |

> **Conclusión del arquitecto:** el *qué* (Deployments, Services, probes) es portable. El *dónde* (registro, balanceador, disco, secretos, identidad) es propio de cada nube. Por eso conviene parametrizarlo con **Helm/Kustomize** (Lab 1, fases 3-4) y la infraestructura con **OpenTofu** (Lab 2). En AKS cambian los nombres (ACR, Application Gateway, Azure Disk, Key Vault, Workload Identity), no la idea: ver el [tema 26](../../02-kubernetes/01-documentation/26-kubernetes-en-la-nube-eks-aks-gke.md).

---

## 8. El frontend se ejecuta en el navegador, no en el pod

El pod `mms-ux` (nginx) **solo entrega archivos** (`index.html`, `*.js`). El JavaScript de Angular se ejecuta en el **navegador del cliente**. Por eso `apiBaseUrl: "http://localhost:8080"` (grabado en la imagen `1.0.1`) solo funciona cuando navegador y orquestador están en la misma máquina (Compose en la VM).

```mermaid
sequenceDiagram
    actor C as Navegador del cliente
    participant ALB as ALB (Ingress)
    participant UX as Pod mms-ux (nginx)
    participant OR as Pod ms-orchestrator
    C->>ALB: GET https://credito.banco.com/
    ALB->>UX: regla "/"
    UX-->>C: index.html + JS (se ejecuta en el cliente)
    C->>ALB: POST /v1/credit-evaluations (URL relativa)
    ALB->>OR: regla "/v1/*"
    OR-->>C: RECHAZADO / APROBADO
```

| Opción | Cómo | Veredicto |
| --- | --- | --- |
| URL absoluta grabada (`http://localhost:8080`) | En el build de Angular | ❌ Falla fuera de la VM y obliga a una imagen por ambiente |
| **URL relativa** (`""`) + Ingress/ALB por ruta (`/` y `/v1`) | Mismo dominio; el balanceador separa por *path* | ✅ Sin CORS; lo que se hizo en el lab 04 con `sub_filter` |
| `config.json` leído al arrancar, montado por ConfigMap | Configuración en tiempo de ejecución | ✅ *Build once, deploy many* |

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿Por qué `localhost:8080` falla en EKS?** Porque `localhost` es la máquina donde corre el JavaScript: la laptop del cliente, no el cluster.
2. **¿Cómo enruta un ALB el frontend y la API con un solo dominio?** Por ruta: `/v1/*` → Service del orquestador; `/` → Service del frontend. Se declara en un Ingress con `ingressClassName: alb`.
3. **¿Por qué no construir una imagen de frontend por ambiente?** Rompe *build once, deploy many*: lo probado en QA no sería lo que llega a prod. La configuración se inyecta al desplegar.
4. **¿Por qué con URL relativa no hace falta CORS?** El navegador ve el mismo origen (esquema + dominio + puerto) para la página y la API.

</details>

Practicado en: Lab 1 · F0 (Compose: funciona por coincidencia en la VM) · lab 04 (`sub_filter` + Ingress) · Lab 1 · F5 (Ingress para ALB).

---

## 9. Recorrido de una petición: del clic al microservicio

**Modelo mental corregido (Lab 1 · F0):** el pod `mms-ux` no "espeja" la app: nginx **entrega archivos** (como descargar un PDF) y el navegador los **ejecuta**. Cada clic en "Evaluar" es una petición HTTP nueva que hace el navegador con `fetch` (en Angular, `HttpClient`): el mismo protocolo que `curl`, pero con las reglas del navegador (CORS, cookies, mismo origen).

```mermaid
sequenceDiagram
    actor C as Navegador del cliente
    participant DNS as Route 53
    participant ALB as ALB :443<br/>(fuera del cluster, cert ACM)
    participant OR as Pod ms-orchestrator
    participant RK as Pod ms-risk-mock
    participant PG as Postgres / RDS
    C->>DNS: ¿IP de credito.banco.com?
    DNS-->>C: IP del ALB
    C->>ALB: POST /v1/credit-evaluations (fetch, TLS)
    Note over ALB: Termina TLS · regla /v1/* → pods del orquestador
    ALB->>OR: HTTP a la IP del pod (target type: ip)
    OR->>RK: GET http://ms-risk-mock:8081 (DNS interno)
    RK-->>OR: score 2, deudas 1
    OR->>PG: INSERT evaluación
    OR-->>ALB: 200 {"finalStatus":"RECHAZADO"}
    ALB-->>C: JSON → Angular pinta el resultado
```

### Ingress en Minikube vs en EKS

| | Minikube (lab 04) | EKS con AWS Load Balancer Controller |
| --- | --- | --- |
| ¿Quién recibe el tráfico? | Un **pod** NGINX Ingress Controller **dentro** del cluster | Un **ALB** administrado por AWS, **fuera** del cluster (en la VPC) |
| El objeto `Ingress` es… | La configuración que lee ese pod | La configuración que el controller **traduce** a reglas del ALB |
| Destino | Service → pods | **Directo a las IP de los pods** (`target-type: ip`) o a los nodos (`instance`) |
| TLS | Secret con el certificado en el cluster | Certificado de **ACM** en el ALB |

### Norte-sur vs este-oeste

| Tráfico | Entre | ¿Lo ve el cliente? | Se controla con |
| --- | --- | --- | --- |
| **Norte-sur** | Internet ↔ cluster | Sí | ALB, WAF, TLS (ACM), Route 53 |
| **Este-oeste** | Pod ↔ pod | Nunca | Services (DNS interno), NetworkPolicies, mTLS (*service mesh*) |

El navegador solo habla con el ALB. `ms-risk-mock` y Postgres **no se exponen** en el Ingress: solo el orquestador llega a ellos.

### De junior a arquitecto: la misma petición

| Nivel | Sabe explicar |
| --- | --- |
| Junior | El balanceador manda el tráfico a la app y el frontend llama a la API |
| Semi-senior | El JS corre en el navegador; URL relativa; el Ingress enruta `/` y `/v1`; risk-mock y la BD son internos |
| Senior | El ALB está fuera del cluster y envía a las IP de los pods; TLS con ACM; Route 53; tráfico este-oeste por DNS interno y NetworkPolicies; el *readiness* decide qué pods reciben tráfico del ALB |
| Arquitecto | Dónde va la seguridad y el costo: WAF delante del ALB, un ALB compartido (*IngressGroup*) en vez de uno por servicio, TLS interno si la normativa lo pide, qué pasa si cae una zona de disponibilidad |

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿El JavaScript usa `curl` para llamar a la API?** No: usa `fetch`/`XMLHttpRequest` del navegador. Es HTTP igual que `curl`, pero el navegador aplica CORS, cookies y la política de mismo origen.
2. **En EKS con ALB, ¿hay un pod de Ingress por el que pase el tráfico?** No: el ALB es un recurso de AWS fuera del cluster; el Ingress es solo configuración que traduce el AWS Load Balancer Controller.
3. **¿Por qué `ms-risk-mock` no va en el Ingress?** Es tráfico este-oeste: solo lo llama el orquestador. Exponerlo agranda la superficie de ataque sin aportar nada.
4. **Un pod del orquestador falla su readiness. ¿Qué hace el ALB?** Lo saca de su *target group* (deja de enviarle peticiones) hasta que vuelva a estar listo.
5. **¿El ALB "abre la puerta" y deja una conexión directa del cliente al pod?** No. Es un **proxy**: hay **dos conexiones** (cliente ↔ ALB y ALB ↔ pod) y **cada petición** se evalúa por separado contra sus reglas (puerto del *listener*, dominio, ruta) y contra los *security groups* y el WAF. Lo que no coincide con una regla recibe un 404 o un rechazo; no hay un túnel "todo permitido". Analogía: el recepcionista de la sucursal lee cada ticket y te manda a la ventanilla correcta; nunca te deja pasar a los pasillos internos.

</details>

### Qué crea cada capa (para no mezclar Terraform con Kubernetes)

| Capa | Qué | Herramienta habitual |
| --- | --- | --- |
| Infraestructura | VPC, subnets, EKS, node groups, ECR, IAM, RDS, Route 53, ACM | **Terraform/OpenTofu** (Lab 2) |
| Plataforma | AWS Load Balancer Controller, External DNS, metrics-server, Karpenter | Terraform (provider `helm`) o GitOps |
| Aplicación | Deployments, Services, Ingress, ConfigMaps, HPA | **Helm / Kustomize / GitOps** (Lab 1) |
| Creado "solo" | El **ALB** y sus reglas | El AWS Load Balancer Controller, al leer el Ingress |

<details><summary>❓ Pregunta de arquitecto</summary>

**¿Se crean los pods y el ALB con Terraform?** Normalmente no. Terraform crea la infraestructura y la plataforma; la aplicación se despliega con Helm/Kustomize/GitOps, que cambian varias veces al día, y el ALB lo crea el controller a partir del Ingress. Mezclarlos ata cada despliegue de la app a un `terraform apply`, y deja *state* que se desincroniza.

</details>

Practicado en: Lab 1 · F0 (navegador → Compose) · Lab 1 · F5 (Ingress para ALB) · lab 04 (`extra-seguridad-red.yaml`, NetworkPolicies).

---

## 10. La base de datos en producción: de un pod a RDS

En el lab Postgres corre como **StatefulSet** (nombre fijo `postgres-0`, disco propio por PVC). Sirve para una POC; en un banco no.

### Stateless vs stateful

| | Stateless (sin estado) | Stateful (con estado) |
| --- | --- | --- |
| Ejemplos | `mms-ux`, `ms-orchestrator`, `ms-risk-mock` | **PostgreSQL** |
| Objeto K8s | Deployment | StatefulSet + PVC |
| Escalar | `replicas: N`, cualquiera atiende | **No** con `replicas: 3`: serían 3 bases distintas |
| 🏦 Banco | Cajeros: cualquiera atiende a cualquier cliente | El **libro mayor**: hay uno solo oficial |

### Cómo tener varias copias sin dos "verdades": primaria + réplicas

```mermaid
flowchart LR
    APP[ms-orchestrator] -->|escribe y lee| P[(PRIMARIA<br/>zona A)]
    P -->|replicación síncrona| S[(STANDBY<br/>zona B)]
    P -.replicación asíncrona.-> R[(Réplica de lectura<br/>reportes)]
    APP -.solo lecturas.-> R
    S -.failover: se promueve si cae la primaria.-> P
```

- **Una sola instancia escribe** (la primaria), así no hay dos verdades.
- La **standby** recibe cada cambio de forma **síncrona**: la transacción no se confirma hasta estar en las dos zonas, así que no se pierde un depósito (RPO ≈ 0).
- Si la primaria cae: **failover**, la standby pasa a primaria (RTO de 1-2 minutos en RDS Multi-AZ).
- 🏦 Un libro mayor oficial + una copia notariada al instante en otra ciudad. Nadie escribe en la copia salvo que el original se queme.

### Las tres opciones reales

| Opción | Qué es | Cuándo |
| --- | --- | --- |
| **Base gestionada: RDS / Aurora** | AWS opera discos, respaldos, parches y **Multi-AZ** | **El estándar en la nube** |
| **On-premise** | Servidores físicos del banco (Oracle, DB2, SQL Server) con equipo de DBA | *Core* bancario; EKS llega por VPN o Direct Connect |
| **Operador en Kubernetes** (CloudNativePG, Crunchy) | Postgres en pods; el operador gestiona primaria, réplicas y respaldos | Equipos muy maduros en K8s; poco común en banca para datos críticos |

### Cómo se protege (RDS)

- **Red:** subred **privada** de la VPC, sin IP pública.
- **Security Group:** el puerto 5432 solo acepta conexiones desde el SG de los nodos/pods de EKS.
- **Credenciales:** Secrets Manager con **rotación automática**, o **IAM database authentication** (sin contraseña).
- **Cifrado:** disco con KMS (AES-256) y conexión con TLS.

**Qué cambia en la app al migrar:** casi nada. Se elimina el StatefulSet y la URL pasa de `postgres.lab04.svc.cluster.local` a `<id>.us-east-1.rds.amazonaws.com`. Por eso la URL va en un ConfigMap y no en el código. RDS no está entre los servicios reales de Floci: en el Lab 2 se puede **declarar** con OpenTofu para ver el código.

<details><summary>❓ Preguntas de arquitecto</summary>

1. **¿Por qué Postgres es StatefulSet y no Deployment?** No es por "tener una sola réplica" (un StatefulSet puede tener varias): es porque necesita **identidad estable** (`postgres-0`), **un disco propio** que lo acompaña (PVC por `volumeClaimTemplates`) y **orden** al arrancar/parar. Un Deployment trata los pods como intercambiables: en un *rolling update* crea el nuevo antes de matar el viejo, y dos Postgres sobre el mismo disco corrompen datos o se quedan atascados.
2. **¿Cómo tengo alta disponibilidad de la base sin dos verdades?** Primaria única que escribe + standby síncrona en otra zona con failover (RDS Multi-AZ).
3. **¿Réplica de lectura = alta disponibilidad?** No: es asíncrona y sirve para descargar lecturas; la HA la da la standby síncrona.
4. **¿Cómo se aísla la base en AWS?** Subred privada, SG que solo admite al cluster, credenciales rotadas en Secrets Manager o IAM auth, cifrado KMS + TLS.

</details>

Practicado en: lab 04 (`fase1-postgres.yaml`: StatefulSet + PVC `datos-postgres-0`) · Lab 1 · F1 (el orquestador se reinició hasta que la base estuvo lista: K8s no ordena el arranque, reintenta hasta converger).

---

## Registro de este documento

| Fecha | Fase del lab | Qué se agregó |
| --- | --- | --- |
| 2026-12-23 | Lab 1 · F0 | Secciones 1-7 a partir de las preguntas de revisión del checkpoint |
| 2026-12-23 | Lab 1 · F0 | 6b · Lockfile y cadena de suministro (hallazgo: `mms-ux` sin `package-lock.json`); evidencia de §4: `ready` incluye la BD, `live` sin checks |
| 2026-12-23 | Lab 1 · F0 | 8 · El frontend se ejecuta en el navegador (`apiBaseUrl` absoluta vs relativa, ALB por ruta, *build once, deploy many*) |
| 2026-12-23 | Lab 1 · F0 | 9 · Recorrido de una petición (fetch vs curl, Ingress en Minikube vs ALB en EKS, norte-sur vs este-oeste, junior→arquitecto) |
| 2026-12-23 | Lab 1 · F1 | §5 ampliado: dónde vive un Secret (API server → etcd), codificar ≠ cifrar ≠ hashear, capas RBAC + KMS + gestor externo, baúl de cada nube · §10 Base de datos en producción (stateless vs stateful, primaria/standby, RDS Multi-AZ, opciones y protección) |
| 2026-12-23 | Lab 1 · F1 | §5 P5 (`create pods` ⇒ leer Secrets) · §10 P1 reescrita: StatefulSet por identidad, disco y orden, no por número de réplicas |
