# 02 · Laboratorios de OpenTofu / Terraform

> **No hay laboratorios duplicados.** La práctica principal es el **[Lab 2 · OpenTofu](../../03-aws-eks/02-laboratorios/lab02-opentofu/README.md)** de `03-aws-eks`, porque usa la infraestructura de la app `poc-credit-evaluation`. El código que escribas va en `04-terraform/lab-credit-evaluation/`.

## Orden

| Paso | Qué | Dónde |
| --- | --- | --- |
| 1 | Leer [01 · Conceptos](../01-documentacion/01-conceptos-y-flujo.md) y [02 · OpenTofu vs Terraform](../01-documentacion/02-opentofu-vs-terraform-e-instalacion.md) | Aquí |
| 2 | Lab 2 · Fases 1-5 (fundamentos, AWS emulada, state remoto, módulos, Helm+K8s) | `03-aws-eks` |
| 3 | Lab 2 · Fases 6-8 (EKS/ECS, comparación, CI/CD) | `03-aws-eks` |
| 4 | Leer [03 · Multinube](../01-documentacion/03-multinube-aws-azure-gcp.md) y hacer el ejercicio de abajo | Aquí |

## Ejercicio extra · Traducir a Azure y GCP (sin cuenta, solo `validate`)

**Objetivo:** comprobar que la habilidad es portable. Tomas lo que hiciste para AWS en la Fase 2 y lo reescribes con otro provider.

```text
04-terraform/lab-credit-evaluation/
├── 06-azure-traduccion/    # TODO: provider azurerm + los recursos equivalentes
└── 07-gcp-traduccion/      # TODO: provider google + los recursos equivalentes
```

| Recurso del Lab 2 (AWS) | Azure | GCP |
| --- | --- | --- |
| 3 repos ECR (`for_each`) | `azurerm_container_registry` (1 registro; las "carpetas" son rutas) | `google_artifact_registry_repository` |
| Bucket de documentos | Storage account + container | `google_storage_bucket` |
| Cola de eventos | Service Bus queue | Pub/Sub topic + subscription |
| Rol "orquestador lee bucket y cola" | Role assignment sobre una identidad administrada | IAM binding sobre una service account |
| State | Backend `azurerm` | Backend `gcs` |

```bash
tofu init && tofu validate     # valida sintaxis y atributos; no necesita credenciales para validate
# tofu plan exigiría credenciales reales: NO se ejecuta en este laboratorio
```

**Preguntas:** ¿qué parte del código se reutilizó tal cual (variables, `for_each`, estructura de módulos)? ¿Qué cambió (nombres, atributos obligatorios, el concepto de *resource group* en Azure)?

**✅ Funcionó si:** ambos directorios pasan `tofu validate` y puedes explicar por qué **no** son intercambiables entre sí.

## ¿Hace falta un curso?

No para empezar. Orden recomendado:
1. Este material + el Lab 2 (cubre el 80 % del uso diario).
2. La documentación oficial y los tutoriales de OpenTofu (los tutoriales de HashiCorp Developer también sirven: el lenguaje es el mismo).
3. Solo si tu trabajo lo pide: **Terraform Associate** (examen de HashiCorp) o la formación de la Linux Foundation sobre OpenTofu. Verifica en las páginas oficiales qué versión del examen está vigente y el precio **antes** de decidir; en tu roadmap la prioridad de certificación es la de Azure.
