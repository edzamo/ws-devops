# 🦭 Curso de Podman

Podman ejecuta las **mismas imágenes** que Docker, con **los mismos comandos**, pero con otro modelo: **sin demonio** y **rootless** (sin root). Además agrupa contenedores en **Pods**, igual que Kubernetes.

> **Requisito:** haber pasado por el [curso de Docker](../01-docker/README.md). Aquí no se repite lo que ya sabes. Nos enfocamos en **lo que cambia** y en **por qué le importa a un banco**.

---

## 🧠 La idea en un dibujo

```text
 DOCKER                                        PODMAN
 tú ──► docker CLI ──► dockerd (root, siempre)  tú ──► podman ──► conmon ──► contenedor
                         ├─► contenedor A                (cada contenedor es un proceso
                         ├─► contenedor B                 hijo de TU usuario; no hay
                         └─► contenedor C                 ningún proceso central)

 Si dockerd se cae, caen todos.                Si un contenedor se cae, cae solo él.
 Quien controla dockerd es root en la máquina. Quien escapa del contenedor es un usuario normal.
```

---

## 📚 Temas

| # | Tema | Lo que aprendes |
|---|---|---|
| 01 | [Instalación y equivalencias con Docker](01-documentation/01-instalacion-y-equivalencias.md) | Instalar, nombres completos de imagen, tabla `docker` ↔ `podman`, Compose |
| 02 | [Sin demonio y rootless](01-documentation/02-sin-demonio-y-rootless.md) | Comprobar con tus ojos quién es dueño del proceso, el socket compatible y systemd en lugar del demonio |
| 03 | [Pods y el puente a Kubernetes](01-documentation/03-pods-y-kubernetes.md) | Pods, `localhost` compartido, `podman kube generate` y `podman kube play` |

## 🧪 Laboratorio

| Lab | Qué haces |
|---|---|
| [Lab 01 · poc-credit-evaluation en un Pod de Podman](02-laboratorios/lab01-credit-evaluation-en-un-pod/README.md) | Levantas tu sistema real (Postgres + 2 Quarkus) **sin root**, en un Pod, con la clave como secreto. Luego lo conviertes en YAML de Kubernetes |

---

## ⚡ Chuleta rápida

| Acción | Comando |
|---|---|
| Versión e información | `podman --version` · `podman info` |
| Correr un contenedor | `podman run -d --name web -p 8080:80 docker.io/library/nginx` |
| Ver contenedores | `podman ps` / `podman ps -a` |
| Logs y entrar | `podman logs web` · `podman exec -it web sh` |
| Quién es el dueño del proceso | `podman top web user huser` |
| Secreto | `printf 'clave' \| podman secret create db-pass -` |
| Crear un Pod | `podman pod create --name app -p 8080:8080` |
| Contenedor dentro del Pod | `podman run -d --pod app ...` |
| Pod → YAML de Kubernetes | `podman kube generate app > app.yaml` |
| YAML de Kubernetes → Pod | `podman kube play app.yaml` · `podman kube down app.yaml` |
| Usar Compose | `podman compose up -d` |
| Limpiar todo | `podman system prune -a` |

---

## 🏦 Cuándo lo vas a necesitar

- El banco usa **RHEL** u **OpenShift**: ahí Podman viene instalado y Docker no.
- Seguridad o auditoría exige que **nada corra como root** en los servidores.
- La empresa no paga Docker Desktop: **Podman Desktop** es gratis en Mac y Windows.
- Quieres probar un YAML de Kubernetes **sin levantar un clúster**.

Comparación con Colima, Rancher Desktop y otros: [Alternativas a Docker](../00-fundamentos/01-alternativas-a-docker.md).

← [Índice de contenedores](../README.md)
