# 🔄 SYNC · contrato con `software-engineering`

Este repo es la **práctica viva** (ejercicios, labs, versiones que cambian). El repo [`software-engineering`](https://github.com/edzamo/software-engineering) es el **centro**: cápsulas de repaso rápido. **Resumen allá, profundización aquí.**

La revisión la hace el agente `sincronizar-devops` desde `software-engineering` (solo lectura). Se ejecuta en la revisión de los viernes o al cerrar un bloque. **Aquí no se copia texto del centro: solo se mantienen al día los estados y esta tabla.**

## Tabla de correspondencia

| Tema en este repo | Cápsula en `software-engineering` | Estado aquí | Cifras que se comparan |
|---|---|---|---|
| [01-contenedores/00-fundamentos](01-contenedores/00-fundamentos/) (alternativas a Docker, emuladores) | `05-plataforma/devops/README.md` §1 | En curso | — |
| [01-contenedores/01-docker](01-contenedores/01-docker/) | `05-plataforma/devops/README.md` §1 | ✅ | — |
| [01-contenedores/02-podman](01-contenedores/02-podman/) | `05-plataforma/devops/README.md` §1 | ✅ | — |
| [02-kubernetes](02-kubernetes/) | `05-plataforma/devops/README.md` §2 | ✅ Cerrado con Minikube | 26 apuntes · 5 labs |
| [03-aws-eks/01-documentacion](03-aws-eks/01-documentacion/00-mapa.md) (EKS, ECR, ALB, ECS, Helm, RBAC, CI/CD en AWS; clásico vs. actual; decisiones de arquitectura) | `05-plataforma/cloud/aws/README.md` y `05-plataforma/devops/README.md` §2 (párrafo "Dónde voy") | ✅ Escrita · falta tu lectura | 15 documentos (00-14) |
| [03-aws-eks/02-laboratorios](03-aws-eks/02-laboratorios/README.md) (Lab 1: Docker→ECR local→Helm→EKS; Lab 2: OpenTofu) | `05-plataforma/devops/README.md` §2 y §4 | ⬜ Pendiente (se hacen en la VM) | 2 labs · 8 fases cada uno |
| [04-terraform](04-terraform/README.md) (OpenTofu/Terraform, multinube AWS-Azure-GCP) | `05-plataforma/devops/README.md` §4 (párrafo IaC) | 🟨 Teoría lista · práctica = Lab 2 de `03-aws-eks` | 3 documentos |
| [05-devsecops-microservicios](05-devsecops-microservicios/) | `05-plataforma/devops/README.md` §3-§4 | ✅ Cerrado | 10 etapas · 4 plataformas |

**Alcance de nube (roadmap):** Azure es la nube principal (cápsulas en `05-plataforma/cloud/azure/`); AWS es **conceptual** y se practica con emuladores (Floci) y Minikube, sin cuenta real. No se persigue certificación de AWS.

**Cierre del frente DevOps:** lo único que falta es **hacer los laboratorios** (Lab 1 y Lab 2). Cuando estén ✅ se puede cerrar el bloque en el roadmap y graduar un resumen a las cápsulas.

## Registro de cambios de ruta (aviso al centro)

El centro enlaza a rutas de este repo. Cambios pendientes de reflejar allá:

| Fecha | Antes | Ahora | Referencias a corregir en `software-engineering` |
|---|---|---|---|
| 2026-12-22 | `04-aws-eks/` | `03-aws-eks/` | `05-plataforma/devops/README.md` línea ~206 (texto: "revisión del curso de AWS en `ws-devops/04-aws-eks`") |
| 2026-12-22 | `03-terraform/` | `04-terraform/` | `05-plataforma/devops/README.md` línea ~238 (enlace `.../tree/main/03-terraform`) |

> Nota: estos cambios están en la rama `feature/revision-aws`. Hasta que se haga el merge a `main`, los enlaces viejos del centro siguen funcionando en GitHub; **tras el merge se rompen**. Conviene corregirlos en el mismo momento.

Última actualización de estados en este repo: **2026-12-22**.

## 📤 Propuestas para graduar al centro

> **Para el agente de `software-engineering`:** si te piden "revisa/actualiza lo de ws-devops", empieza por esta sección. Cada fila dice **qué leer aquí** y **qué cápsula crear o actualizar allá**. Modelo de dos niveles: **allá la chuleta (1 página: ideas, tablas, preguntas sin desarrollo) con enlace; aquí la profundidad**. No copies el texto: resume y enlaza.

| # | Propuesta (cápsula en el centro) | Fuente aquí (leer completo) | Contenido mínimo de la chuleta | Estado |
|---|---|---|---|---|
| 1 | **Kubernetes → AWS para arquitectos** (sugerido: `05-plataforma/cloud/aws/`, enlazada desde `05-plataforma/devops/README.md` §2) | [13-decisiones-de-arquitectura.md](03-aws-eks/01-documentacion/13-decisiones-de-arquitectura.md) | Cómo leer un ARN y "¿quién soy?" (`sts get-caller-identity`); usuario vs rol vs política JSON; un proceso por contenedor y el Pod como "mismo destino"; readiness quita tráfico / liveness reinicia; camino del secreto (Compose → Secret → Secrets Manager); multi-stage JDK→JRE; **lockfile y cadena de suministro** (manifiesto vs lockfile, `npm ci`, quién lo exige: AppSec, auditoría, PCI DSS 6.3.2/SSDF/SLSA; SBOM) con su tabla **🎤 Para una entrevista**; el frontend corre en el navegador (URL relativa + ALB por ruta); recorrido de una petición (norte-sur vs este-oeste; ALB fuera del cluster); tabla **Minikube → EKS: qué se copia igual y qué cambia**; las preguntas de arquitecto (solo enunciados) | ⏳ Esperando que termine el Lab 1 y el Lab 2 (el doc 13 sigue creciendo) |
| 3 | **Brecha de fundamentos de infraestructura** detectada 2026-12-23: viene de desarrollo y no ha operado las capas de red/borde (DNS, TLS y certificados, VPC/subnets/AZ, Security Groups, NAT, ALB vs NLB, WAF, SRE/SLO) | [14-glosario-por-capas.md](03-aws-eks/01-documentacion/14-glosario-por-capas.md) | **Decisión del centro:** ubicarla en el roadmap (¿antes o junto a AWS conceptual / Azure?). Hay un curso de AWS suelto del usuario que puede cubrirla. Chuleta: el diagrama de 6 capas + 1 línea por término | ⏳ Para revisar en el roadmap |
| 2 | Resultado de los laboratorios (qué funcionó en Floci, qué quedó conceptual) | `03-aws-eks/02-laboratorios/lab0*/RESULTADO.md` (se crean al cerrar cada lab) | 5-10 líneas: qué se probó de punta a punta, qué solo contra la API, decisiones tomadas | ⏳ Pendiente |

**Cuándo está listo para graduar:** cuando en la tabla de correspondencia el Lab 1 y el Lab 2 estén ✅ y la rama esté mergeada en `main`. Entonces cambia el estado de cada fila a ✅ y anota la ruta de la cápsula creada.

## Cuándo actualizar este archivo

- Al crear una carpeta nueva de nivel superior: añade su fila.
- Al cambiar el estado de un tema: actualiza esta tabla **y** el README raíz.
- Al renombrar o mover carpetas: avisa, porque el centro enlaza a rutas de aquí (`github.com/edzamo/ws-devops/tree/main/...`).

## Reglas

1. Nada privado aquí (empleador, ofertas, dinero, nombres de personas).
2. No duplicar el contenido del centro: enlazar.
3. Lo aprendido que ya es estable **se gradúa** al centro como cápsula; el detalle y los ejercicios se quedan aquí.
