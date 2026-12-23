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
| [03-aws-eks/01-documentacion](03-aws-eks/01-documentacion/00-mapa.md) (EKS, ECR, ALB, ECS, Helm, RBAC, CI/CD en AWS; clásico vs. actual) | `05-plataforma/cloud/aws/README.md` y `05-plataforma/devops/README.md` §2 (párrafo "Dónde voy") | ✅ Escrita · falta tu lectura | 13 documentos |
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

## Cuándo actualizar este archivo

- Al crear una carpeta nueva de nivel superior: añade su fila.
- Al cambiar el estado de un tema: actualiza esta tabla **y** el README raíz.
- Al renombrar o mover carpetas: avisa, porque el centro enlaza a rutas de aquí (`github.com/edzamo/ws-devops/tree/main/...`).

## Reglas

1. Nada privado aquí (empleador, ofertas, dinero, nombres de personas).
2. No duplicar el contenido del centro: enlazar.
3. Lo aprendido que ya es estable **se gradúa** al centro como cápsula; el detalle y los ejercicios se quedan aquí.
