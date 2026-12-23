# 14 · Glosario por capas: los términos que un desarrollador no suele ver

> **Para qué:** quien desarrolla suele vivir en la capa de **aplicación** ("subo el pod, test y se fue"). Un arquitecto ve **todas las capas**: de dónde llega la petición, por qué red viaja, quién la cifra, quién la deja pasar. Este glosario ordena esos términos **de afuera hacia adentro**, como viaja una petición.
>
> **Cómo leerlo:** una definición en una frase, una analogía bancaria y dónde lo practicas. La profundidad está en el [documento 13](13-decisiones-de-arquitectura.md) y en los documentos de cada tema.

```mermaid
flowchart TB
    subgraph L1["1 · Internet y nombres"]
        DNS[DNS / Route 53] --> TLS[TLS / HTTPS · ACM]
    end
    subgraph L2["2 · Borde: quién entra"]
        WAF[WAF] --> ALB[ALB / NLB]
    end
    subgraph L3["3 · Red privada"]
        VPC[VPC · subnets · AZ] --> SG[Security Groups]
    end
    subgraph L4["4 · Cómputo y cluster"]
        EC2[EC2 · nodos] --> EKS[EKS] --> POD[Pods]
    end
    subgraph L5["5 · Servicios administrados"]
        ECR[ECR] --- RDS[RDS] --- SM[Secrets Manager] --- S3[S3]
    end
    subgraph L6["6 · Identidad y operación"]
        IAM[IAM · ARN · STS] --- CW[CloudWatch] --- SRE[SRE]
    end
    L1 --> L2 --> L3 --> L4 --> L5
    L6 -.cruza todas.- L4
```

---

## 1 · Internet y nombres

| Término | Qué es (en una frase) | Analogía bancaria | Dónde lo practicas |
| --- | --- | --- | --- |
| **DNS** (*Domain Name System*) | Traduce un nombre (`credito.banco.com`) a una IP | La guía telefónica: buscas "Banco" y te da el número | `/etc/hosts` en el lab 04 |
| **Route 53** | El DNS administrado de AWS (zonas, registros, salud) | La guía telefónica oficial del banco | Doc [06](06-external-dns-y-ebs-csi.md) · Lab 1 F5 (External DNS) |
| **HTTP / HTTPS** | El protocolo de la web; HTTPS = HTTP **dentro de TLS** | Carta abierta vs carta en sobre sellado | Todo el lab |
| **TLS** (*Transport Layer Security*) | Cifra la conexión y **prueba la identidad del servidor** con un certificado. Antes se llamaba SSL | El sobre sellado **más** la credencial del cartero: nadie lee la carta y sabes que es el banco de verdad | Lab 1 F5 (anotaciones de ALB con certificado) |
| **Certificado** | Documento digital firmado por una autoridad (CA) que dice "este dominio es de quien dice ser" | La cédula del sitio web, emitida por el Registro Civil (la CA) | Ídem |
| **ACM** (*AWS Certificate Manager*) | Emite y **renueva solo** certificados TLS para ALB y CloudFront | El Registro Civil que además te renueva la cédula sin que vayas | Doc [05](05-aws-load-balancer-controller.md) · Lab 1 F5 |
| **Terminar TLS** | El punto donde se descifra la conexión (normalmente el ALB) | La ventanilla donde se abre el sobre | Doc 13 §9 |

## 2 · Borde: quién entra y a dónde va

| Término | Qué es | Analogía | Dónde |
| --- | --- | --- | --- |
| **Balanceador de carga** | Reparte peticiones entre varias réplicas y deja de enviar a las que están mal | El recepcionista que reparte clientes entre ventanillas abiertas | Lab 1 F1 |
| **ALB** (*Application Load Balancer*) | Balanceador de **capa 7** (HTTP): enruta por **ruta** (`/v1`) o **dominio**; termina TLS | Recepcionista que **lee tu ticket** y te manda a la ventanilla correcta | Docs [03](03-service-loadbalancer-clasico.md), [05](05-aws-load-balancer-controller.md) · Lab 1 F5 |
| **NLB** (*Network Load Balancer*) | Balanceador de **capa 4** (TCP/UDP): reparte conexiones sin leer HTTP; muy rápido | Torniquete que reparte gente sin preguntar a qué viene | Doc 03 (`Service type: LoadBalancer`) |
| **Listener** / **regla** / **target group** | Puerto donde escucha el ALB / condición (ruta, dominio) / grupo de destinos (IPs de pods) | Ventanilla abierta / letrero "créditos →" / los cajeros de esa fila | Lab 1 F5 |
| **WAF** (*Web Application Firewall*) | Filtra peticiones maliciosas (inyección SQL, bots) **antes** del ALB | El guardia que revisa bolsos en la entrada | Conceptual (doc 13 §9) |
| **Ingress** | Objeto de Kubernetes que **declara** reglas de entrada HTTP; un *controller* las hace realidad (NGINX en Minikube, ALB en EKS) | La orden escrita al recepcionista | Lab 04 · Lab 1 F5 |
| **Norte-sur / este-oeste** | Tráfico Internet ↔ cluster / tráfico pod ↔ pod | Clientes entrando / empleados entre oficinas | Doc 13 §9 |

## 3 · Red privada

