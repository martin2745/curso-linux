# Samba: compartición de archivos entre Linux y Windows

## Índice

1. [Introducción a Samba](#1-introducción-a-samba)
2. [Modos de operación de Samba](#2-modos-de-operación-de-samba)
   - 2.1. [Servidor independiente (Standalone)](#21-servidor-independiente-standalone)
   - 2.2. [Miembro de dominio (Active Directory)](#22-miembro-de-dominio-active-directory)
   - 2.3. [Comparativa de modos](#23-comparativa-de-modos)
3. [Arquitectura y demonios de Samba](#3-arquitectura-y-demonios-de-samba)
   - 3.1. [smbd](#31-smbd)
   - 3.2. [nmbd](#32-nmbd)
   - 3.3. [winbindd](#33-winbindd)
   - 3.4. [Comprobar demonios y puertos](#34-comprobar-demonios-y-puertos)
4. [El demonio samba](#4-el-demonio-samba)
5. [Instalación de paquetes esenciales](#5-instalación-de-paquetes-esenciales)
   - 5.1. [Paquete Samba principal](#51-paquete-samba-principal)
   - 5.2. [Paquetes comunes](#52-paquetes-comunes)
   - 5.3. [Paquetes cliente y verificación](#53-paquetes-cliente-y-verificación)
6. [Configuración principal: smb.conf](#6-configuración-principal-smbconf)
   - 6.1. [Estructura del archivo](#61-estructura-del-archivo)
   - 6.2. [Sección \[global\]](#62-sección-global)
   - 6.3. [Directivas clave](#63-directivas-clave)
   - 6.4. [Validar la configuración con testparm](#64-validar-la-configuración-con-testparm)
7. [Definición de recursos compartidos](#7-definición-de-recursos-compartidos)
   - 7.1. [Configuración básica de un recurso](#71-configuración-básica-de-un-recurso)
   - 7.2. [Control de acceso](#72-control-de-acceso)
   - 7.3. [Permisos UNIX: create mask y directory mask](#73-permisos-unix-create-mask-y-directory-mask)
   - 7.4. [Ejemplo completo de recurso](#74-ejemplo-completo-de-recurso)
8. [Gestión de usuarios y seguridad](#8-gestión-de-usuarios-y-seguridad)
   - 8.1. [Mapeo de usuarios (username map)](#81-mapeo-de-usuarios-username-map)
   - 8.2. [Herramientas de gestión: smbpasswd y pdbedit](#82-herramientas-de-gestión-smbpasswd-y-pdbedit)
9. [Herramientas de administración](#9-herramientas-de-administración)
   - 9.1. [smbpasswd](#91-smbpasswd)
   - 9.2. [testparm](#92-testparm)
   - 9.3. [smbstatus](#93-smbstatus)
   - 9.4. [smbcontrol](#94-smbcontrol)
10. [Práctica completa paso a paso](#10-práctica-completa-paso-a-paso)
    - 10.1. [Escenario y topología de red](#101-escenario-y-topología-de-red)

---

## 1. Introducción a Samba

**Samba** es una implementación libre del protocolo **SMB/CIFS** (*Server Message Block / Common Internet File System*), el protocolo que usa Windows para compartir archivos, impresoras y otros recursos en red. Gracias a Samba, un servidor Linux puede:

- Compartir carpetas e impresoras con clientes Windows, Linux y macOS.
- Autenticar usuarios con su propia base de datos o contra un dominio de Windows.
- Unirse a un dominio de **Active Directory** como un miembro más, o incluso actuar como **controlador de dominio**.

Desde el punto de vista del cliente Windows, un servidor Samba es indistinguible de un servidor Windows: se accede a sus recursos con rutas UNC del tipo `\\servidor\recurso`.

> **Nota:** CIFS es el nombre que se dio a una versión antigua de SMB (SMB1). Hoy se usan SMB2 y SMB3, más rápidos y seguros, pero el término "CIFS" sigue apareciendo en herramientas como `mount -t cifs`.

---

## 2. Modos de operación de Samba

Samba ofrece flexibilidad para integrarse en diferentes infraestructuras de red, adaptándose a las necesidades de cada entorno. El modo de operación determina **quién autentica a los usuarios** y **dónde están sus cuentas**, y se controla principalmente con la directiva `security` del archivo `smb.conf`.

### 2.1. Servidor independiente (Standalone)

En este modo, Samba actúa como un **servidor de archivos autónomo**, gestionando sus propios usuarios y grupos. Es ideal para **entornos pequeños** o cuando no se requiere integración con un dominio de Windows. La autenticación de usuarios se realiza directamente en el servidor Linux.

Características principales:

- Las cuentas de Samba se guardan en una base de datos local (por defecto `tdbsam`).
- Cada usuario de Samba **debe existir también como usuario del sistema Linux**, porque Samba accede al disco con los permisos de ese usuario.
- La contraseña de Samba es **independiente** de la contraseña de Linux: se gestiona con `smbpasswd`.
- Se configura con `security = user` (valor por defecto).

```ini
[global]
   workgroup = WORKGROUP
   security = user
   passdb backend = tdbsam
```

> **Recuerda:** En modo standalone no hay un servidor central de cuentas. Si tienes 3 servidores Samba, tendrás que crear los usuarios 3 veces. Por eso este modo encaja en redes pequeñas o laboratorios.

### 2.2. Miembro de dominio (Active Directory)

Samba puede **unirse a un dominio de Active Directory (AD)** de Windows, permitiendo que el servidor Linux actúe como un miembro más del dominio. Esto habilita la **autenticación centralizada de usuarios** y el uso de **políticas de seguridad de AD**, simplificando la gestión en redes más grandes.

Características principales:

- Los usuarios inician sesión con sus credenciales del dominio (`EMPRESA\usuario`); no hay que crear cuentas locales de Samba.
- La autenticación se realiza contra los controladores de dominio mediante **Kerberos**.
- El demonio `winbindd` traduce los usuarios y grupos de AD a usuarios y grupos que Linux entiende (UID/GID).
- Se configura con `security = ads`.

Fragmento orientativo de un servidor miembro de un dominio `EMPRESA.LOCAL`:

```ini
[global]
   workgroup = EMPRESA
   realm = EMPRESA.LOCAL
   security = ads

   # Asignación de IDs de Linux a usuarios/grupos del dominio
   idmap config * : backend = tdb
   idmap config * : range = 3000-7999
   idmap config EMPRESA : backend = rid
   idmap config EMPRESA : range = 10000-999999

   winbind use default domain = yes
   template shell = /bin/bash
```

Una vez configurado, el equipo se une al dominio con una cuenta con permisos de administrador del dominio:

```bash
sudo net ads join -U Administrador
```

| Parámetro | Descripción |
|-----------|-------------|
| `net ads join` | Une el servidor al dominio de Active Directory |
| `-U Administrador` | Usuario del dominio con permisos para unir equipos (pedirá su contraseña) |

> **Importante:** Para unirse a un dominio AD, el servidor Linux debe usar como DNS el del controlador de dominio y tener la **hora sincronizada** con él (por ejemplo con `chrony`). Kerberos rechaza la autenticación si la diferencia horaria supera los 5 minutos.

### 2.3. Comparativa de modos

| Aspecto | Standalone | Miembro de dominio | Controlador de dominio (AD DC) |
|---------|------------|--------------------|--------------------------------|
| Directiva | `security = user` | `security = ads` | `server role = active directory domain controller` |
| ¿Dónde están las cuentas? | En el propio servidor (`tdbsam`) | En el controlador de dominio de AD | En el propio Samba (actúa como AD) |
| Autenticación | Local | Kerberos contra el DC | Samba es el que autentica |
| Demonios principales | `smbd` y `nmbd` | `smbd`, `nmbd` y `winbindd` | `samba` (monolítico) |
| Entorno típico | Pequeño, laboratorio, hogar | Empresa con Windows Server | Empresa que sustituye Windows Server por Linux |

> **Nota:** El tercer rol, el de controlador de dominio, se explica más adelante en [El demonio samba](#4-el-demonio-samba).

---

## 3. Arquitectura y demonios de Samba

Samba utiliza **múltiples demonios** (procesos que se ejecutan en segundo plano) para gestionar servicios de red y autenticación. Cada uno se encarga de una tarea concreta:

```text
          Cliente Windows / Linux
                    │
     ┌──────────────┼──────────────────┐
     │              │                  │
 TCP 445/139    UDP 137/138       Autenticación
     │              │              contra AD
     ▼              ▼                  ▼
  ┌──────┐      ┌──────┐         ┌──────────┐
  │ smbd │      │ nmbd │         │ winbindd │
  └──────┘      └──────┘         └──────────┘
  Archivos e    Nombres NetBIOS   Puente PAM/NSS
  impresoras    y navegación      ↔ Windows AD/NT4
```

### 3.1. smbd

- **Función:** gestiona la **compartición de archivos e impresión**. Se encarga también de la **autenticación y autorización** de los clientes SMB (comprueba quién es el usuario y a qué recursos puede acceder).
- **Puertos:** TCP **445** y **139**.

| Puerto | Protocolo | Uso |
|--------|-----------|-----|
| 445 | TCP | SMB directo sobre TCP (*SMB over TCP*). Es el puerto que usan los clientes modernos |
| 139 | TCP | SMB sobre NetBIOS (*NetBIOS Session Service*). Se mantiene por compatibilidad con clientes antiguos |

> **Nota:** Es el demonio imprescindible: sin `smbd` no hay recursos compartidos. Cada cliente conectado genera un proceso hijo de `smbd`.

### 3.2. nmbd

- **Función:** **resolución de nombres NetBIOS** y **navegación en red** (lo que hace que el servidor aparezca en "Red" del explorador de archivos con su nombre). Es esencial para **redes legacy**.
- **Puertos:** UDP **137** y **138**.

| Puerto | Protocolo | Uso |
|--------|-----------|-----|
| 137 | UDP | *NetBIOS Name Service*: traduce nombres NetBIOS a direcciones IP |
| 138 | UDP | *NetBIOS Datagram Service*: anuncios y navegación por la red |

> **Nota:** **NetBIOS** (*Network Basic Input/Output System*) es un sistema de nombres antiguo, anterior a la generalización de DNS, que originalmente permitía que los ordenadores de una red se localizaran y comunicaran sin tener que usar direcciones IP directamente.
>
> Por ejemplo, un ordenador podría identificarse en la red de las siguientes formas:
>
> - **Nombre NetBIOS:** `PC-SALA`
> - **Dirección IP:** `192.168.1.25`
> - **Nombre DNS local:** `pc-sala.local`
>
> En Windows, el nombre NetBIOS suele coincidir con el nombre del equipo, aunque técnicamente son conceptos distintos. Otros dispositivos pueden usarlo para acceder a carpetas compartidas mediante una ruta como `\\PC-SALA\Documentos`.
>
> En redes modernas, los clientes suelen conectarse por IP o por nombre DNS, por lo que `nmbd` es opcional. Además, las versiones recientes de Windows ya no usan NetBIOS para descubrir equipos en "Red", sino **WS-Discovery**.

### 3.3. winbindd

- **Función:** actúa como **puente entre la autenticación de Linux (PAM/NSS) y los directorios de Windows (AD/NT4)**.
  - **NSS** (*Name Service Switch*): permite que comandos como `id` o `ls -l` muestren usuarios y grupos del dominio como si fueran locales.
  - **PAM** (*Pluggable Authentication Modules*): permite que los usuarios del dominio inicien sesión en el propio Linux.
  - Traduce los identificadores de Windows (**SID**) a identificadores de Linux (**UID/GID**).
- **Indispensable en dominios Active Directory.** En un servidor standalone no es necesario.

### 3.4. Comprobar demonios y puertos

Para ver el estado de los demonios en Debian/Ubuntu:

```bash
root@standalone:~# systemctl status smbd
● smbd.service - Samba SMB Daemon
     Loaded: loaded (/usr/lib/systemd/system/smbd.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-12-02 10:46:47 UTC; 24min ago
...
```

Para comprobar que Samba está escuchando en sus puertos:

```bash
root@standalone:~# ss -tulpn | grep -E ':(137|138|139|445)\b'
tcp   LISTEN 0      50              0.0.0.0:445       0.0.0.0:*    users:(("smbd",pid=1195,fd=29))
tcp   LISTEN 0      50              0.0.0.0:139       0.0.0.0:*    users:(("smbd",pid=1195,fd=30))
tcp   LISTEN 0      50                 [::]:445          [::]:*    users:(("smbd",pid=1195,fd=27))
tcp   LISTEN 0      50                 [::]:139          [::]:*    users:(("smbd",pid=1195,fd=28))
```

| Parámetro | Descripción |
|-----------|-------------|
| `-t` | Muestra sockets TCP |
| `-u` | Muestra sockets UDP |
| `-l` | Solo sockets en escucha (*listening*) |
| `-p` | Muestra el proceso que usa cada socket (requiere `sudo`) |
| `-n` | Muestra puertos en formato numérico, sin resolver nombres |

> **Importante:** En la salida anterior solo aparecen los puertos TCP de `smbd`, y no los UDP 137 y 138 de `nmbd`. La configuración por defecto de Ubuntu incluye `disable netbios = yes` (se ve en la salida de `testparm` del apartado 6.4), así que NetBIOS está desactivado y `nmbd` no atiende peticiones. Para saber si está en marcha en tu servidor, ejecuta `systemctl is-active nmbd`. En estos apuntes se reinicia solo `smbd`; si en tu servidor `nmbd` está activo, reinícialo también con `systemctl restart smbd nmbd`.

Si hay un cortafuegos activo, hay que abrir los puertos de Samba:

```bash
root@standalone:~# ufw allow Samba
```

> **Importante:** El nombre de los servicios cambia según la distribución:
>
> | Demonio | Debian/Ubuntu | CentOS/RHEL |
> |---------|---------------|-------------|
> | `smbd` | `smbd` | `smb` |
> | `nmbd` | `nmbd` | `nmb` |
> | `winbindd` | `winbind` | `winbind` |
> | `samba` (AD DC) | `samba-ad-dc` | `samba` |

---

## 4. El demonio samba

El demonio **`samba`** (en minúsculas) se refiere al **proceso monolítico** que puede operar como un **controlador de dominio de Active Directory**. No hay que confundirlo con "Samba" (el proyecto o el paquete).

Funcionalidad del demonio `samba`:

- Es un **demonio monolítico** cuando opera en el rol de **controlador de dominio de Active Directory**: un único proceso agrupa todos los servicios que necesita un DC (LDAP, Kerberos, DNS interno, replicación, etc.).
- **Inicia los procesos `smbd` y `winbindd` internamente** cuando actúa como controlador de dominio. No hay que arrancarlos por separado.
- **No se utiliza habitualmente** en un servidor de archivos simple que es miembro de un dominio. En ese caso, `smbd` y `nmbd` son los demonios principales.

| Rol del servidor | Qué se arranca |
|------------------|----------------|
| Standalone | `smbd` (+ `nmbd` opcional) |
| Miembro de dominio | `smbd`, `nmbd` y `winbindd` por separado |
| Controlador de dominio AD | Solo `samba`, que lanza internamente `smbd` y `winbindd` |

En un controlador de dominio con Debian/Ubuntu, los servicios independientes se deshabilitan y se usa solo `samba-ad-dc`:

```bash
sudo systemctl disable --now smbd nmbd winbind
sudo systemctl unmask samba-ad-dc
sudo systemctl enable --now samba-ad-dc
```

| Parámetro | Descripción |
|-----------|-------------|
| `disable --now` | Deshabilita el arranque automático y detiene el servicio en ese momento |
| `unmask` | Quita el "bloqueo" de un servicio enmascarado (en Debian `samba-ad-dc` viene enmascarado por defecto) |
| `enable --now` | Habilita el arranque automático y lo inicia inmediatamente |

> **Advertencia:** En un controlador de dominio no deben ejecutarse `smbd`, `nmbd` ni `winbind` como servicios independientes: entrarían en conflicto con los procesos que lanza `samba`.

---

## 5. Instalación de paquetes esenciales

Para configurar un servidor Samba en **modo independiente (standalone)** y compartir carpetas en Linux, es fundamental instalar los paquetes adecuados. Esto asegura que el sistema tenga todas las herramientas y demonios necesarios para funcionar correctamente.

### 5.1. Paquete Samba principal

**Descripción:** proporciona el demonio principal `smbd` y otras utilidades esenciales para la compartición de archivos e impresión.

```bash
root@standalone:~# apt update
root@standalone:~# apt install samba -y
```

| Parámetro | Descripción |
|-----------|-------------|
| `apt update` | Actualiza la lista de paquetes disponibles en los repositorios |
| `apt install <paquete>` | Instala el paquete y sus dependencias |

### 5.2. Paquetes comunes

**Descripción:** incluye archivos de configuración, bibliotecas y utilidades compartidas que son necesarios para el correcto funcionamiento de Samba, tanto del servidor como de componentes comunes.

```bash
root@standalone:~# apt install samba-common -y
```

> **Nota:** Normalmente `samba-common` se instala automáticamente como dependencia de `samba`, pero conviene conocerlo porque es el paquete que aporta, entre otras cosas, la configuración base en `/etc/samba/`.

### 5.3. Paquetes cliente y verificación

Para probar el servidor desde la propia máquina o desde otro Linux conviene instalar también las herramientas cliente:

```bash
root@cliente:~# apt install smbclient cifs-utils -y
```

| Paquete | Para qué sirve |
|---------|----------------|
| `smbclient` | Cliente de línea de comandos tipo FTP para listar y usar recursos SMB. En Red Hat y derivadas, el paquete se llama `samba-client` |
| `cifs-utils` | Permite montar recursos SMB en el sistema de archivos con `mount -t cifs` |

Comprobar la versión instalada y el estado del servicio:

```bash
root@standalone:~# smbd --version
Version 4.23.6-Ubuntu-4.23.6+dfsg-1ubuntu2.2
root@standalone:~# systemctl status smbd
● smbd.service - Samba SMB Daemon
     Loaded: loaded (/usr/lib/systemd/system/smbd.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-12-02 10:46:47 UTC; 30min ago
...
```

> **Nota:** En Debian/Ubuntu el servicio se inicia y habilita automáticamente tras la instalación.

> **Importante:** Una vez instalados estos paquetes, el siguiente paso será configurar el archivo principal `/etc/samba/smb.conf` para definir los recursos compartidos. Antes de tocarlo, haz una copia de seguridad:

```bash
root@standalone:~# cp -pv /etc/samba/smb.conf /etc/samba/smb.conf.bak
'/etc/samba/smb.conf' -> '/etc/samba/smb.conf.bak'
```

---

## 6. Configuración principal: smb.conf

### 6.1. Estructura del archivo

El archivo `/etc/samba/smb.conf` es el **archivo de configuración central** de Samba. Está dividido en **secciones**, cada una con un nombre entre corchetes, seguidas de directivas con el formato `parámetro = valor`.

```ini
# Esto es un comentario
; Esto también es un comentario

[global]
   # Comportamiento general del servidor

[homes]
   # Recurso especial: comparte el directorio personal de cada usuario

[printers]
   # Recurso especial: comparte las impresoras del sistema

[documentos]
   # Recurso compartido personalizado
```

| Sección | Descripción |
|---------|-------------|
| `[global]` | Opciones que afectan a todo el servidor (seguridad, logs, protocolo, grupo de trabajo...) |
| `[homes]` | Sección especial: cada usuario ve automáticamente un recurso con su carpeta personal |
| `[printers]` | Sección especial para compartir impresoras |
| `[nombre]` | Cualquier otro nombre define un recurso compartido con ese nombre |

> **Nota:** Las líneas que empiezan por `#` o `;` son comentarios. La sangría no es obligatoria, pero mejora mucho la legibilidad.

### 6.2. Sección [global]

Define el **comportamiento del servidor** y la **seguridad del sistema**.

```ini
[global]
   workgroup = WORKGROUP
   server string = Servidor Samba
   security = user
   map to guest = Bad User
   log file = /var/log/samba/%m.log
   max log size = 50
   server min protocol = SMB2
```

Explicación línea a línea:

| Directiva | Valor | Significado |
|-----------|-------|-------------|
| `workgroup` | `WORKGROUP` | Grupo de trabajo (o dominio NetBIOS) al que pertenece el servidor. Debe coincidir con el de los clientes Windows, que por defecto es `WORKGROUP` |
| `server string` | `Servidor Samba` | Descripción del servidor que verán los clientes al explorar la red |
| `security` | `user` | Modo de seguridad: los clientes deben identificarse con usuario y contraseña |
| `map to guest` | `Bad User` | Si el usuario no existe, se le trata como invitado en lugar de rechazarlo |
| `log file` | `/var/log/samba/%m.log` | Ruta del log. `%m` se sustituye por el nombre del equipo cliente, así se genera **un log por cliente** |
| `max log size` | `50` | Tamaño máximo de cada log en **KB**. Al superarlo, se renombra a `.old` y se empieza uno nuevo |
| `server min protocol` | `SMB2` | Versión mínima del protocolo aceptada. Deja fuera SMB1 |

Samba permite usar **variables** que se sustituyen en tiempo de ejecución, muy útiles en rutas de logs o de recursos:

| Variable | Se sustituye por |
|----------|------------------|
| `%m` | Nombre NetBIOS del equipo cliente |
| `%I` | Dirección IP del cliente |
| `%U` | Nombre de usuario de la sesión |
| `%S` | Nombre del recurso compartido actual |
| `%h` | Nombre de host del servidor |

### 6.3. Directivas clave

**`security = user`** → Usuario y contraseña. Valida contra una base de datos local (`tdbsam`) o un backend externo.

Es el modo por defecto. El cliente envía usuario y contraseña, y Samba los comprueba en la base de datos indicada por la directiva `passdb backend`:

| Backend | Descripción |
|---------|-------------|
| `tdbsam` | Base de datos local en formato TDB (opción por defecto). Ideal para servidores standalone |
| `ldapsam` | Las cuentas se guardan en un servidor LDAP externo |
| `smbpasswd` | Archivo de texto antiguo; obsoleto, solo por compatibilidad |

**`security = ads`** → Unión a un Active Directory moderno con Kerberos.

El servidor delega la autenticación en los controladores de dominio de AD. Requiere además la directiva `realm` (el nombre DNS del dominio en mayúsculas, p. ej. `EMPRESA.LOCAL`) y unir el equipo con `net ads join`.

Resumen de valores de `security`:

| Valor | Uso |
|-------|-----|
| `user` | Standalone: cuentas locales de Samba (por defecto) |
| `ads` | Miembro de un dominio Active Directory (Kerberos) |
| `domain` | Miembro de un dominio antiguo estilo Windows NT4 (legacy) |

> **Nota:** Los antiguos modos `share` y `server` se eliminaron en Samba 4. Si los ves en apuntes viejos, ya no son válidos.

**`map to guest`** → Permite el acceso como invitado si el usuario no existe.

| Valor | Comportamiento |
|-------|----------------|
| `Never` | Nunca se mapea a invitado; usuario incorrecto = acceso denegado (valor por defecto) |
| `Bad User` | Si el **usuario no existe**, se le trata como invitado. Si existe y la contraseña es incorrecta, se rechaza |
| `Bad Password` | Si la **contraseña es incorrecta**, se le trata como invitado |

El invitado accede con la cuenta Linux indicada en `guest account` (por defecto `nobody`), y solo a los recursos que tengan `guest ok = yes`.

> **Advertencia:** Evita `map to guest = Bad Password`: un usuario que se equivoque de contraseña entraría como invitado sin enterarse, lo que provoca errores difíciles de diagnosticar. Además, las versiones recientes de Windows 10/11 bloquean por defecto el acceso como invitado a recursos SMB2/SMB3.

**`server min protocol`** → *Hardening* básico deshabilitando protocolos inseguros.

Con `server min protocol = SMB2` el servidor rechaza a los clientes que solo hablen SMB1 (también llamado `NT1` o CIFS).

| Versión | Introducida con | Observaciones |
|---------|-----------------|---------------|
| SMB1 / NT1 | Windows antiguos | Insegura y lenta. Debe deshabilitarse |
| SMB2 | Windows Vista / 7 | Mejor rendimiento, menos comandos |
| SMB3 | Windows 8 / Server 2012 | Añade cifrado de extremo a extremo |

> **Advertencia:** SMB1 tiene vulnerabilidades graves; la más conocida es la explotada por el ransomware **WannaCry** (EternalBlue, 2017). Desde Samba 4.11, SMB1 ya viene deshabilitado por defecto, pero conviene dejarlo explícito en la configuración.

### 6.4. Validar la configuración con testparm

Después de cada cambio en `smb.conf` hay que comprobar que no hay errores de sintaxis:

```bash
testparm
testparm -s
```

```bash
root@standalone:~# testparm -s
Load smb config files from /etc/samba/smb.conf
Loaded services file OK.
Weak crypto is allowed by GnuTLS (e.g. NTLM as a compatibility fallback)

Server role: ROLE_STANDALONE

# Global parameters
[global]
        disable netbios = Yes
        log file = /var/log/samba/log.%m
        logging = file
        map to guest = Bad User
        max log size = 1000
        obey pam restrictions = Yes
        pam password change = Yes
        panic action = /usr/share/samba/panic-action %d
        passwd chat = *Enter\snew\s*\spassword:* %n\n *Retype\snew\s*\spassword:* %n\n *password\supdated\ssuccessfully* .
        passwd program = /usr/bin/passwd %u
        server role = standalone server
        server string = %h server (Samba, Ubuntu)
        unix password sync = Yes
        usershare allow guests = Yes
        idmap config * : backend = tdb


[printers]
        browseable = No
        comment = All Printers
        create mask = 0700
        path = /var/tmp
        printable = Yes


[print$]
        comment = Printer Drivers
        path = /var/lib/samba/printers
```

| Parámetro | Descripción |
|-----------|-------------|
| *(sin parámetros)* | Analiza `smb.conf`, informa de errores y, tras pulsar Enter, muestra la configuración cargada |
| `-s` | Muestra la configuración directamente, sin esperar a que se pulse Enter |
| `-v` | Muestra también los valores por defecto de todas las directivas |

Si todo está bien, aparecerá el mensaje `Loaded services file OK.`. Después se reinicia el servicio para aplicar los cambios:

```bash
root@standalone:~# systemctl restart smbd
```

> **Importante:** Reinicia siempre el servicio tras modificar `smb.conf`. Si `testparm` muestra errores, corrígelos antes de reiniciar.

> **Nota:** Tienes más opciones y ejemplos de `testparm` en [Herramientas de administración](#92-testparm). Allí se explica también cómo aplicar cambios sin reiniciar con `smbcontrol`.

---

## 7. Definición de recursos compartidos

Cada sección de `smb.conf` que no sea `[global]`, `[homes]` ni `[printers]` define un **recurso compartido**: un directorio del servidor accesible por red, con su propio **control de acceso y permisos**.

### 7.1. Configuración básica de un recurso

```ini
[documentos]
   comment = Documentos del Departamento
   path = /srv/samba/docs
   read only = no
   browsable = yes
```

| Directiva | Significado |
|-----------|-------------|
| `[documentos]` | Nombre del recurso. Es el nombre con el que se accede desde la red: `\\servidor\documentos` |
| `comment` | Descripción que verán los clientes junto al recurso |
| `path` | Ruta real del directorio en el servidor Linux |
| `read only = no` | Permite escribir en el recurso (equivale a `writable = yes`). Por defecto es `yes` (solo lectura) |
| `browsable = yes` | El recurso aparece al listar los recursos del servidor. Con `no` se oculta, pero sigue siendo accesible si se conoce el nombre |

El directorio indicado en `path` **debe existir** y tener permisos adecuados en Linux, porque Samba no lo crea:

```bash
sudo mkdir -p /srv/samba/docs
sudo chown root:profesores /srv/samba/docs
sudo chmod 2770 /srv/samba/docs
```

| Comando | Descripción |
|---------|-------------|
| `mkdir -p` | Crea el directorio y todos los directorios padre que falten |
| `chown root:profesores` | Asigna como propietario a `root` y como grupo a `profesores` |
| `chmod 2770` | `770` = propietario y grupo con todos los permisos, el resto sin acceso. El `2` inicial activa el bit **setgid**: los archivos creados dentro heredan el grupo `profesores` |

> **Nota — ¿Para qué sirve el setgid aquí?** En Debian/Ubuntu, `useradd` crea para cada usuario un grupo personal con su mismo nombre, que es su grupo principal (`-G profesores` solo añade `profesores` como grupo secundario). Sin setgid, un archivo creado por `antosaco` pertenecería al grupo `antosaco`:
>
> ```bash
> -rw-rw---- 1 antosaco antosaco    informe.odt   ← profe2 no puede ni leerlo
> -rw-rw---- 1 antosaco profesores  informe.odt   ← con setgid: todo el grupo accede
> ```
>
> Con el setgid, todo lo que se crea dentro hereda el grupo `profesores`, y el `rw` del grupo (`create mask = 0660`) se aplica a todos los profesores. Las subcarpetas nuevas también heredan el setgid, así que el efecto se propaga hacia abajo.
>
> **Matiz importante:** `setgid` **no da permiso de acceso** ni simula que alguien ajeno pertenezca al grupo. Con `2770`, el usuario sigue teniendo que pertenecer a `profesores` (como grupo secundario) para poder entrar y crear elementos; lo único que cambia `setgid` es **con qué grupo nacen** los archivos y subcarpetas nuevos (heredan `profesores` en lugar del grupo principal personal del usuario).
>
> El primer dígito de `2770` corresponde a los permisos especiales (4 = setuid, 2 = setgid, 1 = sticky). Con `ls -ld /srv/samba/docs` se reconoce por la `s` en la posición de ejecución del grupo: `drwxrws---`.

> **Importante:** Los permisos efectivos son la **combinación** de dos capas: los permisos de Samba (`smb.conf`) y los permisos del sistema de archivos Linux. Aunque `smb.conf` diga `read only = no`, si el usuario Linux no tiene permiso de escritura en la carpeta, no podrá escribir.

> **Nota:** Un recurso cuyo nombre acaba en `$` (por ejemplo `[admin$]`) queda oculto para los clientes Windows al explorar la red, de forma similar a `browsable = no`.

### 7.2. Control de acceso

Configuración de directorios compartidos con **control de acceso y permisos**:

```bash
   valid users = @profesores, antosaco
   write list = antosaco
   create mask = 0660
   directory mask = 0770
```

**`valid users`** → lista de usuarios y grupos permitidos. Solo ellos pueden conectarse al recurso; cualquier otro usuario será rechazado.

- `@profesores` → el símbolo **`@`** indica que es un **grupo** de Linux: se permite a todos sus miembros.
- `antosaco` → sin `@`, es un **usuario** concreto.
- Los elementos se separan con comas (o espacios).

**`write list`** → usuarios (o `@grupos`) con **permiso de escritura explícito**. Los usuarios de esta lista podrán escribir **aunque el recurso esté en `read only = yes`**.

> **Importante:** Si el recurso tiene `read only = no`, todos los usuarios de `valid users` ya pueden escribir, así que `write list` no aporta nada. `write list` cobra sentido cuando el recurso es de solo lectura (`read only = yes`) y quieres que solo algunos usuarios puedan modificarlo. En este ejemplo: todos los profesores leen, pero solo `antosaco` escribe.

Otras directivas de control de acceso que complementan a las anteriores:

| Directiva | Descripción |
|-----------|-------------|
| `invalid users` | Usuarios o grupos a los que se **deniega** el acceso explícitamente |
| `read list` | Usuarios que solo podrán **leer**, aunque el recurso sea `read only = no` |
| `guest ok` | `yes` permite el acceso como invitado sin contraseña |
| `hosts allow` | Equipos o redes que pueden conectarse (ej: `192.168.100.`) |
| `hosts deny` | Equipos o redes a los que se deniega la conexión |

### 7.3. Permisos UNIX: create mask y directory mask

Cuando un cliente Windows crea un archivo o carpeta en el recurso, Samba tiene que decidir qué **permisos Linux** le asigna. Para eso se usan las máscaras, expresadas en **octal**:

- **`create mask`** → permisos máximos para los **ficheros nuevos** creados a través de Samba dentro del recurso.
- **`directory mask`** → permisos máximos para los **directorios nuevos** (subcarpetas) creados a través de Samba dentro del recurso.

| Máscara | Octal | Simbólico | Propietario | Grupo | Otros |
|---------|-------|-----------|-------------|-------|-------|
| `create mask` | `0660` | `rw-rw----` | Lectura y escritura | Lectura y escritura | Sin acceso |
| `directory mask` | `0770` | `rwxrwx---` | Todo | Todo | Sin acceso |

Recordatorio de los valores octales:

| Valor | Permiso |
|-------|---------|
| 4 | `r` – lectura |
| 2 | `w` – escritura |
| 1 | `x` – ejecución (en directorios: poder entrar en ellos) |
| 0 | Sin permisos |

> **Nota:** Los directorios necesitan el permiso `x` para poder acceder a su contenido; por eso `directory mask` usa `7` (rwx) mientras que `create mask` usa `6` (rw-). Los archivos de datos no necesitan permiso de ejecución.

> **Nota:** Técnicamente la máscara se aplica con un AND lógico sobre los permisos que solicita el cliente: indica el **máximo** permitido, nunca añade permisos. Los valores por defecto son `0744` para archivos y `0755` para directorios.

> **Nota:** Ambas máscaras **solo se aplican a elementos nuevos creados a través de Samba** (fijando los permisos reales con los que nacen en el disco Linux). No modifican los permisos de ficheros o carpetas que ya existían, ni los de la carpeta raíz del recurso, ni los de elementos creados directamente desde la terminal Linux (por SSH o en local).

> **Nota — ¿Por qué `directory mask = 0770` y no `2770`?** Como la máscara actúa como un límite máximo (AND lógico) y no activa bits especiales por sí sola, poner `2770` no activaría el `setgid` (`2`): simplemente dejaría pasar ese bit si el cliente de red lo pidiera, pero los clientes Windows/SMB no solicitan bits especiales de UNIX. El `0` inicial de `0770` indica permisos normales sin bits especiales; la herencia del grupo `profesores` ya queda garantizada por el `chmod 2770` en Linux sobre la carpeta padre y por `force group = profesores` en Samba.

### 7.4. Ejemplo completo de recurso

Uniendo la configuración básica y el control de acceso, con una configuración coherente (todos los profesores leen, solo `antosaco` escribe):

```ini
[documentos]
   comment = Documentos del Departamento
   path = /srv/samba/docs
   browsable = yes
   read only = yes
   valid users = @profesores, antosaco
   write list = antosaco
   create mask = 0660
   directory mask = 0770
   force group = profesores
```

> **Nota:** `force group = profesores` hace que todos los archivos creados pertenezcan al grupo `profesores`, independientemente del grupo principal del usuario que los cree. Así el resto de profesores puede acceder a ellos gracias a los permisos de grupo de las máscaras.

> **Recuerda:** `force group` y el setgid del directorio (`chmod 2770`) consiguen lo mismo, pero en capas distintas:
>
> | Mecanismo | Capa | Cubre |
> |-----------|------|-------|
> | `force group` | Samba (`smb.conf`) | Solo lo que se crea **a través de Samba** |
> | setgid (`chmod 2770`) | Sistema de archivos Linux | **Todo** lo que se crea en la carpeta: por Samba, desde la terminal, con scripts u otros servicios (FTP, NFS...) |
>
> Si solo se accede por Samba, bastaría con `force group`. Aun así, conviene mantener los dos como defensa en profundidad: si uno falla o se elimina, el otro sigue garantizando que los archivos pertenecen al grupo correcto.

**Cómo se combinan los permisos de Samba y Linux en este ejemplo**

El acceso efectivo funciona como **dos filtros seguidos** (siempre manda el más restrictivo): primero filtra **Samba** por red (`smb.conf`) y después **Linux** en disco (`chown root:profesores` y `chmod 2770 /srv/samba/docs`).

| Usuario | En Linux (`2770`, `root:profesores`) | En Samba (`smb.conf`) | Resultado real por red (Samba) |
|---|---|---|---|
| **`antosaco`** | Pertenece a `profesores` → `rwx` en disco | Está en `valid users` y en `write list` → leer y escribir | **Lectura y escritura** |
| **Resto de `@profesores`** | Pertenecen a `profesores` → `rwx` en disco | Están en `valid users`, pero `read only = yes` bloquea la escritura | **Solo lectura** |
| **Otros usuarios** (ej. `alumno1`) | Otros = `0` (`---`) → sin acceso | No están en `valid users` → rechazados | **Sin acceso** |
| **`root`** | Propietario = `7` (`rwx`) → control total en local | No está en `valid users` (no debe usarse por Samba) | **Solo administra en local** |

> **Nota:** Aunque por Samba solo escriba `antosaco`, la carpeta en Linux tiene `2770` (`rwx` para el grupo `profesores`) para dejar el sistema de archivos preparado para trabajo en grupo: así, si más adelante cambias `read only = yes` a `no` (o amplías `write list`), el disco ya lo permite sin tener que tocar permisos UNIX.

---

## 8. Gestión de usuarios y seguridad

### 8.1. Mapeo de usuarios (username map)

El archivo **username map** enlaza **usuarios Windows con usuarios Linux**. Es útil cuando el nombre con el que el usuario se identifica en Windows no coincide con su cuenta de Linux.

Se activa en la sección `[global]` de `smb.conf`:

```ini
[global]
   username map = /etc/samba/smbusers
```

Y en el archivo `/etc/samba/smbusers` se definen las equivalencias con el formato `usuario_linux = nombre(s)_windows`:

```ini
# En smbusers:
root = administrator admin
alumno = "Antonio"
```

| Línea | Significado |
|-------|-------------|
| `root = administrator admin` | Si un cliente se conecta como `administrator` o como `admin`, Samba lo trata como el usuario Linux `root` |
| `alumno = "Antonio"` | Si un cliente se conecta como `Antonio`, Samba lo trata como el usuario Linux `alumno` |

- A la **izquierda** va **un solo** usuario Linux.
- A la **derecha** pueden ir **varios** nombres Windows separados por espacios.
- Las comillas son necesarias cuando el nombre Windows contiene espacios (ej: `"Antonio Saco"`).

> **Nota:** En modo `security = user`, el mapeo se aplica **antes** de la autenticación. Es decir, si alguien se conecta como `admin`, deberá introducir la contraseña de Samba del usuario `root`, no una contraseña propia de `admin`.

> **Advertencia:** Mapear usuarios Windows a `root` es peligroso: quien acceda tendrá privilegios de superusuario sobre los archivos compartidos. Se usa en ejemplos didácticos, pero en producción es mejor evitarlo.

### 8.2. Herramientas de gestión: smbpasswd y pdbedit

En modo standalone, cada usuario de Samba necesita **dos cosas**:

1. Existir como **usuario Linux** (en `/etc/passwd`).
2. Estar dado de alta en la **base de datos de Samba** con su propia contraseña.

```bash
# 1. Crear el usuario Linux (sin shell, si solo va a usar Samba)
sudo useradd -M -s /usr/sbin/nologin antosaco

# 2. Darlo de alta en Samba (pide la contraseña de Samba)
sudo smbpasswd -a antosaco
```

| Parámetro | Descripción |
|-----------|-------------|
| `useradd -M` | No crea directorio personal |
| `useradd -s /usr/sbin/nologin` | Asigna un shell que impide iniciar sesión en el sistema: el usuario solo puede usar Samba |

Herramientas para gestionar los usuarios de Samba:

```bash
sudo smbpasswd -a antosaco    # Añade el usuario a Samba
sudo smbpasswd -e antosaco    # Habilita el usuario
sudo smbpasswd -d antosaco    # Deshabilita el usuario (sin borrarlo)
sudo smbpasswd -x antosaco    # Elimina el usuario de Samba
sudo smbpasswd antosaco       # Cambia la contraseña de Samba del usuario
```

| Parámetro | Descripción |
|-----------|-------------|
| `smbpasswd -a` | **Añade** un usuario a Samba. El usuario debe existir antes en Linux |
| `smbpasswd -e` | **Habilita** un usuario que estaba deshabilitado |
| `smbpasswd -d` | **Deshabilita** un usuario: no podrá conectarse, pero su cuenta se conserva |
| `smbpasswd -x` | **Elimina** el usuario de la base de datos de Samba (no lo borra de Linux) |
| *(sin opción)* | Cambia la contraseña de Samba del usuario indicado |

Para consultar los usuarios dados de alta se usa `pdbedit`:

```bash
sudo pdbedit -L
sudo pdbedit -L -v
sudo pdbedit -L -v -u antosaco
```

| Parámetro | Descripción |
|-----------|-------------|
| `-L` | **Lista** los usuarios de la base de datos de Samba |
| `-v` | Modo detallado (*verbose*): muestra SID, último cambio de contraseña, flags de la cuenta, etc. |
| `-u <usuario>` | Limita la consulta a un usuario concreto |

> **Importante:** La contraseña de Samba es **independiente** de la contraseña de Linux. Cambiar una con `passwd` no cambia la otra; para Samba siempre se usa `smbpasswd`.

> **Nota:** El `smb.conf` que trae Ubuntu por defecto incluye `unix password sync = yes` (se ve en la salida de `testparm` del apartado 6.4). Con esa directiva, cuando un usuario cambia su contraseña de Samba, Samba intenta cambiar también la de Linux. En la práctica no ocurre, porque en el paso 5 se sustituye `smb.conf` por una configuración mínima que no la incluye, y las dos contraseñas son totalmente independientes.

> **Recuerda:** `smbpasswd -x` elimina la cuenta de Samba, pero el usuario sigue existiendo en Linux. Para borrarlo del sistema hay que usar además `userdel`.

> **Nota:** En [Herramientas de administración](#91-smbpasswd) tienes todas las opciones de `smbpasswd`, con ejemplos de salida y su uso en scripts.

**Cómo funciona el acceso desde Windows hasta los permisos UNIX (`security = user`)**

En un servidor standalone, a Samba **no le importa cómo se llame la sesión con la que entraste en Windows** (por ejemplo `Pepe`). Lo que cuenta es el usuario de la base de datos de Samba con el que te autenticas en la conexión:

1. **Petición de credenciales desde Windows:** al acceder a `\\servidor\documentos`, Windows prueba automáticamente primero con el usuario y la contraseña de tu sesión local de Windows. Si no coinciden en Samba (lo habitual), muestra una ventana pidiendo usuario y contraseña de red, donde introduces una cuenta dada de alta con `smbpasswd` (por ejemplo, `antosaco`). *(Solo se traduce un nombre distinto si configuras `username map`)*.
2. **Autenticación en Samba:** Samba comprueba ese usuario y su contraseña en su base de datos local (`tdbsam`).
3. **Directivas del recurso (`smb.conf`):** si la contraseña es válida, verifica `valid users`, `read only`, `write list`, etc.
4. **Permisos UNIX del sistema Linux:** una vez superados los filtros de Samba, el proceso `smbd` actúa como **ese usuario real de Linux** (con su UID y sus grupos, salvo que `force user` o `force group` indiquen otra cosa), y el kernel de Linux aplica los permisos UNIX normales (`chmod`, `chown`, `setgid`) sobre la carpeta y los archivos.

---

## 9. Herramientas de administración

Samba incluye varias herramientas de línea de comandos para administrar el servidor. Estas cuatro cubren el ciclo completo: crear usuarios, validar la configuración, aplicarla y supervisar quién está conectado.

| Herramienta | Para qué sirve | Cuándo usarla |
|-------------|----------------|---------------|
| `smbpasswd` | Gestionar las cuentas y contraseñas de Samba | Al dar de alta, bloquear o eliminar usuarios |
| `testparm` | Comprobar que `smb.conf` es correcto | **Siempre** después de editar `smb.conf` |
| `smbstatus` | Ver quién está conectado, a qué recurso y qué archivos tiene abiertos | Supervisión y diagnóstico |
| `smbcontrol` | Enviar órdenes a los demonios en marcha (recargar, desconectar, depurar...) | Para aplicar cambios o actuar sobre conexiones **sin reiniciar** |

Flujo de trabajo habitual al modificar la configuración:

```text
Editar smb.conf → testparm → smbcontrol reload-config (o systemctl restart) → smbstatus
```

### 9.1. smbpasswd

`smbpasswd` gestiona las cuentas de la **base de datos de Samba** (`tdbsam` por defecto). Ya se vio en la [sección de gestión de usuarios](#82-herramientas-de-gestión-smbpasswd-y-pdbedit). Aquí están todas sus opciones y casos de uso.

Funciona de forma distinta según quién lo ejecute:

```bash
smbpasswd [opciones] [usuario]   # Como root: gestiona cualquier cuenta
smbpasswd [opciones]             # Como usuario normal: solo cambia su propia contraseña
```

| Opción | Descripción | ¿Solo root? |
|--------|-------------|:-----------:|
| `-a` | **Añade** un usuario a Samba. Debe existir antes como usuario Linux | Sí |
| `-x` | **Elimina** el usuario de Samba (no de Linux) | Sí |
| `-d` | **Deshabilita** la cuenta: se conserva, pero no puede conectarse | Sí |
| `-e` | **Habilita** una cuenta deshabilitada | Sí |
| `-n` | Deja la cuenta **sin contraseña** | Sí |
| `-s` | Modo silencioso: lee la contraseña de la entrada estándar en lugar de pedirla (para scripts) | No |
| `-r <equipo>` | Cambia la contraseña en un servidor **remoto** | No |
| `-U <usuario>` | Usuario cuya contraseña se cambia en el servidor remoto (se usa con `-r`) | No |
| `-c <archivo>` | Usa un `smb.conf` distinto del habitual | No |

**Dar de alta un usuario**

```bash
sudo smbpasswd -a antosaco
```

```bash
New SMB password:
Retype new SMB password:
Added user antosaco.
```

Si el usuario no existe en Linux, falla:

```bash
Failed to add entry for user noexiste.
```

**Deshabilitar y volver a habilitar una cuenta**

Útil para bloquear temporalmente a un usuario (una baja, una sanción...) sin perder su cuenta ni su contraseña:

```bash
sudo smbpasswd -d profe2
sudo pdbedit -v -u profe2 | grep "Account Flags"
```

```bash
Disabled user profe2.
Account Flags:        [DU         ]
```

Si `profe2` intenta conectarse, el servidor lo rechaza con `NT_STATUS_ACCOUNT_DISABLED`. Para reactivarlo:

```bash
sudo smbpasswd -e profe2
```

Las letras de `Account Flags` indican el estado de la cuenta:

| Flag | Significado |
|------|-------------|
| `U` | Cuenta de usuario normal |
| `D` | Cuenta deshabilitada (*Disabled*) |
| `N` | No requiere contraseña (*No password*) |
| `X` | La contraseña no caduca |
| `L` | Cuenta bloqueada automáticamente (por ejemplo, tras varios intentos fallidos) |
| `W` | Cuenta de equipo (*Workstation trust*) |

**Eliminar un usuario**

```bash
sudo smbpasswd -x profe2
id profe2
```

```bash
Deleted user profe2.
uid=1002(profe2) gid=1003(profe2) groups=1003(profe2),1001(profesores)
```

Como muestra `id`, el usuario sigue existiendo en Linux; solo se ha borrado su cuenta de Samba.

**Cambiar contraseñas**

```bash
# Root cambia la contraseña de cualquier usuario (no pide la anterior)
sudo smbpasswd antosaco

# El usuario cambia su propia contraseña desde otro equipo de la red
smbpasswd -r 192.168.100.10 -U antosaco
```

```bash
Old SMB password:
New SMB password:
Retype new SMB password:
Password changed for user antosaco on 192.168.100.10.
```

> **Nota:** En la práctica los usuarios se crean con shell `/usr/sbin/nologin`, así que no pueden entrar al servidor a ejecutar `smbpasswd`. La opción `-r` les permite cambiar su contraseña de Samba desde su propio equipo, a través de la red.

**Uso en scripts (alta masiva)**

Con `-s`, `smbpasswd` lee la contraseña (dos veces: contraseña y confirmación) de la entrada estándar:

```bash
(echo 'Passw0rd!'; echo 'Passw0rd!') | sudo smbpasswd -a -s antosaco
```

Ejemplo para dar de alta varios usuarios con una contraseña inicial:

```bash
for u in profe1 profe2 profe3; do
  sudo useradd -M -s /usr/sbin/nologin -G profesores "$u"
  (echo 'Cambiame.2026'; echo 'Cambiame.2026') | sudo smbpasswd -a -s "$u"
done
```

> **Advertencia:** Escribir contraseñas en la línea de comandos las deja guardadas en el historial de bash (`~/.bash_history`). Úsalo solo en laboratorio o con contraseñas iniciales que el usuario vaya a cambiar.

> **Advertencia:** `smbpasswd -n` deja la cuenta sin contraseña. Es un riesgo de seguridad y no debe usarse salvo en pruebas muy controladas.

### 9.2. testparm

`testparm` (*test parameters*) **comprueba la sintaxis de `smb.conf`** y muestra la configuración tal y como la entiende Samba. Es la herramienta que hay que ejecutar **siempre** antes de aplicar un cambio.

```bash
testparm [opciones] [archivo-config] [nombre-host ip-host]
```

| Opción | Descripción |
|--------|-------------|
| *(sin opciones)* | Comprueba `/etc/samba/smb.conf`, muestra errores y, tras pulsar Enter, la configuración cargada |
| `-s` | No espera a que se pulse Enter (útil en scripts o con `\| less`) |
| `-v` | Muestra también los parámetros con su **valor por defecto** |
| `-l` | Omite las comprobaciones lógicas globales |
| `--section-name=<sección>` | Muestra solo una sección, por ejemplo `documentos` |
| `--parameter-name=<parámetro>` | Muestra solo el valor de un parámetro |
| `--show-all-parameters` | Lista todos los parámetros existentes, su tipo y sus valores posibles |

**Comprobación básica**

```bash
testparm
```

Salida con la configuración de la práctica:

```bash
Load smb config files from /etc/samba/smb.conf
Loaded services file OK.
Weak crypto is allowed by GnuTLS (e.g. NTLM as a compatibility fallback)

Server role: ROLE_STANDALONE

Press enter to see a dump of your service definitions
# Global parameters
[global]
	bind interfaces only = Yes
	interfaces = 192.168.100.10/24 lo
	log file = /var/log/samba/%m.log
	map to guest = Bad User
	max log size = 50
	security = USER
	server min protocol = SMB2
	server string = Servidor Samba
	idmap config * : backend = tdb


[documentos]
	comment = Documentos del Departamento
	create mask = 0660
	directory mask = 0770
	force group = profesores
	path = /srv/samba/docs
	valid users = @profesores antosaco
	write list = antosaco
```

Cómo interpretar la salida:

| Línea | Significado |
|-------|-------------|
| `Loaded services file OK.` | El archivo se ha cargado sin errores de sintaxis graves |
| `Weak crypto is allowed by GnuTLS...` | Aviso informativo sobre la librería de cifrado del sistema; no es un error de tu configuración |
| `Server role: ROLE_STANDALONE` | Confirma el modo de operación: servidor independiente |
| Volcado de secciones | La configuración **efectiva**, ordenada alfabéticamente y normalizada |

> **Nota:** `testparm` solo muestra los parámetros que **cambian el valor por defecto**. Por eso no aparecen `workgroup = WORKGROUP`, `browsable = yes` ni `read only = yes`: ya son los valores por defecto. Con `testparm -s -v` se ven todos, que son varios cientos de líneas.

**Detectar errores**

Si se escribe mal un parámetro (por ejemplo `brosable` en lugar de `browsable`):

```bash
Load smb config files from /etc/samba/smb.conf
Unknown parameter encountered: "brosable"
Ignoring unknown parameter "brosable"
Loaded services file OK.
```

> **Advertencia:** Un parámetro mal escrito **no impide** que aparezca `Loaded services file OK.`: Samba simplemente lo ignora. Lee siempre las líneas anteriores en busca de `Unknown parameter` o `Ignoring`, porque la directiva que creías haber puesto no se está aplicando.

**Consultar un parámetro o una sección concreta**

```bash
testparm -s --parameter-name="security"
testparm -s --section-name=documentos --parameter-name="write list"
testparm -s --section-name=documentos
```

```bash
USER
antosaco
```

**Probar un archivo antes de ponerlo en producción**

Se puede validar una copia antes de sustituir la configuración real:

```bash
sudo cp /etc/samba/smb.conf /tmp/smb.conf.nuevo
nano /tmp/smb.conf.nuevo
testparm -s /tmp/smb.conf.nuevo
```

**Simular el acceso de un equipo**

Si se indican un nombre de host y una IP después del archivo, `testparm` comprueba si ese equipo podría conectarse según `hosts allow` y `hosts deny`. Por ejemplo, con `hosts allow = 192.168.100. 127.` en `[global]`:

```bash
testparm -s /etc/samba/smb.conf pc01 10.0.0.5
testparm -s /etc/samba/smb.conf debian 192.168.100.20
```

```bash
Deny connection from pc01 (10.0.0.5) to documentos
Allow connection from debian (192.168.100.20) to documentos
```

### 9.3. smbstatus

`smbstatus` muestra el **estado actual del servidor**: quién está conectado, desde qué equipo, con qué versión del protocolo, a qué recursos y qué archivos tiene abiertos. Necesita `sudo`.

```bash
sudo smbstatus [opciones]
```

| Opción | Descripción |
|--------|-------------|
| *(sin opciones)* | Muestra los tres bloques: sesiones, recursos en uso y archivos bloqueados |
| `-b` | Salida breve: solo las sesiones (usuarios conectados) |
| `-p` | Solo los procesos (sesiones) |
| `-S` | Solo los recursos compartidos en uso |
| `-L` | Solo los archivos bloqueados (abiertos) |
| `-u <usuario>` | Filtra la información de un usuario concreto |
| `-n` | Muestra UID/GID numéricos en lugar de nombres |
| `-v` | Modo detallado |
| `-j` | Salida en formato JSON (útil para scripts y monitorización) |

**Ejemplo de salida** (dos profesores conectados y un archivo abierto):

```bash
sudo smbstatus
```

```bash
Samba version 4.23.6-Ubuntu
PID     Username     Group        Machine                                   Protocol Version  Encryption           Signing
----------------------------------------------------------------------------------------------------------------------------------------
1070    profe2       profe2       192.168.100.30 (ipv4:192.168.100.30:51554) SMB3_11          -                    partial(AES-128-GMAC)
1071    antosaco     antosaco     192.168.100.20 (ipv4:192.168.100.20:51566) SMB3_11          -                    partial(AES-128-GMAC)

Service      pid     Machine        Connected at                     Encryption   Signing
---------------------------------------------------------------------------------------------
documentos   1071    192.168.100.20 Wed Dec  2 07:29:55 2026 CET     -            -
documentos   1070    192.168.100.30 Wed Dec  2 07:29:55 2026 CET     -            -

Locked files:
Pid          User(ID)   DenyMode   Access      R/W        Oplock           SharePath         Name          Time
------------------------------------------------------------------------------------------------------------------------
1070         1002       DENY_NONE  0x1         RDONLY     NONE             /srv/samba/docs   informe.txt   Wed Dec  2 07:30:06 2026
```

La salida tiene tres bloques:

**1. Sesiones** (quién está conectado):

| Columna | Significado |
|---------|-------------|
| `PID` | Proceso `smbd` hijo que atiende a ese cliente (cada cliente tiene el suyo). Se puede usar como destino en `smbcontrol` |
| `Username` / `Group` | Usuario Linux con el que trabaja la sesión y su grupo principal |
| `Machine` | IP (y puerto) del equipo cliente |
| `Protocol Version` | Versión de SMB negociada. `SMB3_11` confirma que `server min protocol = SMB2` funciona: nadie entra con SMB1 |
| `Encryption` / `Signing` | Si la sesión va cifrada y/o firmada |

**2. Recursos en uso** (`Service`): qué recurso tiene montado cada proceso y desde cuándo.

**3. Archivos bloqueados** (`Locked files`): archivos abiertos en este momento.

| Columna | Significado |
|---------|-------------|
| `User(ID)` | UID del usuario que tiene el archivo abierto |
| `DenyMode` | Qué impide a otros usuarios (`DENY_NONE` = no bloquea a nadie; `DENY_WRITE` = otros no pueden escribir...) |
| `R/W` | Modo de apertura: `RDONLY` (lectura), `WRONLY` (escritura) o `RDWR` (ambos) |
| `Oplock` | Bloqueo oportunista: permite al cliente guardar el archivo en caché |
| `SharePath` / `Name` | Ruta del recurso y nombre del archivo |

**Consultas habituales**

```bash
sudo smbstatus -b              # ¿Quién está conectado ahora?
sudo smbstatus -S              # ¿Qué recursos se están usando?
sudo smbstatus -L              # ¿Qué archivos están abiertos?
sudo smbstatus -u profe2       # ¿Qué está haciendo profe2?
sudo watch -n 2 smbstatus -b   # Refresca la lista de sesiones cada 2 segundos
```

> **Nota:** Si un usuario no puede modificar un archivo porque "está en uso", `smbstatus -L` te dice quién lo tiene abierto y desde qué equipo.

> **Importante:** Antes de reiniciar Samba con `systemctl restart`, consulta `smbstatus -b`: el reinicio desconecta a **todos** los usuarios, y quien tenga un documento abierto puede perder los cambios que no haya guardado.

### 9.4. smbcontrol

`smbcontrol` **envía mensajes a los demonios de Samba que ya están en ejecución**. Permite recargar la configuración, desconectar usuarios o cambiar el nivel de log **sin reiniciar el servicio** y sin afectar al resto de conexiones.

```bash
sudo smbcontrol [opciones] <destino> <mensaje> [parámetros]
```

| Destino | A quién se envía el mensaje |
|---------|-----------------------------|
| `smbd` | Al demonio de archivos e impresión |
| `nmbd` | Al demonio de nombres NetBIOS |
| `winbindd` | Al demonio de integración con dominios |
| `all` | A todos los procesos de Samba en ejecución |
| `<PID>` | A un proceso concreto (por ejemplo, el PID de una sesión que muestra `smbstatus`) |

Mensajes más utilizados:

| Mensaje | Destino típico | Qué hace |
|---------|----------------|----------|
| `ping` | cualquiera | Comprueba que el demonio responde (`PONG`) |
| `reload-config` | `smbd`, `winbindd`, `all` | Relee `smb.conf` y aplica los cambios **sin desconectar a nadie** |
| `close-share <recurso>` | `smbd` | Desconecta a **todos** los usuarios de un recurso |
| `close-denied-share <recurso>` | `smbd` | Desconecta solo a los usuarios que **ya no tienen permiso** según la configuración actual |
| `kill-client-ip <IP>` | `smbd` | Desconecta todas las sesiones de un equipo concreto |
| `debug <nivel>` | cualquiera | Cambia el nivel de detalle de los logs (de 0 a 10) en caliente. Enviado a `smbd`, se aplica también a los procesos hijo de cada sesión |
| `debuglevel` | cualquiera | Muestra el nivel de log actual |
| `num-children` | `smbd` | Muestra cuántos procesos hijo tiene `smbd` |
| `shutdown` | cualquiera | Detiene el demonio |

**Comprobar que los demonios responden**

```bash
sudo smbcontrol smbd ping
sudo smbcontrol nmbd ping
sudo smbcontrol smbd num-children
```

```bash
PONG from pid 1012
PONG from pid 1016
5 children
```

**Aplicar cambios de `smb.conf` sin reiniciar**

```bash
testparm -s > /dev/null && sudo smbcontrol all reload-config
```

El `&&` hace que `reload-config` solo se ejecute si `testparm` termina sin error.

| Método | ¿Desconecta a los usuarios? | Cuándo usarlo |
|--------|:---------------------------:|---------------|
| `smbcontrol all reload-config` | No | Cambios en recursos, permisos, usuarios válidos... |
| `systemctl restart smbd` | **Sí, a todos** | Cambios profundos (interfaces, puertos, rol del servidor) o si algo no responde |

> **Nota:** Aunque no hagas nada, `smbd` vuelve a leer `smb.conf` cada cierto tiempo. `reload-config` simplemente fuerza que lo haga en ese momento.

**Caso práctico: quitar el acceso a un grupo en caliente**

Supongamos que hay que dejar el recurso `documentos` solo para `antosaco`, y en ese momento hay profesores conectados:

```bash
# 1. Ver quién está conectado
sudo smbstatus -S

# 2. Editar smb.conf: valid users = antosaco
sudo nano /etc/samba/smb.conf

# 3. Validar y recargar la configuración
testparm -s > /dev/null && sudo smbcontrol smbd reload-config

# 4. Expulsar solo a los que ya no tienen permiso
sudo smbcontrol smbd close-denied-share documentos

# 5. Comprobar: solo queda antosaco
sudo smbstatus -S
```

`reload-config` aplica la nueva regla a las **conexiones nuevas**, pero quien ya estaba conectado sigue dentro. `close-denied-share` revisa las conexiones abiertas y cierra solo las que la configuración actual ya no permite: `profe2` queda fuera y `antosaco` sigue trabajando sin enterarse.

**Desconectar a todos de un recurso o a un equipo concreto**

```bash
sudo smbcontrol smbd close-share documentos      # Todos fuera del recurso
sudo smbcontrol smbd kill-client-ip 192.168.100.30 # Fuera el equipo 192.168.100.30
```

> **Advertencia:** `close-share` y `kill-client-ip` cortan la conexión de golpe: si el usuario tenía un documento abierto sin guardar, puede perder los cambios. Además, si sigue teniendo permiso, su cliente puede volver a conectarse automáticamente. Para bloquearlo de verdad, cambia antes la configuración o deshabilita su cuenta con `smbpasswd -d`.

**Depurar problemas subiendo el nivel de log**

```bash
sudo smbcontrol smbd debug 3                 # Más detalle en los logs
sudo tail -f /var/log/samba/*.log            # Reproducir el problema y observar
sudo smbcontrol smbd debug 0                 # Volver al nivel normal
```

| Nivel | Detalle |
|-------|---------|
| `0` | Solo errores críticos (por defecto) |
| `1`–`3` | Información útil para diagnosticar problemas habituales (autenticación, permisos) |
| `4`–`10` | Cada vez más detallado; solo para depuración profunda, genera logs enormes |

> **Nota:** El cambio de nivel con `smbcontrol` es temporal: se pierde al reiniciar el servicio. Para hacerlo permanente se usa la directiva `log level` en `[global]`.

> **Recuerda:** Aunque `smbcontrol smbd shutdown` detiene el demonio, para parar, arrancar o reiniciar Samba usa siempre `systemctl`, que es quien gestiona el servicio. Así su estado queda registrado correctamente en el sistema.

---

## 10. Práctica completa paso a paso

Montaje de un servidor Samba independiente (*standalone*) en **Ubuntu Server** compartiendo el recurso `documentos` para el grupo `profesores`, con acceso desde un cliente **Windows** y un cliente **Debian 13**.

### 10.1. Escenario y topología de red

Las tres máquinas virtuales disponen de **dos adaptadores de red** en VirtualBox:

| Adaptador | Modo en VirtualBox | Interfaz típica en Linux | Configuración | Función |
|---|---|---|---|---|
| **Adaptador 1** | **NAT** | `enp0s3` | DHCP automático | Salida a **Internet** (paquetes `apt`), puerta de enlace por defecto y DNS |
| **Adaptador 2** | **Red interna:** `samba` | `enp0s8` | IP estática en `192.168.100.0/24` **sin puerta de enlace ni DNS** | Red privada exclusiva para el tráfico **SMB/Samba** entre los tres equipos |

| Equipo | Sistema operativo | IP en red interna (`samba`) | IP en NAT | Rol |
|---|---|---|---|---|
| **Servidor** | Ubuntu Server | `192.168.100.10/24` | DHCP (NAT) | Servidor Samba (`/srv/samba/docs`) |
| **Cliente 1** | Debian 13 | `192.168.100.20/24` | DHCP (NAT) | Cliente `smbclient` y `mount.cifs` |
| **Cliente 2** | Windows | `192.168.100.30/24` | DHCP (NAT) | Cliente gráfico y `cmd` |

```mermaid
flowchart LR
    INET(("Internet"))
    subgraph NAT["Adaptador 1 · NAT (DHCP)"]
        SRV_NAT["enp0s3"]
        WIN_NAT["NAT"]
        DEB_NAT["enp0s3"]
    end
    subgraph INT["Adaptador 2 · Red interna: samba (192.168.100.0/24)"]
        SRV["Ubuntu Server<br>192.168.100.10/24<br>Servidor Samba"]
        WIN["Windows<br>192.168.100.30/24<br>Cliente SMB"]
        DEB["Debian 13<br>192.168.100.20/24<br>Cliente SMB/CIFS"]
    end
    INET --- NAT
    WIN -- "SMB \\\\192.168.100.10\\documentos" --> SRV
    DEB -- "SMB //192.168.100.10/documentos" --> SRV
```

> **Importante:** En el adaptador de la red interna (`192.168.100.x`) **no se configura puerta de enlace ni servidores DNS**. La salida a Internet y la resolución DNS siguen entrando exclusivamente por el Adaptador 1 (NAT); si pusieras una puerta de enlace en la red interna `samba`, el equipo intentaría salir a Internet por una red aislada y perdería conectividad.

---

**Paso 0 — Configurar los dos adaptadores en VirtualBox y la red en cada equipo**

En la configuración de red de VirtualBox de **las tres máquinas virtuales**:
- **Adaptador 1:** habilitado, conectado a **NAT**.
- **Adaptador 2:** habilitado, conectado a **Red interna**, con nombre **`samba`**.

Antes de editar la red en Linux, comprueba el nombre real de tus interfaces y cuál tiene ya IP de NAT (`10.0.2.x`):

```bash
root@standalone:~# ip a
```

*(En los ejemplos siguientes se asume `enp0s3` para NAT y `enp0s8` para la red interna `samba`; sustitúyelos si en tu máquina tienen otro nombre).*

**A) En Ubuntu Server (`192.168.100.10/24`) con Netplan**

Comprueba qué fichero YAML hay en `/etc/netplan/`. Lo crea el instalador y se llama normalmente `00-installer-config.yaml` o `50-cloud-init.yaml`:

```bash
root@standalone:~# ls -l /etc/netplan/
root@standalone:~# cat /etc/netplan/00-installer-config.yaml
```

Ese fichero configura `enp0s3` por DHCP y suele atar la configuración a la MAC de la tarjeta (`match: macaddress`). Netplan combina todos los ficheros de `/etc/netplan/`, así que, para no mezclar configuraciones, se aparta el del instalador y se crea uno propio con los dos adaptadores. Es el mismo método del apartado 2.1 del [documento 01](./01_ldap-slapd.md), donde se explica en detalle:

```bash
root@standalone:~# mv /etc/netplan/00-installer-config.yaml /root/00-installer-config.yaml.bak
root@standalone:~# nano /etc/netplan/01-red.yaml
```

Contenido del fichero `/etc/netplan/01-red.yaml`, con `enp0s3` por DHCP y la IP estática en `enp0s8`, sin `routes` ni `nameservers`:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.100.10/24
```

> **Nota:** Si el fichero del instalador se llamaba `50-cloud-init.yaml`, se aparta igual y, además, hay que impedir que cloud-init lo vuelva a crear: `echo 'network: {config: disabled}' > /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`.

Asegura permisos restrictivos sobre el fichero, comprueba la configuración resultante y aplica los cambios:

```bash
root@standalone:~# chmod 600 /etc/netplan/01-red.yaml
root@standalone:~# netplan get ethernets
root@standalone:~# netplan try
root@standalone:~# netplan apply
```

`netplan get ethernets` debe mostrar solo lo que hay en `01-red.yaml`. Si aparecen opciones como `match` o `set-name`, queda otro fichero en `/etc/netplan/` que hay que apartar.

**B) En Windows (`192.168.100.30/24`)**

1. Abre **Conexiones de red** en Windows 11 por cualquiera de estas tres vías:
   - **Desde Configuración:** **Inicio** → **Configuración** → **Red e Internet** → **Configuración avanzada de red** → **Más opciones del adaptador de red** *(en la parte inferior, en "Configuración relacionada")*.
   - **Desde el Panel de control:** **Inicio** → escribe **Panel de control** → **Redes e Internet** → **Centro de redes y recursos compartidos** → **Cambiar configuración del adaptador** *(en el menú de la izquierda)*.
   - **Acceso directo:** pulsa `Win + R`, escribe `ncpa.cpl` y pulsa Enter.
2. Identifica qué adaptador pertenece a NAT (si haces doble clic y pulsas *Detalles*, tendrá una IP tipo `10.0.2.15` por DHCP) y cuál es el adaptador de la red interna `samba` (normalmente `Ethernet 2`).
3. Haz clic derecho sobre el adaptador de red interna → **Propiedades** → **Protocolo de Internet versión 4 (TCP/IPv4)** → **Propiedades** y selecciona *Usar la siguiente dirección IP*:
   - **Dirección IP:** `192.168.100.30`
   - **Máscara de subred:** `255.255.255.0`
   - **Puerta de enlace predeterminada:** *(dejar en blanco)*
   - **Servidores DNS:** *(dejar en blanco)*

Como alternativa desde **PowerShell (como Administrador)**, consultando antes el nombre del adaptador con `Get-NetAdapter`:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.100.30 -PrefixLength 24
```

> **Nota:** Si Windows clasifica la nueva red interna como perfil **Pública**, su cortafuegos bloqueará los `ping` entrantes desde Ubuntu o Debian (aunque Windows sí podrá hacer `ping` al servidor y conectarse a Samba sin problema). Si necesitas que responda al `ping` durante la práctica, puedes desactivar el Firewall de Windows temporalmente:
>
> - **Desde Seguridad de Windows (entorno gráfico):** **Inicio** → escribe **Seguridad de Windows** → **Firewall y protección de red** → entra en **Red pública** *(o el perfil marcado como activo)* y desactiva **Firewall de Microsoft Defender**. *(También desde **Panel de control** → **Sistema y seguridad** → **Firewall de Windows Defender** → **Activar o desactivar el Firewall de Windows Defender**)*.
> - **Desde PowerShell (como Administrador):**
>
> ```powershell
> # Desactivar el firewall (solo perfil público, o todos con Domain,Public,Private)
> Set-NetFirewallProfile -Profile Public -Enabled False
> Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
>
> # Volver a activarlo al terminar la práctica
> Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
> ```
>
> *(Alternativa sin desactivar todo el firewall: permitir únicamente la entrada de `ping` ICMPv4 en PowerShell como Administrador con `New-NetFirewallRule -DisplayName "Permitir Ping ICMPv4" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow`).*

**C) En Debian 13 (`192.168.100.20/24`)**

A diferencia de Ubuntu (que usa Netplan), Debian 13 sin entorno gráfico gestiona la red de forma tradicional mediante **`ifupdown`** (`/etc/network/interfaces` y `/etc/network/interfaces.d/*`).

Para dejar configurada la interfaz interna **de forma persistente directamente por comando** (sin tocar `enp0s3` y sin `gateway` ni `dns-nameservers`), crea un archivo para `enp0s8` en `/etc/network/interfaces.d/` y levántala:

```bash
root@debian:~# nano /etc/network/interfaces.d/enp0s8
```

```text
auto enp0s8
allow-hotplug enp0s8
iface enp0s8 inet static
    address 192.168.100.20/24
```

```bash
root@debian:~# ifup enp0s8
```

*(Si `enp0s8` ya estaba levantada previamente, recárgala con `sudo ifdown enp0s8 && sudo ifup enp0s8` o con `sudo systemctl restart networking`).*

> **Nota:** Para que Debian cargue ese archivo, `/etc/network/interfaces` debe contener la línea `source /etc/network/interfaces.d/*` (viene incluida por defecto). Si solo quieres probar la IP de forma **temporal** hasta el próximo reinicio, puedes hacerlo únicamente con `ip`:
>
> ```bash
> root@debian:~# ip addr add 192.168.100.20/24 dev enp0s8
> root@debian:~# ip link set enp0s8 up
> ```

**D) Comprobar conectividad entre los tres equipos antes de empezar con Samba**

En **Ubuntu Server** y **Debian 13** comprueba las IPs y la conectividad tanto por la red interna como hacia Internet:

```bash
ip a                              # Deben verse la IP de NAT (enp0s3) y la 192.168.100.x (enp0s8)
ip route                          # La ruta "default" debe salir por enp0s3 (NAT)
ping -c 2 192.168.100.10          # Desde Debian hacia Ubuntu Server
ping -c 2 192.168.100.20          # Desde Ubuntu Server hacia Debian
ping -c 2 8.8.8.8                 # Comprobar que ambos mantienen salida a Internet por NAT
```

En **Windows** (`cmd` o PowerShell):

```bat
ipconfig
ping -n 2 192.168.100.10
ping -n 2 8.8.8.8
```

---

**Paso 1 — Instalar Samba en el servidor y herramientas cliente en Debian 13**

En **Ubuntu Server (`192.168.100.10`)**:

```bash
root@standalone:~# apt update
root@standalone:~# apt install -y samba
```

En **Debian 13 (`192.168.100.20`)**:

```bash
root@debian:~# apt update
root@debian:~# apt install -y smbclient cifs-utils
```

**Paso 2 — Crear el grupo y los usuarios Linux (en Ubuntu Server)**

```bash
root@standalone:~# groupadd profesores
root@standalone:~# useradd -M -s /usr/sbin/nologin -G profesores antosaco
root@standalone:~# useradd -M -s /usr/sbin/nologin -G profesores profe2
```

**Paso 3 — Darlos de alta en Samba (en Ubuntu Server)**

```bash
root@standalone:~# smbpasswd -a antosaco
root@standalone:~# smbpasswd -a profe2
root@standalone:~# pdbedit -L
```

**Paso 4 — Crear el directorio compartido con sus permisos (en Ubuntu Server)**

```bash
root@standalone:~# mkdir -p /srv/samba/docs
root@standalone:~# chown root:profesores /srv/samba/docs
root@standalone:~# chmod 2770 /srv/samba/docs
root@standalone:~# ls -ld /srv/samba/docs    # Debe mostrar drwxrws--- root profesores
```

> **Nota:** El `2` de `2770` activa el setgid para que los archivos hereden el grupo `profesores`. Ver la explicación en [Configuración básica de un recurso](#71-configuración-básica-de-un-recurso).

**Paso 5 — Configurar `smb.conf` (en Ubuntu Server)**

```bash
root@standalone:~# cp -pv /etc/samba/smb.conf /etc/samba/smb.conf.bak
root@standalone:~# nano /etc/samba/smb.conf
```

Contenido mínimo del archivo:

```ini
[global]
   workgroup = WORKGROUP
   server string = Servidor Samba
   security = user
   map to guest = Bad User
   log file = /var/log/samba/%m.log
   max log size = 50
   server min protocol = SMB2

   # Opcional: restringir Samba únicamente a la red interna y loopback (sin escuchar en NAT)
   interfaces = 192.168.100.10/24 lo
   bind interfaces only = yes

[documentos]
   comment = Documentos del Departamento
   path = /srv/samba/docs
   browsable = yes
   read only = yes
   valid users = @profesores, antosaco
   write list = antosaco
   create mask = 0660
   directory mask = 0770
   force group = profesores
```

Resumen de las directivas de **`[global]`** (configuración general del servidor):

| Directiva | Valor | Descripción |
|-----------|-------|-------------|
| `workgroup` | `WORKGROUP` | Grupo de trabajo al que pertenece el servidor (coincide con el valor por defecto en Windows) |
| `server string` | `Servidor Samba` | Nombre descriptivo del servidor visible al explorar la red |
| `security` | `user` | Modo *standalone*: los clientes deben autenticarse con un usuario y contraseña locales de Samba |
| `map to guest` | `Bad User` | Si el usuario introducido no existe en Samba, se le trata como invitado (solo podrá acceder a recursos con `guest ok = yes`) |
| `log file` | `/var/log/samba/%m.log` | Crea un archivo de log distinto por cada equipo cliente (`%m` = nombre NetBIOS del cliente) |
| `max log size` | `50` | Tamaño máximo de cada archivo de log en KB (al superarlo rota a `.old`) |
| `server min protocol` | `SMB2` | Exige al menos SMB2 para conectarse, deshabilitando el protocolo antiguo e inseguro SMB1 |
| `interfaces` | `192.168.100.10/24 lo` | Indica las interfaces/redes donde debe escuchar Samba (la red interna `samba` y `localhost`) |
| `bind interfaces only` | `yes` | Fuerza a Samba a escuchar **exclusivamente** en las interfaces listadas arriba, ignorando el adaptador NAT |

Resumen de las directivas de **`[documentos]`** (configuración del recurso compartido):

| Directiva | Valor | Descripción |
|-----------|-------|-------------|
| `comment` | `Documentos del Departamento` | Descripción que ven los clientes junto al recurso |
| `path` | `/srv/samba/docs` | Ruta real del directorio compartido en el servidor Ubuntu |
| `browsable` | `yes` | Hace visible el recurso al listar los recursos del servidor (ej. con `smbclient -L`) |
| `read only` | `yes` | Pone el recurso en **solo lectura** por defecto para todos los usuarios autorizados |
| `valid users` | `@profesores, antosaco` | Lista blanca de acceso: solo pueden conectarse los miembros del grupo `profesores` y `antosaco` |
| `write list` | `antosaco` | Excepción a `read only = yes`: permite escribir únicamente a `antosaco` |
| `create mask` | `0660` | Permisos UNIX máximos (`rw-rw----`) para los **ficheros nuevos** creados a través de Samba |
| `directory mask` | `0770` | Permisos UNIX máximos (`rwxrwx---`) para los **directorios nuevos** creados a través de Samba |
| `force group` | `profesores` | Fuerza que todo lo creado por Samba pertenezca al grupo `profesores` |

> **Nota:** Las directivas `interfaces` y `bind interfaces only = yes` hacen que `smbd` escuche únicamente en la red interna `samba` (`192.168.100.10`) y en `localhost`, evitando exponer los puertos SMB en el adaptador NAT.

**Paso 6 — Validar, reiniciar el servicio y abrir el cortafuegos (en Ubuntu Server)**

```bash
root@standalone:~# testparm
root@standalone:~# systemctl restart smbd
root@standalone:~# ufw allow in on enp0s8 to any app Samba
```

*(Si no usas UFW, puedes comprobar si está inactivo con `sudo ufw status`; si está activo, la regla anterior abre los puertos de Samba únicamente en la interfaz interna `enp0s8`).*

> **Nota:** Para los cambios que hagas más adelante, cuando ya haya usuarios conectados, aplica la configuración sin reiniciar: `testparm -s > /dev/null && sudo smbcontrol all reload-config`. Ver [smbcontrol](#94-smbcontrol).

Creamos una carpeta y un fichero de prueba desde la terminal del servidor:

```bash
root@standalone:~# cd /srv/samba/docs
root@standalone:/srv/samba/docs# mkdir prueba
root@standalone:/srv/samba/docs# echo "Hola SAMBA" > texto.txt
root@standalone:/srv/samba/docs# ls -l
total 8
drwxr-sr-x 2 root profesores 4096 Dec  2 19:50 prueba
-rw-r--r-- 1 root profesores   11 Dec  2 19:50 texto.txt
```

Los dos pertenecen al grupo `profesores` gracias al setgid de la carpeta, que además ha pasado a la subcarpeta `prueba` (la `s` de `drwxr-sr-x`). Sus permisos, en cambio, los decide la `umask` de `root` (`022`), y no `create mask` ni `directory mask`: las máscaras de Samba solo se aplican a lo que se crea **a través de Samba** (apartado 7.3). Por eso `texto.txt` no tiene permiso de escritura para el grupo, y ni siquiera `antosaco` podrá modificarlo desde la red.

**Paso 7 — Probar y comprobar permisos desde el cliente Debian 13 (`192.168.100.20`)**

En **Debian 13**, lista los recursos del servidor y conéctate por red a `192.168.100.10`:

```bash
root@debian:~# smbclient -L //192.168.100.10 -U antosaco
root@debian:~# smbclient //192.168.100.10/documentos -U antosaco
```

| Parámetro | Descripción |
|-----------|-------------|
| `-L //servidor` | Lista los recursos compartidos del servidor |
| `//servidor/recurso` | Se conecta al recurso indicado y abre una consola interactiva (`ls`, `get`, `put`, `mkdir`, `exit`) |
| `-U usuario` | Usuario con el que autenticarse |
| `-N` | Conexión anónima, sin contraseña |

Comprueba que `antosaco` puede escribir y que `profe2` solo puede leer (`-c` ejecuta el comando directamente sin abrir sesión interactiva):

```bash
# antosaco está en write list: puede subir archivos
root@debian:~# echo "hola desde debian" > informe.txt
root@debian:~# smbclient //192.168.100.10/documentos -U antosaco -c 'put informe.txt'

# profe2 solo puede leer: la escritura debe fallar con NT_STATUS_ACCESS_DENIED
root@debian:~# smbclient //192.168.100.10/documentos -U profe2 -c 'put informe.txt otro.txt'
```

También puedes montar el recurso como si fuera una carpeta local en Debian 13 usando `cifs-utils`:

```bash
root@debian:~# mkdir -p /mnt/documentos
root@debian:~# mount -t cifs //192.168.100.10/documentos /mnt/documentos -o username=antosaco
root@debian:~# ls -l /mnt/documentos
```

> **Nota:** En el cliente, `ls -l` muestra todos los ficheros a nombre de `root`, aunque en el servidor pertenezcan a `antosaco` o a `profesores`. Al montar como `root` sin indicar otra cosa, el cliente presenta todo el recurso con su propio usuario. Es solo cómo lo **ve** el cliente: quien decide qué se puede hacer es el servidor, con los permisos del usuario con el que se ha autenticado el montaje (`antosaco`). Para ver los ficheros a nombre de un usuario local del cliente, se monta con las opciones `uid=` y `gid=`.

> **Nota — Hacer el montaje permanente en `/etc/fstab`:** El comando `mount -t cifs` anterior es temporal y se pierde al reiniciar Debian. Para que se monte automáticamente en cada arranque, hay que añadir una entrada en `/etc/fstab`. Como `/etc/fstab` lo puede leer cualquier usuario del sistema, las credenciales se guardan en un fichero aparte protegido para `root`:
>
> ```bash
> # 1. Crear el fichero de credenciales accesible solo para root
> cat << 'EOF' | sudo tee /root/.smbcredentials-antosaco > /dev/null
> username=antosaco
> password=TU_CONTRASEÑA_SAMBA
> EOF
> sudo chmod 600 /root/.smbcredentials-antosaco
>
> # 2. Añadir la línea a /etc/fstab (_netdev espera a la red; nofail evita bloquear el arranque si el servidor está apagado)
> echo '//192.168.100.10/documentos /mnt/documentos cifs credentials=/root/.smbcredentials-antosaco,_netdev,nofail 0 0' | sudo tee -a /etc/fstab
>
> # 3. Comprobar que /etc/fstab monta bien sin reiniciar
> sudo mount -a
> ```

**Paso 8 — Probar desde el cliente Windows (`192.168.100.30`)**

En **Windows**, abre el Explorador de archivos y escribe en la barra de direcciones:

```bat
\\192.168.100.10\documentos
```

Cuando pida credenciales de red, introduce `antosaco` y su contraseña de Samba. Prueba a crear un archivo de texto y un directorio.


> **Nota:** Windows guarda en caché las credenciales de la sesión SMB. Si después quieres probar el acceso con `profe2` desde el mismo Windows (para comprobar que solo puede leer y no escribir), cierra primero la conexión anterior en `cmd`:
>
> ```bat
> net use * /delete /y
> net stop workstation /y
> net start workstation
> ```

Comprueba en **Ubuntu Server** que los archivos subidos desde Debian 13 y desde Windows han nacido con propietario `antosaco`, grupo `profesores` y los permisos de las máscaras (`0660` los ficheros y `0770` las carpetas):

```bash
root@standalone:/srv/samba/docs# ls -l
total 16
-rw-rw----  1 antosaco profesores   18 Dec  2 19:48  informe.txt
drwxr-sr-x  2 root     profesores 4096 Dec  2 19:50  prueba
drwxrws---+ 2 antosaco profesores 4096 Dec  2 19:50 'prueba carpeta'
-rw-rw----+ 1 antosaco profesores    0 Dec  2 19:50 'prueba texto.txt'
-rw-r--r--  1 root     profesores   11 Dec  2 19:50  texto.txt
```

| Elemento | Creado | Qué se observa |
|----------|--------|----------------|
| `informe.txt` | Desde Debian, con `smbclient` (paso 7) | Propietario `antosaco`, grupo `profesores` y `rw-rw----`: se han aplicado `force group` y `create mask` |
| `prueba carpeta` y `prueba texto.txt` | Desde Windows | Lo mismo, y la carpeta tiene además `rws` en el grupo: ha heredado el setgid |
| `prueba` y `texto.txt` | Desde la terminal del servidor (paso 6) | Permisos de la `umask` de `root`: las máscaras de Samba no se aplican |

> **Nota:** El `+` al final de los permisos de lo creado desde Windows indica que el fichero tiene **ACL** (documento 28 de los apuntes de Linux). Windows envía sus propios permisos al crear un fichero, y Samba los traduce a ACL de Linux para conservarlos. Se pueden ver con `getfacl`:
>
> ```bash
> root@standalone:/srv/samba/docs# getfacl 'prueba texto.txt'
> ```

> **Nota — Cambiar el grupo de trabajo en Windows:** Si en `smb.conf` cambias `workgroup = WORKGROUP` por otro nombre (por ejemplo, `workgroup = AULA`), puedes ajustar el mismo grupo en Windows 11 así:
>
> - **Entorno gráfico:** ve a **Inicio** → **Configuración** → **Sistema** → **Información** → **Dominio o grupo de trabajo** *(o pulsa `Win + R` y ejecuta `sysdm.cpl`)*. En la pestaña **Nombre de equipo**, pulsa **Cambiar...**, escribe el nuevo nombre en **Grupo de trabajo**, acepta y **reinicia Windows**.
> - **PowerShell (como Administrador):**
>
> ```powershell
> Add-Computer -WorkgroupName "AULA" -Restart
> ```

**Paso 9 — Supervisar ambos clientes conectados a la vez desde Ubuntu Server**

Deja abiertas las conexiones desde **Windows** (`192.168.100.30`, por ejemplo con `profe2`) y desde **Debian 13** (`192.168.100.20`, por ejemplo con el recurso montado como `antosaco`), y ejecuta en **Ubuntu Server**:

```bash
root@standalone:~# smbstatus                        # Conexiones activas: deben verse 192.168.100.30 y 192.168.100.20
root@standalone:~# smbstatus -b                     # Solo los usuarios conectados
root@standalone:~# smbcontrol smbd ping             # ¿Responde smbd?
root@standalone:~# smbpasswd -d profe2              # Bloquear temporalmente a un usuario
root@standalone:~# pdbedit -v -u profe2 | grep "Account Flags"   # Debe mostrar [DU ]
root@standalone:~# smbpasswd -e profe2              # Desbloquearlo
```

Si algo falla, sube el nivel de log, reproduce el problema y vuelve al nivel normal:

```bash
root@standalone:~# smbcontrol smbd debug 3
root@standalone:~# tail -f /var/log/samba/*.log     # Logs en tiempo real
root@standalone:~# smbcontrol smbd debug 0
```