# 06 · External DNS y EBS CSI

> 🧪 **Practica este tema en:** [Lab 1 · Fase 5](../02-laboratorios/lab01-credit-evaluation/README.md) (anotación de DNS) y Fase 1 (PVC de Postgres como volumen persistente).

---

# Parte A · External DNS

> **En una frase:** Un pod que **crea y actualiza registros en Route 53** automáticamente a partir de tus Ingress/Services.
>
> **Analogía:** La **guía telefónica que se actualiza sola**: si el ALB cambia de número (DNS), el controlador corrige la entrada.

**Problema que resuelve:** cada vez que recreas un ALB cambia su nombre DNS. Apuntar tu dominio a mano se rompe.

```mermaid
sequenceDiagram
    actor Dev
    participant K as Kubernetes
    participant ED as External DNS (pod)
    participant R53 as Route 53
    participant ALBC as ALB Controller
    Dev->>K: Ingress con host app.midominio.com
    ALBC->>K: Crea ALB y escribe su DNS en el Ingress
    ED->>K: Observa Ingress
    ED->>R53: Crea registro app.midominio.com → ALB (alias/CNAME)
    Dev->>K: Borra el Ingress
    ED->>R53: Elimina el registro
```

> ⚠️ **Actualizado:** hoy se prefiere **Pod Identity** para el rol (ver [doc 12](12-clasico-vs-actual.md)) y existe un **add-on comunitario de EKS** de external-dns que evita el Helm manual. En Auto Mode, el EBS CSI ya viene gestionado.

**Receta (mismo patrón que el ALB Controller):**
1. Tener una **zona hospedada** en Route 53 (dominio propio).
2. Política IAM con permisos sobre Route 53.
3. `eksctl create iamserviceaccount` → rol ligado a un ServiceAccount.
4. Instalar con Helm (chart de External DNS) apuntando a tu dominio.
5. En el Ingress, indicar `host: app.midominio.com`.

```yaml
spec:
  ingressClassName: alb
  rules:
    - host: app.midominio.com      # External DNS lee esto
      http: { paths: [{ path: /, pathType: Prefix, backend: { service: { name: nginx-svc, port: { number: 80 } } } }] }
```

### 🧪 Ejercicio 6A
1. Con el [ALB Controller](05-aws-load-balancer-controller.md) funcionando, instala External DNS.
2. Añade `host:` a tu Ingress.
3. `dig app.midominio.com` o abre la URL.
4. Borra y recrea el Ingress: el registro se **actualiza solo**.

**✅ Funcionó si:** el dominio responde tras recrear el ALB sin tocar Route 53 a mano.
*Sin dominio propio no podrás hacer este ejercicio en real; solo estúdialo.*

---

# Parte B · EBS con EBS CSI Controller

> **En una frase:** Permite que un pod pida un **disco persistente** y AWS lo cree como volumen **EBS** automáticamente.
>
> **Analogía:** Un **pendrive que se crea al pedirlo** y viaja con la app aunque el pod muera.

```mermaid
classDiagram
    class Pod
    class PVC {
        +storageClassName
        +storage: 5Gi
    }
    class StorageClass {
        +provisioner: ebs.csi.aws.com
        +type: gp3
    }
    class PV
    class EBS_AWS["Volumen EBS (AWS)"]
    Pod --> PVC : monta
    PVC --> StorageClass : pide a
    StorageClass ..> PV : crea dinámicamente
    PV --> EBS_AWS : respaldado por
```

Puntos clave:
- Requiere instalar el **driver EBS CSI** (add-on de EKS) con su rol IAM (mismo patrón IRSA).
- Un EBS vive en **una sola zona (AZ)**: el pod solo puede reprogramarse en esa AZ.
- Modo `ReadWriteOnce`: un nodo a la vez. (Para compartir entre nodos: EFS.)
- Si borras el PVC y la política es `Delete`, **el disco se borra**.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: datos }
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: gp3          # nombre según tu StorageClass
  resources: { requests: { storage: 5Gi } }
```

### 🧪 Ejercicio 6B
1. Instala el add-on EBS CSI con su rol.
2. Crea un PVC y un pod que escriba un archivo en el volumen.
3. Borra el pod, créalo de nuevo → el archivo **sigue ahí**.
4. Limpieza: borra pod → PVC → comprueba en EC2 → Volumes que el disco desaparece.

**✅ Funcionó si:** los datos sobreviven al reinicio del pod.