| Término | Qué es | Analogía | Dónde |
| --- | --- | --- | --- |
| **VPC** (*Virtual Private Cloud*) | Tu **red privada** dentro de AWS, aislada de las demás. **No es una máquina virtual** | La urbanización cerrada donde están tus edificios | Lab 2 (lectura del módulo de EKS) |
| **Subnet** (pública / privada) | Un tramo de la VPC; la pública tiene salida directa a Internet, la privada no | Calles con salida a la avenida vs calles internas | Lab 2 F6 |
| **AZ** (*Availability Zone*) | Uno o más centros de datos separados dentro de una región | Dos sucursales en barrios distintos: si una se inunda, la otra sigue | Doc [02](02-crear-cluster-eks.md) |
| **Región** | Zona geográfica con varias AZ (`us-east-1`) | La ciudad | Doc [01](01-preparar-entorno-aws.md) |
| **SG** (*Security Group*) | Firewall **por recurso**: qué puertos y desde dónde se aceptan | El guardia de **cada** puerta, con su lista de quién pasa | Lab 2 |
| **NAT Gateway** | Deja que lo privado **salga** a Internet (descargar imágenes) sin que nadie **entre** | La garita de salida: sales, pero no entra nadie por ahí | Doc 00 (costo) |
| **CIDR** (`10.0.0.0/16`) | Forma de escribir un rango de IPs | El rango de números de casa de la urbanización | Lab 2 |

## 4 · Cómputo y cluster

| Término | Qué es | Analogía | Dónde |
| --- | --- | --- | --- |
| **EC2** | Máquina virtual de AWS | Una oficina alquilada | Doc 02 |
| **Nodo** | Máquina (normalmente EC2) donde corren pods | Una sucursal | `02-kubernetes` |
| **EKS** | Kubernetes administrado: AWS opera el *control plane* | La gerencia la pone AWS; tú pones las sucursales | Doc 02 · Floci (k3s) |
| **Fargate** | Cómputo **sin servidores que administrar**: AWS pone la máquina por pod | Pagas por cajero por hora, sin alquilar la oficina | Doc [07](07-autoescalado-y-fargate.md) |
| **Karpenter / Cluster Autoscaler** | Agregan o quitan **nodos** según los pods pendientes | El gerente que abre otra sucursal cuando hay fila | Doc 07 |
| **ECS** | El orquestador de contenedores **propio** de AWS (alternativa a EKS) | Otra cadena de sucursales con su propio reglamento | Doc [09](09-ecs-y-fargate.md) |

## 5 · Servicios administrados

| Término | Qué es | Analogía | Dónde |
| --- | --- | --- | --- |
| **ECR** (*Elastic Container Registry*) | Registro **privado** de imágenes de contenedor (como Docker Hub, pero tuyo) | La bodega interna del banco | Lab 1 **F2** (Floci) |
| **RDS / Aurora** | Base de datos relacional administrada (backups, réplicas, parches) | La bóveda que mantiene una empresa especializada | Doc 13 §3 |
| **EBS** | Disco de bloque para una EC2 o un PVC | El archivador de una oficina | Doc 06 |
| **S3** | Almacenamiento de objetos (archivos) prácticamente ilimitado | El archivo central | Floci · Lab 2 (state remoto) |
| **Secrets Manager** | Guarda y **rota** secretos (contraseñas, claves) | La caja de seguridad con cambio automático de combinación | Doc 13 §5 |

## 6 · Identidad y operación (cruzan todas las capas)

| Término | Qué es | Analogía | Dónde |
| --- | --- | --- | --- |
| **IAM** | Quién eres y qué puedes hacer en AWS (usuarios, roles, políticas JSON) | Recursos humanos + el reglamento de firmas | Doc 01 §4 · Doc 13 §1 |
| **ARN** | Identificador único de cualquier recurso | El número de cédula | Doc 13 §1 |
| **STS** | Emite credenciales **temporales**; `get-caller-identity` = "¿quién soy?" | El gafete de visitante que vence | Lab 1 F0 |
| **Pod Identity / IRSA** | Rol IAM para un pod, sin claves dentro | El gafete que trae cada cajero, emitido por RR.HH. | Lab 1 F5 |
| **RBAC** | Permisos **dentro** de Kubernetes | Qué puede hacer cada empleado dentro de la sucursal | Lab 1 F7 |
| **CloudWatch** | Métricas, logs y alarmas de AWS | Las cámaras y el tablero de la sala de control | Lab 1 F6 |
| **SRE** (*Site Reliability Engineering*) | Disciplina que opera sistemas con prácticas de ingeniería: SLO, error budget, postmortems | El equipo que garantiza que las sucursales abran todos los días | Conceptual |
| **SLA / SLO / SLI** | Compromiso con el cliente / objetivo interno / la métrica medida | "Abrimos 99,9 %" / "apuntamos a 99,95 %" / el % real medido | Conceptual |

---

## Autoevaluación rápida

<details><summary>❓ Pon a prueba el glosario</summary>

1. **¿VPC es una máquina virtual?** No: es la red privada. La máquina virtual es EC2.
2. **¿Qué diferencia a un ALB de un NLB?** El ALB entiende HTTP (enruta por ruta o dominio y termina TLS); el NLB reparte conexiones TCP sin leerlas.
3. **¿Qué dos cosas da TLS?** Confidencialidad (cifrado) y autenticidad del servidor (certificado).
4. **¿Para qué sirve ACM si ya tengo un certificado?** Para que AWS lo emita y **renueve solo**: los certificados vencidos son una causa clásica de caídas.
5. **¿Security Group o NetworkPolicy?** SG filtra en la red de AWS (por recurso); NetworkPolicy filtra entre pods dentro del cluster. Se complementan.

</details>

## Registro

| Fecha | Origen | Qué se agregó |
| --- | --- | --- |
| 2026-12-23 | Lab 1 · F0 (dudas de términos: ALB, TLS, VPC, "SR" = ECR, DNS) | Versión inicial por capas |
