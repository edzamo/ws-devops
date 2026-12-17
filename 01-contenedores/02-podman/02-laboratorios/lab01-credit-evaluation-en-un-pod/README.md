# Lab 01 · poc-credit-evaluation en un Pod de Podman

| Nivel | Duración | Temas que necesitas |
| --- | --- | --- |
| Junior → Semi-senior | 60-90 min | [01 · Instalación](../../01-documentation/01-instalacion-y-equivalencias.md) · [02 · Rootless](../../01-documentation/02-sin-demonio-y-rootless.md) · [03 · Pods](../../01-documentation/03-pods-y-kubernetes.md) |

## La historia

El área de seguridad del banco publicó una norma: **en los servidores de pruebas nada puede correr como root**, y Docker queda fuera. Te piden demostrar que el sistema de evaluación de crédito corre igual con **Podman rootless**, sin reconstruir las imágenes, porque la imagen que se escaneó es la que se usa.

Y ya que estás, dejas el primer borrador del YAML de Kubernetes **generado desde algo que funciona**.

```text
 ┌──────────────── Pod "credit"  (localhost compartido) ───────────────┐
 │  infra    credit-db (5432)    credit-risk (8081)    credit-orch (8080) │
 └──────────────────────────────────────────────────────────── :8080 ──┘
                    ▲ secreto: credit-db-pass        ▲ volumen: credit-datos
```

## 0 · Preparar

```bash
podman info | grep rootless          # rootless: true
mkdir -p ~/lab-podman && cd ~/lab-podman      # FUERA del repo: aquí quedará un YAML generado

REG=docker.io/edzamo13
ORCH=$REG/austro-ms-orchestrator-credit-evaluation@sha256:799ed5833887a2c8093474b02741613dd57b6dab7e869483e2abe136d617c3da
RISK=$REG/austro-ms-risk-mock-credit-evaluation@sha256:d2fd5c780f98ab60dd56113fcdb1ffe7c50c8209094a1f99102e7c75808e1fb4

podman pull $ORCH && podman pull $RISK && podman pull docker.io/library/postgres:16-alpine
podman images
```

> ¿Por qué hay que descargarlas otra vez si ya las tienes en Docker? (pista: [tema 01](../../01-documentation/01-instalacion-y-equivalencias.md), "no comparten imágenes").

## 1 · La clave, como secreto

```bash
printf '%s' '<inventa-una-clave>' | podman secret create credit-db-pass -
podman secret ls
podman secret inspect credit-db-pass        # ¿aparece la clave?
```

## 2 · El Pod y la base de datos

```bash
podman pod create --name credit -p 8080:8080      # solo publicamos la API

podman run -d --pod credit --name credit-db \
  -e POSTGRES_DB=credit_evaluation_db -e POSTGRES_USER=austro_user \
  --secret credit-db-pass,type=env,target=POSTGRES_PASSWORD \
  -v credit-datos:/var/lib/postgresql/data \
  docker.io/library/postgres:16-alpine

podman exec credit-db pg_isready -U austro_user -d credit_evaluation_db    # repite hasta "accepting connections"
```

## 3 · Los dos Quarkus

Completa los `TODO`. Recuerda: **dentro del Pod, todos comparten `localhost`**.

```bash
podman run -d --pod credit --name credit-risk \
  -e QUARKUS_HTTP_PORT=TODO \
  $RISK

podman run -d --pod credit --name credit-orch \
  -e QUARKUS_HTTP_PORT=8080 \
  -e DB_URL=jdbc:postgresql://TODO:5432/credit_evaluation_db \
  -e DB_USERNAME=austro_user \
  --secret credit-db-pass,type=env,target=TODO \
  -e RISK_SERVICE_URL=http://TODO:TODO \
  $ORCH

podman logs -f credit-orch          # busca "Flyway" y "started in"; Ctrl+C para salir
```

Si algo no arranca, diagnostica igual que en Kubernetes: `podman ps -a --pod`, `podman logs <contenedor>`, `podman inspect <contenedor>`.

## 4 · Pruébalo

```bash
curl -s localhost:8080/q/health/ready; echo

curl -s -X POST localhost:8080/v1/credit-evaluations \
  -H "Content-Type: application/json" \
  -d '{"cedula":"1111111116","requestedAmount":5000,"years":3,"salary":1200}'; echo
curl -s localhost:8080/v1/credit-evaluations; echo
```

## 5 · ¿De verdad no hay root?

```bash
podman top credit-orch user huser
podman top credit-db user huser
ps -o user,pid,cmd -C java
pgrep -a dockerd || echo "Docker puede estar corriendo, pero este sistema no lo usa"
```

## 6 · Del Pod a Kubernetes, y de vuelta

```bash
podman kube generate credit > credit-pod.yaml
less credit-pod.yaml
```

Busca en el YAML: el `kind`, los tres contenedores, `DB_URL`, cómo quedó `DB_PASSWORD` y cómo quedó el volumen `credit-datos`.

Ahora borra el Pod (**no** el volumen) y recréalo desde el YAML:

```bash
podman pod rm -f credit
podman volume ls                     # credit-datos sigue ahí
podman kube play credit-pod.yaml
podman pod ps && podman ps -a --pod  # ¿arrancaron los tres? ¿cómo se llaman ahora?
curl -s localhost:8080/v1/credit-evaluations; echo      # ¿sigue tu evaluación del paso 4?
```

Si el orquestador no arrancó, diagnostica con `podman logs`. Pista: ¿en qué **orden** arrancaron los contenedores esta vez? Para reintentar: `podman start <nombre-del-contenedor>`.

## 7 · Limpieza

```bash
podman kube down credit-pod.yaml
podman volume rm credit-datos
podman secret rm credit-db-pass
```

**Avisa: "Lab Podman terminado".**

---

## Preguntas para conversar en clase

1. **Paso 3:** ¿por qué el risk-mock **tiene** que escuchar en 8081 y no en 8080? ¿Qué pasaría en Kubernetes si cada uno estuviera en su propio Pod?
2. **Paso 3:** en Compose (proyecto 05) el orquestador buscaba la BD en `postgres:5432`, y aquí en `localhost:5432`. En el lab 04 de Kubernetes, ¿cuál usaste y por qué?
3. **Paso 5:** `podman top` mostró `root` dentro y tu usuario fuera. Si alguien explota una vulnerabilidad en Quarkus y escapa del contenedor, ¿qué puede hacer en la máquina? ¿Y con Docker?
4. **Paso 6:** ¿el YAML generado está listo para producción? Haz la lista de lo que le falta (pista: probes, `resources`, labels, Service, réplicas) y de lo que sobra.
5. **Paso 6:** ¿cómo quedó la clave en el YAML? ¿Lo subirías a Git?
6. **Paso 6:** si `kube play` arrancó el orquestador antes que Postgres, ¿qué pieza de Kubernetes resuelve ese problema sin que tengas que reiniciar a mano? (pista: lab 04, fase 2).
7. **Pregunta de arquitecto:** metiste los tres componentes en **un** Pod. ¿Por qué en el lab 04 de Kubernetes cada uno tiene su propio objeto? ¿Cuándo sí tiene sentido poner dos contenedores en el mismo Pod?

← [Curso de Podman](../../README.md)
