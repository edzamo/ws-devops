# 🔄 SYNC · contrato con `software-engineering`

Este repo es la **práctica viva** (ejercicios, labs, versiones que cambian). El repo [`software-engineering`](https://github.com/edzamo/software-engineering) es el **centro**: cápsulas de repaso rápido. **Resumen allá, profundización aquí.**

La revisión la hace el agente `sincronizar-devops` desde `software-engineering` (solo lectura). Se ejecuta en la revisión de los viernes o al cerrar un bloque. **Aquí no se copia texto del centro: solo se mantienen al día los estados y esta tabla.**

## Tabla de correspondencia

| Tema en este repo | Cápsula en `software-engineering` | Estado aquí |
|---|---|---|
| [01-contenedores/00-fundamentos](01-contenedores/00-fundamentos/) (alternativas a Docker, emuladores) | `05-plataforma/devops/README.md` §1 | En curso |
| [01-contenedores/01-docker](01-contenedores/01-docker/) | `05-plataforma/devops/README.md` §1 | ✅ |
| [01-contenedores/02-podman](01-contenedores/02-podman/) | `05-plataforma/devops/README.md` §1 | ✅ |
| [02-kubernetes](02-kubernetes/) (26 apuntes, labs 01-05) | `05-plataforma/devops/README.md` §2 | ✅ Cerrado con Minikube |
| [03-aws-eks](03-aws-eks/) (documentación + 2 labs en Floci/Minikube) | `05-plataforma/cloud/` (aws, azure) | 🟨 Docs listas, labs pendientes |
| [04-terraform](04-terraform/) (Terraform y OpenTofu, multinube) | `05-plataforma/devops/README.md` §4 (párrafo IaC) | 🟨 Teoría lista · falta Lab 2 |
| [05-devsecops-microservicios](05-devsecops-microservicios/) | `05-plataforma/devops/README.md` §3-§4 | ✅ Cerrado |

## Cuándo actualizar este archivo

- Al crear una carpeta nueva de nivel superior: añade su fila.
- Al cambiar el estado de un tema: actualiza esta tabla **y** el README raíz.
- Al renombrar o mover carpetas: avisa, porque el centro enlaza a rutas de aquí (`github.com/edzamo/ws-devops/tree/main/...`).

## Reglas

1. Nada privado aquí (empleador, ofertas, dinero, nombres de personas).
2. No duplicar el contenido del centro: enlazar.
3. Lo aprendido que ya es estable **se gradúa** al centro como cápsula; el detalle y los ejercicios se quedan aquí.
