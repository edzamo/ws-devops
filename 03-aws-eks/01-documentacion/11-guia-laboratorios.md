# 11 · Conceptos de las prácticas en la nube (ACM, cert-manager, ALB vs nginx)

> 🧪 **Practica este tema en:** los laboratorios reales de esta carpeta: [Lab 1](../02-laboratorios/lab01-credit-evaluation/README.md) y [Lab 2](../02-laboratorios/lab02-opentofu/README.md). Esta guía solo explica conceptos (ACM, cert-manager, ALB vs nginx).

> **Referencia.** Las 6 prácticas del curso original y los conceptos que traen. Nuestros laboratorios (Lab 1 y Lab 2) las reemplazan con la app propia; aquí queda lo que vale la pena entender.

## 1. Las prácticas del curso original (referencia)

```mermaid
flowchart LR
    L1[Lab 1<br/>Docker + Supervisor<br/>+ Compose + MySQL] --> L2[Lab 2<br/>Minikube]
    L2 --> L3[Lab 3<br/>EKS + ALB + DNS + SSL]
    L3 --> L4[Lab 4<br/>nginx ingress + Let's Encrypt]
    L1 --> L5[Lab 5<br/>ECR]
    L5 --> L6[Lab 6<br/>Helm]
```

| Lab | Qué practicas | Dónde se hace | Costo |
| --- | --- | --- | --- |
| **1** | Imagen Docker, **Supervisor** (varios procesos en un contenedor), **Docker Compose**, MySQL | Tu VM | Gratis |
| **2** | Desplegar la app del lab 1 en **Minikube** | Tu VM | Gratis |
| **3 · P1** | App en EKS con **ALB + External DNS** (dominio automático) | AWS | 💰 Cluster + ALB + dominio |
| **3 · P2** | Lo anterior + **HTTPS con ACM** (certificado de AWS) | AWS | 💰 Igual + certificado (ACM público es gratis) |
| **4** | **nginx Ingress Controller** + **Let's Encrypt** (cert-manager) en vez de ALB | AWS | 💰 Cluster + NLB/ELB |
| **5** | **ECR**: subir la imagen y usarla desde EKS | AWS | 💰 Bajo (ECR) |
| **6** | **Helm**: empaquetar la app y desplegarla | Minikube o AWS | Gratis en Minikube |

> ⚠️ **Lab 4:** `ingress-nginx` fue **retirado en marzo 2026** (sin parches de seguridad). Hazlo para entender el concepto (Ingress controller + cert-manager + Let's Encrypt), pero para producción mira **Gateway API**. Detalle en [doc 12](12-clasico-vs-actual.md). En los labs con Helm, evita charts de Bitnami (usa otro chart de ejemplo).

## 2. Conceptos nuevos que aparecen

| Concepto | Una línea |
| --- | --- |
| **Supervisor** | Programa que arranca y vigila varios procesos en un mismo contenedor (ej. nginx + php-fpm). Útil de conocer; la práctica recomendada es **un proceso por contenedor**. |
| **Docker Compose** | Define varios contenedores (app + base de datos) en un YAML y los levanta juntos. |
| **ACM** | AWS Certificate Manager: certificados SSL gratuitos para ALB/CloudFront; se **validan por DNS**. |
| **cert-manager + Let's Encrypt** | Pide y **renueva** certificados gratis dentro de Kubernetes; se usa con nginx Ingress. |

```mermaid
flowchart TB
    subgraph A["Lab 3: ALB + ACM"]
        U1[Usuario] -->|HTTPS| ALB1[ALB con cert de ACM] --> P1[Pods HTTP]
    end
    subgraph B["Lab 4: nginx + Let's Encrypt"]
        U2[Usuario] -->|HTTPS| LB[NLB/ELB] --> NGX[nginx Ingress<br/>cert de Let's Encrypt] --> P2[Pods]
    end
```

| | ALB + ACM | nginx + Let's Encrypt |
| --- | --- | --- |
| Quién termina el HTTPS | **AWS** (en el balanceador) | **Tu cluster** (nginx) |
| Certificados | ACM (solo en servicios AWS) | Let's Encrypt (en cualquier nube) |
| Balanceador | Uno por Ingress/grupo | Uno solo para todo nginx |
| Portable a otra nube | ❌ | ✅ |

## 3. Checklist antes de cada lab en AWS

- [ ] `aws sts get-caller-identity` muestra tu usuario IAM
- [ ] Región correcta (`eu-west-2`)
- [ ] Cluster creado y `kubectl get nodes` en `Ready`
- [ ] Tienes dominio y zona en Route 53 (labs 3 y 4)
- [ ] Sabes cómo **limpiar** (Ingress → Services → cluster)
- [ ] Reservaste una sesión corta (2-3 h) para no dejar nada encendido

## 4. Orden recomendado (sin gastar)

1. Labs **1, 2 y 6** completos en tu VM/Minikube.
2. Labs 3-5: **leer** y hacer **una sola sesión en AWS** que cubra 3, 4 y 5 seguidos.
