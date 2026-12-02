# Administración y mantenimiento del servidor Samba

## Índice

1. [La herramienta samba-tool](#1-la-herramienta-samba-tool)
2. [Gestión de usuarios](#2-gestión-de-usuarios)
3. [Gestión de grupos](#3-gestión-de-grupos)
4. [Gestión de equipos](#4-gestión-de-equipos)
5. [Política de contraseñas](#5-política-de-contraseñas)
6. [Inicio de sesión en el propio servidor con usuarios del dominio](#6-inicio-de-sesión-en-el-propio-servidor-con-usuarios-del-dominio)
   - 6.1. [Para qué sirve y cómo funciona](#61-para-qué-sirve-y-cómo-funciona)
   - 6.2. [Opciones de Winbind en smb.conf](#62-opciones-de-winbind-en-smbconf)
   - 6.3. [NSS y PAM](#63-nss-y-pam)
   - 6.4. [Cambio de contraseña con passwd](#64-cambio-de-contraseña-con-passwd)
   - 6.5. [Comprobación](#65-comprobación)

---

## 1. La herramienta samba-tool

**SERVIDOR**

`samba-tool` es la herramienta de línea de órdenes para administrar el dominio. Trabaja sobre la misma base de datos que las RSAT del [documento 06](./06_rsat_administrar_servidor_samba.md): lo que se crea con una aparece inmediatamente en la otra.

Sus órdenes se organizan por el tipo de objeto que gestionan:

| Orden | Qué gestiona |
|-------|--------------|
| `samba-tool user` | Usuarios del dominio |
| `samba-tool group` | Grupos del dominio |
| `samba-tool computer` | Cuentas de equipo |
| `samba-tool ou` | Unidades organizativas |
| `samba-tool dns` | Zonas y registros del DNS interno |
| `samba-tool domain` | El dominio: aprovisionamiento, nivel funcional, política de contraseñas... |

Cada una tiene su ayuda, con la lista de subórdenes disponibles:

```bash
root@dc:~# samba-tool -h
root@dc:~# samba-tool user -h
```

---

## 2. Gestión de usuarios

**SERVIDOR**

| Orden | Qué hace |
|-------|----------|
| `samba-tool user add usuario` | Crea un usuario y pide su contraseña. `create` es un sinónimo |
| `samba-tool user list` | Lista los usuarios del dominio |
| `samba-tool user show usuario` | Muestra todos los atributos de un usuario |
| `samba-tool user setpassword usuario` | Cambia la contraseña de un usuario sin necesidad de conocer la anterior |
| `samba-tool user disable usuario` | Deshabilita la cuenta sin borrarla, por ejemplo en una baja temporal |
| `samba-tool user enable usuario` | Vuelve a habilitar una cuenta deshabilitada |
| `samba-tool user delete usuario` | Borra el usuario de forma permanente |

Crear un usuario:

```bash
root@dc:~# samba-tool user add juan
New Password:
Retype Password:
User 'juan' added successfully
```

Listar los usuarios. Además de los creados, aparecen los que trae el dominio (`Administrator`, `Guest` y `krbtgt`, documento 02):

```bash
root@dc:~# samba-tool user list
alumno
prueba
Guest
juan
Administrator
krbtgt
```

Cambiar su contraseña:

```bash
root@dc:~# samba-tool user setpassword juan
New Password:
Retype Password:
Changed password OK
```

Deshabilitar la cuenta y volver a habilitarla:

```bash
root@dc:~# samba-tool user disable juan
root@dc:~# samba-tool user enable juan
Enabled user 'juan'
```

Borrar el usuario:

```bash
root@dc:~# samba-tool user delete juan
Deleted user juan
```

> **Advertencia:** El borrado es inmediato y no se puede deshacer: aunque se vuelva a crear un usuario con el mismo nombre, será una cuenta distinta, con otro identificador (SID), y perderá los permisos y pertenencias del anterior.

---

## 3. Gestión de grupos

**SERVIDOR**

| Orden | Qué hace |
|-------|----------|
| `samba-tool group add grupo` | Crea un grupo de seguridad |
| `samba-tool group list` | Lista los grupos del dominio |
| `samba-tool group listmembers grupo` | Muestra los miembros de un grupo |
| `samba-tool group addmembers grupo usuario` | Añade uno o varios usuarios (separados por comas) a un grupo |
| `samba-tool group removemembers grupo usuario` | Quita usuarios de un grupo |
| `samba-tool group delete grupo` | Borra el grupo |

Crear el grupo `alumnos`, añadir a `juan` y comprobarlo:

```bash
root@dc:~# samba-tool group add alumnos
Added group alumnos
root@dc:~# samba-tool group addmembers alumnos juan
Added members to group alumnos
root@dc:~# samba-tool group listmembers alumnos
juan
```

Los grupos que trae el dominio son los de Active Directory. Los más usados son:

| Grupo | Miembros |
|-------|----------|
| `Domain Users` | Todos los usuarios del dominio |
| `Domain Admins` | Los administradores del dominio, como `Administrator` |
| `Domain Computers` | Todas las cuentas de equipo, salvo los controladores de dominio |

```bash
root@dc:~# samba-tool group listmembers 'Domain Admins'
Administrator
```

---

## 4. Gestión de equipos

**SERVIDOR**

Las cuentas de equipo se crean normalmente al unir el equipo al dominio (documentos 03 y 04), pero también se pueden gestionar a mano:

| Orden | Qué hace |
|-------|----------|
| `samba-tool computer list` | Lista las cuentas de equipo |
| `samba-tool computer create equipo` | Crea la cuenta de un equipo antes de unirlo |
| `samba-tool computer delete equipo` | Borra la cuenta: el equipo deja de pertenecer al dominio |

```bash
root@dc:~# samba-tool computer list
W101$
UD101$
DC$
```

---

## 5. Política de contraseñas

**SERVIDOR**

El dominio impone una política a todas las contraseñas:

```bash
root@dc:~# samba-tool domain passwordsettings show
Password information for domain 'DC=instituto,DC=local'

Password complexity: on
Store plaintext passwords: off
Password history length: 24
Minimum password length: 7
Minimum password age (days): 1
Maximum password age (days): 42
Account lockout duration (mins): 30
Account lockout threshold (attempts): 0
Reset account lockout after (mins): 30
```

| Parámetro | Valor | Significado |
|-----------|-------|-------------|
| `Password complexity` | `on` | Exige tres de estos cuatro tipos de caracteres: minúsculas, mayúsculas, números y símbolos |
| `Password history length` | `24` | No se puede repetir ninguna de las últimas 24 contraseñas |
| `Minimum password length` | `7` | Longitud mínima |
| `Minimum password age` | `1` día | Tiempo mínimo antes de poder cambiarla otra vez |
| `Maximum password age` | `42` días | Caducidad: pasado ese tiempo, hay que cambiarla. Por eso `kinit` avisaba de la caducidad en el documento 02 |
| `Account lockout threshold` | `0` | Intentos fallidos antes de bloquear la cuenta. `0` desactiva el bloqueo |

Cada parámetro se cambia con `samba-tool domain passwordsettings set`. Por ejemplo, para que las contraseñas no caduquen en el laboratorio y para bloquear la cuenta tras 5 intentos fallidos:

```bash
root@dc:~# samba-tool domain passwordsettings set --max-pwd-age=0
root@dc:~# samba-tool domain passwordsettings set --account-lockout-threshold=5
```

---

## 6. Inicio de sesión en el propio servidor con usuarios del dominio

**SERVIDOR**

### 6.1. Para qué sirve y cómo funciona

A veces interesa que los administradores del dominio puedan iniciar sesión por consola o por SSH **en el propio controlador de dominio** con su cuenta del dominio, en lugar de con una cuenta local del servidor. Para ello se usan las mismas piezas que en el cliente Ubuntu del [documento 04](./04_unir_ubuntu_desktop_dominio.md): NSS y PAM consultan a Winbind. La diferencia es que en el controlador de dominio no hay que unir nada: Winbind lo lanza el propio servicio `samba-ad-dc`, y consulta directamente la base de datos local del dominio.

```mermaid
flowchart LR
    subgraph DC["Servidor dc"]
        P["su, login, ssh"] --> PAM["PAM<br>pam_winbind"]
        Q["getent, id"] --> NSS["NSS<br>módulo winbind"]
        PAM --> WB["Winbind interno<br>de samba-ad-dc"]
        NSS --> WB
        WB --> DB[("Base de datos<br>del dominio")]
    end
```

### 6.2. Opciones de Winbind en smb.conf

Se añaden a la sección `[global]` de `/etc/samba/smb.conf` las opciones de Winbind para los usuarios del dominio:

```ini
# Global parameters
[global]
        dns forwarder = 8.8.8.8
        netbios name = DC
        realm = INSTITUTO.LOCAL
        server role = active directory domain controller
        workgroup = INSTITUTO

        # Opciones de Winbind para el inicio de sesión local
        template shell = /bin/bash
        winbind use default domain = true
        winbind offline logon = false
        winbind enum users = yes
        winbind enum groups = yes

[sysvol]
        path = /var/lib/samba/sysvol
        read only = No

[netlogon]
        path = /var/lib/samba/sysvol/instituto.local/scripts
        read only = No
```

| Directiva | Descripción |
|-----------|-------------|
| `template shell = /bin/bash` | Shell de los usuarios del dominio. Sin ella, se les asigna `/bin/false` y no pueden abrir una sesión |
| `winbind use default domain` | Pide que los usuarios se muestren sin el prefijo del dominio |
| `winbind offline logon = false` | No guarda las credenciales en caché |
| `winbind enum users` y `winbind enum groups` | Permiten listar todos los usuarios y grupos del dominio con `getent` |

Se comprueba la sintaxis y se reinicia el servicio:

```bash
root@dc:~# testparm
Load smb config files from /etc/samba/smb.conf
Loaded services file OK.
root@dc:~# systemctl restart samba-ad-dc
```

### 6.3. NSS y PAM

Se añade `winbind` a las líneas `passwd` y `group` de `/etc/nsswitch.conf`, igual que en el cliente:

```bash
root@dc:~# grep -E '^(passwd|group|shadow):' /etc/nsswitch.conf
passwd:         files systemd winbind
group:          files systemd winbind
shadow:         files systemd
```

Y se ejecuta `pam-auth-update`, marcando las opciones *Winbind NT/Active Directory authentication* y *Create home directory on login*:

```bash
root@dc:~# pam-auth-update
```

> **Nota:** En el controlador de dominio no debe estar activo el servicio `winbind` de Ubuntu, porque `samba-ad-dc` ya lanza su propio Winbind y los dos chocarían. Se deshabilitó en el apartado 4 del [documento 02](./02_promover_samba_AD.md); si no se hizo, se hace ahora con `systemctl disable --now winbind`.

### 6.4. Cambio de contraseña con passwd

Para que un usuario del dominio pueda cambiar su contraseña con la orden `passwd` de Linux, hay que ajustar `/etc/pam.d/common-password`. En el documento 02 se instaló `libpam-krb5`, y su módulo `pam_krb5` intenta cambiar la contraseña por Kerberos antes que Winbind, lo que impide el cambio. Los ajustes son:

| Cambio | Por qué |
|--------|---------|
| Comentar las líneas de `pam_krb5.so` y la primera de `pam_winbind.so` | Se quita el cambio por Kerberos y se reordena Winbind |
| Quitar la opción `use_authtok` de la línea de `pam_unix.so` | `use_authtok` obliga a `pam_unix` a usar la contraseña que le pase un módulo anterior. Al quedar `pam_unix` el primero, debe pedirla él |
| Añadir `pam_winbind.so try_first_pass` justo debajo de `pam_unix.so` | Si el usuario no es local, `pam_unix` falla y se pasa a Winbind, que cambia la contraseña en el dominio con la que ya se escribió |

El bloque principal del fichero queda así:

```bash
root@dc:~# cat /etc/pam.d/common-password
...
# here are the per-package modules (the "Primary" block)
password        [success=2 default=ignore]      pam_unix.so obscure try_first_pass yescrypt
password        [success=1 default=ignore]      pam_winbind.so try_first_pass
# here's the fallback if no module succeeds
password        requisite                       pam_deny.so
...
```

> **Advertencia:** Un error en los ficheros de PAM puede dejar el servidor sin acceso, incluso para `root`. Antes de editarlos hay que abrir una segunda sesión de `root` y no cerrarla hasta comprobar que se puede entrar. Además, este bloque lo genera `pam-auth-update`: si se vuelve a ejecutar, hay que revisar que los cambios se mantienen.

### 6.5. Comprobación

`wbinfo` consulta directamente a Winbind:

```bash
root@dc:~# wbinfo -g
INSTITUTO\cert publishers
INSTITUTO\domain admins
...
INSTITUTO\alumnos
root@dc:~# wbinfo -u
INSTITUTO\administrator
INSTITUTO\guest
INSTITUTO\juan
root@dc:~# wbinfo -i juan
INSTITUTO\juan:*:3000023:100::/home/INSTITUTO/juan:/bin/bash
```

`getent` comprueba que el sistema los reconoce a través de NSS:

```bash
root@dc:~# getent passwd | grep juan
INSTITUTO\juan:*:3000023:100::/home/INSTITUTO/juan:/bin/bash
root@dc:~# getent group | grep alumnos
INSTITUTO\alumnos:x:3000051:
```

Hay dos diferencias con el cliente Ubuntu del documento 04:

| Diferencia | Motivo |
|------------|--------|
| Los nombres aparecen con el prefijo `INSTITUTO\` | En el controlador de dominio, Winbind no aplica `winbind use default domain`. Los usuarios se escriben como `juan` o como `INSTITUTO\juan` |
| Los UID empiezan en el `3000000`, y el grupo principal es el `100` (`users`) | El controlador de dominio asigna los números de su propia base de datos a partir del `3000000`, y hace corresponder el grupo `Domain Users` con el grupo `users` de Linux |

Se inicia sesión como `juan`. Desde `root` no se pide la contraseña, pero se comprueba que el usuario tiene una sesión válida y que se crea su directorio personal:

```bash
root@dc:~# su - juan
Creating directory '/home/INSTITUTO/juan'.
INSTITUTO\juan@dc:~$ id
uid=3000023(INSTITUTO\juan) gid=100(users) groups=100(users),3000009(BUILTIN\users),3000023(INSTITUTO\juan),3000051(INSTITUTO\alumnos)
```

Al cambiar la contraseña con `passwd`, se aplica la política de contraseñas del dominio (apartado 5):

```bash
INSTITUTO\juan@dc:~$ passwd
Changing password for INSTITUTO\juan
(current) NT password:
Enter new NT password:
Retype new NT password:
Your password must be at least 7 characters; cannot repeat any of your previous 24 passwords; must contain capitals, numerals or punctuation; and cannot contain your account or full name; Please type a different password. Type a password which meets these requirements in both text boxes.
passwd: Authentication token manipulation error
passwd: password unchanged
```

> **Nota:** El error `Authentication token manipulation error` aparece porque la contraseña propuesta no cumple la política del dominio. Que lo rechace el dominio demuestra que `passwd` ya está cambiando la contraseña de Active Directory, y no la de un usuario local.
