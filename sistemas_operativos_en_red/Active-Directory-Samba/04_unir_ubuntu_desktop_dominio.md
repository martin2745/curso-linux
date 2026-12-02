# Unión de clientes Ubuntu Desktop al dominio

## Índice

1. [Cómo se integra un equipo Linux en el dominio](#1-cómo-se-integra-un-equipo-linux-en-el-dominio)
2. [Preparación del cliente](#2-preparación-del-cliente)
   - 2.1. [Nombre del equipo y resolución del dominio](#21-nombre-del-equipo-y-resolución-del-dominio)
   - 2.2. [Sincronización de la hora](#22-sincronización-de-la-hora)
3. [Instalación de paquetes](#3-instalación-de-paquetes)
4. [Configuración de Samba y Winbind](#4-configuración-de-samba-y-winbind)
5. [Unión del equipo al dominio](#5-unión-del-equipo-al-dominio)
6. [Usuarios del dominio en el sistema: NSS](#6-usuarios-del-dominio-en-el-sistema-nss)
7. [Inicio de sesión con usuarios del dominio: PAM](#7-inicio-de-sesión-con-usuarios-del-dominio-pam)
8. [Pruebas de inicio de sesión](#8-pruebas-de-inicio-de-sesión)
9. [Permisos de administración para los administradores del dominio](#9-permisos-de-administración-para-los-administradores-del-dominio)

---

## 1. Cómo se integra un equipo Linux en el dominio

Un equipo Linux no entiende de forma nativa los usuarios de Active Directory. Para que los reconozca, se usan las mismas dos piezas que en la práctica de LDAP ([documento 01](../01_ldap-slapd.md) de *Sistemas operativos en red*, apartado 10.1):

| Pieza | Pregunta que responde | Qué se configura |
|-------|----------------------|------------------|
| **NSS** | ¿Quién es este usuario? (UID, grupos, home, shell) | `/etc/nsswitch.conf`, para que consulte también a Winbind |
| **PAM** | ¿Es correcta su contraseña? | `/etc/pam.d/`, para que compruebe la contraseña contra el dominio |

En lugar de SSSD, aquí el intermediario es **Winbind**, el servicio de Samba que habla con el controlador de dominio. Además de consultar usuarios y validar contraseñas, Winbind **traduce** los identificadores de Windows (los **SID**) a identificadores de Linux (**UID** y **GID**).

```mermaid
flowchart LR
    subgraph CLI["Ubuntu Desktop · ud101"]
        P1["getent, id, ls -l"] --> NSS["NSS<br>módulo winbind"]
        P2["login, su, ssh,<br>pantalla gráfica"] --> PAM["PAM<br>pam_winbind"]
        NSS --> WB["Winbind<br>traduce SID a UID/GID"]
        PAM --> WB
    end
    WB -->|"LDAP y Kerberos"| DC["Controlador de dominio<br>dc.instituto.local"]
```

---

## 2. Preparación del cliente

**CLIENTE UBUNTU**

### 2.1. Nombre del equipo y resolución del dominio

Se le da al equipo un nombre identificable en el dominio, `ud101` (Ubuntu Desktop, equipo 1):

```bash
root@ubuntu:~# hostnamectl set-hostname ud101
root@ubuntu:~# hostname
ud101
```

En `/etc/hosts` se actualiza la línea `127.0.1.1` con el nuevo nombre y se añaden el dominio y el controlador de dominio:

```bash
root@ubuntu:~# cat /etc/hosts
127.0.0.1 localhost
127.0.1.1 ud101

192.168.100.6 instituto.local instituto
192.168.100.6 dc.instituto.local dc
...
```

> **Nota:** En este punto, el cliente todavía no usa el controlador de dominio como servidor DNS, y estas líneas le permiten encontrarlo. Lo correcto, y lo que se hace en el [documento 05](./05_snat_con_nftables_ubuntu_server.md) al configurar la red completa del cliente, es que el DNS sea el propio controlador de dominio: así el cliente encuentra también los registros SRV y no hacen falta entradas fijas.

Se comprueba que el dominio responde:

```bash
root@ud101:~# ping -c 3 instituto.local
PING instituto.local (192.168.100.6) 56(84) bytes of data.
64 bytes from instituto.local (192.168.100.6): icmp_seq=1 ttl=64 time=1.42 ms
64 bytes from instituto.local (192.168.100.6): icmp_seq=2 ttl=64 time=0.791 ms
64 bytes from instituto.local (192.168.100.6): icmp_seq=3 ttl=64 time=0.741 ms

--- instituto.local ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2012ms
rtt min/avg/max/mdev = 0.741/0.983/1.418/0.308 ms
```

### 2.2. Sincronización de la hora

Kerberos rechaza la autenticación si la hora del cliente y la del servidor difieren en más de 5 minutos. Para ajustarla al momento, se usa `ntpdate` contra el controlador de dominio, que es el servidor de hora de la red (documento 02, apartado 6):

```bash
root@ud101:~# apt install ntpdate -y
root@ud101:~# ntpdate -q instituto.local
2026-01-10 00:44:24.891035 (+0100) +0.222763 +/- 0.000836 instituto.local 192.168.100.6 s3 no-leap
root@ud101:~# ntpdate instituto.local
2026-01-10 00:45:22.889470 (+0100) +0.190513 +/- 0.000861 instituto.local 192.168.100.6 s3 no-leap
```

| Orden | Descripción |
|-------|-------------|
| `ntpdate -q servidor` | Solo consulta (*query*): muestra la diferencia con el servidor (`+0.222763` segundos) sin cambiar la hora |
| `ntpdate servidor` | Ajusta la hora del equipo a la del servidor |

`ntpdate` ajusta la hora una sola vez. Para que el cliente se sincronice de forma **permanente** con el controlador de dominio, se configura el servicio de hora de Ubuntu, `systemd-timesyncd`, editando `/etc/systemd/timesyncd.conf`:

```ini
[Time]
NTP=dc.instituto.local
```

```bash
root@ud101:~# systemctl restart systemd-timesyncd
root@ud101:~# timedatectl timesync-status
```

---

## 3. Instalación de paquetes

**CLIENTE UBUNTU**

Se instalan los paquetes necesarios para que el equipo sea miembro del dominio:

```bash
root@ud101:~# apt install -y samba krb5-config krb5-user winbind libpam-winbind libnss-winbind
```

| Paquete | Para qué sirve |
|---------|----------------|
| `samba` | Incluye la orden `net`, con la que se une el equipo al dominio, y el servicio `smbd`, que solo hace falta si el equipo va a compartir carpetas |
| `krb5-config` y `krb5-user` | Configuración de Kerberos y órdenes `kinit` y `klist` |
| `winbind` | El servicio que habla con el controlador de dominio |
| `libnss-winbind` | Módulo de NSS para resolver usuarios y grupos del dominio |
| `libpam-winbind` | Módulo de PAM para validar contraseñas contra el dominio |

`krb5-config` hace las mismas tres preguntas que en el servidor:

| Pregunta | Respuesta |
|----------|-----------|
| Reino (*realm*) predeterminado | `INSTITUTO.LOCAL` (siempre en mayúsculas) |
| Servidores Kerberos del reino | `dc.instituto.local` |
| Servidor administrativo del reino | `dc.instituto.local` |

Se comprueba que el cliente ya puede autenticarse contra el KDC del dominio, pidiendo un TGT para el administrador:

```bash
root@ud101:~# kinit administrator@INSTITUTO.LOCAL
Password for administrator@INSTITUTO.LOCAL:
Warning: Your password will expire in 40 days on vie 20 feb 2026 11:08:27
root@ud101:~# klist
Ticket cache: FILE:/tmp/krb5cc_0
Default principal: administrator@INSTITUTO.LOCAL

Valid starting     Expires            Service principal
11/01/26 10:38:06  11/01/26 20:38:06  krbtgt/INSTITUTO.LOCAL@INSTITUTO.LOCAL
        renew until 12/01/26 10:38:01
```

> **Nota:** Si `kinit` falla con un error de hora (*Clock skew too great*), hay que repetir la sincronización del apartado 2.2.

---

## 4. Configuración de Samba y Winbind

**CLIENTE UBUNTU**

El cliente es un **miembro del dominio**, no un controlador. Su configuración de Samba indica a qué dominio pertenece y cómo traducir los usuarios del dominio a usuarios de Linux. Se aparta el `smb.conf` por defecto y se crea uno nuevo:

```bash
root@ud101:~# mv /etc/samba/smb.conf /etc/samba/smb.conf.initial
root@ud101:~# nano /etc/samba/smb.conf
```

Contenido del fichero `/etc/samba/smb.conf`:

```ini
[global]
    workgroup = INSTITUTO
    realm = INSTITUTO.LOCAL
    netbios name = ud101
    security = ADS

    # Mapeo de identidades: de SID de Windows a UID/GID de Linux
    idmap config * : backend = tdb
    idmap config * : range = 50000-1000000

    # Opciones de Winbind
    template homedir = /home/%D/%U
    template shell = /bin/bash
    winbind use default domain = true
    winbind offline logon = false
    winbind enum users = yes
    winbind enum groups = yes

    # Permisos de Windows en el sistema de ficheros
    vfs objects = acl_xattr
    map acl inherit = Yes
    store dos attributes = Yes
```

| Directiva | Descripción |
|-----------|-------------|
| `workgroup = INSTITUTO` | Nombre NetBIOS del dominio |
| `realm = INSTITUTO.LOCAL` | Reino de Kerberos del dominio |
| `netbios name = ud101` | Nombre del equipo en el dominio |
| `security = ADS` | El equipo es miembro de un dominio de Active Directory |
| `idmap config * : backend = tdb` y `range` | Winbind asigna a cada usuario y grupo del dominio un UID o GID del rango `50000-1000000`, y guarda la correspondencia en una base de datos local |
| `template homedir = /home/%D/%U` | Directorio personal de los usuarios del dominio: `%D` es el dominio y `%U` el usuario, por ejemplo `/home/INSTITUTO/alumno` |
| `template shell = /bin/bash` | Shell de los usuarios del dominio |
| `winbind use default domain = true` | Los usuarios del dominio se escriben sin prefijo: `alumno` en lugar de `INSTITUTO\alumno` |
| `winbind offline logon = false` | No guarda credenciales en caché: sin conexión con el servidor, los usuarios del dominio no pueden entrar |
| `winbind enum users` y `winbind enum groups` | Permiten listar todos los usuarios y grupos del dominio, por ejemplo con `getent passwd`. En dominios grandes conviene desactivarlo, porque ralentiza |
| `vfs objects = acl_xattr` y las dos siguientes | Guardan los permisos y atributos de Windows en el sistema de ficheros, por si el equipo comparte carpetas |

> **Nota:** Con el *backend* `tdb`, cada equipo asigna los números por su cuenta, en el orden en que va conociendo a los usuarios, así que el mismo usuario puede tener un UID distinto en cada cliente. Si los clientes van a compartir ficheros por NFS, conviene que coincidan. El *backend* `rid` los calcula a partir del SID del usuario y da el mismo resultado en todos los equipos:
>
> ```ini
> idmap config INSTITUTO : backend = rid
> idmap config INSTITUTO : range = 10000-999999
> ```

> **Nota:** `template homedir = /home/%D/%U` crea los homes de los usuarios del dominio en `/home/INSTITUTO/`. Esa ruta da problemas con las aplicaciones Snap, como se explica en el [documento 05](./05_snat_con_nftables_ubuntu_server.md). Con `template homedir = /home/%U`, los homes quedan directamente en `/home` y el problema no aparece.

---

## 5. Unión del equipo al dominio

**CLIENTE UBUNTU**

Se une el equipo al dominio con la orden `net ads join`, usando un usuario con permisos de administración del dominio:

```bash
root@ud101:~# net ads join -U administrator
Password for [INSTITUTO\administrator]:
get_kdc_ip_string: get_kdc_list (site-less) fail NT_STATUS_NO_LOGON_SERVERS
Using short domain name -- INSTITUTO
Joined 'UD101' to dns domain 'instituto.local'
No DNS domain configured for ud101. Unable to perform DNS Update.
DNS update failed: NT_STATUS_INVALID_PARAMETER
```

| Línea | Significado |
|-------|-------------|
| `Joined 'UD101' to dns domain 'instituto.local'` | La unión se ha completado: es la línea importante |
| `get_kdc_list ... NT_STATUS_NO_LOGON_SERVERS` | No ha encontrado el KDC por DNS, porque el cliente todavía no usa el controlador de dominio como DNS. Lo ha encontrado igualmente gracias a `/etc/hosts` y a `krb5.conf` |
| `No DNS domain configured ... DNS update failed` | No ha podido registrar el nombre del equipo en el DNS del dominio, por el mismo motivo. No impide la unión |

> **Nota:** Estos avisos desaparecen cuando el cliente usa el controlador de dominio como servidor DNS (documento 05).

Se reinicia Winbind para que aplique la configuración del dominio:

```bash
root@ud101:~# systemctl restart winbind
```

En el controlador de dominio aparece la nueva cuenta de equipo:

```bash
root@dc:~# samba-tool computer list
W101$
UD101$
DC$
```

---

## 6. Usuarios del dominio en el sistema: NSS

**CLIENTE UBUNTU**

Para que el sistema reconozca a los usuarios del dominio, se añade la fuente `winbind` a las líneas `passwd` y `group` de `/etc/nsswitch.conf`:

```bash
root@ud101:~# nano /etc/nsswitch.conf
root@ud101:~# grep -E '^(passwd|group|shadow):' /etc/nsswitch.conf
passwd:         files systemd winbind
group:          files systemd winbind
shadow:         files systemd
```

NSS consulta las fuentes en orden. Con `getent passwd administrator`, por ejemplo:

```mermaid
flowchart LR
    Q["getent passwd administrator"] --> F{"¿Está en<br>/etc/passwd?"}
    F -->|"Sí"| R1["Usa la cuenta local"]
    F -->|"No"| W{"¿Lo conoce Winbind<br>en el dominio?"}
    W -->|"Sí"| R2["Devuelve la cuenta del dominio<br>con su UID de Linux"]
    W -->|"No"| R3["El usuario no existe"]
```

> **Nota:** En algunas guías aparece `compat` en lugar de `files`. `compat` es un modo antiguo que admite una sintaxis especial de NIS en `/etc/passwd`; para los ficheros locales funciona igual que `files`, que es lo que trae Ubuntu.

Se reinicia Winbind y se comprueba que ve los usuarios y grupos del dominio:

```bash
root@ud101:~# systemctl restart winbind
root@ud101:~# wbinfo -u
alumno
guest
administrator
krbtgt
root@ud101:~# wbinfo -g
ras and ias servers
protected users
domain guests
domain users
cert publishers
schema admins
read-only domain controllers
allowed rodc password replication group
domain controllers
enterprise read-only domain controllers
domain admins
enterprise admins
denied rodc password replication group
group policy creator owners
dnsupdateproxy
domain computers
dnsadmins
```

Y que el sistema los reconoce como usuarios propios, a través de NSS:

```bash
root@ud101:~# getent passwd | grep administrator
administrator:*:50002:50000::/home/INSTITUTO/administrator:/bin/bash
root@ud101:~# getent group | grep 'domain admins'
domain admins:x:50010:
root@ud101:~# id administrator
uid=50002(administrator) gid=50000(domain users) grupos=50000(domain users),50010(domain admins),50012(denied rodc password replication group),50005(schema admins),50011(enterprise admins),50013(group policy creator owners)
```

| Orden | Qué muestra |
|-------|-------------|
| `cat /etc/passwd` | Solo los usuarios locales |
| `wbinfo -u` | Solo los usuarios del dominio, preguntando directamente a Winbind |
| `getent passwd` | Todos, locales y del dominio, a través de NSS. Si aparecen aquí, el sistema los reconoce |

El UID `50002` y el GID `50000` salen del rango de `idmap` del apartado 4, y el home y la shell, de las plantillas `template homedir` y `template shell`.

---

## 7. Inicio de sesión con usuarios del dominio: PAM

**CLIENTE UBUNTU**

NSS hace que el sistema sepa que los usuarios existen, pero no basta para que puedan entrar: falta que **PAM** compruebe sus contraseñas contra el dominio. Se configura con `pam-auth-update`:

```bash
root@ud101:~# pam-auth-update
```

En el menú hay que dejar marcadas estas opciones:

| Opción | Para qué sirve |
|--------|----------------|
| *Winbind NT/Active Directory authentication* | Añade `pam_winbind` a PAM: las contraseñas de los usuarios del dominio se validan contra el controlador de dominio |
| *Create home directory on login* | Añade `pam_mkhomedir`: crea el directorio personal del usuario la primera vez que entra |

> **Importante:** No se deben editar a mano los ficheros `common-*` de `/etc/pam.d/` para añadir estos módulos: `pam-auth-update` los regenera y perdería los cambios. Además, cada módulo debe ir en su fichero: `pam_mkhomedir` actúa al abrir la sesión, así que su sitio es `common-session` y no `common-account`.

---

## 8. Pruebas de inicio de sesión

**CLIENTE UBUNTU**

La prueba se hace **desde un usuario local normal**, como `usuario`. Cuando es `root` quien ejecuta `su`, no se pide la contraseña y no se comprobaría PAM:

```bash
usuario@ud101:~$ su - administrator
Contraseña:
Creando directorio «/home/INSTITUTO/administrator».
administrator@ud101:~$
```

Al introducir la contraseña del administrador del dominio, `pam_winbind` la valida contra el servidor y `pam_mkhomedir` crea su directorio personal.

Desde la pantalla de inicio de sesión gráfica también se puede entrar con un usuario del dominio, escribiendo el nombre como `administrator`, `administrator@instituto.local` o `INSTITUTO\administrator`.

Los homes de los usuarios del dominio se crean dentro de un directorio con el nombre del dominio, según la plantilla `template homedir`:

```bash
root@ud101:~# ls /home
INSTITUTO  usuario
root@ud101:~# ls /home/INSTITUTO/
administrator
```

---

## 9. Permisos de administración para los administradores del dominio

**CLIENTE UBUNTU**

Los usuarios del dominio no son administradores del equipo. Para que los **administradores del dominio** puedan usar `sudo` en el cliente, se les da permiso mediante su grupo, `domain admins`, en un fichero propio de `sudoers` (documento 28 de los apuntes de Linux):

```bash
root@ud101:~# echo '%domain\ admins ALL=(ALL:ALL) ALL' > /etc/sudoers.d/domain-admins
root@ud101:~# chmod 440 /etc/sudoers.d/domain-admins
root@ud101:~# visudo -c
```

| Parte | Descripción |
|-------|-------------|
| `%domain\ admins` | El grupo `domain admins` del dominio. El `%` indica que es un grupo, y la barra invertida escapa el espacio de su nombre |
| `ALL=(ALL:ALL) ALL` | Puede ejecutar cualquier orden como cualquier usuario y grupo, en este equipo |
| `chmod 440` y `visudo -c` | Los ficheros de `sudoers` deben ser de solo lectura, y `visudo -c` comprueba que la sintaxis es correcta |

> **Nota:** `usermod -aG sudo administrator` no sirve para un usuario del dominio: `usermod` solo modifica usuarios que existan en `/etc/passwd`, y los usuarios del dominio no están en ese fichero. Dar el permiso al grupo del dominio tiene además la ventaja de que se aplica automáticamente a cualquier administrador nuevo.
