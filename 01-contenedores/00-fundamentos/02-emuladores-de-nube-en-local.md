# ☁️ Emuladores de nube en local: AWS, Azure y Google Cloud en un contenedor

> **En una frase:** un emulador es un contenedor que **responde como si fuera la nube** (S3, colas, bases de datos, secretos). Tu código y tus herramientas (`aws`, `az`, Terraform, SDKs) le hablan igual que a la nube real, pero sin cuenta, sin costo y sin internet.
>
> **Analogía:** es el **simulador de vuelo** del piloto. Sirve para practicar, ensayar fallas y repetir maniobras sin riesgo. Pero nadie obtiene la licencia sin volar el avión real.

---

## 🧠 1. Cómo funciona

```text
  Tu app / aws CLI / Terraform / SDK
        │   en vez de  https://s3.us-east-1.amazonaws.com
        │   apuntas a  http://localhost:4566        (--endpoint-url / variable de entorno)
  ┌─────▼──────────────────────────────┐
  │  Emulador (contenedor Docker)       │
  │   imita la API de S3, SQS, ...      │
  └─────────────────────────────────────┘
```

Lo único que cambia es el **endpoint**. Por eso es clave que tu aplicación lo lea de **configuración** (variable de entorno o ConfigMap) y no lo tenga fijo en el código: es el mismo principio del lab 04.

---

## 🟧 2. AWS

| Herramienta | Licencia | Qué es | Cuándo usarla |
|---|---|---|---|
| **LocalStack** | Comercial, con plan gratuito **solo para uso no comercial** | La referencia histórica, con la mayor cobertura de servicios. Puerto 4566 | Empresas que pagan la licencia y necesitan servicios avanzados |
| **Floci** | Open source (MIT) | Nació en marzo de 2026 como alternativa a LocalStack: misma imagen de uso (puerto 4566, mismas variables), sin cuenta | Aprender y hacer pruebas sin cuenta. **Es reciente**: verifica en su repositorio qué servicios cubre |
| **Moto** | Open source (Apache 2.0) | Librería de Python que simula AWS **dentro de los tests**, sin contenedor | Tests unitarios de código Python que usa `boto3` |
| **MinIO** | Open source (AGPL) | Almacenamiento de objetos compatible con la API de S3 | Cuando solo necesitas "un S3" |
| **DynamoDB Local** | Gratuito, de AWS | Emulador oficial de DynamoDB | Desarrollo con DynamoDB |

> **El cambio de LocalStack (2026):** hasta marzo de 2026 existía una edición *Community* gratuita y sin registro. Desde la versión 2026.03.0 hay **una sola imagen** que exige cuenta y **token de autenticación**, con un plan gratuito *Hobby* solo para uso no comercial. La edición Community quedó archivada. Esto empujó la aparición de alternativas como Floci. **Revisa siempre las condiciones vigentes** antes de usarlo en una empresa.

```bash
# Ejemplo con Floci (o LocalStack): un "S3" en tu laptop
docker run -d --name aws-local -p 4566:4566 floci/floci:latest

export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
aws --endpoint-url http://localhost:4566 s3 mb s3://evaluaciones
aws --endpoint-url http://localhost:4566 s3 ls
```

---

## 🟦 3. Azure

Microsoft publica emuladores **oficiales** por servicio:

| Emulador | Qué imita | Nota |
|---|---|---|
| **Azurite** | Azure Storage: Blob, Queue y Table | Open source. Imagen Docker o paquete npm |
| **Cosmos DB emulator (Linux / vNext)** | Azure Cosmos DB | Contenedor Docker. Disponible de forma general (GA) desde junio de 2026, en x64 y ARM64 |
| **Service Bus emulator** | Colas y tópicos de Service Bus | Contenedor Docker, con menos funciones que el servicio real (por ejemplo, un solo namespace) |
| **Event Hubs emulator** | Event Hubs (streaming) | Contenedor Docker. Usa Azurite por debajo |
| **Azure Functions Core Tools** | Ejecuta Azure Functions en local | Herramienta oficial de línea de comandos |

