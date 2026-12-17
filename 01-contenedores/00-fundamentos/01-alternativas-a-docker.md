# 🔀 Alternativas a Docker: Colima, Podman y compañía

> **En una frase:** Docker no es "el contenedor". Las imágenes siguen un estándar abierto (**OCI**), así que varias herramientas pueden construirlas y ejecutarlas. Elegir una u otra depende del **sistema operativo**, la **licencia** y la **seguridad** que necesites.
>
> **Analogía:** la imagen es un contenedor de carga con medidas estándar. Docker, Podman o containerd son **grúas de distintas marcas**: todas levantan el mismo contenedor porque las medidas son las mismas.

---

## 🧠 1. Las capas: qué es cada cosa

```text
  Lo que escribes         CLI:      docker · podman · nerdctl
        │
  Quien administra        Motor:    dockerd → containerd   |   podman (sin demonio)   |   CRI-O
        │
  Quien crea el proceso   Runtime:  runc / crun   (namespaces + cgroups del kernel Linux)
        │
  El paquete              Imagen OCI  ← la misma para todos
```

- **Demonio (daemon):** un proceso que corre **siempre en segundo plano**, esperando órdenes. Docker tiene uno central (`dockerd`): el comando `docker` solo le manda mensajes. Si el demonio se cae, se caen todos tus contenedores. Y como corre como **root**, quien controla el demonio controla la máquina.
- **Sin demonio (daemonless):** no hay proceso central. Cada contenedor es un proceso hijo del comando que lo lanzó (así funciona Podman).
- **Rootless:** el contenedor corre con **tu usuario**, sin privilegios de administrador. Si alguien escapa del contenedor, llega como usuario normal y no como root.

> **Por qué en Mac y Windows siempre hay una máquina virtual:** un contenedor usa el **kernel de Linux**, y macOS y Windows no lo tienen. Por eso Docker Desktop, Colima, Podman o Rancher Desktop levantan por debajo una **VM Linux** (en Windows, normalmente con WSL2). En Linux no hace falta: el kernel ya está.

---

## 🗺️ 2. Las opciones

| Herramienta | Qué es | Sistemas | Licencia |
|---|---|---|---|
| **Docker Engine** | El motor nativo: `dockerd` + containerd | Linux (y dentro de WSL2) | Open source (Apache 2.0) |
| **Docker Desktop** | App con GUI, VM, Compose y Kubernetes opcional | Mac, Windows, Linux | **De pago** en empresas con más de 250 empleados **o** más de 10 M USD de ingresos anuales |
| **Colima** | *Containers on Lima*: una VM liviana que se maneja desde la terminal, con Docker o containerd dentro y Kubernetes opcional | **Pensado para Mac** (también corre en Linux) | Open source (MIT) |
| **Podman** / **Podman Desktop** | Motor **sin demonio** y **rootless**, con comandos compatibles con Docker | Linux nativo; Mac y Windows con VM | Open source (Apache 2.0) |
| **Rancher Desktop** | App con GUI; eliges containerd o dockerd; trae k3s (Kubernetes) | Mac, Windows, Linux | Open source (Apache 2.0) |
| **containerd + nerdctl** | El motor que Docker usa por dentro, con un CLI parecido a `docker` | Linux | Open source |
| **OrbStack** | Muy rápido y liviano | Solo Mac | De pago para uso comercial |

---

## 🍏 3. Colima: el reemplazo de Docker Desktop en Mac

```text
  macOS
   └─ docker CLI (el mismo de siempre)
        │  socket
   ┌────▼──────────────────────────┐
   │  VM Linux (Lima)              │  ← Colima la crea y administra
   │   dockerd  o  containerd      │
   │   (opcional) Kubernetes       │
   └───────────────────────────────┘
```

Sigues escribiendo `docker ...`. Solo cambia **dónde** corre el motor.

```bash
brew install colima docker docker-compose
colima start --cpu 4 --memory 8        # levanta la VM con Docker adentro
docker context ls                      # el contexto "colima" queda activo
docker run -d -p 8080:80 nginx         # todo igual que antes

colima start --runtime containerd      # variante sin Docker (usa nerdctl)
colima start --kubernetes              # un clúster local, alternativa a Minikube
colima stop                            # apaga la VM y libera la RAM
```

| ✅ Ventajas | ⚠️ Límites |
|---|---|
| Gratis: evita la licencia de Docker Desktop | Solo terminal, sin interfaz gráfica |
| Más liviano que Docker Desktop | Dentro de la VM, `dockerd` sigue corriendo como root: **no mejora la seguridad** |
| Cero cambios: mismos comandos y mismo Compose | Proyecto comunitario, sin una empresa que dé soporte |
| Kubernetes opcional con un flag | En Linux aporta poco: agrega una VM encima de un Docker que ya corre nativo |

