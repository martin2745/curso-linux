# Script de creación de usuarios

## Índice

1. [Objetivo](#1-objetivo)
2. [Fichero de entrada: usuarios.csv](#2-fichero-de-entrada-usuarioscsv)
3. [Script de creación: crear-samba-users.sh](#3-script-de-creación-crear-samba-userssh)
4. [Script de borrado: borrar-samba-users.sh](#4-script-de-borrado-borrar-samba-userssh)
5. [Posibles mejoras](#5-posibles-mejoras)

---

## 1. Objetivo

En un centro educativo o en una empresa es inviable crear cientos de cuentas a mano, una a una, desde las RSAT o con `samba-tool`. Lo habitual es **automatizar el alta masiva** de usuarios y grupos a partir de un fichero **CSV**, como el que se puede exportar de la aplicación de gestión del centro.

En este documento hay dos *scripts* de Bash: uno da de alta los usuarios del fichero y los añade a su grupo, y el otro hace el proceso inverso. Se ejecutan como `root` en el controlador de dominio.

---

## 2. Fichero de entrada: usuarios.csv

**SERVIDOR**

La primera línea del fichero es la cabecera, y cada una de las siguientes describe un usuario, con los campos separados por comas:

```bash
root@dc:~/scripts# cat usuarios.csv
usuario,password,shell,grupo
juan.perez,abc123.,/bin/bash,clase1
maria.gomez,abc123.,/bin/bash,clase1
luis.rodriguez,abc123.,/bin/bash,clase2
ana.martinez,abc123.,/bin/bash,clase2
carlos.sanchez,abc123.,/bin/bash,clase1
```

| Campo | Descripción |
|-------|-------------|
| `usuario` | Nombre de inicio de sesión |
| `password` | Contraseña inicial. Debe cumplir la política de contraseñas del dominio (documento 08, apartado 5) |
| `shell` | Shell del usuario en los equipos Linux del dominio |
| `grupo` | Grupo al que pertenece, por ejemplo su clase o su departamento |

> **Importante:** Si el CSV se ha creado o editado en Windows, sus líneas terminan con `\r\n` en lugar de `\n`. Ese `\r` invisible quedaría pegado al último campo (el grupo se llamaría `clase1\r`), así que los *scripts* lo eliminan.

---

## 3. Script de creación: crear-samba-users.sh

**SERVIDOR**

Para cada línea del CSV, el *script* crea el grupo si todavía no existe, crea el usuario si no existe y lo añade a su grupo:

```mermaid
flowchart TB
    A["Leer la siguiente línea<br>de usuarios.csv"] --> B{"¿Existe el grupo?"}
    B -->|"No"| C["samba-tool group add"]
    B -->|"Sí"| D{"¿Existe el usuario?"}
    C --> D
    D -->|"Sí"| E["Anotar en el registro<br>que ya existía"]
    D -->|"No"| F["samba-tool user create"]
    F --> G["samba-tool group addmembers"]
    E --> H{"¿Quedan líneas?"}
    G --> H
    H -->|"Sí"| A
    H -->|"No"| I["Fin"]
```

```bash
#!/bin/bash

## VARIABLES
ARCHIVO='usuarios.csv'
ARCHIVODELOG='samba_usuarios.log'

## main()
echo "--- Inicio del proceso: $(date) ---" >> "$ARCHIVODELOG"

# tail -n +2 salta la cabecera; tr -d '\r' quita los finales de línea de Windows
tail -n +2 "$ARCHIVO" | tr -d '\r' | while IFS=',' read -r USUARIO PASSWORD SHELL_PATH GRUPO
do
  # Se ignoran las líneas vacías
  [ -z "$USUARIO" ] && continue

  # 1. GRUPO: se crea si no existe
  if ! samba-tool group show "$GRUPO" > /dev/null 2>&1; then
    echo "El grupo $GRUPO no existe. Creando..." >> "$ARCHIVODELOG"
    samba-tool group add "$GRUPO" >> "$ARCHIVODELOG" 2>&1
  fi

  # 2. USUARIO: se crea si no existe y se añade a su grupo
  if samba-tool user show "$USUARIO" > /dev/null 2>&1; then
    echo "El usuario $USUARIO ya existe en el dominio" >> "$ARCHIVODELOG"
  elif samba-tool user create "$USUARIO" "$PASSWORD" --login-shell="$SHELL_PATH" >> "$ARCHIVODELOG" 2>&1; then
    samba-tool group addmembers "$GRUPO" "$USUARIO" >> "$ARCHIVODELOG" 2>&1
    echo "[OK] Usuario $USUARIO creado y añadido a $GRUPO"
  else
    echo "[ERROR] Falló la creación de $USUARIO" | tee -a "$ARCHIVODELOG"
  fi
done

echo "Proceso finalizado. Revisa $ARCHIVODELOG"
```

| Parte del *script* | Qué hace |
|--------------------|----------|
| `tail -n +2 "$ARCHIVO"` | Muestra el fichero a partir de la segunda línea, es decir, sin la cabecera |
| `tr -d '\r'` | Borra los caracteres de retorno de carro de los ficheros creados en Windows |
| `while IFS=',' read -r USUARIO PASSWORD SHELL_PATH GRUPO` | Lee cada línea y reparte sus campos en las cuatro variables, usando la coma como separador (`IFS`). `-r` evita que se interpreten las barras invertidas |
| `samba-tool group show` y `samba-tool user show` | Muestran un grupo o un usuario. Si no existe, terminan con error, y así se sabe si hay que crearlo |
| `samba-tool user create USUARIO PASSWORD` | Crea el usuario con esa contraseña inicial |
| `--login-shell` | Guarda la shell del usuario en sus atributos Unix. Requiere que el dominio se aprovisionara con `--use-rfc2307` (documento 02, apartado 5.1) |
| `>> "$ARCHIVODELOG" 2>&1` | Envía la salida y los errores de cada orden al fichero de registro, para no llenar la pantalla |
| `tee -a` | Muestra el mensaje en pantalla y además lo añade al registro |

> **Nota:** Todas las variables van entre comillas (`"$USUARIO"`). Sin ellas, un valor con espacios se partiría en varias palabras, y un campo vacío desaparecería de la orden, que recibiría sus argumentos desplazados.

> **Advertencia:** Al pasar la contraseña como argumento de `samba-tool user create`, cualquier usuario del servidor puede verla en la lista de procesos (`ps`) mientras se ejecuta la orden. En un dominio real es mejor crear los usuarios con `--random-password` y entregar después las contraseñas por otra vía, o forzar el cambio en el primer inicio de sesión con `--must-change-at-next-login`.

---

## 4. Script de borrado: borrar-samba-users.sh

**SERVIDOR**

El *script* de borrado hace el proceso inverso: borra los usuarios del CSV y, después, los grupos que hayan quedado vacíos.

> **Importante:** En Active Directory, borrar un grupo **no comprueba si tiene miembros**: `samba-tool group delete` lo borra igualmente, y sus miembros simplemente dejan de pertenecer a él. Por eso el *script* borra primero todos los usuarios y, solo al final, cada grupo, y únicamente si ya no tiene ningún miembro. Así no se borra un grupo del que aún forman parte usuarios que no estaban en el CSV.

```bash
#!/bin/bash

## VARIABLES
ARCHIVO='usuarios.csv'
ARCHIVODELOG='borrado_usuarios.log'
GRUPOS=$(mktemp)

## main()
echo "--- Inicio del proceso de borrado: $(date) ---" >> "$ARCHIVODELOG"

# 1. USUARIOS: se borran y se anotan sus grupos
tail -n +2 "$ARCHIVO" | tr -d '\r' | while IFS=',' read -r USUARIO PASSWORD SHELL_PATH GRUPO
do
  [ -z "$USUARIO" ] && continue
  echo "$GRUPO" >> "$GRUPOS"

  if samba-tool user show "$USUARIO" > /dev/null 2>&1; then
    if samba-tool user delete "$USUARIO" >> "$ARCHIVODELOG" 2>&1; then
      echo "[OK] Usuario $USUARIO eliminado correctamente."
    else
      echo "[ERROR] Falló el borrado del usuario $USUARIO." | tee -a "$ARCHIVODELOG"
    fi
  else
    echo "El usuario $USUARIO no existe en el dominio." >> "$ARCHIVODELOG"
  fi
done

# 2. GRUPOS: se borran solo los que han quedado vacíos
sort -u "$GRUPOS" | while read -r GRUPO
do
  samba-tool group show "$GRUPO" > /dev/null 2>&1 || continue

  if [ -z "$(samba-tool group listmembers "$GRUPO" 2>/dev/null)" ]; then
    samba-tool group delete "$GRUPO" >> "$ARCHIVODELOG" 2>&1
    echo "[OK] Grupo $GRUPO eliminado (había quedado vacío)."
  else
    echo "[INFO] El grupo $GRUPO conserva miembros: no se elimina." >> "$ARCHIVODELOG"
  fi
done

rm -f "$GRUPOS"
echo "Proceso de borrado finalizado. Revisa $ARCHIVODELOG"
```

| Parte del *script* | Qué hace |
|--------------------|----------|
| `GRUPOS=$(mktemp)` | Crea un fichero temporal donde se van anotando los grupos de los usuarios borrados |
| `sort -u "$GRUPOS"` | Ordena la lista y quita los repetidos, para revisar cada grupo una sola vez |
| `samba-tool group listmembers` | Muestra los miembros del grupo. Si la salida está vacía (`-z`), el grupo ya no tiene miembros y se puede borrar |
| `rm -f "$GRUPOS"` | Borra el fichero temporal al terminar |

---

## 5. Posibles mejoras

Los dos *scripts* son una base que se puede ampliar según las necesidades de cada organización:

| Mejora | Cómo |
|--------|------|
| Crear los usuarios en una unidad organizativa por grupo | `samba-tool ou add` para crear la OU, y la opción `--userou` de `samba-tool user create` |
| Obligar a cambiar la contraseña en el primer inicio de sesión | `--must-change-at-next-login` en `samba-tool user create` |
| Datos personales | Opciones como `--given-name`, `--surname` o `--mail-address`, con columnas nuevas en el CSV |
| Caducidad de las cuentas del alumnado | `samba-tool user setexpiry usuario --days=N` al final del curso |
| Homes en el servidor para los perfiles móviles | Crear la carpeta de cada usuario con sus permisos, como en el [documento 03](../03_perfiles_moviles.md) de *Sistemas operativos en red* |
