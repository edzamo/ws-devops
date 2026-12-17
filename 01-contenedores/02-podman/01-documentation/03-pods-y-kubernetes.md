# 03 · Pods y el puente a Kubernetes

> **En una frase:** un Pod es un grupo de contenedores que **comparten la red**: se hablan por `localhost` y publican puertos juntos. Es exactamente el Pod de Kubernetes, y Podman (*Pod Manager*) lleva ese concepto a tu laptop.
>
> **Analogía:** cada contenedor es un empleado. Un **Pod es una oficina**: los que están adentro se hablan sin llamar por teléfono (`localhost`) y comparten la misma puerta hacia la calle (los puertos publicados).

---

## 1. Un Pod a mano

```bash
podman pod create --name oficina -p 8080:80      # los puertos se publican en el POD, no en el contenedor
podman run -d --pod oficina --name web docker.io/library/nginx
podman run -it --rm --pod oficina docker.io/curlimages/curl:8.11.1 -s localhost:80 | head -3
#  ↑ un contenedor distinto llega a nginx por "localhost": comparten la red
podman pod ps
podman ps --pod                                  # columna POD
```

Verás un contenedor extra que no creaste, llamado `<id>-infra`. Es el que **sostiene la red** del Pod. Kubernetes hace lo mismo con su contenedor *pause*.

```text
 ┌──────────── Pod "oficina" (una IP, un localhost) ────────────┐
 │  infra (pause)    web (nginx :80)    curl                    │
 └──────────────────────────── :8080 ───────────────────────────┘
```

> **Consecuencia importante:** dentro de un Pod, **dos contenedores no pueden escuchar en el mismo puerto**, porque comparten la red. Lo vas a vivir en el laboratorio con dos Quarkus.

---

## 2. Del Pod al YAML de Kubernetes

```bash
podman kube generate oficina > oficina.yaml      # genera un "kind: Pod" de Kubernetes
cat oficina.yaml

podman pod rm -f oficina
podman kube play oficina.yaml                    # lo recrea desde el YAML, sin clúster
podman kube down oficina.yaml                    # lo borra
```

Y al revés: `podman kube play` acepta un subconjunto de los objetos de Kubernetes. Entiende `Pod`, `Deployment`, `ConfigMap`, `Secret` y `PersistentVolumeClaim` (lo convierte en un volumen de Podman). Lo que es **del clúster** no tiene sentido en una sola máquina: `Service`, `Ingress`, `StatefulSet`, probes de readiness que sacan tráfico, autorreparación entre nodos.

| Sirve para | No reemplaza |
|---|---|
| Probar rápido si un YAML arranca | Minikube ni un clúster real |
| Escribir el primer borrador de un manifiesto a partir de algo que ya funciona | Revisar el YAML: el generado trae ruido y le faltan probes, recursos y labels |
| Correr un "mini Kubernetes" en un servidor sin clúster (con Quadlet `.kube`) | Escalar réplicas, balancear o actualizar sin corte |

---

## 3. Un Pod no es "toda mi aplicación"

Como un Pod comparte red, es tentador meter **todo** el sistema en uno: base de datos, backend y frontend. Funciona en la laptop, pero en Kubernetes es un **antipatrón**:

| Todo en un Pod | Un Pod por componente (como en el lab 04 de K8s) |
|---|---|
| Para escalar el backend, también duplicas la base de datos | Cada componente escala por separado |
| Si cambias el frontend, reinicias la base de datos | Cada uno se despliega solo |
| Todo cae junto | Fallas aisladas |

**Regla:** en un Pod van los contenedores que **nacen, escalan y mueren juntos**. Por ejemplo, la app y su *sidecar* (un proxy, un agente de logs).

---

## ✅ Checklist

- [ ] Creé un Pod y comprobé que dos contenedores se hablan por `localhost`.
- [ ] Generé un YAML con `podman kube generate` y lo volví a levantar con `podman kube play`.
- [ ] Puedo explicar por qué meter la base de datos y el backend en el mismo Pod es mala idea en Kubernetes.

---

← [02 · Sin demonio y rootless](02-sin-demonio-y-rootless.md) · [Curso de Podman](../README.md) · [Lab 01](../02-laboratorios/lab01-credit-evaluation-en-un-pod/README.md) →