---

## 🦭 4. Podman: sin demonio y rootless

> Curso completo con práctica: [02-podman](../02-podman/README.md).

```bash
# Linux (Ubuntu/Debian)
sudo apt install podman

podman run -d --name web -p 8080:80 docker.io/library/nginx   # rootless: sin sudo
podman ps
ps -ef | grep nginx            # el proceso es TUYO, no de root ni de un demonio

alias docker=podman            # el "switch": sigues escribiendo docker ...
```

Lo que lo diferencia de verdad:

| Característica | Para qué sirve |
|---|---|
| **Sin demonio** | No hay un punto único de falla ni un socket root expuesto |
| **Rootless por defecto** | Menos impacto si alguien escapa del contenedor. Los auditores lo valoran |
| **Pods** (`podman pod create`) | Agrupa contenedores como un Pod de Kubernetes |
| **`podman kube generate` / `podman kube play`** | Convierte contenedores en YAML de Kubernetes, y ejecuta un YAML de K8s sin clúster |
| **Quadlet + systemd** | Corre contenedores como servicios del sistema operativo, sin Compose |
| **`podman compose`** | Ejecuta archivos `docker-compose.yml` |

> **Diferencias que te vas a encontrar:** en Podman conviene escribir el nombre completo de la imagen (`docker.io/library/nginx`). En modo rootless no se pueden publicar puertos menores a 1024 sin configuración adicional. Y algunas herramientas que hablan directo con el socket de Docker necesitan activar `podman.socket`.

---

## ☸️ 5. La conexión con Kubernetes

Desde la versión **1.24 (2022), Kubernetes ya no usa Docker** para ejecutar contenedores (se eliminó el *dockershim*). Habla con el motor a través de una interfaz llamada **CRI**:

| Plataforma | Motor que ejecuta los contenedores |
|---|---|
| EKS, AKS, GKE, Minikube | **containerd** |
| OpenShift (Red Hat) | **CRI-O** |

No se rompió nada porque las imágenes son **OCI**. Docker sigue siendo una muy buena herramienta para **construir** imágenes en tu laptop y en el pipeline, pero en producción las **ejecuta** otro motor. Compruébalo:

```bash
kubectl get nodes -o wide     # columna CONTAINER-RUNTIME
```

---

## 🧭 6. ¿Cuál uso? (criterios de arquitecto)

| Situación | Recomendación | Por qué |
|---|---|---|
| Laptop **Linux** (como este curso) | **Docker Engine** o **Podman** | Corren nativo, sin VM. Podman si quieres rootless |
| **Mac** personal o empresa pequeña | Docker Desktop o **Colima** | Docker Desktop es gratis en ese caso. Colima si prefieres algo liviano por terminal |
| **Mac** en una empresa grande sin licencia de Docker Desktop | **Colima** | Gratis y sin cambios para el equipo |
| **Windows** en empresa grande | **Podman Desktop**, **Rancher Desktop** o Docker Engine dentro de **WSL2** | Evitan la licencia de Docker Desktop |
| Quieres GUI + Kubernetes local en un solo paquete | **Rancher Desktop** | Trae k3s y deja elegir el motor |
| Banco con **RHEL / OpenShift** | **Podman** | Es lo nativo del ecosistema Red Hat y es rootless |
| Servidores donde la seguridad pesa más | **Podman rootless** | Sin demonio root expuesto |
| Construir imágenes **dentro** de un pipeline en Kubernetes | **Buildah** o **Kaniko** | Construyen sin demonio y sin privilegios |

> **Regla práctica:** el equipo puede usar herramientas distintas en cada laptop sin problema, porque todas producen y consumen **imágenes OCI**. Lo que sí hay que estandarizar es el **pipeline** y el **registro de imágenes**.

---

## ✅ Checklist junior → senior

- [ ] **Junior:** explico qué es un demonio y por qué en Mac y Windows hay una VM escondida.
- [ ] **Semi-senior:** cambio entre Docker, Colima o Podman sin reescribir mis Dockerfiles ni mis Compose.
- [ ] **Senior:** recomiendo una herramienta por equipo con criterios de licencia, seguridad (rootless) y plataforma destino (containerd / CRI-O).

---

← [Índice de contenedores](../README.md) · [Curso de Docker](../01-docker/README.md) · [Curso de Podman](../02-podman/README.md) · [02 · Emuladores de nube en local](02-emuladores-de-nube-en-local.md) →
