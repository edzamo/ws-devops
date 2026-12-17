# 01 · Instalación y equivalencias con Docker

> **En una frase:** casi todo lo que sabes de Docker funciona en Podman cambiando la palabra `docker` por `podman`. Lo que cambia está **debajo**, no en los comandos.

---

## 1. Instalar

```bash
# Ubuntu 24.04 / Debian
sudo apt update && sudo apt install -y podman podman-compose

# RHEL / Fedora: normalmente ya viene instalado
sudo dnf install -y podman

podman --version      # 4.9.x con el apt de Ubuntu 24.04; 5.x si lo instalaste de otra fuente
podman info | grep -A2 rootless     # rootless: true  ← corre sin root
```

> **Mac y Windows:** instala **Podman Desktop** (gratis). Crea una VM Linux con `podman machine init` y `podman machine start`. Es la misma idea que Colima o Docker Desktop.

**Docker y Podman conviven sin problema** en la misma máquina, pero **no comparten imágenes**. Cada uno tiene su propio almacén:

| | Dónde guarda las imágenes |
|---|---|
| Docker | `/var/lib/docker` (de root) |
| Podman rootless | `~/.local/share/containers` (tuyo) |

Para pasar una imagen de uno al otro: `docker save mi-imagen:1.0 | podman load`.

---

## 2. La primera diferencia: el nombre completo de la imagen

Docker asume que todo viene de Docker Hub. Podman **no asume nada**: busca en la lista de registros de `/etc/containers/registries.conf`, y según la distribución puede preguntarte de cuál descargar o fallar.

```bash
podman pull nginx                         # puede preguntar o fallar, según la distribución
podman pull docker.io/library/nginx       # siempre funciona: registro/organización/imagen
```

> **Por qué es mejor así:** escribir el registro completo evita el ataque de *suplantación de imagen*, donde alguien publica una imagen con el mismo nombre en otro registro. En un banco, de hecho, las imágenes deberían venir con registro **y digest**: `docker.io/edzamo13/imagen@sha256:...`.

---

## 3. Tabla de equivalencias

| Docker | Podman | ¿Cambia algo? |
|---|---|---|
| `docker run / ps / logs / exec / stop / rm` | `podman run / ps / logs / exec / stop / rm` | No |
| `docker build -t app .` | `podman build -t app .` | No. Lee el mismo `Dockerfile` (también acepta `Containerfile`) |
| `docker images / pull / push / tag` | `podman images / pull / push / tag` | Usa nombres completos |
| `docker volume ...` · `docker network ...` | `podman volume ...` · `podman network ...` | No |
| `docker login` | `podman login` | No |
| `docker compose up` | `podman compose up` | Usa `podman-compose` por debajo |
| — | `podman pod ...` | **Nuevo**: Pods como en Kubernetes |
| — | `podman kube generate / play` | **Nuevo**: puente con Kubernetes |
| — | `podman top <c> user huser` | Muestra el usuario dentro **y fuera** del contenedor |
| `docker run -p 80:80` | `podman run -p 8080:80` | Rootless no puede usar puertos de host menores a 1024 sin configuración extra |

El "switch" que mucha gente usa:

```bash
alias docker=podman       # agrégalo a ~/.bashrc si quieres que sea permanente
```

---

## 4. Compose

Tus archivos `docker-compose.yml` sirven tal cual. Pruébalo con uno mínimo, fuera del repo:

```bash
mkdir -p ~/prueba-compose && cd ~/prueba-compose
cat > compose.yaml <<'EOF'
services:
  web:
    image: docker.io/library/nginx:alpine
    ports: ["8080:80"]
  cache:
    image: docker.io/library/redis:7-alpine
EOF

podman compose up -d
podman ps                      # ¿de qué usuario son los procesos? (tema 02)
curl -s localhost:8080 | head -3
podman compose down
```

> Los ejemplos de [01-docker/03-docker-compose](../../01-docker/03-docker-compose/) usan nombres cortos (`nginx:latest`, `redis`) y carpetas del host montadas como volumen (`./data`). Con Podman rootless, esas carpetas quedan con dueños "raros" (tema 02). Es un buen ejercicio para después.

`podman compose` es un envoltorio: llama a `podman-compose` (o a `docker-compose` si está instalado). Casi todo funciona igual. Las diferencias aparecen en opciones avanzadas como `depends_on` con `condition: service_healthy`, así que prueba cada archivo antes de confiar en él.

---

## ✅ Checklist

- [ ] Instalé Podman y `podman info` dice `rootless: true`.
- [ ] Sé por qué Podman pide el nombre completo de la imagen y por qué eso es más seguro.
- [ ] Ejecuté un `docker-compose.yml` del curso de Docker con `podman compose`.

---

← [Curso de Podman](../README.md) · [02 · Sin demonio y rootless](02-sin-demonio-y-rootless.md) →
