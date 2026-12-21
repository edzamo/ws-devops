# ☁️ ¿AWS o Azure? Decisión antes de poner una tarjeta

> **En una frase:** el 80 % de lo que enseña el curso (contenedores, Kubernetes, Helm, Terraform, CI/CD, RBAC) **es portable**. Lo que cambia entre nubes son los nombres y la integración. Por eso se puede avanzar sin tarjeta mientras se decide.
>
> **Estado:** borrador del 21-dic-2026. Las fechas y precios de certificaciones cambian: **verifica en la página oficial antes de comprar un examen**.

## 1. Mapa de equivalencias (lo que ya sabes → su nombre en cada nube)

| Concepto | AWS | Azure | Se practica sin pagar con |
|---|---|---|---|
| Kubernetes gestionado | EKS | AKS | Minikube / kind |
| Registro de imágenes | ECR | ACR | Registro local (`registry:2`) |
| Contenedores sin Kubernetes | ECS / Fargate | Container Apps / ACI | Docker Compose |
| Balanceador / entrada | ALB + Load Balancer Controller | Application Gateway / Front Door | Ingress NGINX, Traefik, Kong, APISIX |
| DNS | Route 53 + External DNS | Azure DNS | CoreDNS local |
| Identidad | IAM, IRSA | Entra ID, Workload Identity | Keycloak (conceptual) |
| Almacenamiento de objetos | S3 | Blob Storage | Floci/LocalStack, **Azurite** (oficial) |
| Colas / mensajería | SQS, SNS | Service Bus, Event Hubs | Floci, emuladores oficiales de Azure |
| IaC propio | CloudFormation | Bicep / ARM | (se aprende con la nube real) |
| CI/CD | CodePipeline + CodeBuild | Azure DevOps / GitHub Actions | GitHub Actions, Jenkins local |
| Infra como código **neutral** | Terraform / **OpenTofu** | Terraform / **OpenTofu** | Funciona con ambas |

Ya tienes [mapeo tema por tema](../02-kubernetes/01-documentation/26-kubernetes-en-la-nube-eks-aks-gke.md) de EKS/AKS/GKE.

## 2. Criterios de decisión

| Criterio | AWS | Azure | Pesa más si… |
|---|---|---|---|
| **Uso en el trabajo actual** | Neutral | **Es la nube del trabajo y la más común en banca** | Quieres que lo aprendido se use ya |
| **Curso que sigues** | Sí (EKS, ECR, ECS, Helm, Terraform, CodePipeline) | No lo cubre | Quieres terminar lo empezado |
| **Mercado** | Mayor cuota global | Fuerte en banca/empresa con ecosistema Microsoft | Depende del sector al que apuntes |
| **Emuladores gratis** | Floci, LocalStack (token), Moto, MinIO | Oficiales de Microsoft por servicio (Azurite, Cosmos, Service Bus) | Quieres practicar sin cuenta |
| **Kubernetes en emulador** | Floci corre EKS sobre Docker real (verificar alcance) | No hay emulador de AKS: se usa Minikube | Quieres aprender K8s, no el servicio |
| **Costo de aprender con cuenta real** | Tarjeta obligatoria; riesgo de cargos por recursos olvidados | Crédito inicial; también tarjeta | Vas a hacer labs reales |

**Lectura:** Azure tiene más retorno inmediato; el curso de AWS enseña los mismos conceptos y sirve para entender el otro lado. Son decisiones compatibles: conceptos con el curso de AWS, certificación en Azure.

## 3. Certificaciones (verificar en fuentes oficiales)

| Nivel | AWS | Azure |
|---|---|---|
| Fundamentos | Cloud Practitioner (~100 USD) | AZ-900 (actualizado en ene-2026) |
| Administración | SysOps → renombrado **CloudOps Engineer** (Associate) | AZ-104 (actualización anunciada para abr-2026) |
| Arquitecto | Solutions Architect Associate; Professional pasa a **SAP-C03** (nov-2026) | AZ-305 (actualizado abr-2026) |
| DevOps | DevOps Engineer Professional (~300 USD) | AZ-400 (algunas fuentes indican retiro en feb-2027: **confirmar**) |
| Desarrollo | Developer Associate | AZ-204 (estado discrepante entre fuentes: **confirmar**) |

- Microsoft: las certificaciones asociate/expert se renuevan cada año con una evaluación gratuita; las de fundamentos no caducan.
- AWS: precios por nivel (fundamentos ~100, associate ~150, professional ~300 USD); se actualizan al menos una vez al año.

Fuentes consultadas: [AWS Training and Certification Blog](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/), [AWS políticas de certificación](https://aws.amazon.com/certification/policies/before-testing), [Microsoft Learn: AZ-900](https://learn.microsoft.com/certifications/exams/az-900), [Microsoft Learn: exámenes retirados](https://learn.microsoft.com/certifications/retired-certification-exams), [Microsoft Learn: retiro de credenciales](https://learn.microsoft.com/credentials/support/credential-retirement).

## 4. Decisión (según el roadmap de Software Engineer)

El roadmap ya respondía la pregunta; esta nota solo la aplica:

| Pregunta | Respuesta del roadmap |
|---|---|
| ¿Nube principal? | **Azure**. AWS queda **conceptual**: el curso es un banco de ideas, **sin perseguir su certificación**. |
| ¿Certificación? | **AZ-104** (columna de la ruta); está propuesto cambiarla por la de desarrollador. **Ojo:** las fuentes discrepan sobre el retiro de AZ-204/AZ-400: confirmar en Microsoft Learn antes de decidir. |
| ¿Terminar el curso de AWS? | Sí, como **Frente 1**, cerrando con `poc-credit-evaluation` en Minikube con Helm + un pipeline. |
| ¿Cuenta real y tarjeta? | No hace falta: el despliegue en la nube real va **al final**, en AKS. |

## 5. Ruta resultante

1. **Frente 1 (este curso):** revisar lecciones → Helm, RBAC, Kustomize, Terraform, CI/CD, monitoreo → app en Minikube con Helm + pipeline.
2. **Terraform/OpenTofu** ([03-terraform](../03-terraform/)): está dentro del curso (sección 12); se practica contra emuladores, sin tarjeta.
3. **Al cerrar:** desplegar en **AKS** con límites de presupuesto (alerta, un solo grupo de recursos, destruir al terminar) y escribir el caso en system design.
4. Las secciones de AWS puro (ALB, External DNS, ECS, CodePipeline) se **estudian y documentan**, sin replicarlas.