```bash
docker run -d --name azurite -p 10000:10000 -p 10001:10001 -p 10002:10002 \
  mcr.microsoft.com/azure-storage/azurite
```

> El proyecto Floci también publica un emulador para Azure (**floci-az**). Es reciente: evalúalo con el mismo cuidado.

---

## 🟩 4. Google Cloud

Google incluye emuladores **oficiales** en el `gcloud` CLI:

| Emulador | Comando |
|---|---|
| **Pub/Sub** | `gcloud beta emulators pubsub start` |
| **Firestore** | `gcloud emulators firestore start` |
| **Bigtable** | `gcloud beta emulators bigtable start` |
| **Spanner** | `gcloud emulators spanner start` (también hay imagen Docker) |
| **Cloud Storage** | No hay oficial. Se usa **fake-gcs-server** (comunidad, open source) |

```bash
gcloud beta emulators pubsub start --project=demo-local &
$(gcloud beta emulators pubsub env-init)     # exporta PUBSUB_EMULATOR_HOST para los SDKs
```

> Floci también tiene un emulador para GCP, igual de reciente que el de Azure.

---

## 🧪 5. Un truco que une todo: Testcontainers

**Testcontainers** es una librería (Java, Python, Go, .NET, Node) que, desde un test, **levanta el emulador en un contenedor, ejecuta las pruebas y lo destruye al final**. Tiene módulos para LocalStack, Azurite, los emuladores de GCP, PostgreSQL y otros.

Encaja muy bien con Quarkus: sus **Dev Services** usan esta idea para levantar automáticamente un PostgreSQL de prueba cuando ejecutas los tests.

---

## 🧭 6. ¿Cuándo usar un emulador y cuándo la nube real?

| ✅ Úsalo para | ❌ No lo uses para |
|---|---|
| Aprender sin cuenta ni tarjeta de crédito | Validar **IAM, políticas y permisos**: casi ningún emulador los aplica de verdad |
| Tests de integración rápidos en el pipeline | Medir **rendimiento, latencia o costos** |
| Probar Terraform o CloudFormation antes de gastar | Probar **cuotas, límites, multi-región o alta disponibilidad** |
| Desarrollar sin internet | Dar el **"visto bueno" final** de un despliegue |
| Ensayar fallas (borrar un bucket, una cola caída) | Datos reales: el emulador no tiene cifrado ni auditoría de verdad |

**Estrategia recomendada en un banco**, de lo más barato a lo más caro:

```text
 1. Tests unitarios        → Moto / mocks                (segundos, en la laptop)
 2. Tests de integración   → emulador + Testcontainers   (minutos, en el pipeline)
 3. Entorno de pruebas     → cuenta real de sandbox, con presupuesto, alertas y limpieza automática
 4. Producción             → la nube real, con el mismo IaC validado en los pasos anteriores
```

> **Ojo con las licencias:** "gratis para aprender" no siempre es "gratis para una empresa". LocalStack es el ejemplo más claro. Antes de meter un emulador al pipeline corporativo, revisa su licencia y quién lo mantiene.

---

## 🏦 7. En este workspace

- El pipeline del proyecto [05-devsecops-microservicios](../../05-devsecops-microservicios/) tiene pendiente **simular AWS en local** (ECR, S3, Secrets Manager) con Floci o LocalStack. Es el siguiente paso después del lab 04 de Kubernetes.
- Para la comparación entre EKS, AKS y GKE, ver el [tema 26 de Kubernetes](../../02-kubernetes/01-documentation/26-kubernetes-en-la-nube-eks-aks-gke.md).

---

## ✅ Checklist junior → senior

- [ ] **Junior:** levanto un emulador en Docker y le hablo con el CLI cambiando solo el endpoint.
- [ ] **Semi-senior:** uso Testcontainers para que mis tests de integración levanten su propio emulador.
- [ ] **Senior:** defino en qué etapa se usa emulador y en cuál nube real, y reviso licencias y límites (IAM, cuotas) antes de confiar en él.

---

← [01 · Alternativas a Docker](01-alternativas-a-docker.md) · [Índice de contenedores](../README.md)
