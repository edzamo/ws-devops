# 04 · Helm y stern

> 🧪 **Practica este tema en:** [Lab 1 · Fase 3](../02-laboratorios/lab01-credit-evaluation/README.md) (tu propio chart) y Fase 6 (stern).

---

# Parte A · Helm

> **En una frase:** Helm es el **gestor de paquetes de Kubernetes** (como `apt` o `npm`): instalas una aplicación completa con un comando.
>
> **Analogía:** En vez de comprar tornillos, madera y herramientas por separado, compras el **mueble de IKEA empaquetado** (*chart*) con las instrucciones y lo armas con parámetros (*values*).

## 1. Piezas

| Término | Qué es |
| --- | --- |
| **Chart** | Paquete: contiene varios manifiestos (Deployment, Service, Ingress…) como plantillas. |
| **Repositorio** | Lugar donde se publican charts (ej. el de Bitnami). Buscador: Artifact Hub. |
| **Release** | Una **instalación concreta** de un chart, con un nombre que tú eliges. |
| **Values** | Parámetros que personalizan el chart. |

```mermaid
classDiagram
    class Repositorio {
        +nombre
        +url
    }
    class Chart {
        +nombre
        +version
        +templates[]
        +values.yaml
    }
    class Release {
        +nombre
        +namespace
        +revision
    }
    class RecursosK8s {
        Deployment
        Service
        Ingress
    }
    Repositorio "1" o-- "*" Chart : publica
    Chart "1" --> "*" Release : se instala como
    Release "1" *-- "*" RecursosK8s : crea
```

## 2. Instalar Helm

```sh
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
rm get_helm.sh
```

## 3. Ciclo de vida

```sh
helm repo add podinfo https://stefanprodan.github.io/podinfo   # 1. añadir repositorio
helm repo update

helm install mi-app podinfo/podinfo                        # 2. instalar → release "mi-app"
kubectl get all                                            #    verás Deployment, ReplicaSet, Pods, Service

helm ls                                                    # 3. listar releases (-n <ns> para otro namespace)
helm uninstall mi-app                                      # 4. desinstalar TODO lo que creó
```

**Qué observarás:**
- Al instalar, el chart imprime **notas** con cómo acceder al servicio.
- Al desinstalar, los recursos desaparecen poco a poco; **si el chart creó un balanceador, es lo último** y tarda más.

> ℹ️ Muchos tutoriales usan charts de Bitnami (`bitnami/nginx`), pero desde ago-2025 su catálogo gratuito cambió y pueden fallar con `ImagePullBackOff`. Aquí usamos **podinfo**, un chart de ejemplo mantenido. Hoy se instala **Helm 4**; estos comandos son los mismos. Ver [doc 12](12-clasico-vs-actual.md).

## 🧪 Ejercicio 4A — Instalar y borrar un chart

1. Instala Helm y añade el repo de podinfo.
2. `helm install mi-app podinfo/podinfo`.
3. `kubectl get all` y localiza el Service y sus pods. Prueba: `kubectl port-forward svc/mi-app-podinfo 9898:9898` y abre `localhost:9898`.
4. `helm ls`, luego `helm uninstall mi-app` y vuelve a `kubectl get all`.
(Funciona igual en Minikube: no cuesta nada.)

**✅ Funcionó si:** tras `uninstall` no queda ningún recurso de ese release.
**Profundización:** parámetros, inspección y crear tus propios charts → [documento 10](10-helm-rbac-kustomize-terraform-cicd.md).

---

# Parte B · stern (logs de varios pods)

> **En una frase:** `kubectl logs` solo muestra **un pod**; **stern** muestra los logs de **todos los pods cuyo nombre empiece por X**, a la vez, en colores.

## 1. Problema

```sh
kubectl logs pod-a pod-b     # ❌ no permitido: hay que indicar un solo pod
```

## 2. Instalación (binario)

```sh
# Descarga el binario de la última release en GitHub (releases de stern)
chmod +x stern
sudo mv stern /usr/local/bin/stern
```

## 3. Uso

```sh
stern nginx-deployment                 # todos los pods que empiezan así; modo follow por defecto
stern -n kube-system aws-load-balancer # en otro namespace
```

- Cada pod sale con **color distinto** y su nombre al inicio de línea.
- Lo usaremos para **ver en vivo** lo que hace el AWS Load Balancer Controller mientras creamos un Ingress.

## 🧪 Ejercicio 4B — Logs de 2 pods a la vez

1. Despliega el deployment de nginx con 2 réplicas ([ejercicio 3](03-service-loadbalancer-clasico.md)).
2. Intenta `kubectl logs` con dos pods → falla.
3. Ejecuta `stern nginx-deployment` en una terminal y genera tráfico con `curl` en otra.

**✅ Funcionó si:** ves líneas de ambos pods intercaladas con colores diferentes.
