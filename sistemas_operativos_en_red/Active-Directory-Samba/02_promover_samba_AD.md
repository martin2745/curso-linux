# Instalación y promoción a controlador de dominio

## Índice

1. [Objetivo y pasos](#1-objetivo-y-pasos)
2. [Preparación del servidor](#2-preparación-del-servidor)
   - 2.1. [Nombre del equipo](#21-nombre-del-equipo)
   - 2.2. [Fichero /etc/hosts](#22-fichero-etchosts)
   - 2.3. [Resolución DNS del propio servidor](#23-resolución-dns-del-propio-servidor)
3. [Instalación de paquetes](#3-instalación-de-paquetes)
4. [Servicios de Samba](#4-servicios-de-samba)
5. [Aprovisionamiento del dominio](#5-aprovisionamiento-del-dominio)
   - 5.1. [samba-tool domain provision](#51-samba-tool-domain-provision)
   - 5.2. [Configuración de Kerberos y arranque](#52-configuración-de-kerberos-y-arranque)
6. [Sincronización horaria con chrony](#6-sincronización-horaria-con-chrony)
7. [Verificación del controlador de dominio](#7-verificación-del-controlador-de-dominio)
   - 7.1. [Registros DNS](#71-registros-dns)
   - 7.2. [Recursos compartidos](#72-recursos-compartidos)
   - 7.3. [Autenticación con Kerberos](#73-autenticación-con-kerberos)
   - 7.4. [Configuración y nivel funcional](#74-configuración-y-nivel-funcional)
8. [Primer usuario del dominio](#8-primer-usuario-del-dominio)

---

## 1. Objetivo y pasos

En este documento el `Ubuntu Server` se convierte en el **controlador de dominio** de `instituto.local`. A este proceso se le llama **promocionar** el servidor o **aprovisionar** el dominio.

```mermaid
flowchart TB
    A["1. Preparar el servidor<br>nombre, /etc/hosts y DNS"] --> B["2. Instalar Samba, Kerberos y chrony"]
    B --> C["3. Desactivar smbd, nmbd y winbind<br>y activar samba-ad-dc"]
    C --> D["4. Aprovisionar el dominio<br>samba-tool domain provision"]
    D --> E["5. Copiar krb5.conf y arrancar samba-ad-dc"]
    E --> F["6. Configurar chrony como servidor de hora"]
    F --> G["7. Verificar DNS, Kerberos y recursos"]
```

Todos los pasos se hacen en el servidor.

---

## 2. Preparación del servidor

**SERVIDOR**

### 2.1. Nombre del equipo

Se cambia el nombre del servidor por uno que represente su función, `dc` (*domain controller*):

```bash
root@ubuntuserver:~# hostnamectl set-hostname dc
root@ubuntuserver:~# hostname
dc
```

| Parámetro | Descripción |
|-----------|-------------|
| `set-hostname` | Asigna de forma persistente el nombre indicado al equipo |

> **Nota:** El prompt sigue mostrando `ubuntuserver` hasta que se abre una nueva sesión. A partir del apartado 5 aparece ya como `root@dc`.

### 2.2. Fichero /etc/hosts

El nombre completo del servidor (*FQDN*, *Fully Qualified Domain Name*), `dc.instituto.local`, debe resolverse a su **IP real** en la red interna, y no a una dirección de *loopback*. Se edita `/etc/hosts`:

```bash
root@ubuntuserver:~# cat /etc/hosts
127.0.0.1 localhost
192.168.100.6 dc.instituto.local dc

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

| Línea | Para qué sirve |
|-------|----------------|
| `192.168.100.6 dc.instituto.local dc` | Asocia la IP de la red interna con el nombre completo y con el nombre corto del servidor |
| `127.0.1.1 ubuntuserver` (eliminada) | El instalador de Ubuntu añade esta línea con el nombre antiguo. Se borra: si se cambiara por `dc`, el nombre del controlador de dominio se resolvería a `127.0.1.1`, y Samba necesita que se resuelva a su IP real |

Se comprueba el FQDN y que el servidor resuelve su propio nombre:

```bash
root@ubuntuserver:~# hostname -f
dc.instituto.local
root@ubuntuserver:~# ping -c 3 dc
PING dc.instituto.local (192.168.100.6) 56(84) bytes of data.
64 bytes from dc.instituto.local (192.168.100.6): icmp_seq=1 ttl=64 time=0.036 ms
64 bytes from dc.instituto.local (192.168.100.6): icmp_seq=2 ttl=64 time=0.048 ms
64 bytes from dc.instituto.local (192.168.100.6): icmp_seq=3 ttl=64 time=0.036 ms

--- dc.instituto.local ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2046ms
rtt min/avg/max/mdev = 0.036/0.040/0.048/0.005 ms
```

> **Recuerda:** El `ping` a `dc` responde desde `dc.instituto.local (192.168.100.6)`: el nombre corto se ha traducido al nombre completo y a la IP de la red interna, que es justo lo que necesita Samba.

### 2.3. Resolución DNS del propio servidor

Samba incluye su propio **servidor DNS**, que escucha en el puerto **53**. En Ubuntu, ese puerto lo ocupa `systemd-resolved`, el resolvedor local, así que hay que desactivarlo; si no, Samba no podrá arrancar su DNS:

```bash
root@ubuntuserver:~# systemctl disable --now systemd-resolved
Removed "/etc/systemd/system/dbus-org.freedesktop.resolve1.service".
Removed "/etc/systemd/system/sysinit.target.wants/systemd-resolved.service".
```

| Parámetro | Descripción |
|-----------|-------------|
| `disable` | Impide que el servicio arranque al iniciar el sistema |
| `--now` | Además, lo detiene en este momento |

En Ubuntu, `/etc/resolv.conf` es un enlace simbólico a un fichero de `systemd-resolved`. Se elimina el enlace y se crea un fichero normal:

```bash
root@ubuntuserver:~# unlink /etc/resolv.conf
root@ubuntuserver:~# nano /etc/resolv.conf
root@ubuntuserver:~# cat /etc/resolv.conf
nameserver 192.168.100.6
nameserver 8.8.8.8
search instituto.local
```

| Línea | Para qué sirve |
|-------|----------------|
| `nameserver 192.168.100.6` | El servidor se pregunta a sí mismo: su DNS será el único que conozca los registros del dominio |
| `nameserver 8.8.8.8` | DNS externo de reserva. Es necesario durante la instalación, porque el DNS de Samba todavía no existe y `apt` tiene que resolver los nombres de los repositorios |
| `search instituto.local` | Dominio que se añade a los nombres cortos: `ping pc1` busca `pc1.instituto.local` |

> **Nota:** Una vez aprovisionado el dominio, la línea `nameserver 8.8.8.8` ya no hace falta, porque el DNS de Samba reenvía a `8.8.8.8` lo que no conoce (el *forwarder* del apartado 5). Se puede quitar para que las consultas del dominio nunca acaben, por error, en un DNS externo que no lo conoce.

Para que ningún servicio sobrescriba el fichero, se le aplica el atributo **inmutable**:

```bash
root@ubuntuserver:~# chattr +i /etc/resolv.conf
```

| Parámetro | Descripción |
|-----------|-------------|
| `+i` | Atributo inmutable: el fichero no se puede modificar, borrar ni renombrar, ni siquiera como `root`, hasta que se quite con `chattr -i` (documento 28 de los apuntes de Linux) |

---

## 3. Instalación de paquetes

**SERVIDOR**

Se actualiza la lista de paquetes y se instala Samba con todo lo necesario para Active Directory:

```bash
root@ubuntuserver:~# apt update
root@ubuntuserver:~# apt install -y acl attr samba samba-dsdb-modules samba-vfs-modules smbclient winbind libpam-winbind libnss-winbind libpam-krb5 krb5-config krb5-user dnsutils chrony net-tools
```

| Paquete | Para qué sirve |
|---------|----------------|
| `acl` y `attr` | Herramientas para las ACL y los atributos extendidos, donde Samba guarda los permisos de Windows |
| `samba`, `samba-dsdb-modules` y `samba-vfs-modules` | Samba y los módulos de la base de datos del directorio y del sistema de ficheros que necesita un controlador de dominio |
| `smbclient` | Cliente SMB de línea de órdenes, para comprobar los recursos |
| `winbind`, `libpam-winbind` y `libnss-winbind` | Integración de los usuarios del dominio con el sistema Linux (documento 08) |
| `libpam-krb5`, `krb5-config` y `krb5-user` | Kerberos en el sistema: configuración y órdenes como `kinit` y `klist` |
| `dnsutils` | Órdenes de consulta DNS como `host` y `dig` |
| `chrony` | Servidor de hora NTP (apartado 6) |
| `net-tools` | Órdenes de red clásicas como `netstat` |

Durante la instalación, `krb5-config` hace tres preguntas sobre Kerberos:

| Pregunta | Respuesta | Significado |
|----------|-----------|-------------|
| Reino (*realm*) predeterminado | `INSTITUTO.LOCAL` | Nombre del dominio para Kerberos, siempre en **mayúsculas** |
| Servidores Kerberos del reino | `dc.instituto.local` | Equipo que comprueba las contraseñas (el KDC) |
| Servidor administrativo del reino | `dc.instituto.local` | Equipo que gestiona las cuentas, por ejemplo al cambiar una contraseña |

> **Nota:** Es normal que algunos servicios de Samba fallen al arrancar durante la instalación: todavía no existe el dominio.

---

## 4. Servicios de Samba

**SERVIDOR**

Ubuntu instala Samba pensando que va a ser un **servidor de ficheros**, y arranca tres servicios independientes:

| Servicio | Función | Puertos |
|----------|---------|---------|
| `smbd` | Comparte carpetas e impresoras | TCP 445 y 139 |
| `nmbd` | Anuncia el servidor en la red con NetBIOS | UDP 137 y 138 |
| `winbind` | Traduce los usuarios de Windows (SID) a usuarios de Linux (UID y GID) | No escucha en la red |

Un controlador de dominio no usa esos tres servicios por separado, sino un único servicio, **`samba-ad-dc`**, que integra todas las funciones y lanza internamente sus propios procesos `smbd` y `winbindd`. Si los servicios independientes siguieran activos, chocarían con él. Se detienen y se deshabilitan:

```bash
root@ubuntuserver:~# systemctl disable --now smbd nmbd winbind
```

El servicio `samba-ad-dc` viene **enmascarado** en una instalación estándar, para que no arranque por error en un servidor que no es controlador de dominio. Se desenmascara y se habilita para que arranque con el sistema:

```bash
root@ubuntuserver:~# systemctl unmask samba-ad-dc
root@ubuntuserver:~# systemctl enable samba-ad-dc
```

| Orden | Descripción |
|-------|-------------|
| `unmask` | Quita el enmascaramiento: un servicio enmascarado no se puede arrancar de ninguna forma |
| `enable` | Lo habilita para que arranque al iniciar el sistema. Todavía no se arranca, porque falta crear el dominio |

---

## 5. Aprovisionamiento del dominio

**SERVIDOR**

### 5.1. samba-tool domain provision

La orden de aprovisionamiento genera su propio `smb.conf`, así que primero se aparta el que trae Ubuntu:

```bash
root@dc:~# mv /etc/samba/smb.conf /etc/samba/smb.conf.orig
```

`samba-tool domain provision` crea la base de datos del directorio, el DNS del dominio, la configuración de Kerberos y el nuevo `smb.conf`:

```bash
root@dc:~# samba-tool domain provision --use-rfc2307 --option="interfaces=lo enp0s8" --option="bind interfaces only=yes"
Realm [INSTITUTO.LOCAL]:
Domain [INSTITUTO]:
Server Role (dc, member, standalone) [dc]:
DNS backend (SAMBA_INTERNAL, BIND9_FLATFILE, BIND9_DLZ, NONE) [SAMBA_INTERNAL]:
DNS forwarder IP address (write 'none' to disable forwarding) [192.168.100.6]:  8.8.8.8
Administrator password:
Retype password:
...
```

| Pregunta | Respuesta | Significado |
|----------|-----------|-------------|
| `Realm` | `INSTITUTO.LOCAL` (por defecto) | Reino de Kerberos. Lo deduce del nombre completo del servidor |
| `Domain` | `INSTITUTO` (por defecto) | Nombre NetBIOS del dominio, el que se usa en `INSTITUTO\usuario` |
| `Server Role` | `dc` (por defecto) | El servidor será controlador de dominio |
| `DNS backend` | `SAMBA_INTERNAL` (por defecto) | Se usa el DNS interno de Samba, sin instalar BIND9 |
| `DNS forwarder` | `8.8.8.8` | DNS al que se reenvían las consultas que no son del dominio. La propuesta por defecto es la primera línea de `resolv.conf`, el propio servidor, y no sirve: se reenviaría las consultas a sí mismo |
| `Administrator password` | `abc123.` (no se ve al escribirla) | Contraseña del usuario `Administrator` del dominio |

| Opción de la orden | Para qué sirve |
|--------------------|----------------|
| `--use-rfc2307` | Activa en el directorio los atributos Unix (UID, GID, shell...). Los usa el *script* de altas del [documento 10](./10_crear_usuarios.md) |
| `--option="interfaces=lo enp0s8"` y `--option="bind interfaces only=yes"` | Samba escucha y se registra en el DNS **solo** por la red interna. Sin ellas, registra también la IP del adaptador NAT (`10.0.2.15`), y los clientes pueden recibirla como dirección del controlador de dominio, que desde la red interna no es accesible |

> **Advertencia:** La contraseña del administrador debe cumplir la política de complejidad de Active Directory: al menos 7 caracteres y tres de estos cuatro tipos: minúsculas, mayúsculas, números y símbolos. `abc123.` la cumple (minúsculas, números y un símbolo).

### 5.2. Configuración de Kerberos y arranque

El aprovisionamiento ha generado una configuración de Kerberos adaptada al dominio en `/var/lib/samba/private/krb5.conf`. Se guarda la del sistema y se sustituye por ella:

```bash
root@dc:~# mv /etc/krb5.conf /etc/krb5.conf.orig
root@dc:~# cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
```

Ya se puede arrancar el controlador de dominio y comprobar su estado:

```bash
root@dc:~# systemctl start samba-ad-dc
root@dc:~# systemctl status samba-ad-dc
● samba-ad-dc.service - Samba AD Daemon
     Loaded: loaded (/usr/lib/systemd/system/samba-ad-dc.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-01-09 10:14:54 UTC; 5min ago
       Docs: man:samba(8)
             man:samba(7)
             man:smb.conf(5)
    Process: 4073 ExecCondition=/usr/share/samba/is-configured samba (code=exited, status=0/S>
   Main PID: 4076 (samba)
```

---

## 6. Sincronización horaria con chrony

**SERVIDOR**

Kerberos exige que los relojes del servidor y de los clientes no difieran en más de **5 minutos**; si no, rechaza la autenticación. Para garantizarlo, el controlador de dominio actúa como **servidor de hora** (NTP) de la red con `chrony`.

> **Nota:** La sincronización horaria impide además los ataques de repetición (*replay attacks*), en los que alguien reenvía un ticket capturado: un ticket fuera de plazo se rechaza.

Los clientes Windows del dominio solo aceptan la hora si el servidor **firma** sus respuestas NTP con la clave del dominio. La firma la hace Samba, a través de un *socket* en `/var/lib/samba/ntp_signd/`, y `chrony` (que funciona con el usuario `_chrony`) necesita permiso para usarlo:

```bash
root@dc:~# chown root:_chrony /var/lib/samba/ntp_signd/
root@dc:~# chmod 750 /var/lib/samba/ntp_signd/
```

Se añade la configuración del servidor de hora al final de `/etc/chrony/chrony.conf`:

```bash
root@dc:~# nano /etc/chrony/chrony.conf
root@dc:~# tail -4 /etc/chrony/chrony.conf
# Configuración para NTP del AD
bindcmdaddress 192.168.100.6
allow 192.168.100.0/24
ntpsigndsocket /var/lib/samba/ntp_signd
```

| Directiva | Descripción |
|-----------|-------------|
| `allow 192.168.100.0/24` | Permite que los equipos de la red interna pidan la hora a este servidor. Sin ella, `chrony` solo sincroniza su propio reloj |
| `ntpsigndsocket /var/lib/samba/ntp_signd` | Ruta del *socket* de Samba que firma las respuestas NTP, imprescindible para los clientes Windows del dominio |
| `bindcmdaddress 192.168.100.6` | Dirección en la que `chronyd` atiende las órdenes de administración de `chronyc`. Por defecto solo escucha en `localhost`; no es necesaria para servir la hora y puede omitirse |

Se reinicia el servicio y se comprueba su estado:

```bash
root@dc:~# systemctl restart chrony
root@dc:~# systemctl status chrony
```

---

## 7. Verificación del controlador de dominio

**SERVIDOR**

### 7.1. Registros DNS

El DNS de Samba debe resolver el dominio y el nombre del servidor a la IP de la red interna:

```bash
root@dc:~# host -t A instituto.local
instituto.local has address 192.168.100.6
root@dc:~# host -t A dc.instituto.local
dc.instituto.local has address 192.168.100.6
```

> **Importante:** Si el dominio se aprovisionó sin las opciones `interfaces` y `bind interfaces only`, aparece también la dirección `10.0.2.15`, la del adaptador NAT. Hay que eliminarla del DNS y añadir esas dos líneas a la sección `[global]` de `/etc/samba/smb.conf`, para que Samba no la vuelva a registrar al reiniciarse:
>
> ```bash
> root@dc:~# samba-tool dns delete 127.0.0.1 instituto.local dc A 10.0.2.15 -U administrator
> root@dc:~# samba-tool dns delete 127.0.0.1 instituto.local @ A 10.0.2.15 -U administrator
> ```
>
> ```ini
> [global]
>         interfaces = lo enp0s8
>         bind interfaces only = yes
> ```

Los **registros SRV** son los que usan los clientes para encontrar los servicios del dominio. Deben apuntar al nombre del servidor:

```bash
root@dc:~# host -t SRV _kerberos._udp.instituto.local
_kerberos._udp.instituto.local has SRV record 0 100 88 dc.instituto.local.
root@dc:~# host -t SRV _ldap._tcp.instituto.local
_ldap._tcp.instituto.local has SRV record 0 100 389 dc.instituto.local.
```

| Campo del registro SRV | Valor | Significado |
|------------------------|-------|-------------|
| Prioridad | `0` | Si hubiera varios servidores, se prefiere el de menor prioridad |
| Peso | `100` | Reparto de carga entre servidores con la misma prioridad |
| Puerto | `88` (Kerberos) y `389` (LDAP) | Puerto del servicio |
| Destino | `dc.instituto.local.` | Equipo que ofrece el servicio |

> **Importante:** Si estos registros no se resuelven, los clientes no podrán unirse al dominio ni iniciar sesión.

### 7.2. Recursos compartidos

Un controlador de dominio ofrece siempre dos recursos compartidos:

| Recurso | Contenido |
|---------|-----------|
| `sysvol` | Las directivas de grupo (GPO) del dominio |
| `netlogon` | Los *scripts* que se ejecutan al iniciar sesión |
| `IPC$` | Recurso oculto para la comunicación entre procesos que usan las herramientas de administración |

```bash
root@dc:~# smbclient -L localhost -N
Anonymous login successful

        Sharename       Type      Comment
        ---------       ----      -------
        sysvol          Disk
        netlogon        Disk
        IPC$            IPC       IPC Service (Samba 4.19.5-Ubuntu)
SMB1 disabled -- no workgroup available
```

| Parámetro | Descripción |
|-----------|-------------|
| `-L` | Lista los recursos compartidos del servidor indicado |
| `-N` | Conexión anónima, sin contraseña |

### 7.3. Autenticación con Kerberos

Se pide un ticket TGT para el administrador del dominio, lo que comprueba que el KDC funciona:

```bash
root@dc:~# kinit administrator@INSTITUTO.LOCAL
Password for administrator@INSTITUTO.LOCAL:
Warning: Your password will expire in 41 days on vie 20 feb 2026 10:08:27
root@dc:~# klist
Ticket cache: FILE:/tmp/krb5cc_0
Default principal: administrator@INSTITUTO.LOCAL

Valid starting     Expires            Service principal
09/01/26 10:57:05  09/01/26 20:57:05  krbtgt/INSTITUTO.LOCAL@INSTITUTO.LOCAL
        renew until 10/01/26 10:57:03
```

| Orden | Descripción |
|-------|-------------|
| `kinit usuario@REINO` | Se autentica ante el KDC y guarda el TGT en la caché de tickets |
| `klist` | Muestra los tickets de la caché. El servicio `krbtgt/INSTITUTO.LOCAL` corresponde al TGT |

> **Nota:** El aviso de caducidad aparece porque la política de contraseñas del dominio obliga a cambiarlas cada 42 días (documento 08).

Con la contraseña del administrador se accede también al recurso `netlogon` por SMB:

```bash
root@dc:~# smbclient //localhost/netlogon -U 'administrator'
Password for [INSTITUTO\administrator]:
Try "help" to get a list of possible commands.
smb: \> exit
```

> **Nota:** La contraseña del administrador se puede cambiar en cualquier momento con `samba-tool user setpassword administrator`.

### 7.4. Configuración y nivel funcional

`testparm` muestra la configuración que ha generado el aprovisionamiento:

```bash
root@dc:~# testparm
Load smb config files from /etc/samba/smb.conf
Loaded services file OK.
Weak crypto is allowed by GnuTLS (e.g. NTLM as a compatibility fallback)

Server role: ROLE_ACTIVE_DIRECTORY_DC

Press enter to see a dump of your service definitions

# Global parameters
[global]
        bind interfaces only = Yes
        dns forwarder = 8.8.8.8
        interfaces = lo enp0s8
        passdb backend = samba_dsdb
        realm = INSTITUTO.LOCAL
        server role = active directory domain controller
        workgroup = INSTITUTO
        idmap_ldb:use rfc2307 = yes
        rpc_server:tcpip = no
        ...
        vfs objects = dfs_samba4 acl_xattr


[sysvol]
        path = /var/lib/samba/sysvol
        read only = No


[netlogon]
        path = /var/lib/samba/sysvol/instituto.local/scripts
        read only = No
```

| Línea | Significado |
|-------|-------------|
| `Server role: ROLE_ACTIVE_DIRECTORY_DC` | El servidor funciona como controlador de dominio |
| `server role = active directory domain controller` | El rol, tal como queda escrito en `smb.conf` |
| `passdb backend = samba_dsdb` | Las cuentas se guardan en la base de datos del directorio |
| `idmap_ldb:use rfc2307 = yes` | Efecto de `--use-rfc2307`: se usan los atributos Unix del directorio |
| `vfs objects = dfs_samba4 acl_xattr` | Módulos que guardan los permisos de Windows en atributos extendidos del sistema de ficheros |

Por último, se comprueba el **nivel funcional** del dominio, que indica a qué versión de Windows Server equivale:

```bash
root@dc:~# samba-tool domain level show
Domain and forest function level for domain 'DC=instituto,DC=local'

Forest function level: (Windows) 2008 R2
Domain function level: (Windows) 2008 R2
Lowest function level of a DC: (Windows) 2008 R2
```

---

## 8. Primer usuario del dominio

**SERVIDOR**

Para probar los clientes en los documentos siguientes hace falta un usuario del dominio. Se crea `alumno` con `samba-tool`:

```bash
root@dc:~# samba-tool user create alumno
New Password:
Retype Password:
User 'alumno' added successfully
root@dc:~# samba-tool user list
alumno
Guest
Administrator
krbtgt
```

| Usuario | Qué es |
|---------|--------|
| `alumno` | El usuario que se acaba de crear |
| `Administrator` | Administrador del dominio, creado en el aprovisionamiento |
| `Guest` | Cuenta de invitado, deshabilitada por defecto |
| `krbtgt` | Cuenta interna de Kerberos, con cuya clave se cifran los TGT. No se usa para iniciar sesión |

El resto de órdenes de administración de usuarios, grupos y equipos con `samba-tool` se explica en el [documento 08](./08_administrar_servidor_samba.md).
