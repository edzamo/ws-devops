# 02 · Sin demonio y rootless

> **En una frase:** en Docker, todo pasa por un proceso central que es root. En Podman no hay proceso central, y el contenedor corre con **tu** usuario. Si alguien rompe el contenedor, llega a la máquina como un usuario normal y no como administrador.
>
> **Analogía (banco):** Docker es una sucursal donde **un solo guardia con la llave maestra** abre todas las cajas de seguridad. Si lo engañan, se abren todas. Podman es una sucursal donde **cada cliente tiene la llave de su propia caja**, y ninguna llave abre la bóveda.

---

## 1. Compruébalo con tus ojos

```bash
# Docker: ¿quién es el dueño del proceso?
docker run -d --name web-docker nginx
ps -o user,pid,cmd -C nginx | head -3          # root

# Podman: el mismo nginx
podman run -d --name web-podman docker.io/library/nginx
ps -o user,pid,cmd -C nginx | head -5          # aparece TU usuario
podman top web-podman user huser
#   USER   HUSER
#   root   1000       ← "root" DENTRO del contenedor, tu usuario (1000) FUERA
```

Ese `root → 1000` es la clave del modelo rootless. Se llama **user namespace**: el contenedor *cree* que es root, pero para el kernel es tu usuario sin privilegios.

```bash
podman unshare cat /proc/self/uid_map
#   0   1000      1        ← el uid 0 del contenedor es tu uid 1000
#   1   100000    65536    ← los demás usuarios del contenedor salen de /etc/subuid
```

Limpieza: `docker rm -f web-docker; podman rm -f web-podman`.

---

## 2. ¿Y si no hay demonio, quién reinicia los contenedores?

En Docker, `--restart=always` funciona porque `dockerd` siempre está vivo. En Podman ese papel lo cumple **systemd**, el administrador de servicios que Linux ya tiene. Así se usa una pieza estándar del sistema operativo en lugar de inventar otra.

La forma moderna (desde Podman 4.4) se llama **Quadlet**: escribes un archivo corto y systemd lo convierte en un servicio.

```ini
# ~/.config/containers/systemd/web.container
[Container]
Image=docker.io/library/nginx
PublishPort=8080:80

[Service]
Restart=always

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user start web          # el servicio se llama igual que el archivo
systemctl --user status web
curl -s localhost:8080 | head -3
systemctl --user stop web
```

> Para que el servicio siga vivo aunque cierres sesión: `loginctl enable-linger $USER`.

---

## 3. "Necesito el socket de Docker"

Algunas herramientas (Testcontainers, ciertos plugins de IDE) hablan **directo** con el socket de Docker. Podman puede ofrecer un socket compatible **solo cuando se necesita**:

```bash
systemctl --user enable --now podman.socket
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock
docker ps          # el CLI de Docker, hablando con Podman
```

---

## 4. Lo que rootless no puede hacer (o hace distinto)

| Límite | Por qué | Solución |
|---|---|---|
| Publicar puertos menores a 1024 (`-p 80:80`) | Solo root puede abrir esos puertos | Usa `-p 8080:80`, o baja el límite con `sysctl net.ipv4.ip_unprivileged_port_start` |
| Red un poco más lenta | Sin root no se pueden crear interfaces de red reales: se emulan (pasta / slirp4netns) | En laptop no se nota. En servidores de alto tráfico, evalúa |
| Volúmenes con permisos raros | El uid de adentro no es el de afuera | `podman unshare chown ...`. En RHEL con SELinux, agrega `:Z` al volumen |

---

## 🏦 Por qué esto le importa a un banco

1. **Menor radio de impacto:** escapar de un contenedor es una vulnerabilidad que aparece cada cierto tiempo. Con rootless, el atacante no queda como root.
2. **Auditoría:** "nada corre como root" es más fácil de demostrar que "confiamos en quien está en el grupo `docker`".
3. **Mismo principio en Kubernetes:** `runAsNonRoot: true` y `securityContext` (y las *Pod Security Standards*) aplican la misma idea dentro del clúster.

---

## ✅ Checklist

- [ ] Vi con `ps` y `podman top` que el proceso es de mi usuario, no de root.
- [ ] Puedo explicar qué es un user namespace con el ejemplo `root → 1000`.
- [ ] Levanté un contenedor como servicio con Quadlet y entiendo por qué no hace falta un demonio.

---

← [01 · Instalación y equivalencias](01-instalacion-y-equivalencias.md) · [Curso de Podman](../README.md) · [03 · Pods y Kubernetes](03-pods-y-kubernetes.md) →
