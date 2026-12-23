# AWS DevOps Workspace

Notas, laboratorios y ejemplos para aprender DevOps **de junior a arquitecto**: contenedores, Kubernetes, Kubernetes en AWS, infraestructura como código y DevSecOps. Todo se practica en local (Docker, Minikube y un emulador de AWS), sin cuenta en la nube, con una aplicación propia de evaluación de crédito.

## Índice

1. 🧭 [**Ruta de aprendizaje**](ruta-de-aprendizaje.md): si quieres aprender con ejercicios, empieza aquí. Son 22 peldaños, de contenedor a arquitecto, cada uno con su analogía de banco, la confusión típica y dónde practicar con YAML.
2. 📁 [Contenido por carpeta](#contenido-por-carpeta)
3. 📚 [Conceptos clave de DevSecOps](#-conceptos-clave-de-devsecops)

## Contenido por carpeta

| Carpeta | Tema | Estado |
|---|---|---|
| [01-contenedores](01-contenedores/) | [Docker](01-contenedores/01-docker/) (Dockerfiles, volúmenes, redes, Compose) · [Podman](01-contenedores/02-podman/) (sin demonio, rootless, Pods) · alternativas y emuladores de nube | En curso |
| [02-kubernetes](02-kubernetes/) | Minikube, Pods, Deployments, Services, almacenamiento, ConfigMaps/Secrets, probes, affinity, Ingress, EKS/AKS/GKE (26 temas + resumen para arquitectos) | ✅ Cerrado con Minikube (labs 01-05) · siguiente: Kubernetes en AWS |
| [03-aws-eks](03-aws-eks/) | **Kubernetes y Docker en AWS**: 15 documentos (EKS, ECR, ALB, ECS/Fargate, Helm, RBAC, Kustomize, CI/CD) y 2 laboratorios con la app propia en la VM (Floci + Minikube) | 🟨 Documentación lista · labs pendientes |
| [04-terraform](04-terraform/) | Terraform y OpenTofu: infraestructura como código, 3 documentos (conceptos, OpenTofu vs Terraform, multinube AWS/Azure/GCP) y práctica contra Floci y Minikube con el Lab 2 de `03-aws-eks` | 🟨 Teoría lista · falta el Lab 2 |
| [05-devsecops-microservicios](05-devsecops-microservicios/) | **DevSecOps**: pipeline CI/CD con seguridad integrada (GitHub Actions, Jenkins, Azure DevOps, AWS) sobre `poc-credit-evaluation` (Angular + 2 Quarkus), imágenes en Docker Hub | ✅ Cerrado · siguiente: [laboratorios de `03-aws-eks`](03-aws-eks/02-laboratorios/README.md) (simulación local de AWS) |

## 📚 Conceptos clave de DevSecOps

Material de estudio dentro de [05-devsecops-microservicios](05-devsecops-microservicios/):

| Concepto | En una frase | Documento |
|---|---|---|
| **Pipeline CI/CD** | Línea de producción del software: del repositorio a producción sin pasos manuales | [Arquitectura](05-devsecops-microservicios/devsecops-pipeline/docs/01-ARQUITECTURA.md) |
| **DevSecOps** | Los controles de seguridad van dentro del pipeline, no al final (*shift left*) | [DevSecOps](05-devsecops-microservicios/devsecops-pipeline/docs/05-DEVSECOPS-APRENDIZAJE.md) |
| **SAST** | Analiza el código fuente sin ejecutarlo (Semgrep, SonarQube, Checkmarx) | [DevSecOps § 2.2](05-devsecops-microservicios/devsecops-pipeline/docs/05-DEVSECOPS-APRENDIZAJE.md#22-sast--static-application-security-testing--etapa-6) |
| **SCA** | Busca vulnerabilidades conocidas (CVE) en librerías de terceros (Trivy, Dependency-Check, Snyk) | [DevSecOps § 2.3](05-devsecops-microservicios/devsecops-pipeline/docs/05-DEVSECOPS-APRENDIZAJE.md#23-sca--software-composition-analysis--etapa-6) |
| **DAST** | Ataca la aplicación mientras corre, desde afuera (OWASP ZAP, Burp Suite) | [DevSecOps § 2.8](05-devsecops-microservicios/devsecops-pipeline/docs/05-DEVSECOPS-APRENDIZAJE.md#28-dast--dynamic-application-security-testing--etapa-10) |
| **SBOM** | Inventario de todo lo que contiene una imagen | [DevSecOps § 2.6](05-devsecops-microservicios/devsecops-pipeline/docs/05-DEVSECOPS-APRENDIZAJE.md#26-sbom--software-bill-of-materials--etapa-8) |
| **Quality gate** | Umbrales de calidad que el código debe cumplir para avanzar | [Etapas](05-devsecops-microservicios/devsecops-pipeline/docs/02-ETAPAS.md) |
| **Plantilla de pipeline** | Un pipeline central y versionado que todos los proyectos reutilizan | [Plantillas](05-devsecops-microservicios/devsecops-pipeline/docs/06-PLANTILLAS-DE-PIPELINE.md) |
| **Gobernanza** | Aprobaciones, ramas → ambientes, plantilla obligatoria | [Gobernanza](05-devsecops-microservicios/devsecops-pipeline/docs/04-GOBERNANZA-Y-NUBE.md) |

Glosario completo en [Arquitectura § 9](05-devsecops-microservicios/devsecops-pipeline/docs/01-ARQUITECTURA.md#9-glosario).

Cada carpeta tiene su propio `README.md` y subcarpetas `01-documentation` (apuntes) y los ejemplos correspondientes.
