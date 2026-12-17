# 📦 Contenedores: Docker, Podman y el estándar que los une

Docker hizo popular el contenedor, pero no es la única forma de usarlo. Las imágenes siguen un estándar abierto (**OCI**), así que la misma imagen corre en Docker, en Podman o en Kubernetes. Esta carpeta enseña primero la herramienta que usa casi todo el mundo (Docker) y después una alternativa con otro modelo de seguridad (Podman). Así tienes **los conocimientos abiertos** y puedes elegir según la empresa.

## Cómo está organizada

| Carpeta | Qué aprendes | Por dónde empezar |
|---|---|---|
| [00-fundamentos](00-fundamentos/) | Qué alternativas a Docker existen y cuándo usar cada una. Cómo emular AWS, Azure y GCP en tu laptop | [01 · Alternativas a Docker](00-fundamentos/01-alternativas-a-docker.md) · [02 · Emuladores de nube](00-fundamentos/02-emuladores-de-nube-en-local.md) |
| [01-docker](01-docker/) | El curso base: imágenes, Dockerfiles, volúmenes, redes, Compose y Docker Hub | [README del curso](01-docker/README.md) |
| [02-podman](02-podman/) | Lo mismo, pero **sin demonio** y **rootless**, más los Pods y el puente directo a Kubernetes | [README del curso](02-podman/README.md) |

## Orden recomendado

```text
 01-docker  ──►  00-fundamentos/01 (alternativas)  ──►  02-podman  ──►  ../02-kubernetes
   la base         el mapa de opciones                   otro modelo       los Pods en serio
```

Podman se aprende **después** de Docker porque casi todo se repite. Ese curso se concentra en lo que **cambia** y por qué le importa a un banco.

## Docker vs Podman en una tabla

| | Docker | Podman |
|---|---|---|
| Arquitectura | Demonio central (`dockerd`) que corre como root | Sin demonio: cada contenedor es un proceso tuyo |
| Usuario | Root (o el grupo `docker`, que equivale a root) | Rootless por defecto |
| Comandos | `docker ...` | Los mismos: `podman ...` |
| Compose | `docker compose` | `podman compose` / `podman-compose` |
| Pods | No tiene | Sí: igual que en Kubernetes |
| Del contenedor a Kubernetes | Hay que escribir el YAML a mano | `podman kube generate` y `podman kube play` |
| Dónde lo vas a ver | La mayoría de laptops y pipelines | RHEL, OpenShift, servidores con requisitos de seguridad |

← [Workspace](../README.md)
