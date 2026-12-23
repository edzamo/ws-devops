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

## 4. Variante local: el mismo flujo contra Floci (sin cuenta)

En la VM no hay cuenta real: **Floci** imita la API de AWS en `http://localhost:4566`. El flujo es el mismo de la sección 1, con una diferencia clave: hay que decirle a la CLI **a dónde** enviar las peticiones (`endpoint_url`). Sin eso, la CLI va a Amazon real.

```mermaid
sequenceDiagram
    actor Tú
    participant CLI as AWS CLI<br/>(perfil floci / floci-admin)
    participant F as Floci :4566<br/>(IAM y STS emulados)
    Tú->>F: docker compose up -d (~/lab-aws)
    Tú->>CLI: perfil "floci" = test/test + endpoint_url
    CLI->>F: sts get-caller-identity
    F-->>Tú: Arn ...:root ⚠️ (llave maestra)
    Tú->>CLI: iam create-user admin-eks + AdministratorAccess
    CLI->>F: iam create-access-key
    F-->>Tú: AccessKeyId + SecretAccessKey (falsas)
    Tú->>CLI: perfil "floci-admin" con esas claves
    CLI->>F: sts get-caller-identity
    F-->>Tú: Arn ...:user/admin-eks ✅
```

```sh
# 1. Levantar el emulador (compose con versión fija, fuera del repo)
cd ~/lab-aws && docker compose up -d

# 2. Perfil "floci": credenciales de prueba + endpoint del emulador
aws configure set aws_access_key_id test --profile floci
aws configure set aws_secret_access_key test --profile floci
aws configure set region us-east-1 --profile floci
aws configure set output json --profile floci
aws configure set endpoint_url http://localhost:4566 --profile floci
export AWS_PROFILE=floci
aws sts get-caller-identity        # Arn ...:root → en AWS real, señal de alarma

# 3. Usuario de trabajo (no root), igual que en la sección 1
aws iam create-user --user-name admin-eks
aws iam attach-user-policy --user-name admin-eks \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam create-access-key --user-name admin-eks   # copia AccessKeyId y SecretAccessKey

# 4. Perfil "floci-admin" con esas claves (reemplaza los valores, sin < >)
aws configure set aws_access_key_id AKIA...EJEMPLO --profile floci-admin
aws configure set aws_secret_access_key 'secreto-con-símbolos' --profile floci-admin
aws configure set region us-east-1 --profile floci-admin
aws configure set output json --profile floci-admin
aws configure set endpoint_url http://localhost:4566 --profile floci-admin
export AWS_PROFILE=floci-admin
aws sts get-caller-identity        # Arn ...:user/admin-eks ✅
```

| Concepto | Qué es | Dónde vive |
| --- | --- | --- |
| **Perfil** | Un juego con nombre de credenciales + región + endpoint | `~/.aws/credentials` (claves) y `~/.aws/config` (región, salida, endpoint) |
| `AWS_PROFILE` | Qué perfil usa la terminal actual | Variable de entorno; **solo dura en esa terminal** (no la pongas en `~/.bashrc`) |
| `endpoint_url` | A qué servidor van las peticiones | Lo **único** que distingue Floci de AWS real |
| `default` | El perfil que se usa si no eliges otro | Déjalo limpio (`us-east-1`, `json`) para el día que uses una cuenta real |

> ⚠️ **Floci guarda el estado en memoria.** Si lo reinicias (`docker compose down`, reinicio de la VM), `admin-eks` desaparece y `floci-admin` da `InvalidClientTokenId`: repite los pasos 3 y 4. Los perfiles en `~/.aws/` sí sobreviven.
>
> 🏦 **En un banco:** un perfil por ambiente (`dev`, `qa`, `prod`) y `aws sts get-caller-identity` antes de cualquier operación destructiva. Una clave real pegada en un chat, ticket o log se considera **filtrada**: se desactiva (`aws iam update-access-key --status Inactive`) y se rota. Mejor aún: credenciales temporales (SSO, `aws login`, roles) en vez de claves fijas.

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
| `Could not connect to the endpoint URL: "https://sts.ec.amazonaws.com/"` | Región inventada (`ec`) y sin `endpoint_url`: la CLI arma una URL de AWS real que no existe | Región válida (`us-east-1`) y, para Floci, `endpoint_url http://localhost:4566` (sección 4) |
| Salida rara o error de formato | `output` con valor no válido | Solo `json`, `text`, `table`, `yaml`, `yaml-stream` |
| `No such file or directory` al configurar una clave | Copiaste el marcador `<AccessKeyId>` tal cual: bash lee `<` como "entrada desde archivo" | Reemplaza el marcador completo por el valor, sin `< >` |
| `Arn` termina en `:root` | Estás con la llave maestra (en Floci, `test/test` = root) | Crea el usuario de trabajo y su perfil (sección 4, pasos 3-4) |
| `Could not connect ... localhost:4566` | Floci apagado | `cd ~/lab-aws && docker compose up -d` |
