# 02 · OpenTofu vs Terraform e instalación en Linux

> **En una frase:** son la misma herramienta con distinta licencia. **Elige OpenTofu como principal** (open source real) y mantén Terraform solo para comparar.
>
> 🧪 **Practica en:** [Lab 2 · Fase 7](../../03-aws-eks/02-laboratorios/lab02-opentofu/README.md) (comparación) y toda la Fase 1 (instalación).

## 1. Diferencias

| | Terraform | OpenTofu |
| --- | --- | --- |
| Licencia | BSL 1.1 desde la 1.6 (la 1.5.x fue la última MPL) | **MPL 2.0** |
| Gobierno | HashiCorp (hoy parte de IBM) | Linux Foundation / **CNCF** |
| Comando | `terraform` | `tofu` |
| Archivos | `.tf` | Los mismos |
| Cuándo | Empresa que ya lo usa o exige soporte HashiCorp | Proyecto nuevo, open source, sin dependencia de un proveedor |

Para aprender, ambos sirven. La licencia BSL **no te impide** usar Terraform en tu trabajo o en laboratorios; limita ofrecer un producto competidor.

## 2. ¿Se puede instalar Terraform en Linux?

Sí, y **pueden convivir** en la misma VM (`tofu` y `terraform` son binarios distintos).

```bash
# --- OpenTofu (instalador oficial: léelo antes de ejecutarlo) ---
curl --proto '=https' --tlsv1.2 -fsSL https://get.opentofu.org/install-opentofu.sh -o install-opentofu.sh
less install-opentofu.sh                       # revisa el script
chmod +x install-opentofu.sh
./install-opentofu.sh --install-method deb     # en Ubuntu/Debian
tofu version

# --- Terraform (repositorio apt oficial de HashiCorp) ---
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
terraform version
```
> Confirma los comandos en la documentación oficial de cada proyecto (cambian). La serie actual de OpenTofu es la **1.13** (dic-2026); revisa la última en su página de *releases*.

## 3. Convivir sin problemas

| Riesgo | Cómo evitarlo |
| --- | --- |
| Mezclar herramientas sobre el mismo state | Un state = una herramienta |
| `required_version` solo para Terraform | Ajusta la restricción si usas `tofu` |
| `.terraform.lock.hcl` con registros distintos | Genera el lock con la herramienta que usarás |
| Funciones exclusivas (cifrado de state en OpenTofu, etc.) | Si las usas, no hay vuelta atrás fácil a Terraform |
