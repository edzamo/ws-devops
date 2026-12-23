# 01 · Preparar el entorno AWS 

> 🧪 **Practica este tema en:** [Lab 1 · Fase 0](../02-laboratorios/lab01-credit-evaluation/README.md#fase-0--checkpoint-no-se-rehace-solo-se-verifica) (credenciales falsas contra Floci). Con cuenta real: este documento paso a paso.

> **En una frase:** Antes de crear nada, dejas la cuenta segura (nunca trabajar como *root*) y tu terminal lista para hablar con AWS.
>
> **Analogía:** El usuario *root* es la **llave maestra del edificio**: se guarda en una caja fuerte. Para el día a día creas un **usuario con llave de administrador** que puedes revocar sin perder el edificio.

---

## 1. Qué se hace y por qué

```mermaid
sequenceDiagram
    actor Tú
    participant Root as Usuario root
    participant IAM as AWS IAM
    participant CLI as AWS CLI (terminal)
    participant STS as AWS STS
    Tú->>Root: Entro una sola vez
    Root->>IAM: Crear usuario "admin-eks"<br/>(consola + acceso programático)
    IAM-->>Tú: Access Key ID + Secret Access Key
    Tú->>Root: Cierro sesión root
    Tú->>CLI: aws configure (claves + región)
    CLI->>STS: aws sts get-caller-identity
    STS-->>Tú: UserId, Account, Arn ✅
```

| Paso | Detalle |
| --- | --- |
| Evitar root | Riesgo de seguridad; además, más adelante EKS asocia permisos al **usuario que crea el cluster**, y conviene que no sea root. |
| Usuario IAM | Nombre `admin-eks` con **contraseña** (consola) y **acceso programático** (claves). |
| Permisos | Política `AdministratorAccess` (válido para aprender; en producción, mínimo privilegio). |
| Claves | Se muestran **una sola vez**: guárdalas o descarga el CSV. **Nunca** al repositorio. |
| Región | Ejemplo con **Londres: `eu-west-2`**. Elige una y úsala siempre (los recursos son por región). |

---

## 2. Instalar AWS CLI v2

Usa siempre la **v2** y la versión más reciente de la documentación oficial.

```sh
# Linux x86_64 (los mismos tres comandos de la doc oficial)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

aws --version          # comprobar
aws help               # lista de servicios
rm -rf aws awscliv2.zip   # ya no hacen falta
```

## 3. Configurar credenciales

```sh
aws configure
# AWS Access Key ID:     <tu access key>
# AWS Secret Access Key: <tu secret>
# Default region name:   eu-west-2
# Default output format: (vacío o json)
```

**Truco — comprueba siempre quién eres:**

```sh
aws sts get-caller-identity
```

Devuelve `UserId`, `Account` y `Arn`. El `Arn` debe terminar en `user/admin-eks` (o el nombre que pusiste). Si dice `root`, estás con el usuario equivocado.

---

## 🧪 Ejercicio 1 — Entorno listo

1. Crea el usuario IAM con consola + acceso programático y `AdministratorAccess`.
2. Instala AWS CLI v2 y ejecuta `aws configure`.
3. Ejecuta `aws sts get-caller-identity`.

**✅ Sabes que funcionó si:** el `Arn` muestra tu usuario IAM y **no** `:root`.
**Reto extra:** activa MFA en root y en el usuario admin.

## Errores comunes

| Síntoma | Causa | Arreglo |
| --- | --- | --- |
| `Unable to locate credentials` | No ejecutaste `aws configure` | Hazlo, o exporta `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` |
| `InvalidClientTokenId` | Clave mal copiada | Vuelve a configurar |
| No ves tus recursos en la consola | Región distinta | Cambia arriba a la región de trabajo |
