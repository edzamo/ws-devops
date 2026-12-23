# 01 · Conceptos y flujo de trabajo

> **En una frase:** Terraform/OpenTofu compara **lo que escribiste** (código) con **lo que existe** (state) y calcula los cambios mínimos para igualarlos.
>
> **Analogía:** el **inventario de una bodega**. Tú escribes la lista de lo que *debe* haber; la herramienta cuenta lo que *hay* y solo compra o retira la diferencia.

> 🧪 **Practica en:** [Lab 2 · Fases 1-4](../../03-aws-eks/02-laboratorios/lab02-opentofu/README.md).

## 1. Las piezas

| Pieza | Qué es | Ejemplo |
| --- | --- | --- |
| **Provider** | Plugin que habla con una API | `aws`, `azurerm`, `google`, `kubernetes`, `helm` |
| **Resource** | Algo que se crea y gestiona | `aws_ecr_repository`, `azurerm_container_registry` |
| **Data source** | Algo que solo se **lee** | Una VPC que ya existe |
| **Variable / Output** | Entrada y salida del código | `variable "env"`, `output "registry_url"` |
| **State** | Archivo con lo que la herramienta cree que existe | `terraform.tfstate` (puede contener secretos) |
| **Módulo** | Carpeta de `.tf` reutilizable | `modules/ecr-repo` |
| **Backend** | Dónde se guarda el state | Local, S3, Azure Blob, GCS |

```mermaid
classDiagram
    class Configuracion {
        +providers
        +variables
        +resources
        +outputs
    }
    class Modulo {
        +inputs
        +outputs
    }
    class State {
        +recursos conocidos
        +backend: local|S3|Blob|GCS
    }
    class Provider {
        +aws|azurerm|google|kubernetes|helm
    }
    class NubeReal {
        AWS / Azure / GCP / Minikube
    }
    Configuracion "1" o-- "*" Modulo : llama
    Configuracion --> Provider : usa
    Provider ..> NubeReal : API
    Configuracion ..> State : compara con
```

## 2. El ciclo

```mermaid
sequenceDiagram
    actor Dev
    participant T as tofu / terraform
    participant S as State
    participant N as Nube (o emulador)
    Dev->>T: init (descarga providers)
    Dev->>T: plan
    T->>S: ¿qué creo que existe?
    T->>N: ¿qué existe de verdad? (refresh)
    T-->>Dev: diferencia: + crear · ~ modificar · - destruir
    Dev->>T: apply
    T->>N: ejecuta solo la diferencia
    T->>S: actualiza el state
    Dev->>T: destroy (limpieza)
```

| Símbolo del plan | Significa |
| --- | --- |
| `+` | Se creará |
| `~` | Se modificará en sitio |
| `-/+` | Se **destruirá y recreará** (¡cuidado con bases de datos!) |
| `-` | Se destruirá |

## 3. Reglas de oro

1. **Nunca** edites el state a mano.
2. **Siempre** lee el `plan` antes del `apply`.
3. Un state compartido necesita **backend remoto con bloqueo**.
4. **Sin secretos** en el código ni en Git; usa variables `sensitive` y el gestor de secretos de la nube.
5. Un solo state por ambiente/capa (red, cluster, app) para limitar el daño de un error.
6. *Drift* = alguien cambió la nube a mano. `plan` lo detecta; la solución es volver al código, no al clic.

## 4. ¿Con Terraform "hacemos todo"?

| Tarea | ¿Terraform/OpenTofu? | Mejor complemento |
| --- | --- | --- |
| Red, cluster, registros, bases de datos, colas, DNS, IAM | ✅ Su fuerte | — |
| Instalar add-ons con Helm | ✅ (`helm_release`) | GitOps (Argo CD/Flux) para el día a día |
| Desplegar la app en cada commit | ⚠️ Posible, pero no ideal | Pipeline CI/CD + Helm/Kustomize |
| Configurar el interior de servidores (paquetes, archivos) | ⚠️ Débil | Ansible |
| Datos de la aplicación | ❌ | Migraciones (Flyway/Liquibase) |

> **Regla práctica:** Terraform crea **la infraestructura**; el pipeline y GitOps despliegan **la aplicación**.
