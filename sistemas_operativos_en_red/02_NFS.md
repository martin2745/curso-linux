# NFS (Network File System)

## Índice

1. [¿Qué es NFS?](#1-qué-es-nfs)
   - [1.1. Arquitectura cliente-servidor](#11-arquitectura-cliente-servidor)
   - [1.2. Evolución del protocolo](#12-evolución-del-protocolo)
   - [1.3. NFS, Samba y los clientes Windows](#13-nfs-samba-y-los-clientes-windows)
2. [NFSv3 frente a NFSv4](#2-nfsv3-frente-a-nfsv4)
   - [2.1. Comparativa](#21-comparativa)
   - [2.2. Establecimiento de la conexión en NFSv3](#22-establecimiento-de-la-conexión-en-nfsv3)
   - [2.3. Establecimiento de la conexión en NFSv4](#23-establecimiento-de-la-conexión-en-nfsv4)
   - [2.4. El pseudo sistema de ficheros de NFSv4](#24-el-pseudo-sistema-de-ficheros-de-nfsv4)
3. [Componentes y paquetes](#3-componentes-y-paquetes)
   - [3.1. Demonios y módulos del kernel](#31-demonios-y-módulos-del-kernel)
   - [3.2. Instalación y servicios](#32-instalación-y-servicios)
4. [Configuración del servidor: /etc/exports](#4-configuración-del-servidor-etcexports)
   - [4.1. Sintaxis](#41-sintaxis)
   - [4.2. Especificación de clientes](#42-especificación-de-clientes)
   - [4.3. Opciones de exportación](#43-opciones-de-exportación)
   - [4.4. Squashing: qué identidad recibe cada usuario](#44-squashing-qué-identidad-recibe-cada-usuario)
   - [4.5. El comando exportfs](#45-el-comando-exportfs)
   - [4.6. Niveles de restricción del acceso](#46-niveles-de-restricción-del-acceso)
5. [Configuración del cliente](#5-configuración-del-cliente)
   - [5.1. Montaje manual](#51-montaje-manual)
   - [5.2. Opciones de montaje](#52-opciones-de-montaje)
   - [5.3. hard frente a soft](#53-hard-frente-a-soft)
   - [5.4. Montaje permanente con /etc/fstab](#54-montaje-permanente-con-etcfstab)
6. [Diagnóstico y monitorización](#6-diagnóstico-y-monitorización)
7. [El problema de los usuarios: UID, GID e idmapd](#7-el-problema-de-los-usuarios-uid-gid-e-idmapd)
   - [7.1. AUTH_SYS: el servidor se fía del cliente](#71-auth_sys-el-servidor-se-fía-del-cliente)
   - [7.2. rpc.idmapd y los nombres user@dominio](#72-rpcidmapd-y-los-nombres-userdominio)
   - [7.3. Posibles soluciones](#73-posibles-soluciones)
8. [Kerberos](#8-kerberos)
   - [8.1. ¿Qué es Kerberos?](#81-qué-es-kerberos)
   - [8.2. Conceptos básicos](#82-conceptos-básicos)
   - [8.3. Una analogía: el parque de atracciones](#83-una-analogía-el-parque-de-atracciones)
   - [8.4. Funcionamiento paso a paso](#84-funcionamiento-paso-a-paso)
   - [8.5. Kerberos aplicado a NFS](#85-kerberos-aplicado-a-nfs)
   - [8.6. Requisitos de Kerberos](#86-requisitos-de-kerberos)
9. [Práctica: servidor de ficheros NFS paso a paso](#9-práctica-servidor-de-ficheros-nfs-paso-a-paso)
   - [9.1. Escenario](#91-escenario)
   - [9.2. Preparación de los equipos](#92-preparación-de-los-equipos)
   - [9.3. Fase 1: instalación del servidor NFS](#93-fase-1-instalación-del-servidor-nfs)
   - [9.4. Fase 1: grupos, usuarios y carpetas](#94-fase-1-grupos-usuarios-y-carpetas)
   - [9.5. Fase 1: primera exportación](#95-fase-1-primera-exportación)
   - [9.6. Fase 1: montaje en el cliente](#96-fase-1-montaje-en-el-cliente)
   - [9.7. Problema 1: root no es root en el recurso](#97-problema-1-root-no-es-root-en-el-recurso)
   - [9.8. Problema 2: los UID y GID no coinciden](#98-problema-2-los-uid-y-gid-no-coinciden)
   - [9.9. Solución parcial: igualar los UID y GID](#99-solución-parcial-igualar-los-uid-y-gid)
   - [9.10. Problema 3: cualquiera puede hacerse pasar por otro](#910-problema-3-cualquiera-puede-hacerse-pasar-por-otro)
   - [9.11. Fase 2: instalación del KDC en el servidor](#911-fase-2-instalación-del-kdc-en-el-servidor)
   - [9.12. Fase 2: principales y keytab del servidor](#912-fase-2-principales-y-keytab-del-servidor)
   - [9.13. Fase 2: exportación con sec=krb5p](#913-fase-2-exportación-con-seckrb5p)
   - [9.14. Fase 2: configuración Kerberos del cliente](#914-fase-2-configuración-kerberos-del-cliente)
   - [9.15. Fase 2: montaje permanente con /etc/fstab](#915-fase-2-montaje-permanente-con-etcfstab)
   - [9.16. Verificación final](#916-verificación-final)
10. [Resumen: problemas y soluciones](#10-resumen-problemas-y-soluciones)
11. [Ejercicios propuestos](#11-ejercicios-propuestos)

---

> **Convención de etiquetas usada en estos apuntes:**
>
> **SERVIDOR** — El paso se realiza en la máquina Ubuntu Server 26.04 LTS que exporta las carpetas (`servidor.empresa.local`, `192.168.100.10`).
>
> **CLIENTE** — El paso se realiza en la máquina Debian 13 que monta las carpetas (`cliente.empresa.local`, `192.168.100.20`).

---

## 1. ¿Qué es NFS?

**NFS** (*Network File System*) es un protocolo de red que permite a un equipo **acceder a ficheros que están en otro equipo como si estuvieran en su propio disco**. Se basa en una arquitectura **cliente-servidor**: el servidor *exporta* (comparte) uno o varios directorios y los clientes los *montan* en un punto de su propio árbol de directorios.

Para el usuario y para las aplicaciones del cliente el directorio remoto es una carpeta más: se puede abrir, guardar, copiar o borrar con los mismos comandos que en local (`ls`, `cp`, `nano`…). Toda la comunicación de red ocurre **de forma transparente dentro del kernel** de Linux.

> **Nota:** NFS nació en el mundo Unix y es el protocolo natural para compartir ficheros entre sistemas Linux/Unix. En Linux tanto el cliente como el servidor están implementados en el propio kernel (el servidor se conoce como **knfsd**, *kernel NFS daemon*), lo que le da un rendimiento muy alto.

### 1.1. Arquitectura cliente-servidor

NFS se apoya en **RPC** (*Remote Procedure Call*, llamada a procedimiento remoto): cada operación sobre un fichero remoto (leer, escribir, listar un directorio, cambiar permisos…) se convierte en una llamada que el cliente envía al servidor, que la ejecuta sobre su disco y devuelve el resultado.

```mermaid
flowchart LR
    subgraph CLI["Cliente NFS"]
        APP["Aplicación<br>(ls, cp, nano...)"] --> VFS1["VFS del kernel"]
        VFS1 --> NFSC["Cliente NFS<br>(módulo nfs)"]
    end
    subgraph SRV["Servidor NFS"]
        NFSD["nfsd<br>(knfsd)"] --> VFS2["VFS del kernel"]
        VFS2 --> DISK[("Disco<br>ext4, xfs...")]
    end
    NFSC -- "Llamadas RPC<br>TCP 2049" --> NFSD
    NFSD -- "Respuestas" --> NFSC
```

El **VFS** (*Virtual File System*) es la capa del kernel que ofrece a las aplicaciones una interfaz única para cualquier sistema de ficheros. Por eso una aplicación no necesita saber si el fichero que abre está en un disco local ext4 o en un servidor NFS a cientos de metros: el VFS se encarga de pasar la petición al módulo correspondiente.

### 1.2. Evolución del protocolo

NFS fue desarrollado por **Sun Microsystems en 1984** y desde entonces ha evolucionado en varias versiones:

| Versión | Año | Especificación | Novedades principales |
|---|---|---|---|
| NFSv2 | 1989 | RFC 1094 | Primera versión pública. Solo UDP, ficheros de hasta 2 GB. Obsoleta. |
| NFSv3 | 1995 | RFC 1813 | Ficheros de 64 bits, escrituras asíncronas, soporte de TCP. Todavía muy extendida. |
| NFSv4 | 2000 / 2003 | RFC 3530 (actual RFC 7530) | Protocolo con estado, un único puerto (2049), bloqueos integrados, ACL, seguridad con Kerberos obligatoria en la especificación. |
| NFSv4.1 | 2010 | RFC 5661 (actual RFC 8881) | Sesiones, pNFS (acceso en paralelo a varios servidores de datos). |
| NFSv4.2 | 2016 | RFC 7862 | Copia en el lado del servidor, ficheros dispersos (*sparse*), etiquetas de seguridad (SELinux). |

> **Recuerda:** En la actualidad, tanto Debian como Ubuntu montan por defecto con **NFSv4.2** si el servidor lo admite. NFSv3 sigue presente por compatibilidad con equipos antiguos y algunos dispositivos NAS.

### 1.3. NFS, Samba y los clientes Windows

Windows también puede actuar como cliente NFS: las ediciones Pro, Enterprise y Education incluyen los **Servicios para NFS** como característica opcional (*Panel de control > Programas > Activar o desactivar las características de Windows*), y una vez activados el recurso se monta desde el símbolo del sistema con el comando `mount`.

Sin embargo, en la práctica **tiene poco sentido**. El cliente NFS de Windows no integra bien la identidad de sus usuarios: no existe correspondencia entre un usuario de Windows y un UID de Linux, por lo que suele acceder como usuario anónimo (`nobody`, UID 65534) y todo depende de abrir los permisos de la carpeta a cualquiera. En una red con clientes Windows, la solución natural es compartir mediante el protocolo **SMB** con **Samba**: es el protocolo nativo de Windows y autentica a cada usuario con su nombre y contraseña.

> **Recuerda:** La regla general es utilizar cada protocolo con sus clientes naturales: **NFS entre sistemas Linux/Unix** y **SMB (Samba) cuando hay clientes Windows** de por medio.

---

## 2. NFSv3 frente a NFSv4

### 2.1. Comparativa

NFSv4 no es una simple actualización de NFSv3: es un rediseño completo del protocolo pensado para redes modernas, cortafuegos e Internet.

| Característica | NFSv3 | NFSv4 |
|---|---|---|
| **Transporte** | UDP o TCP | Solo TCP |
| **Puertos** | Dinámicos, asignados a través de `rpcbind` (puerto 111) | Fijo: TCP 2049 |
| **Estado** | Sin estado (*stateless*): el servidor no recuerda a los clientes; la recuperación de bloqueos depende de `rpc.statd` | Con estado (*stateful*): el servidor conoce los ficheros abiertos y los bloqueos de cada cliente |
| **Bloqueos de ficheros** | Protocolo aparte: NLM (`lockd`) | Integrados en el propio protocolo |
| **Montaje** | Protocolo aparte: MOUNT (`rpc.mountd`) | Integrado: el cliente consulta directamente a `nfsd` |
| **Identidad de usuarios** | UID y GID numéricos | Cadenas de texto `usuario@dominio` (traducidas por `idmapd`) |
| **ACL** | POSIX ACL mediante un protocolo auxiliar (`nfs_acl`) | ACL propias de NFSv4, más ricas (similares a las de Windows) |
| **Espacio de nombres** | Cada exportación se monta por separado | Pseudo sistema de ficheros: todas las exportaciones cuelgan de una raíz virtual |
| **Seguridad** | `AUTH_SYS` (el cliente declara sus UID); Kerberos opcional | Kerberos (RPCSEC_GSS) incluido en la especificación |
| **Cortafuegos** | Complejo: 111 + 2049 + puertos dinámicos de `mountd`, `statd` y `lockd` | Sencillo: solo TCP 2049 |

> **Importante:** NFSv4 **elimina la dependencia de red** de `rpcbind`, `rpc.mountd`, `rpc.statd` y `lockd`. El cliente ya no necesita hablar con ellos: todo viaja por un único puerto, TCP 2049. Esto simplifica enormemente el cortafuegos y es una de las razones principales para usar NFSv4 siempre que sea posible.

### 2.2. Establecimiento de la conexión en NFSv3

En NFSv3 el cliente necesita hablar con **tres servicios distintos** antes de poder leer un solo fichero, y solo conoce de antemano el puerto de uno de ellos (`rpcbind`, puerto 111):

```mermaid
sequenceDiagram
    participant C as Cliente NFS
    participant R as rpcbind (111)
    participant M as rpc.mountd (puerto dinámico)
    participant N as nfsd (2049)
    C->>R: 1. ¿En qué puerto escucha mountd?
    R-->>C: 2. En el puerto 45033
    C->>M: 3. Quiero montar /srv/datos
    M->>M: Comprueba /etc/exports
    M-->>C: 4. Permitido. Toma el file handle de la raíz
    C->>N: 5. READ, WRITE, GETATTR... usando el file handle
    N-->>C: 6. Datos
```

1. El cliente pregunta al **portmapper** (`rpcbind`, puerto 111) en qué puerto está escuchando `rpc.mountd`.
2. `rpcbind` responde con el puerto, que es dinámico y cambia en cada arranque salvo que se fije en la configuración.
3. El cliente solicita el montaje a `rpc.mountd`, que comprueba en `/etc/exports` si ese cliente tiene permiso.
4. Si lo tiene, `mountd` devuelve un **file handle**: un identificador opaco del directorio exportado.
5. A partir de ese momento todas las operaciones sobre ficheros se envían a `nfsd` (puerto 2049) usando el file handle.

Además, si se usan bloqueos de ficheros intervienen otros dos servicios, `lockd` y `rpc.statd`, cada uno con su propio puerto dinámico.

### 2.3. Establecimiento de la conexión en NFSv4

En NFSv4 todo ocurre en **una única conexión TCP al puerto 2049**:

```mermaid
sequenceDiagram
    participant C as Cliente NFS
    participant N as nfsd (2049)
    C->>N: 1. Conexión TCP al puerto 2049
    C->>N: 2. EXCHANGE_ID / CREATE_SESSION (identificación del cliente)
    C->>N: 3. PUTROOTFH + LOOKUP "srv" + LOOKUP "datos"
    N-->>C: 4. File handle de /srv/datos
    C->>N: 5. OPEN, READ, WRITE, LOCK... (operaciones agrupadas en COMPOUND)
    N-->>C: 6. Datos
```

El cliente no necesita conocer ningún puerto dinámico: se conecta a 2049, se identifica, recorre el **pseudo sistema de ficheros** desde su raíz hasta el directorio que quiere montar y trabaja directamente. Además, NFSv4 permite agrupar varias operaciones en una sola petición (`COMPOUND`), lo que reduce el número de viajes por la red.

### 2.4. El pseudo sistema de ficheros de NFSv4

En NFSv4 el servidor presenta todas sus exportaciones colgando de una **raíz virtual** (`/`), llamada **pseudo sistema de ficheros** (*pseudo filesystem*). El cliente ve un árbol que contiene **solo** los directorios exportados, sin conocer la estructura real del disco del servidor.

La forma clásica de construirlo es crear un directorio que hará de raíz (por ejemplo `/export`), «enganchar» dentro los directorios reales mediante **montajes bind** y exportar la raíz con la opción `fsid=0`:

```mermaid
flowchart LR
    subgraph REAL["Disco real del servidor"]
        H["/home"]
        D["/srv/datos"]
    end
    subgraph PSEUDO["Pseudo sistema de ficheros (/export, fsid=0)"]
        R["/ (raíz virtual)"] --> EH["home"]
        R --> ED["datos"]
    end
    H -- "mount --bind" --> EH
    D -- "mount --bind" --> ED
    subgraph CL["Vista del cliente"]
        M["/mnt/nfs"] --> MH["home"]
        M --> MD["datos"]
    end
    R -- "mount -t nfs4 servidor:/ /mnt/nfs" --> M
```

**SERVIDOR**

1. Se fija el dominio para la traducción de identidades (se explica en el [apartado 7.2](#72-rpcidmapd-y-los-nombres-userdominio)):

```ini
# /etc/idmapd.conf
[General]
Domain = empresa.local
```

2. Se crea la raíz del pseudo sistema de ficheros y se enganchan los directorios reales:

```bash
usuario@servidor:~$ sudo mkdir -p /export/{home,datos}
usuario@servidor:~$ sudo mount --bind /home /export/home
usuario@servidor:~$ sudo mount --bind /srv/datos /export/datos
```

Para que los montajes bind sobrevivan a un reinicio se añaden a `/etc/fstab`:

```text
/home       /export/home    none    bind    0    0
/srv/datos  /export/datos   none    bind    0    0
```

3. Se exportan la raíz y sus subdirectorios en `/etc/exports`:

```text
/export        192.168.100.0/24(rw,fsid=0,sync,no_subtree_check,crossmnt)
/export/home   192.168.100.0/24(rw,sync,no_subtree_check)
/export/datos  192.168.100.0/24(ro,sync,no_subtree_check)
```

4. Se aplican los cambios:

```bash
usuario@servidor:~$ sudo exportfs -ra && sudo systemctl restart nfs-server
```

**CLIENTE**

El cliente monta la **raíz virtual** (`/`) y ve dentro `home` y `datos`:

```bash
usuario@cliente:~$ sudo mount -t nfs4 servidor.empresa.local:/ /mnt/nfs
usuario@cliente:~$ ls /mnt/nfs
datos  home
```

| Opción | Significado |
|---|---|
| `fsid=0` | Marca esa exportación como la **raíz** del pseudo sistema de ficheros NFSv4. Solo puede haber una. |
| `crossmnt` | Permite al cliente atravesar los puntos de montaje que hay debajo (los bind de `home` y `datos`) sin tener que montarlos uno a uno. |
| `mount --bind` | Hace visible un directorio en otra ruta, sin copiar nada: `/export/home` y `/home` son el mismo contenido. |

> **Nota:** Las versiones actuales del servidor NFS de Linux **construyen el pseudo sistema de ficheros automáticamente** a partir de las rutas reales exportadas, de modo que `fsid=0` y los montajes bind ya no son obligatorios. Si se exporta `/srv/nfs/documentos`, el cliente puede montar directamente `servidor:/srv/nfs/documentos`, y si monta `servidor:/` verá un árbol virtual con solo `srv/nfs/documentos`. Es lo que se hará en la práctica del [apartado 9](#9-práctica-servidor-de-ficheros-nfs-paso-a-paso). El esquema con `fsid=0` sigue siendo útil cuando se quiere ocultar las rutas reales del servidor y ofrecer a los clientes rutas cortas como `servidor:/home`.

> **Advertencia:** Si se usa `fsid=0`, las rutas que monta el cliente son **relativas a la raíz virtual**: con el ejemplo anterior el cliente monta `servidor:/home`, no `servidor:/export/home`. Es un error muy habitual al mezclar los dos estilos.

---

## 3. Componentes y paquetes

### 3.1. Demonios y módulos del kernel

Un servidor NFS no es un único programa, sino un conjunto de piezas. Unas viven en el kernel y otras son demonios en espacio de usuario:

| Componente | Dónde se ejecuta | Función | Versión |
|---|---|---|---|
| `nfsd` | Kernel (servidor) | Servidor NFS propiamente dicho. Atiende las peticiones en el puerto TCP 2049. Se ve como varios hilos `[nfsd]` en `ps`. | v3 y v4 |
| `rpcbind` | Servidor | *Portmapper*: informa a los clientes del puerto en que escucha cada servicio RPC. Puerto 111. | Obligatorio en v3; no necesario en v4 |
| `rpc.mountd` | Servidor | Atiende las peticiones de montaje y consulta `/etc/exports`. | v3 como servicio de red; en v4 solo se usa internamente, el kernel le consulta los permisos de exportación |
| `rpc.statd` | Servidor y cliente | NSM (*Network Status Monitor*): avisa a los clientes para que recuperen sus bloqueos tras un reinicio del servidor. | Solo v3 |
| `lockd` | Kernel | NLM (*Network Lock Manager*): bloqueos de ficheros. | Solo v3 (en v4 los bloqueos están integrados) |
| `rpc.idmapd` / `nfsidmap` | Servidor / cliente | Traducen entre UID/GID numéricos y nombres `usuario@dominio`. | Solo v4 |
| `rpc.gssd` | Cliente | Obtiene los tickets Kerberos de los usuarios para hablar con el servidor. | Con `sec=krb5*` |
| `gssproxy` (antes `rpc.svcgssd`) | Servidor | Verifica los tickets Kerberos que presentan los clientes usando el keytab del servidor. `rpc.svcgssd` es el demonio clásico; en las distribuciones actuales lo sustituye `gssproxy`. | Con `sec=krb5*` |

### 3.2. Instalación y servicios

| | Debian / Ubuntu | RHEL / Rocky / Fedora |
|---|---|---|
| **Paquete del servidor** | `nfs-kernel-server` (arrastra `nfs-common` y `rpcbind`) | `nfs-utils` |
| **Paquete del cliente** | `nfs-common` | `nfs-utils` |
| **Servicio del servidor** | `nfs-server` (alias `nfs-kernel-server`) | `nfs-server` |
| **Fichero de configuración general** | `/etc/nfs.conf` | `/etc/nfs.conf` |

**SERVIDOR**

```bash
# Debian / Ubuntu
usuario@servidor:~$ sudo apt install -y nfs-kernel-server

# RHEL / Rocky / Fedora
[usuario@servidor ~]$ sudo dnf install -y nfs-utils
```

En Debian y Ubuntu el servicio queda habilitado y arrancado tras la instalación. En la familia Red Hat hay que hacerlo a mano:

```bash
sudo systemctl enable --now nfs-server
sudo systemctl enable --now rpcbind      # solo necesario si se va a servir NFSv3
sudo systemctl enable --now nfs-idmapd   # traducción de identidades NFSv4
```

> **Nota:** `systemctl status nfs-server` muestra el servicio como `active (exited)`. Es lo normal: el servicio de systemd solo se encarga de arrancar los hilos `nfsd` del kernel y de cargar las exportaciones; una vez hecho, termina, pero el servidor NFS sigue funcionando dentro del kernel.

---

## 4. Configuración del servidor: /etc/exports

### 4.1. Sintaxis

El fichero `/etc/exports` define **qué directorios se comparten, con quién y con qué opciones**. Cada línea sigue el formato:

```text
directorio    cliente1(opciones)    cliente2(opciones) ...
```

Por ejemplo:

```text
/srv/nfs/documentos   192.168.100.0/24(rw,sync,no_subtree_check)   192.168.200.5(ro,sync,no_subtree_check)
```

Las líneas que empiezan por `#` son comentarios y una línea larga puede partirse con `\` al final.

> **Advertencia:** Entre el cliente y el paréntesis de las opciones **no puede haber ningún espacio**. Las dos líneas siguientes parecen iguales, pero no lo son:
>
> ```text
> /srv/datos  192.168.100.50(rw)     # El equipo 192.168.100.50 tiene lectura y escritura
> /srv/datos  192.168.100.50 (rw)    # ¡192.168.100.50 tiene solo lectura y CUALQUIER equipo del mundo tiene rw!
> ```
>
> Con el espacio, `192.168.100.50` queda con las opciones por defecto (`ro`) y `(rw)` se interpreta como una entrada aparte **sin cliente**, que significa «cualquier equipo». `exportfs` avisa de este caso con un *warning*, pero aplica la configuración igualmente.

### 4.2. Especificación de clientes

| Formato | Ejemplo | Significado |
|---|---|---|
| Nombre de equipo | `cliente.empresa.local` | Un único equipo, resuelto por DNS o `/etc/hosts` |
| IP exacta | `192.168.100.20` | Un único equipo |
| Red en notación CIDR | `192.168.100.0/24` | Todos los equipos de la red |
| Red con máscara | `192.168.100.0/255.255.255.0` | Equivalente a la anterior |
| Comodín DNS | `*.empresa.local` | Cualquier equipo cuyo nombre (por resolución inversa) termine en `empresa.local` |
| Grupo de red NIS | `@aulas` | Los equipos de un *netgroup* NIS/LDAP |
| Asterisco | `*` | **Cualquier equipo**. Inseguro: debe evitarse |

> **Recuerda:** Lo más habitual y seguro en una red local es restringir por **red CIDR** o por **IP exacta**. Las restricciones por nombre dependen de que la resolución DNS inversa funcione y no haya sido manipulada.

### 4.3. Opciones de exportación

| Opción | Descripción |
|---|---|
| `ro` | Solo lectura: los clientes pueden leer el recurso pero no modificarlo. Es el valor por defecto. |
| `rw` | Lectura y escritura. Los permisos del sistema de ficheros del servidor se siguen aplicando: `rw` no da permisos que el usuario no tenga. |
| `sync` | Confirma las escrituras en disco **antes** de responder al cliente. Más seguro, algo más lento. Es el valor por defecto y el recomendado. |
| `async` | Responde al cliente sin esperar a que la escritura llegue al disco. Más rápido, pero puede perder o corromper datos si el servidor cae con escrituras pendientes. |
| `subtree_check` | Cuando se exporta un subdirectorio, el servidor verifica en cada petición que el fichero sigue dentro del subárbol exportado. Añade sobrecarga y da problemas al renombrar ficheros abiertos. |
| `no_subtree_check` | Desactiva la comprobación anterior. Es el valor por defecto en las versiones actuales y la opción recomendada. |
| `root_squash` | El `root` del cliente se convierte en el usuario anónimo (`nobody`). Es el valor por defecto. Ver [apartado 4.4](#44-squashing-qué-identidad-recibe-cada-usuario). |
| `no_root_squash` | El `root` del cliente conserva sus privilegios de root sobre el recurso. **Peligroso**. |
| `all_squash` | **Todos** los usuarios del cliente se convierten en el usuario anónimo. |
| `anonuid=N` / `anongid=N` | UID y GID que se asignan al usuario anónimo en lugar de los de `nobody` (65534). |
| `secure` | Solo acepta peticiones desde puertos privilegiados del cliente (menores de 1024), que solo puede usar root. Es el valor por defecto. |
| `insecure` | Acepta peticiones desde cualquier puerto. Necesario para algunos clientes (macOS, clientes en espacio de usuario). |
| `fsid=0` | Raíz del pseudo sistema de ficheros NFSv4 ([apartado 2.4](#24-el-pseudo-sistema-de-ficheros-de-nfsv4)). |
| `crossmnt` | Permite al cliente atravesar los sistemas de ficheros montados por debajo del directorio exportado. |
| `sec=` | Método de seguridad: `sys` (por defecto), `krb5`, `krb5i` o `krb5p`. Ver [apartado 8.5](#85-kerberos-aplicado-a-nfs). |

> **Advertencia:** Las parejas de opciones son excluyentes entre sí (`ro`/`rw`, `sync`/`async`, `root_squash`/`no_root_squash`, `secure`/`insecure`, `subtree_check`/`no_subtree_check`). Las opciones se escriben separadas por comas y **sin espacios**.

**`subtree_check` y `no_subtree_check` en detalle**

NFS no trabaja con rutas. La primera vez que el cliente busca un fichero por su nombre, el servidor le devuelve un identificador llamado ***file handle***, y a partir de ahí el cliente pide todo con ese identificador. El *file handle* indica, básicamente, **en qué disco está el fichero y su número de inodo**, pero no contiene la ruta.

Cuando se exporta una **subcarpeta** de un disco (por ejemplo `/srv/nfs/documentos`, en el mismo disco que `/etc` o `/home`), un cliente malintencionado con root y herramientas especiales podría fabricar a mano un *file handle* con el inodo de un fichero **de fuera** de la carpeta compartida, pero del mismo disco:

| Opción | Qué hace el servidor en cada petición | Inconvenientes |
|---|---|---|
| `subtree_check` | Comprueba que el fichero está **dentro** del directorio exportado, reconstruyendo su ruta hasta la raíz | Lenta, y provoca errores `Stale file handle` cuando se renombra o mueve un fichero que otro usuario tiene abierto |
| `no_subtree_check` | No hace esa comprobación | La protección contra identificadores fabricados recae en otras medidas |

Por eso **se recomienda `no_subtree_check`**, que además es el valor por defecto: `subtree_check` da más problemas de los que resuelve. La protección se consigue mejor de otra forma:

- **Exportando un disco o partición completa** dedicada a los datos compartidos (por ejemplo, un disco montado en `/srv/nfs`). Así un identificador fabricado solo puede apuntar a ficheros de ese disco, que ya está todo compartido.
- Con los **permisos de Linux** y **`root_squash`**, que se siguen aplicando a cualquier fichero. Con `sec=sys` no son una barrera completa, porque el atacante puede hacerse pasar por otro UID; con **Kerberos** sí lo son.

> **Nota:** Un usuario normal no puede salir de la carpeta compartida navegando: `cd /mnt/documentos/..` lleva al `/mnt` **del propio cliente**, no al servidor. El riesgo descrito solo existe para quien fabrique peticiones NFS a mano.

### 4.4. Squashing: qué identidad recibe cada usuario

*Squash* significa «aplastar»: el servidor «aplasta» la identidad con la que llega una petición y la sustituye por la del **usuario anónimo**. En Debian y Ubuntu el anónimo es `nobody:nogroup` (UID y GID 65534); en sistemas Red Hat antiguos se llamaba `nfsnobody`.

| Usuario que hace la petición en el cliente | `root_squash` (por defecto) | `no_root_squash` | `all_squash` |
|---|---|---|---|
| `root` (UID 0) | `nobody` (65534) | `root` (0) | `nobody` (65534) |
| Un usuario normal (UID 1001) | 1001 | 1001 | `nobody` (65534) |

- **`root_squash`** existe para que ser root en un cliente **no** dé privilegios de root sobre los ficheros del servidor. Sin él, cualquiera con un portátil propio (donde es root) podría leer y modificar todos los ficheros exportados.
- **`no_root_squash`** solo se justifica en casos muy concretos (equipos sin disco que arrancan su sistema por NFS, copias de seguridad desde un equipo de confianza). Supone confiar plenamente en el root de cada cliente.
- **`all_squash`** es útil para carpetas **públicas** en las que no interesa distinguir usuarios: todo lo que se crea pertenece al mismo usuario.

Combinando `all_squash` con `anonuid`/`anongid` se consigue que todos los ficheros de una carpeta pública pertenezcan a un usuario concreto del servidor. Por ejemplo, con un usuario `publico` de UID y GID 2000:

```text
/srv/publico   192.168.100.0/24(rw,sync,no_subtree_check,all_squash,anonuid=2000,anongid=2000)
```

Cualquier usuario de cualquier cliente que cree un fichero en `/srv/publico` lo creará como `publico:publico` en el servidor.

### 4.5. El comando exportfs

`exportfs` gestiona las exportaciones activas sin necesidad de reiniciar el servicio:

| Comando | Función |
|---|---|
| `sudo exportfs -ra` | Relee `/etc/exports` y sincroniza: añade las nuevas exportaciones y retira las que se hayan borrado. Es el comando habitual tras editar el fichero. |
| `sudo exportfs -a` | Exporta todo lo que hay en `/etc/exports` (no retira lo borrado). |
| `sudo exportfs -v` | Muestra las exportaciones activas con **todas** sus opciones, incluidas las que se aplican por defecto. |
| `sudo exportfs -s` | Muestra las exportaciones activas con el formato de `/etc/exports`. |
| `sudo exportfs -o rw,sync 192.168.100.50:/srv/temp` | Exporta un directorio de forma **temporal**, sin tocar `/etc/exports`. Se pierde al reiniciar. |
| `sudo exportfs -u 192.168.100.50:/srv/temp` | Retira una exportación concreta. |
| `sudo exportfs -ua` | Retira **todas** las exportaciones. |

> **Nota:** Hay dos ficheros que no deben confundirse:
>
> - `/etc/exports` es el fichero que **edita el administrador**. También pueden usarse ficheros con extensión `.exports` dentro de `/etc/exports.d/`.
> - `/var/lib/nfs/etab` es la **tabla interna** que mantiene `exportfs` con lo que está exportado en cada momento y con todas las opciones. No debe editarse a mano.

### 4.6. Niveles de restricción del acceso

El acceso a un servidor NFS puede limitarse en tres niveles, que se complementan:

| Nivel | Herramienta | Qué controla |
|---|---|---|
| 1. Exportaciones | `/etc/exports` | Qué equipos pueden montar cada directorio y con qué opciones. |
| 2. TCP Wrappers | `/etc/hosts.allow` y `/etc/hosts.deny` | Qué equipos pueden hablar con `rpcbind` y `mountd`. **Solo afecta a NFSv3** y está en desuso: muchas distribuciones actuales ya no compilan sus servicios con soporte para TCP Wrappers. |
| 3. Cortafuegos | `ufw`, `nftables`, `firewalld` | Qué tráfico llega al servidor. |

En el cortafuegos, NFSv4 solo necesita el puerto **TCP 2049**:

```bash
usuario@servidor:~$ sudo ufw allow from 192.168.100.0/24 to any port 2049 proto tcp
```

NFSv3, en cambio, necesita además el puerto 111 de `rpcbind` y los puertos de `mountd`, `statd` y `lockd`, que por defecto son **dinámicos**. Para poder abrirlos en el cortafuegos hay que fijarlos. Los de `mountd` y `statd` se fijan en `/etc/nfs.conf`:

```ini
[mountd]
port=20048

[statd]
port=32765
outgoing-port=32766
```

Y el de `lockd`, al ser parte del kernel, mediante parámetros `sysctl` (por ejemplo en `/etc/sysctl.d/nfs-lockd.conf`):

```ini
fs.nfs.nlm_tcpport = 32768
fs.nfs.nlm_udpport = 32768
```

> **Recuerda:** Este es uno de los argumentos más claros a favor de NFSv4: un único puerto fijo frente a cinco o seis servicios, algunos de ellos con puertos que hay que fijar a mano.

---

## 5. Configuración del cliente

### 5.1. Montaje manual

El cliente necesita el paquete `nfs-common` (Debian/Ubuntu) o `nfs-utils` (Red Hat). El montaje se hace con `mount` indicando el servidor, la ruta exportada y el punto de montaje local, que debe existir:

```bash
# NFSv4 (lo recomendado)
usuario@cliente:~$ sudo mount -t nfs4 servidor.empresa.local:/srv/datos /mnt/datos

# Forzar NFSv3
usuario@cliente:~$ sudo mount -t nfs -o vers=3 servidor.empresa.local:/srv/datos /mnt/datos

# Montaje con opciones habituales de producción
usuario@cliente:~$ sudo mount -t nfs4 -o hard,rsize=1048576,wsize=1048576 servidor.empresa.local:/srv/datos /mnt/datos
```

Para desmontar:

```bash
usuario@cliente:~$ sudo umount /mnt/datos
```

> **Nota:** Con `-t nfs` (sin el 4) el cliente negocia la versión más alta que admita el servidor, normalmente 4.2. Con `-t nfs4` se exige NFSv4. Si se monta un directorio que no está vacío, su contenido local queda **oculto** (no borrado) mientras dure el montaje.

### 5.2. Opciones de montaje

| Opción | Descripción |
|---|---|
| `vers=4.2` / `vers=3` | Versión del protocolo (también `nfsvers=`). Por defecto se negocia la más alta. |
| `rw` / `ro` | Lectura y escritura o solo lectura en el cliente (además de lo que permita el servidor). |
| `hard` | Si el servidor no responde, el cliente reintenta **indefinidamente**. Valor por defecto y recomendado. |
| `soft` | Tras agotar los reintentos devuelve un error de E/S a la aplicación. |
| `timeo=N` | Tiempo de espera antes de reintentar, en **décimas** de segundo (por defecto 600 con TCP, es decir, 60 s). |
| `retrans=N` | Número de reintentos antes de actuar (con `soft`, devolver error; con `hard`, avisar en el registro del kernel). Por defecto 2. |
| `rsize=N` / `wsize=N` | Tamaño máximo en bytes de cada lectura y escritura. Si no se indica, se negocia el máximo que admitan ambos (hasta 1 MiB). |
| `bg` / `fg` | Si el primer intento de montaje falla, seguir intentándolo en segundo plano (`bg`) o fallar en primer plano (`fg`, por defecto). |
| `sec=` | Método de seguridad: `sys`, `krb5`, `krb5i`, `krb5p`. Debe ser uno de los permitidos por el servidor. |
| `_netdev` | Indica a systemd que el montaje necesita red, para que espere a que esté disponible. |
| `nofail` | Si el montaje falla en el arranque, el sistema sigue arrancando en lugar de quedarse en modo de emergencia. |
| `x-systemd.automount` | No monta al arrancar, sino la primera vez que alguien accede al directorio. |
| `noatime` | No actualiza la fecha de último acceso de los ficheros al leerlos. Ahorra escrituras en el servidor. |
| `nosuid` / `noexec` | Ignora los bits SUID/SGID o impide ejecutar programas desde el recurso. Recomendable en carpetas de datos. |

> **Nota:** En muchos manuales antiguos aparece `rsize=65536,wsize=65536` (o incluso 8192) como recomendación de rendimiento. Era necesario en NFSv2 y NFSv3 sobre UDP; hoy, con TCP, el cliente negocia por sí mismo el máximo posible y fijar un valor pequeño suele **empeorar** el rendimiento.

### 5.3. hard frente a soft

Esta es la opción de montaje más importante para la integridad de los datos:

| | `hard` (recomendado) | `soft` |
|---|---|---|
| **Si el servidor cae** | El cliente espera y reintenta indefinidamente | Tras `retrans` intentos devuelve un error de E/S (`EIO`) |
| **Procesos afectados** | Quedan en estado **D** (*uninterruptible sleep*) hasta que vuelve el servidor | Reciben el error y pueden continuar (o fallar) |
| **Cuando vuelve el servidor** | Las operaciones continúan donde se quedaron, sin pérdida de datos | Lo que falló, falló: las escrituras pueden haberse perdido a medias |
| **Uso** | Datos importantes: homes, documentos, bases de datos | Solo datos de lectura no críticos, donde es preferible un error a un bloqueo |

> **Advertencia:** `soft` puede provocar **corrupción silenciosa** de datos: una aplicación que no compruebe bien los errores de escritura puede creer que ha guardado un fichero que en realidad está incompleto. Por eso `hard` es el valor por defecto.

Un proceso en estado D no puede matarse ni con `kill -9` mientras espera al servidor; se ve con `ps` en la columna `STAT`:

```bash
usuario@cliente:~$ ps -eo pid,stat,cmd | grep ' D'
   2314 D    ls /mnt/datos
```

### 5.4. Montaje permanente con /etc/fstab

Para que el recurso se monte en cada arranque se añade una línea a `/etc/fstab`:

```text
# <origen>                          <punto de montaje>  <tipo>  <opciones>                   <dump> <pass>
servidor.empresa.local:/srv/datos   /mnt/datos          nfs4    defaults,_netdev,nofail      0      0
servidor.empresa.local:/home        /home               nfs     vers=3,hard,_netdev          0      0
```

| Campo | Valor para NFS |
|---|---|
| Origen | `servidor:/ruta/exportada` |
| Punto de montaje | Directorio local, que debe existir |
| Tipo | `nfs4` o `nfs` |
| Opciones | Las del [apartado 5.2](#52-opciones-de-montaje), separadas por comas |
| `dump` | `0` |
| `pass` | **Siempre `0`**: `fsck` no puede comprobar un sistema de ficheros remoto |

Antes de reiniciar conviene probar la línea, porque un error en `/etc/fstab` puede impedir el arranque:

```bash
usuario@cliente:~$ sudo systemctl daemon-reload
usuario@cliente:~$ sudo mount -a
usuario@cliente:~$ findmnt -t nfs4
```

> **Nota:** En sistemas con systemd, `_netdev`, `nofail` y `x-systemd.automount` sustituyen con ventaja a la antigua opción `bg`: systemd ya ordena los montajes de red para después de que la red esté lista y `nofail` evita que un servidor caído bloquee el arranque del cliente.

---

## 6. Diagnóstico y monitorización

| Comando | Dónde | Qué muestra |
|---|---|---|
| `sudo exportfs -v` | Servidor | Exportaciones activas con todas sus opciones |
| `showmount -e servidor` | Cliente | Lista de exportaciones del servidor (consulta a `mountd`, por tanto requiere NFSv3 habilitado en el servidor) |
| `showmount -a servidor` | Cliente | Clientes que tienen montado algo según `mountd`. Poco fiable y no incluye los montajes NFSv4 |
| `rpcinfo -p servidor` | Ambos | Servicios RPC registrados en `rpcbind` y sus puertos |
| `rpcinfo -t servidor nfs 4` | Cliente | Comprueba que el servicio NFSv4 responde por TCP |
| `nfsstat -s` | Servidor | Estadísticas de operaciones atendidas por el servidor |
| `nfsstat -c` | Cliente | Estadísticas de operaciones del cliente |
| `nfsstat -m` | Cliente | Montajes NFS activos con las opciones **realmente negociadas** (versión, `rsize`, `sec`…) |
| `findmnt -t nfs,nfs4` | Cliente | Montajes NFS activos |
| `grep nfs /proc/mounts` | Cliente | Montajes NFS según el kernel. Más fiable que `/etc/mtab` |
| `ss -tn sport = :2049` | Servidor | Conexiones TCP establecidas por los clientes |
| `journalctl -u nfs-server` | Servidor | Registro del servicio |

Algunos ejemplos de salida:

```bash
usuario@cliente:~$ rpcinfo -t servidor.empresa.local nfs 4
program 100003 version 4 ready and waiting

usuario@cliente:~$ nfsstat -m
/mnt/datos from servidor.empresa.local:/srv/datos
 Flags:	rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,clientaddr=192.168.100.20,local_lock=none,addr=192.168.100.10
```

> **Recuerda:** `nfsstat -m` es la forma más rápida de saber **qué se ha negociado de verdad**: con qué versión se ha montado, con qué método de seguridad (`sec=`) y con qué tamaños de bloque.

---

## 7. El problema de los usuarios: UID, GID e idmapd

### 7.1. AUTH_SYS: el servidor se fía del cliente

En Linux los ficheros no tienen dueño «con nombre»: lo que se guarda en el disco es el **UID y el GID numéricos**. El nombre que muestra `ls -l` lo traduce cada máquina por su cuenta consultando su propio `/etc/passwd` y `/etc/group`.

Por defecto NFS utiliza el método de seguridad **`AUTH_SYS`** (`sec=sys`): en cada petición el cliente **declara** con qué UID y con qué GID se hace, y el servidor **se lo cree** sin más comprobación. Con esos números decide si se cumplen los permisos del fichero:

```mermaid
sequenceDiagram
    participant U as pepe en el cliente (UID 1003)
    participant C as Cliente NFS
    participant S as Servidor NFS
    U->>C: cat /mnt/documentos/examen.txt
    C->>S: READ examen.txt — credencial: UID 1003, GID 1002
    S->>S: En MI /etc/passwd el 1003 es martin, el propietario. Permitido
    S-->>C: Contenido del fichero
    C-->>U: Contenido del fichero
```

De aquí se derivan **dos problemas**:

1. **Incoherencia**: si el mismo usuario tiene UID distintos en el cliente y en el servidor, verá ficheros de otros como suyos y no podrá acceder a los suyos. Cada máquina interpreta los números a su manera.
2. **Suplantación**: aunque los UID coincidan, el servidor no comprueba **quién** está detrás del número. Cualquiera que sea root en un cliente (por ejemplo, en su propio portátil conectado a la red) puede crear un usuario con el UID que quiera y acceder a los ficheros de esa persona.

> **Importante:** `root_squash` **no protege** de la suplantación: solo impide que el UID 0 sea root en el servidor. Un root del cliente no necesita usar el UID 0; le basta con convertirse en el UID de su víctima.

### 7.2. rpc.idmapd y los nombres user@dominio

NFSv4 cambia la forma de transmitir el **propietario de los ficheros**: en lugar de números, envía cadenas de texto con el formato `usuario@dominio` (por ejemplo `pepe@empresa.local`). La traducción entre esas cadenas y los UID/GID locales de cada máquina la hacen `rpc.idmapd` en el servidor y `nfsidmap` en el cliente, configurados en `/etc/idmapd.conf`:

```ini
[General]
Domain = empresa.local
```

> **Importante:** El valor de `Domain` debe ser **idéntico en el cliente y en el servidor**. Si no coincide, el cliente no sabe traducir los nombres que recibe y **todos los ficheros aparecen como propiedad de `nobody:nogroup`**. Si no se indica, se toma la parte de dominio del nombre completo (FQDN) del equipo.

Ahora bien, hay un detalle fundamental que muchos manuales pasan por alto: **con `sec=sys`, Linux desactiva por defecto esta traducción por nombres** y envía los UID y GID como números (en forma de texto, `"1003"`). Puede comprobarse en los parámetros de los módulos del kernel:

```bash
usuario@cliente:~$ cat /sys/module/nfs/parameters/nfs4_disable_idmapping
Y
usuario@servidor:~$ cat /sys/module/nfsd/parameters/nfs4_disable_idmapping
Y
```

El motivo es que con `AUTH_SYS` **la credencial de cada petición sigue siendo numérica**: aunque se tradujera el nombre que se muestra en `ls -l`, el servidor seguiría decidiendo los permisos con el UID que le declara el cliente. Traducir nombres solo daría una falsa apariencia de coherencia. Por eso **idmapd por sí solo no resuelve el problema de los usuarios**: la traducción por nombres se usa de verdad cuando la identidad viaja con **Kerberos**, como se verá en el [apartado 8](#8-kerberos).

### 7.3. Posibles soluciones

| Solución | Resuelve la incoherencia | Resuelve la suplantación | Comentario |
|---|---|---|---|
| Igualar a mano los UID/GID en todas las máquinas | Sí | **No** | Laborioso, propenso a errores y no escala. |
| Directorio centralizado (LDAP, Active Directory) | Sí | **No** | Todas las máquinas consultan la misma base de usuarios, pero con `sec=sys` el servidor sigue creyéndose el UID que declare el cliente. |
| `all_squash` | No aplica | Sí | Solo sirve para carpetas públicas: elimina la distinción entre usuarios. |
| **Kerberos** (`sec=krb5`, `krb5i`, `krb5p`) | Sí | **Sí** | El usuario debe **demostrar** quién es con un ticket. El servidor ya no se fía del número que declara el cliente. |

> **Recuerda:** La única solución completa es que el servidor deje de creerse lo que dice el cliente y exija una **prueba de identidad**. Eso es exactamente lo que aporta Kerberos.

---

## 8. Kerberos

### 8.1. ¿Qué es Kerberos?

**Kerberos** es un **protocolo de autenticación en red** desarrollado en el MIT en los años 80 dentro del Proyecto Athena. La versión actual, Kerberos 5, está definida en el RFC 4120. Su nombre viene del **Cerbero** de la mitología griega, el perro de tres cabezas que guardaba la puerta del inframundo: las tres cabezas representan las tres partes que intervienen en cada autenticación, **el cliente, el servidor y un tercero de confianza**.

Su objetivo es que un usuario pueda demostrar su identidad ante cualquier servicio de la red **sin que su contraseña viaje nunca por la red**, ni siquiera cifrada. Sus características principales son:

- **Tercero de confianza**: existe un servidor central, el **KDC**, que conoce las claves de todos los usuarios y servicios. Usuarios y servicios no se conocen entre sí, pero ambos confían en el KDC.
- **Criptografía simétrica**: cada usuario y cada servicio comparte una clave secreta con el KDC. La del usuario se deriva de su contraseña; la de un servicio se guarda en un fichero llamado **keytab**.
- **Tickets con caducidad**: tras autenticarse, el usuario recibe **tickets** que le sirven de credencial durante un tiempo limitado (por defecto, 10 horas).
- **Inicio de sesión único** (*Single Sign-On*): el usuario escribe su contraseña **una sola vez** y, mientras su ticket sea válido, accede a todos los servicios sin volver a escribirla.
- **Autenticación mutua**: no solo el servidor comprueba quién es el cliente; el cliente también puede comprobar que habla con el servidor auténtico.

> **Nota:** Kerberos es el sistema de autenticación de **Active Directory** de Microsoft. Cada vez que un usuario inicia sesión en un dominio Windows está usando Kerberos, de modo que lo que se aprende aquí es directamente aplicable a redes Windows.

### 8.2. Conceptos básicos

| Concepto | Descripción | Ejemplo en la práctica |
|---|---|---|
| **Reino** (*realm*) | Dominio administrativo de Kerberos. Por convenio se escribe en **mayúsculas** y coincide con el dominio DNS. | `EMPRESA.LOCAL` |
| **Principal** | Cualquier identidad del reino: un usuario, un servicio o un equipo. Formato `nombre/instancia@REINO`. | `pepe@EMPRESA.LOCAL`, `nfs/servidor.empresa.local@EMPRESA.LOCAL` |
| **KDC** (*Key Distribution Center*) | Servidor central de Kerberos. Contiene la base de datos con las claves de todos los principales y está formado por el AS y el TGS. | `servidor.empresa.local` |
| **AS** (*Authentication Service*) | Parte del KDC que autentica al usuario al principio y le entrega el TGT. | |
| **TGS** (*Ticket Granting Service*) | Parte del KDC que, a cambio del TGT, entrega tickets para servicios concretos. | |
| **TGT** (*Ticket Granting Ticket*) | «Ticket para pedir tickets». Demuestra que el usuario ya se autenticó. Se obtiene con `kinit`. | `krbtgt/EMPRESA.LOCAL@EMPRESA.LOCAL` |
| **Ticket de servicio** | Credencial para acceder a **un** servicio concreto. Va cifrado con la clave de ese servicio. | Ticket para `nfs/servidor.empresa.local` |
| **Clave de sesión** | Clave temporal que el KDC genera para que dos partes se comuniquen durante la vida de un ticket. | |
| **Autenticador** | Nombre del usuario y marca de tiempo cifrados con la clave de sesión. Demuestra que quien presenta el ticket es su dueño y que no es una copia antigua. | |
| **Keytab** | Fichero que guarda la clave de un servicio o equipo, para que pueda autenticarse sin que nadie escriba una contraseña. Es tan sensible como una contraseña. | `/etc/krb5.keytab` |
| **Caché de credenciales** | Lugar donde se guardan los tickets del usuario. | `/tmp/krb5cc_1001` |

### 8.3. Una analogía: el parque de atracciones

El funcionamiento de Kerberos se parece mucho al de un parque de atracciones:

1. Al llegar, vas a la **taquilla** (el **AS**), enseñas tu DNI (tu **contraseña**) y te ponen una **pulsera** (el **TGT**) válida para todo el día.
2. Cada vez que quieres subir a una atracción, vas al **puesto de fichas** (el **TGS**), enseñas la pulsera y te dan una **ficha** para esa atracción concreta (el **ticket de servicio**). No vuelves a enseñar el DNI.
3. En la **atracción** (el **servidor NFS**), el operario comprueba que la ficha es auténtica y te deja pasar. No necesita llamar a la taquilla: sabe reconocer las fichas buenas por sí mismo (gracias a su **keytab**).
4. Al final del día la pulsera **caduca**. Al día siguiente hay que volver a la taquilla.

### 8.4. Funcionamiento paso a paso

El siguiente esquema muestra lo que ocurre cuando `pepe` ejecuta `kinit` y después accede a la carpeta NFS:

```mermaid
sequenceDiagram
    autonumber
    actor P as pepe (cliente)
    participant AS as KDC: AS
    participant TGS as KDC: TGS
    participant NFS as Servidor NFS<br>(keytab con clave nfs/)
    Note over P: kinit — pepe escribe su contraseña<br>y el cliente deriva de ella su clave
    P->>AS: AS-REQ: soy pepe@EMPRESA.LOCAL, quiero un TGT<br>(+ marca de tiempo cifrada con la clave de pepe)
    AS->>AS: Busca la clave de pepe en su base de datos<br>y comprueba la marca de tiempo
    AS-->>P: AS-REP: TGT (cifrado con la clave del KDC)<br>+ clave de sesión 1 (cifrada con la clave de pepe)
    Note over P: Solo quien conoce la contraseña de pepe<br>puede descifrar la clave de sesión 1
    Note over P: pepe hace ls /mnt/documentos
    P->>TGS: TGS-REQ: TGT + autenticador (cifrado con clave de sesión 1)<br>quiero acceder a nfs/servidor.empresa.local
    TGS->>TGS: Descifra el TGT con su clave<br>y valida el autenticador
    TGS-->>P: TGS-REP: ticket de servicio (cifrado con la clave de nfs/)<br>+ clave de sesión 2 (cifrada con clave de sesión 1)
    P->>NFS: AP-REQ: ticket de servicio + autenticador (cifrado con clave de sesión 2)
    NFS->>NFS: Descifra el ticket con su keytab:<br>«es pepe, y el autenticador es reciente»
    NFS-->>P: AP-REP: confirmación (autenticación mutua)
    Note over P,NFS: A partir de aquí, las peticiones NFS de pepe<br>viajan protegidas con la clave de sesión 2
```

1. **AS-REQ**. Al ejecutar `kinit`, el cliente pide un TGT para `pepe`. No envía la contraseña: envía la hora actual cifrada con la clave derivada de ella (*preautenticación*).
2. **Comprobación en el AS**. El KDC tiene la clave de `pepe` en su base de datos; si consigue descifrar la marca de tiempo y la hora es correcta, sabe que el cliente conoce la contraseña.
3. **AS-REP**. El KDC devuelve dos cosas: el **TGT**, cifrado con una clave que solo conoce el KDC (pepe no puede leerlo ni modificarlo, solo guardarlo), y una **clave de sesión** cifrada con la clave de pepe. Si alguien interceptara la respuesta sin conocer la contraseña, no podría usarla.
4. **TGS-REQ**. Cuando pepe accede a la carpeta NFS, el cliente presenta al TGS el TGT junto con un **autenticador** (su nombre y la hora, cifrados con la clave de sesión 1) y pide un ticket para el servicio `nfs/servidor.empresa.local`.
5. **Comprobación en el TGS**. El TGS descifra el TGT, extrae de él la clave de sesión 1 y con ella valida el autenticador.
6. **TGS-REP**. El TGS devuelve un **ticket de servicio**, cifrado con la clave del servicio NFS, y una nueva **clave de sesión 2** para que pepe y el servidor NFS se comuniquen.
7. **AP-REQ**. El cliente presenta al servidor NFS el ticket de servicio y un nuevo autenticador.
8. **Comprobación en el servidor**. El servidor NFS descifra el ticket con **su propia clave, que tiene guardada en el keytab**. Dentro encuentra el nombre `pepe@EMPRESA.LOCAL` y la clave de sesión 2, con la que valida el autenticador. **No necesita contactar con el KDC.**
9. **AP-REP**. El servidor responde demostrando a su vez que conoce la clave de sesión: el cliente sabe que habla con el servidor auténtico.

> **Importante:** Observa que en ningún momento **viaja la contraseña** de pepe, y que el servidor NFS **ya no se fía del UID que declara el cliente**: sabe que es pepe porque ha recibido un ticket que solo el KDC pudo fabricar y que solo pepe pudo obtener.

> **Nota:** Los pasos 1 a 3 solo se repiten cuando caduca el TGT (por defecto, a las 10 horas). Los pasos 4 a 6 se hacen una vez por cada servicio distinto. Todos los tickets obtenidos se pueden consultar con `klist`.

### 8.5. Kerberos aplicado a NFS

Cuando una exportación usa Kerberos, intervienen las siguientes piezas:

```mermaid
flowchart LR
    subgraph SRV["servidor.empresa.local"]
        KDC["KDC<br>krb5-kdc / krb5-admin-server<br>Base de datos de principales"]
        NFSD["nfsd<br>exportación sec=krb5p"]
        SVC["gssproxy<br>(antes rpc.svcgssd)"]
        KT1[("/etc/krb5.keytab<br>nfs/servidor.empresa.local")]
        NFSD --- SVC
        SVC --- KT1
    end
    subgraph CLI["cliente.empresa.local"]
        USR["pepe<br>caché /tmp/krb5cc_UID"]
        GSSD["rpc.gssd"]
        NFSC["Cliente NFS (kernel)"]
        KT2[("/etc/krb5.keytab<br>host/cliente.empresa.local")]
        USR --- GSSD
        GSSD --- NFSC
        GSSD --- KT2
    end
    USR -- "kinit: obtiene el TGT" --> KDC
    GSSD -- "pide el ticket de servicio nfs/" --> KDC
    NFSC -- "RPC con el ticket de pepe<br>(TCP 2049)" --> NFSD
```

- En el **cliente**, cuando un usuario accede al montaje, el kernel pide a **`rpc.gssd`** las credenciales de ese usuario. `rpc.gssd` busca su TGT en la caché (`/tmp/krb5cc_UID`) y con él obtiene un ticket de servicio para `nfs/servidor.empresa.local`. Si el usuario no tiene ticket, se le deniega el acceso.
- El **propio equipo cliente** también necesita una identidad Kerberos (`host/cliente.empresa.local`, guardada en su keytab) para las operaciones que hace root, como el montaje al arrancar desde `/etc/fstab`.
- En el **servidor**, `gssproxy` (en sistemas antiguos, `rpc.svcgssd`) descifra los tickets con la clave guardada en el keytab (`nfs/servidor.empresa.local`) y traduce el principal `pepe@EMPRESA.LOCAL` al usuario local `pepe` del servidor, **con su UID y sus grupos del servidor**.

NFS admite tres niveles de seguridad con Kerberos, que se indican con la opción `sec=` tanto en la exportación como en el montaje:

| Valor | Autenticación | Integridad | Cifrado | Descripción |
|---|---|---|---|---|
| `sys` | No (el cliente declara su UID) | No | No | Valor por defecto. Visto en el [apartado 7.1](#71-auth_sys-el-servidor-se-fía-del-cliente). |
| `krb5` | **Sí** | No | No | El usuario se autentica con Kerberos; los datos viajan en claro. |
| `krb5i` | **Sí** | **Sí** | No | Además, cada mensaje lleva una firma que impide modificarlo por el camino (*integrity*). |
| `krb5p` | **Sí** | **Sí** | **Sí** | Además, todo el tráfico va cifrado (*privacy*). Nadie que capture el tráfico puede leer los ficheros. |

> **Recuerda:** Cuanto más alto el nivel, más protección y algo más de consumo de CPU. En una red actual, `krb5p` es perfectamente asumible y es la opción más segura. Se pueden ofrecer varios a la vez en la exportación (`sec=krb5:krb5i:krb5p`) y que cada cliente elija, pero es preferible **exigir** uno concreto para evitar que un atacante fuerce el más débil.

### 8.6. Requisitos de Kerberos

Kerberos es muy estricto. Antes de configurarlo hay que asegurar tres cosas:

| Requisito | Motivo | Cómo comprobarlo |
|---|---|---|
| **Nombres de equipo completos (FQDN) y resolubles** | Los principales de servicio incluyen el nombre del equipo (`nfs/servidor.empresa.local`). El cliente construye ese nombre a partir del servidor al que se conecta, así que todos los equipos deben resolver los nombres igual, en ambos sentidos (nombre → IP → nombre). | `hostname -f`, `getent hosts servidor.empresa.local` |
| **Relojes sincronizados** | Los autenticadores llevan una marca de tiempo. Si los relojes difieren más de **5 minutos**, el KDC y el servidor rechazan la autenticación (protección contra la reutilización de tickets capturados). | `timedatectl` |
| **Keytabs protegidos** | Un keytab permite autenticarse como el servicio o el equipo sin contraseña. Si se roba, se puede suplantar al servidor. | `ls -l /etc/krb5.keytab` debe mostrar `-rw------- root root` |

> **Advertencia:** El error más frecuente al montar Kerberos en Debian y Ubuntu es la línea `127.0.1.1 nombre-del-equipo` que el instalador añade a `/etc/hosts`. Con ella, el nombre del equipo resuelve a una dirección de *loopback* en lugar de a su IP real y los principales no coinciden. En la práctica esa línea se sustituye por la IP real del equipo.

---

## 9. Práctica: servidor de ficheros NFS paso a paso

En esta práctica se montará un servidor de ficheros NFS para una pequeña organización con alumnos y profesores. Se empezará por la configuración más sencilla y se irá mejorando a medida que aparezcan los problemas estudiados en la teoría, hasta llegar a la solución óptima: **NFSv4 con Kerberos y montaje permanente con `/etc/fstab`**.

### 9.1. Escenario

| Equipo | Sistema | Nombre completo (FQDN) | IP | Función |
|---|---|---|---|---|
| Servidor | Ubuntu Server 26.04 LTS | `servidor.empresa.local` | `192.168.100.10` | Servidor NFS y, en la fase 2, KDC de Kerberos |
| Cliente | Debian 13 | `cliente.empresa.local` | `192.168.100.20` | Cliente NFS |

| Elemento | Valor |
|---|---|
| Red | NAT `192.168.100.0/24` |
| Dominio DNS | `empresa.local` |
| Reino Kerberos | `EMPRESA.LOCAL` |
| Carpeta compartida | `/srv/nfs/documentos` |
| Subcarpetas | `alumnos` y `profesores` |
| Grupos | `alumnos` y `profesores` |
| Usuarios | `pepe` y `ana` (grupo `alumnos`), `martin` (grupo `profesores`) |
| Punto de montaje en el cliente | `/mnt/documentos` |

```mermaid
flowchart LR
    subgraph RED["Red NAT 192.168.100.0/24 — dominio empresa.local"]
        subgraph S["servidor.empresa.local — 192.168.100.10<br>Ubuntu Server 26.04"]
            D["/srv/nfs/documentos"] --> A["alumnos<br>root:alumnos 2770"]
            D --> P["profesores<br>root:profesores 2770"]
            K["KDC Kerberos<br>EMPRESA.LOCAL (fase 2)"]
        end
        subgraph C["cliente.empresa.local — 192.168.100.20<br>Debian 13"]
            M["/mnt/documentos"]
        end
    end
    M -- "NFSv4, TCP 2049" --> D
```

El objetivo de permisos es el siguiente:

| Carpeta | `pepe` | `ana` | `martin` |
|---|---|---|---|
| `alumnos` | Lectura y escritura | Lectura y escritura | Sin acceso |
| `profesores` | Sin acceso | Sin acceso | Lectura y escritura |

> **Nota:** Se parte de dos máquinas recién instaladas en las que ya existe el usuario administrador `usuario` (UID 1000) y la red está configurada con las IP estáticas de la tabla. La práctica es independiente: no requiere ningún otro servicio de red.

> **Importante:** Esta práctica se hace en **máquinas virtuales propias** (nuevas o clones), y no en las del escenario de LDAP aunque usen las mismas direcciones IP: cambia los nombres de los equipos, crea usuarios locales e instala un KDC con otro reino. Si se va a reutilizar una máquina, conviene crear antes una instantánea para poder volver a su estado anterior. Las dos redes no deben estar activas a la vez en la misma red NAT de VirtualBox, porque las IP coincidirían.

### 9.2. Preparación de los equipos

**SERVIDOR**

1. Se asigna el nombre del equipo:

```bash
usuario@servidor:~$ sudo hostnamectl set-hostname servidor
```

2. Se edita `/etc/hosts` para que ambos equipos se resuelvan por su nombre completo. La línea `127.0.1.1` que añade el instalador **se elimina** y se sustituye por la IP real (ver la advertencia del [apartado 8.6](#86-requisitos-de-kerberos)):

```bash
usuario@servidor:~$ sudo nano /etc/hosts
usuario@servidor:~$ cat /etc/hosts
127.0.0.1       localhost
192.168.100.10  servidor.empresa.local  servidor
192.168.100.20  cliente.empresa.local   cliente

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

> **Importante:** En cada línea, el **nombre completo debe ir antes que el nombre corto**. El primer nombre de la línea es el que el sistema considera el nombre «oficial» del equipo y es el que usará Kerberos.

3. Se comprueba el nombre completo y la sincronización del reloj:

```bash
usuario@servidor:~$ hostname -f
servidor.empresa.local
usuario@servidor:~$ timedatectl
               Local time: lun 2026-12-07 10:02:15 CET
           Universal time: lun 2026-12-07 09:02:15 UTC
                 RTC time: lun 2026-12-07 09:02:15
                Time zone: Europe/Madrid (CET, +0100)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

**CLIENTE**

Se repiten los mismos pasos en el cliente:

```bash
usuario@cliente:~$ sudo hostnamectl set-hostname cliente
usuario@cliente:~$ sudo nano /etc/hosts
usuario@cliente:~$ cat /etc/hosts
127.0.0.1       localhost
192.168.100.20  cliente.empresa.local   cliente
192.168.100.10  servidor.empresa.local  servidor

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
usuario@cliente:~$ hostname -f
cliente.empresa.local

usuario@cliente:~$ ping -c 2 servidor.empresa.local
PING servidor.empresa.local (192.168.100.10) 56(84) bytes of data.
64 bytes from servidor.empresa.local (192.168.100.10): icmp_seq=1 ttl=64 time=0.412 ms
64 bytes from servidor.empresa.local (192.168.100.10): icmp_seq=2 ttl=64 time=0.388 ms
```

> **Nota:** Ambos relojes deben mostrar `System clock synchronized: yes` en `timedatectl`. Si alguno no está sincronizado, hay que revisar el acceso a Internet de la máquina o configurar un servidor NTP común antes de llegar a la fase de Kerberos.

### 9.3. Fase 1: instalación del servidor NFS

**SERVIDOR**

1. Se instala el servidor NFS:

```bash
usuario@servidor:~$ sudo apt install -y nfs-kernel-server
Instalando:
  nfs-kernel-server

Instalando dependencias:
  keyutils  libnfsidmap1  nfs-common  rpcbind
```

2. Se comprueba que el servicio está activo:

```bash
usuario@servidor:~$ systemctl status nfs-server
● nfs-server.service - NFS server and services
     Loaded: loaded (/usr/lib/systemd/system/nfs-server.service; enabled; preset: enabled)
     Active: active (exited) since Mon 2026-12-07 10:05:41 CET; 12s ago
```

3. Se comprueban los servicios RPC registrados. Ubuntu deja activos por defecto NFSv3 y NFSv4, por eso aparecen también `mountd` y `nlockmgr` (`lockd`) con puertos dinámicos:

```bash
usuario@servidor:~$ rpcinfo -p
   program vers proto   port  service
    100000    4   tcp    111  portmapper
    100000    3   tcp    111  portmapper
    100000    2   tcp    111  portmapper
    100000    4   udp    111  portmapper
    100000    3   udp    111  portmapper
    100000    2   udp    111  portmapper
    100005    1   udp  47643  mountd
    100005    1   tcp  45033  mountd
    100005    2   udp  40191  mountd
    100005    2   tcp  45811  mountd
    100005    3   udp  56243  mountd
    100005    3   tcp  39661  mountd
    100003    3   tcp   2049  nfs
    100003    4   tcp   2049  nfs
    100227    3   tcp   2049  nfs_acl
    100021    1   udp  41569  nlockmgr
    100021    3   udp  41569  nlockmgr
    100021    4   udp  41569  nlockmgr
    100021    1   tcp  35227  nlockmgr
    100021    3   tcp  35227  nlockmgr
    100021    4   tcp  35227  nlockmgr
```

> **Nota:** Los números de puerto de `mountd` y `nlockmgr` serán distintos en cada equipo y en cada arranque: son los **puertos dinámicos** de NFSv3 explicados en el [apartado 2.2](#22-establecimiento-de-la-conexión-en-nfsv3). `nfs` siempre está en el 2049.

### 9.4. Fase 1: grupos, usuarios y carpetas

**SERVIDOR**

1. Se crean los grupos y los usuarios en el orden indicado. El orden importa, porque determina qué UID y GID recibe cada uno:

```bash
usuario@servidor:~$ sudo groupadd alumnos
usuario@servidor:~$ sudo groupadd profesores
usuario@servidor:~$ sudo useradd -m -s /bin/bash -g alumnos pepe
usuario@servidor:~$ sudo useradd -m -s /bin/bash -g alumnos ana
usuario@servidor:~$ sudo useradd -m -s /bin/bash -g profesores martin
```

| Parámetro | Significado |
|---|---|
| `-m` | Crea el directorio personal (`/home/pepe`) y copia en él la plantilla de `/etc/skel` (`.bashrc`, `.profile`…). En Debian y Ubuntu, `useradd` **no** lo crea si no se indica |
| `-s /bin/bash` | Shell del usuario. Sin él se asigna `/bin/sh`, más limitada |
| `-g alumnos` | Grupo principal. Sin él se crearía un grupo propio con el nombre del usuario |

> **Nota:** El parámetro contrario a `-m` es `-M` (mayúscula): no crear el directorio personal. Se usará en el [apartado 9.10](#910-problema-3-cualquiera-puede-hacerse-pasar-por-otro) para un usuario que solo existe para suplantar un UID.

2. Se comprueban los identificadores asignados:

```bash
usuario@servidor:~$ id pepe; id ana; id martin
uid=1001(pepe) gid=1001(alumnos) grupos=1001(alumnos)
uid=1002(ana) gid=1001(alumnos) grupos=1001(alumnos)
uid=1003(martin) gid=1002(profesores) grupos=1002(profesores)
```

> **Recuerda:** Si no se indica el número con `-u` o `-g`, Linux asigna a cada usuario o grupo nuevo **el siguiente número libre** a partir del valor `UID_MIN` / `GID_MIN` de `/etc/login.defs` (1000). Como el instalador ya creó a `usuario` con el 1000, el primer grupo recibe el 1001, el segundo el 1002, y lo mismo con los usuarios. **El número depende solo del orden de creación**, no del nombre.

> **Nota:** En el servidor no hace falta asignar contraseña a los usuarios: nadie va a iniciar sesión en él con esas cuentas. Solo se necesitan para que los ficheros tengan propietario y para que el servidor sepa a qué grupos pertenece cada uno.

3. Se crea la estructura de carpetas:

```bash
usuario@servidor:~$ sudo mkdir -p /srv/nfs/documentos/{alumnos,profesores}
```

4. Se asigna cada carpeta a su grupo con permisos `2770`:

```bash
usuario@servidor:~$ sudo chown root:alumnos /srv/nfs/documentos/alumnos
usuario@servidor:~$ sudo chown root:profesores /srv/nfs/documentos/profesores
usuario@servidor:~$ sudo chmod 2770 /srv/nfs/documentos/alumnos /srv/nfs/documentos/profesores
usuario@servidor:~$ ls -l /srv/nfs/documentos
total 8
drwxrws--- 2 root alumnos    4096 dic  7 10:10 alumnos
drwxrws--- 2 root profesores 4096 dic  7 10:10 profesores
```

| Permiso | Significado |
|---|---|
| `2` (SGID en un directorio) | Todo lo que se cree dentro hereda el grupo de la carpeta (`alumnos` o `profesores`), y no el grupo principal de quien lo crea. |
| `7` (propietario `root`) | Control total para root. |
| `7` (grupo) | Los miembros del grupo pueden entrar, listar, crear y borrar. |
| `0` (otros) | Nadie más puede ni siquiera entrar en la carpeta. |

5. Se crean dos ficheros de prueba, uno en cada carpeta, actuando como sus propietarios:

```bash
usuario@servidor:~$ sudo -u pepe sh -c 'echo "Apuntes de redes de pepe" > /srv/nfs/documentos/alumnos/apuntes_pepe.txt'

usuario@servidor:~$ sudo -u martin sh -c 'echo "Examen de redes: soluciones" > /srv/nfs/documentos/profesores/examen.txt'

usuario@servidor:~$ sudo ls -l /srv/nfs/documentos/*
/srv/nfs/documentos/alumnos:
total 4
-rw-r--r-- 1 pepe alumnos 25 dic  7 10:12 apuntes_pepe.txt

/srv/nfs/documentos/profesores:
total 4
-rw-r--r-- 1 martin profesores 28 dic  7 10:12 examen.txt

usuario@servidor:~$ sudo ls -ln /srv/nfs/documentos/*
/srv/nfs/documentos/alumnos:
total 4
-rw-r--r-- 1 1001 1001 25 dic  7 10:12 apuntes_pepe.txt

/srv/nfs/documentos/profesores:
total 4
-rw-r--r-- 1 1003 1002 28 dic  7 10:12 examen.txt
```

> **Recuerda:** `ls -ln` muestra los propietarios **como números**, que es lo que realmente se guarda en el disco: `apuntes_pepe.txt` pertenece al UID 1001 y al GID 1001; `examen.txt`, al UID 1003 y al GID 1002. Conviene tener estos números presentes para entender lo que ocurrirá en el cliente.

### 9.5. Fase 1: primera exportación

**SERVIDOR**

1. Se añade al final de `/etc/exports` la exportación de la carpeta para toda la red:

```bash
usuario@servidor:~$ sudo nano /etc/exports
```

```bash
# Documentos de la empresa
/srv/nfs/documentos   192.168.100.0/24(rw,sync,no_subtree_check)
```

La línea dice **qué** se comparte, **con quién** y **cómo**. La primera línea, que empieza por `#`, es un comentario:

| Parte | Significado |
|---|---|
| `/srv/nfs/documentos` | **Qué**: el directorio del servidor que se comparte, con todo su contenido. Es la ruta que indicará el cliente al montar |
| `192.168.100.0/24` | **Con quién**: cualquier equipo de la red `192.168.100.0/24` puede montarlo. Entre la red y el paréntesis **no puede haber espacios** |
| `rw` | Lectura y escritura. Sin ella se aplicaría `ro`, solo lectura |
| `sync` | El servidor no confirma una escritura al cliente hasta que está realmente en su disco. Si el servidor se apaga de golpe, no se pierde nada que el cliente crea guardado |
| `no_subtree_check` | No comprobar en cada petición que el fichero sigue dentro de la carpeta compartida. Es la opción recomendada (se explica en el [apartado 4.3](#43-opciones-de-exportación)) |

> **Importante:** `rw` es un permiso **del recurso compartido**, no de las personas. Los permisos de Linux de cada carpeta se siguen aplicando: aunque la exportación sea `rw`, pepe no podrá escribir en `profesores`, porque su grupo no tiene permiso en esa carpeta. Para escribir hacen falta las dos cosas.

2. Se aplica y se comprueba qué opciones están realmente activas:

```bash
usuario@servidor:~$ sudo exportfs -ra
usuario@servidor:~$ sudo exportfs -v
/srv/nfs/documentos
		192.168.100.0/24(sync,wdelay,hide,no_subtree_check,sec=sys,rw,secure,root_squash,no_all_squash)
```

Observa que, sin haberlas escrito, se aplican `sec=sys` (el servidor se fía del UID que declara el cliente) y `root_squash` (el root del cliente será `nobody`). Ambas serán protagonistas de los problemas que siguen.

| Opción por defecto | Qué hace |
|---|---|
| `sec=sys` | En cada petición, el cliente envía el UID, el GID y hasta 16 grupos secundarios del usuario, y el servidor **se los cree** sin pedir ninguna prueba. No hay contraseña, ni firma, ni cifrado ([apartado 7.1](#71-auth_sys-el-servidor-se-fía-del-cliente)) |
| `root_squash` | Las peticiones de root (UID 0) del cliente llegan al servidor como `nobody` ([apartado 4.4](#44-squashing-qué-identidad-recibe-cada-usuario)) |
| `wdelay` | Agrupa escrituras que llegan muy seguidas para hacer menos accesos a disco |
| `hide` | No muestra a los clientes otros discos montados dentro del directorio exportado |
| `secure` | Solo acepta conexiones desde puertos del cliente menores de 1024, que solo puede abrir root |
| `no_all_squash` | Los usuarios normales conservan su UID; solo se «aplasta» a root |

### 9.6. Fase 1: montaje en el cliente

**CLIENTE**

1. Se instala el cliente NFS:

```bash
usuario@cliente:~$ sudo apt install -y nfs-common
```

2. Se consulta qué exporta el servidor:

```bash
usuario@cliente:~$ showmount -e servidor.empresa.local
Export list for servidor.empresa.local:
/srv/nfs/documentos 192.168.100.0/24
```

3. Se crea el punto de montaje y se monta el recurso:

```bash
usuario@cliente:~$ sudo mkdir -p /mnt/documentos
usuario@cliente:~$ sudo mount -t nfs4 servidor.empresa.local:/srv/nfs/documentos /mnt/documentos
```

4. Se comprueba el montaje y lo que se ha negociado:

```bash
usuario@cliente:~$ nfsstat -m
/mnt/documentos from servidor.empresa.local:/srv/nfs/documentos
 Flags:	rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,clientaddr=192.168.100.20,local_lock=none,addr=192.168.100.10

usuario@cliente:~$ ls -l /mnt/documentos
total 8
drwxrws--- 2 root 1001 4096 dic  7 10:12 alumnos
drwxrws--- 2 root 1002 4096 dic  7 10:12 profesores
```

El recurso está montado con **NFSv4.2** y `sec=sys`. Como el cliente todavía no tiene los grupos `alumnos` ni `profesores`, `ls -l` muestra los GID como números.

### 9.7. Problema 1: root no es root en el recurso

**CLIENTE**

Se intenta crear un fichero y entrar en una de las carpetas como root:

```bash
usuario@cliente:~$ sudo touch /mnt/documentos/prueba.txt
touch: no se puede efectuar `touch' sobre '/mnt/documentos/prueba.txt': Permiso denegado
usuario@cliente:~$ sudo ls /mnt/documentos/profesores
ls: no se puede abrir el directorio '/mnt/documentos/profesores': Permiso denegado
```

**¿Qué ha pasado?** Por la opción `root_squash`, las peticiones de root del cliente llegan al servidor como `nobody` (UID 65534). `/srv/nfs/documentos` pertenece a `root` con permisos `755` y las subcarpetas tienen `0` para «otros», así que `nobody` no puede escribir en la primera ni entrar en las segundas.

**¿Es un problema?** No: es **el comportamiento correcto y deseable**. Si se exportara con `no_root_squash`, cualquiera que fuera root en un equipo de la red (por ejemplo, en su propio portátil) tendría control total sobre todos los ficheros del servidor. La solución es **no** usar root para trabajar con el recurso, sino los usuarios correspondientes. Por tanto, se mantiene `root_squash`.

### 9.8. Problema 2: los UID y GID no coinciden

Para que los usuarios trabajen en el cliente, hay que crear allí sus cuentas. Para simular lo que ocurre cuando cada máquina se administra por separado, se crean **en distinto orden** que en el servidor.

**CLIENTE**

1. Se crean los grupos y los usuarios, empezando por el profesor:

```bash
usuario@cliente:~$ sudo groupadd profesores
usuario@cliente:~$ sudo groupadd alumnos
usuario@cliente:~$ sudo useradd -m -s /bin/bash -g profesores martin
usuario@cliente:~$ sudo useradd -m -s /bin/bash -g alumnos ana
usuario@cliente:~$ sudo useradd -m -s /bin/bash -g alumnos pepe
usuario@cliente:~$ sudo passwd martin
usuario@cliente:~$ sudo passwd ana
usuario@cliente:~$ sudo passwd pepe
usuario@cliente:~$ id pepe; id ana; id martin
uid=1003(pepe) gid=1002(alumnos) grupos=1002(alumnos)
uid=1002(ana) gid=1002(alumnos) grupos=1002(alumnos)
uid=1001(martin) gid=1001(profesores) grupos=1001(profesores)
```

Comparando con el servidor:

| | Servidor | Cliente |
|---|---|---|
| `pepe` | UID 1001 | UID **1003** |
| `ana` | UID 1002 | UID 1002 |
| `martin` | UID 1003 | UID **1001** |
| `alumnos` | GID 1001 | GID **1002** |
| `profesores` | GID 1002 | GID **1001** |

> **Nota:** No es casualidad. Como se vio en el [apartado 9.4](#94-fase-1-grupos-usuarios-y-carpetas), cada máquina asigna los números por **orden de creación**: el primer usuario que se crea recibe el 1001, el segundo el 1002, etc. Al crearlos al revés, `martin` y `pepe` intercambian sus números, y `ana`, que va en medio en los dos casos, coincide por pura suerte. Es exactamente lo que ocurre en una red real cuando cada equipo se administra por separado.

2. Se observa la carpeta compartida desde el cliente:

```bash
usuario@cliente:~$ ls -l /mnt/documentos
total 8
drwxrws--- 2 root profesores 4096 dic  7 10:12 alumnos
drwxrws--- 2 root alumnos    4096 dic  7 10:12 profesores
```

¡Las carpetas aparecen con los grupos **cruzados**! El cliente recibe el GID 1001 y lo traduce con su propio `/etc/group`, donde el 1001 es `profesores`.

3. Se inicia sesión como `pepe` en el cliente y se intenta acceder a su carpeta y a la de los profesores:

```bash
usuario@cliente:~$ su - pepe
Contraseña:
pepe@cliente:~$ ls /mnt/documentos/alumnos
ls: no se puede abrir el directorio '/mnt/documentos/alumnos': Permiso denegado
pepe@cliente:~$ ls -l /mnt/documentos/profesores
total 4
-rw-r--r-- 1 pepe alumnos 28 dic  7 10:12 examen.txt
pepe@cliente:~$ cat /mnt/documentos/profesores/examen.txt
Examen de redes: soluciones
pepe@cliente:~$ exit
```

**¿Qué ha pasado?** Un alumno **no puede entrar en la carpeta de alumnos**, pero **puede leer el examen de los profesores**, que además el cliente le muestra como si fuera suyo. Al estar en `sec=sys`, el cliente envía la credencial de pepe como «UID 1003, GID 1002», y el servidor la interpreta con **sus** tablas:

```mermaid
flowchart LR
    subgraph C["Cliente"]
        P["pepe<br>UID 1003 / GID 1002"]
    end
    subgraph S["Servidor"]
        M["UID 1003 = martin<br>GID 1002 = profesores"]
        A["alumnos (root:1001, 2770)<br>Denegado"]
        PR["profesores (root:1002, 2770)<br>Permitido"]
        E["examen.txt (1003:1002)<br>Es el propietario"]
    end
    P -- "sec=sys: «soy 1003, grupo 1002»" --> M
    M --> A
    M --> PR
    PR --> E
```

Para el servidor, quien hace la petición **es martin**: no pertenece a `alumnos` (por eso no entra en esa carpeta) y es el **propietario** de `examen.txt` (por eso puede leerlo, e incluso modificarlo).

> **Nota:** Puede que configurar `Domain` en `/etc/idmapd.conf` parezca la solución. No lo es: como se explicó en el [apartado 7.2](#72-rpcidmapd-y-los-nombres-userdominio), con `sec=sys` la traducción por nombres está desactivada y, aunque no lo estuviera, el servidor seguiría decidiendo los permisos con el UID numérico que declara el cliente.

### 9.9. Solución parcial: igualar los UID y GID

La primera solución que se le ocurre a cualquier administrador es hacer que los números coincidan en todas las máquinas. Como en el cliente los identificadores están cruzados, lo más limpio es borrar las cuentas y crearlas de nuevo **indicando explícitamente** el UID y el GID del servidor.

**CLIENTE**

1. Se eliminan los usuarios y grupos creados:

```bash
usuario@cliente:~$ sudo userdel -r pepe
usuario@cliente:~$ sudo userdel -r ana
usuario@cliente:~$ sudo userdel -r martin
usuario@cliente:~$ sudo groupdel alumnos
usuario@cliente:~$ sudo groupdel profesores
```

2. Se crean de nuevo con los mismos identificadores que en el servidor:

```bash
usuario@cliente:~$ sudo groupadd -g 1001 alumnos
usuario@cliente:~$ sudo groupadd -g 1002 profesores
usuario@cliente:~$ sudo useradd -m -s /bin/bash -u 1001 -g alumnos pepe
usuario@cliente:~$ sudo useradd -m -s /bin/bash -u 1002 -g alumnos ana
usuario@cliente:~$ sudo useradd -m -s /bin/bash -u 1003 -g profesores martin
usuario@cliente:~$ sudo passwd pepe
usuario@cliente:~$ sudo passwd ana
usuario@cliente:~$ sudo passwd martin
usuario@cliente:~$ id pepe; id ana; id martin
uid=1001(pepe) gid=1001(alumnos) grupos=1001(alumnos)
uid=1002(ana) gid=1001(alumnos) grupos=1001(alumnos)
uid=1003(martin) gid=1002(profesores) grupos=1002(profesores)
```

3. Se repite la prueba:

```bash
usuario@cliente:~$ ls -l /mnt/documentos
total 8
drwxrws--- 2 root alumnos    4096 dic  7 10:12 alumnos
drwxrws--- 2 root profesores 4096 dic  7 10:12 profesores
usuario@cliente:~$ su - pepe
Contraseña:
pepe@cliente:~$ ls -l /mnt/documentos/alumnos
total 4
-rw-r--r-- 1 pepe alumnos 25 dic  7 10:12 apuntes_pepe.txt
pepe@cliente:~$ echo "Tema 2: NFS" >> /mnt/documentos/alumnos/apuntes_pepe.txt
pepe@cliente:~$ cat /mnt/documentos/alumnos/apuntes_pepe.txt
Apuntes de redes de pepe
Tema 2: NFS
pepe@cliente:~$ ls /mnt/documentos/profesores
ls: no se puede abrir el directorio '/mnt/documentos/profesores': Permiso denegado
pepe@cliente:~$ exit
```

Ahora todo parece funcionar: cada usuario accede a su carpeta y no a la de los demás.

**Limitaciones de esta solución:**

- Hay que mantener los mismos UID y GID **a mano en todos los equipos**. Con 30 equipos y 500 usuarios es inviable y cualquier error vuelve a cruzar los permisos.
- Un directorio centralizado (LDAP o Active Directory) resolvería este punto, porque todas las máquinas consultarían la misma lista de usuarios.
- Pero queda un problema más grave que **ni igualar los números ni un directorio centralizado resuelven**, como se ve a continuación.

### 9.10. Problema 3: cualquiera puede hacerse pasar por otro

Con `sec=sys` el servidor no comprueba **quién** hay detrás de cada número. Para demostrarlo, se simula lo que podría hacer cualquier persona que sea administradora de un equipo de la red: crear un usuario cualquiera con el UID de `martin`.

**CLIENTE**

```bash
usuario@cliente:~$ sudo useradd -M -o -u 1003 intruso
usuario@cliente:~$ sudo -u intruso cat /mnt/documentos/profesores/examen.txt
cat: /mnt/documentos/profesores/examen.txt: Permiso denegado
usuario@cliente:~$ sudo -u intruso -g profesores cat /mnt/documentos/profesores/examen.txt
Examen de redes: soluciones
```

| Opción | Significado |
|---|---|
| `-M` | No crea directorio personal |
| `-o` | Permite un UID repetido (el 1003 ya es de `martin`) |
| `-u 1003` | UID que se quiere suplantar |
| `sudo -u intruso -g profesores` | Ejecuta el comando como `intruso` y con el grupo `profesores` |

El primer intento falla porque, aunque el UID es el de martin, `intruso` tiene como grupo `intruso` y el servidor no le deja **atravesar** la carpeta `profesores` (permisos `---` para otros). Con el grupo adecuado, el servidor ve «UID 1003, GID 1002», es decir, a martin, y entrega el examen. El nombre `intruso` no le importa: **solo ve números**.

Se elimina el usuario de prueba:

```bash
usuario@cliente:~$ sudo userdel intruso
```

> **Importante:** Esta es la debilidad de fondo de `sec=sys`: **el servidor se fía del cliente**. La restricción por IP de `/etc/exports` no ayuda, porque el ataque se hace desde un equipo autorizado, ni tampoco `root_squash`, porque el atacante no usa el UID 0. La única solución es que el servidor exija una **prueba de identidad** que no se pueda falsificar desde el cliente: **Kerberos**.

### 9.11. Fase 2: instalación del KDC en el servidor

En esta fase el servidor actuará también como **KDC** del reino `EMPRESA.LOCAL`. En una red real el KDC suele ser una máquina independiente, pero para la práctica basta con una.

**SERVIDOR**

1. Se instalan el KDC, el servidor de administración de Kerberos y las herramientas de usuario (`kinit`, `klist`):

```bash
usuario@servidor:~$ sudo apt install -y krb5-kdc krb5-admin-server krb5-user
```

Durante la instalación, el asistente de configuración hace tres preguntas:

| Pregunta | Respuesta |
|---|---|
| *Default Kerberos version 5 realm* | `EMPRESA.LOCAL` |
| *Kerberos servers for your realm* | `servidor.empresa.local` |
| *Administrative server for your Kerberos realm* | `servidor.empresa.local` |

> **Nota:** Es normal que al terminar la instalación aparezca un aviso de que `krb5-kdc` no ha podido arrancar: todavía no existe la base de datos del reino. Se crea en el paso 3.

2. Se revisa `/etc/krb5.conf`, el fichero de configuración del cliente Kerberos. El que genera el asistente contiene muchos reinos de ejemplo que no se necesitan, así que **se sustituye entero** por esta versión mínima. Primero se guarda una copia del original:

```bash
usuario@servidor:~$ sudo cp -pv /etc/krb5.conf /etc/krb5.conf.orig
```

Y se escribe el fichero nuevo de una vez con `tee`, que reemplaza todo su contenido por el texto que hay entre `<<'EOF'` y `EOF`:

```bash
usuario@servidor:~$ sudo tee /etc/krb5.conf > /dev/null <<'EOF'
[libdefaults]
    default_realm = EMPRESA.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false

[realms]
    EMPRESA.LOCAL = {
        kdc = servidor.empresa.local
        admin_server = servidor.empresa.local
    }

[domain_realm]
    .empresa.local = EMPRESA.LOCAL
    empresa.local = EMPRESA.LOCAL
EOF
usuario@servidor:~$ cat /etc/krb5.conf
```

> **Advertencia:** No basta con **añadir** este bloque al final del fichero original con `nano`. El original ya tiene sus propias secciones `[libdefaults]` y `[realms]`, y al quedar dos de cada, Kerberos puede quedarse con los valores antiguos. `cat /etc/krb5.conf` debe mostrar **solo** las líneas de arriba.

| Sección | Función |
|---|---|
| `[libdefaults]` | Reino por defecto. Se desactiva la búsqueda del KDC por DNS porque en la práctica no hay servidor DNS. |
| `[realms]` | Dónde está el KDC y el servidor de administración de cada reino. |
| `[domain_realm]` | A qué reino pertenece cada dominio DNS. Así se sabe que `servidor.empresa.local` es del reino `EMPRESA.LOCAL`. |

3. Se crea la base de datos del reino con `krb5_newrealm`. Pedirá la **contraseña maestra** de la base de datos, con la que se cifra todo su contenido:

```bash
usuario@servidor:~$ sudo krb5_newrealm
This script should be run on the master KDC/admin server to initialize
a Kerberos realm.  It will ask you to type in a master key password.
This password will be used to generate a key that is stored in
/etc/krb5kdc/stash.  You should try to remember this password, but it
is much more important that it be a strong password than that it be
remembered.  However, if you lose the password and /etc/krb5kdc/stash,
you cannot decrypt your Kerberos database.
Loading random data
Initializing database '/var/lib/krb5kdc/principal' for realm 'EMPRESA.LOCAL',
master key name 'K/M@EMPRESA.LOCAL'
You will be prompted for the database Master Password.
It is important that you NOT FORGET this password.
Enter KDC database master key:
Re-enter KDC database master key to verify:
```

4. Se arrancan (o reinician) el KDC (`krb5kdc`, puerto 88) y el servidor de administración (`kadmind`, puerto 749), para que lean la base de datos recién creada y el `krb5.conf` nuevo, y se comprueba que están en marcha y escuchando:

```bash
usuario@servidor:~$ sudo systemctl restart krb5-kdc krb5-admin-server
usuario@servidor:~$ systemctl is-active krb5-kdc krb5-admin-server
active
active
usuario@servidor:~$ sudo ss -tulnp | grep -E ':(88|749)\s'
udp   UNCONN 0      0            0.0.0.0:88         0.0.0.0:*    users:(("krb5kdc",pid=2210,fd=13))
tcp   LISTEN 0      5            0.0.0.0:88         0.0.0.0:*    users:(("krb5kdc",pid=2210,fd=15))
tcp   LISTEN 0      5            0.0.0.0:749        0.0.0.0:*    users:(("kadmind",pid=2214,fd=11))
```

> **Advertencia:** La contraseña maestra **no** es la contraseña de ningún usuario. Si se pierde junto con el fichero `/etc/krb5kdc/stash`, la base de datos de Kerberos queda inservible y habría que crear el reino de nuevo.

> **Nota:** En un entorno real, la base de datos del KDC se respalda junto con el fichero `stash` y se guardan **en otro equipo**. La copia de la base de datos se hace con `sudo kdb5_util dump /root/kdc.dump` y se restaura con `sudo kdb5_util load /root/kdc.dump`. El volcado sigue cifrado con la clave maestra, así que sin el `stash` (o la contraseña maestra) no sirve de nada. Reinstalar el paquete con `dpkg-reconfigure` **no** recupera nada: solo vuelve a preguntar el reino y los servidores, no reconstruye claves perdidas.

### 9.12. Fase 2: principales y keytab del servidor

**SERVIDOR**

1. Se crean los principales con `kadmin.local`, la consola de administración local del KDC (solo funciona en el propio KDC y como root):

```bash
usuario@servidor:~$ sudo kadmin.local
Authenticating as principal root/admin@EMPRESA.LOCAL with password.
kadmin.local:  addprinc admin/admin
No policy specified for admin/admin@EMPRESA.LOCAL; defaulting to no policy
Enter password for principal "admin/admin@EMPRESA.LOCAL":
Re-enter password for principal "admin/admin@EMPRESA.LOCAL":
Principal "admin/admin@EMPRESA.LOCAL" created.
kadmin.local:  addprinc pepe
No policy specified for pepe@EMPRESA.LOCAL; defaulting to no policy
Enter password for principal "pepe@EMPRESA.LOCAL":
Re-enter password for principal "pepe@EMPRESA.LOCAL":
Principal "pepe@EMPRESA.LOCAL" created.
kadmin.local:  addprinc ana
...
Principal "ana@EMPRESA.LOCAL" created.
kadmin.local:  addprinc martin
...
Principal "martin@EMPRESA.LOCAL" created.
kadmin.local:  addprinc -randkey nfs/servidor.empresa.local
No policy specified for nfs/servidor.empresa.local@EMPRESA.LOCAL; defaulting to no policy
Principal "nfs/servidor.empresa.local@EMPRESA.LOCAL" created.
kadmin.local:  addprinc -randkey host/cliente.empresa.local
No policy specified for host/cliente.empresa.local@EMPRESA.LOCAL; defaulting to no policy
Principal "host/cliente.empresa.local@EMPRESA.LOCAL" created.
```

| Principal | Tipo | Para qué sirve |
|---|---|---|
| `admin/admin` | Administrador | Administrar el reino **desde otros equipos** con `kadmin` (se usará desde el cliente). |
| `pepe`, `ana`, `martin` | Usuarios | Cada usuario se autentica con su contraseña de Kerberos. |
| `nfs/servidor.empresa.local` | Servicio | Identidad del servicio NFS del servidor. Los tickets de servicio se cifran con su clave. |
| `host/cliente.empresa.local` | Equipo | Identidad del equipo cliente, para las operaciones que hace root (el montaje al arrancar). |

> **Nota:** La opción `-randkey` genera una clave aleatoria en lugar de pedir una contraseña. Es lo adecuado para servicios y equipos: nadie va a escribir su contraseña, sino que su clave se guarda en un keytab.

2. Sin salir de `kadmin.local`, se guarda la clave del servicio NFS en el keytab del servidor y se listan los principales:

```bash
kadmin.local:  ktadd nfs/servidor.empresa.local
Entry for principal nfs/servidor.empresa.local with kvno 2, encryption type aes256-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
Entry for principal nfs/servidor.empresa.local with kvno 2, encryption type aes128-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
kadmin.local:  listprincs
K/M@EMPRESA.LOCAL
admin/admin@EMPRESA.LOCAL
ana@EMPRESA.LOCAL
host/cliente.empresa.local@EMPRESA.LOCAL
kadmin/admin@EMPRESA.LOCAL
kadmin/changepw@EMPRESA.LOCAL
krbtgt/EMPRESA.LOCAL@EMPRESA.LOCAL
martin@EMPRESA.LOCAL
nfs/servidor.empresa.local@EMPRESA.LOCAL
pepe@EMPRESA.LOCAL
kadmin.local:  quit
```

Además de los creados, aparecen los principales internos del reino. El más importante es `krbtgt/EMPRESA.LOCAL`: su clave es la que usa el KDC para cifrar los TGT.

3. Se comprueba el keytab y sus permisos:

```bash
usuario@servidor:~$ sudo klist -k
Keytab name: FILE:/etc/krb5.keytab
KVNO Principal
---- --------------------------------------------------------------------------
   2 nfs/servidor.empresa.local@EMPRESA.LOCAL
   2 nfs/servidor.empresa.local@EMPRESA.LOCAL
usuario@servidor:~$ ls -l /etc/krb5.keytab
-rw------- 1 root root 196 dic  7 10:40 /etc/krb5.keytab
```

Aparecen dos entradas porque se guarda la clave con dos algoritmos de cifrado distintos. **KVNO** (*Key Version Number*) es la versión de la clave: aumenta cada vez que se regenera.

4. Se autoriza al principal `admin/admin` a administrar el reino de forma remota. Se edita `/etc/krb5kdc/kadm5.acl` y se deja esta línea:

```bash
usuario@servidor:~$ sudo nano /etc/krb5kdc/kadm5.acl
```

```bash
*/admin@EMPRESA.LOCAL    *
```

La línea significa: «cualquier principal con instancia `admin` tiene todos los permisos (`*`)». Se reinicia el servidor de administración:

```bash
usuario@servidor:~$ sudo systemctl restart krb5-admin-server
```

5. Se prueba que un usuario puede obtener un ticket:

```bash
usuario@servidor:~$ kinit pepe
Password for pepe@EMPRESA.LOCAL:
usuario@servidor:~$ klist
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: pepe@EMPRESA.LOCAL

Valid starting       Expires              Service principal
07/12/26 10:45:02  07/12/26 20:45:02  krbtgt/EMPRESA.LOCAL@EMPRESA.LOCAL
	renew until 08/12/26 10:44:58
usuario@servidor:~$ kdestroy
```

El KDC funciona: `pepe` ha obtenido su **TGT** (`krbtgt/EMPRESA.LOCAL`), válido durante 10 horas. `kdestroy` borra la caché de tickets.

> **Nota:** El ticket se guarda en la caché del usuario del sistema que ejecuta `kinit` (`usuario`, UID 1000, de ahí `krb5cc_1000`), aunque el principal sea `pepe`. La identidad de Kerberos es independiente de la cuenta local.

**Si `kinit` se queda esperando y termina con `Cannot contact any KDC for realm 'EMPRESA.LOCAL'`**

La traza de Kerberos muestra a qué dirección envía `kinit` la petición y si recibe respuesta:

```bash
usuario@servidor:~$ KRB5_TRACE=/dev/stdout kinit pepe
...
[2731] 1765281432.118: Sending initial UDP request to dgram 192.168.100.10:88
[2731] 1765281433.120: Initiating TCP connection to stream 192.168.100.10:88
[2731] 1765281434.122: Sending retry UDP request to dgram 192.168.100.10:88
...
kinit: Cannot contact any KDC for realm 'EMPRESA.LOCAL' while getting initial credentials
```

Si después de `Sending initial UDP request` nunca aparece `Received answer`, la petición no llega al KDC. Se comprueba en otra sesión con `sudo journalctl -u krb5-kdc -f`: si no aparece ninguna línea `AS_REQ` al lanzar `kinit`, el KDC no ha recibido nada. Las causas habituales, por orden:

| Comprobación | Orden | Qué debe salir |
|---|---|---|
| `krb5.conf` correcto y sin secciones duplicadas | `cat /etc/krb5.conf` | Solo las líneas del paso 2 del [apartado 9.11](#911-fase-2-instalación-del-kdc-en-el-servidor) |
| El nombre del KDC apunta a la IP correcta | `getent hosts servidor.empresa.local` | `192.168.100.10` |
| El servidor **tiene de verdad** esa IP | `ip -c a` | `inet 192.168.100.10/24` en la interfaz de red. Si sale otra (por ejemplo una `dynamic` del DHCP), falta configurar la IP fija con Netplan |
| No hay otra máquina con la misma IP | Apagar las demás máquinas virtuales de la red | Sobre todo las del escenario LDAP, que usan las mismas IP (ver el [apartado 9.1](#91-escenario)) |
| Ningún cortafuegos bloquea el puerto 88 | `sudo ufw status` | `inactive`, o bien abrir el puerto con `sudo ufw allow 88` |

> **Nota:** En la traza puede aparecer `Error loading plugin module pkinit`. No es un problema: PKINIT es una extensión para autenticarse con certificados que no se usa en esta práctica, y el aviso sale siempre que no está instalado el paquete `krb5-pkinit`.

### 9.13. Fase 2: exportación con sec=krb5p

**SERVIDOR**

1. Se fija el dominio de traducción de identidades en `/etc/idmapd.conf`. En la sección `[General]` se descomenta o añade la línea `Domain`:

```bash
usuario@servidor:~$ sudo nano /etc/idmapd.conf
```

```ini
[General]
Domain = empresa.local
```

2. Se modifica la exportación en `/etc/exports` para exigir Kerberos con cifrado. La línea de la fase 1 **se cambia**, no se añade otra debajo: para cada directorio debe quedar una sola línea:

```bash
usuario@servidor:~$ sudo nano /etc/exports
```

```bash
# Documentos de la empresa
/srv/nfs/documentos   192.168.100.0/24(rw,sync,no_subtree_check,sec=krb5p)
```

3. Se aplica la exportación, se reinicia el servidor NFS y se comprueba que la opción activa es ahora `sec=krb5p`:

```bash
usuario@servidor:~$ sudo exportfs -ra
usuario@servidor:~$ sudo systemctl restart nfs-server
usuario@servidor:~$ sudo exportfs -v
/srv/nfs/documentos
		192.168.100.0/24(sync,wdelay,hide,no_subtree_check,sec=krb5p,rw,secure,root_squash,no_all_squash)
```

> **Importante:** Si `exportfs -v` sigue mostrando `sec=sys`, el cambio no se ha aplicado (o hay otra línea para el mismo directorio en `/etc/exports` o en `/etc/exports.d/`). El cliente pedirá `krb5p`, el servidor solo ofrecerá `sys` y el montaje fallará con `Operation not permitted`, aunque todo lo de Kerberos esté perfecto.

4. Se comprueba la pieza del servidor que **verifica los tickets** que presentan los clientes. Lo hace el demonio **`gssproxy`**: recibe del kernel cada ticket y lo descifra con la clave `nfs/servidor.empresa.local` del keytab. En Ubuntu Server ya viene instalado y configurado para el servidor NFS:

```bash
usuario@servidor:~$ systemctl is-active gssproxy
active
usuario@servidor:~$ cat /proc/net/rpc/use-gss-proxy
1
usuario@servidor:~$ cat /etc/gssproxy/24-nfs-server.conf
[service/nfs-server]
  mechs = krb5
  socket = /run/gssproxy.sock
  cred_store = keytab:/etc/krb5.keytab
  trusted = yes
  kernel_nfsd = yes
  euid = 0
```

| Comprobación | Significado |
|---|---|
| `gssproxy` → `active` | El demonio está en marcha |
| `use-gss-proxy` → `1` | El kernel le delega la verificación de los tickets |
| `24-nfs-server.conf` | Le indica que atienda al servidor NFS (`kernel_nfsd = yes`) usando el keytab `/etc/krb5.keytab` |

> **Nota:** El demonio clásico para esta tarea es `rpc.svcgssd`, y el servicio `rpc-svcgssd` sigue existiendo, pero `systemctl status rpc-svcgssd` mostrará `inactive (dead)` con el aviso `ConditionPathExists=|!/run/gssproxy.pid was not met`. **Es correcto**: solo arranca si `gssproxy` no está funcionando, porque los dos hacen lo mismo. Si en otra distribución no estuviera `gssproxy`, se instala (`sudo apt install -y gssproxy`) y se **reinicia el servidor**: el kernel elige el mecanismo con la primera petición Kerberos que recibe y no lo cambia hasta el siguiente arranque.

> **Recuerda:** Si se regenera la clave del servicio (otro `ktadd`), la versión (KVNO) del keytab debe coincidir con la del KDC. Se compara con `sudo kadmin.local -q "getprinc nfs/servidor.empresa.local" | grep vno` y `sudo klist -k`. Si no coinciden, el servidor no puede descifrar los tickets.

### 9.14. Fase 2: configuración Kerberos del cliente

**CLIENTE**

1. Se desmonta el recurso de la fase 1, que usaba `sec=sys` y ya no está permitido:

```bash
usuario@cliente:~$ sudo umount /mnt/documentos
```

2. Se instalan las herramientas de cliente de Kerberos. El asistente hace las mismas tres preguntas que en el servidor y se responden igual (`EMPRESA.LOCAL` y `servidor.empresa.local`):

```bash
usuario@cliente:~$ sudo apt install -y krb5-user
```

3. Se deja `/etc/krb5.conf` **exactamente igual** que en el servidor ([apartado 9.11](#911-fase-2-instalación-del-kdc-en-el-servidor), paso 2), sustituyéndolo entero:

```bash
usuario@cliente:~$ sudo cp -pv /etc/krb5.conf /etc/krb5.conf.orig
usuario@cliente:~$ sudo tee /etc/krb5.conf > /dev/null <<'EOF'
[libdefaults]
    default_realm = EMPRESA.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false

[realms]
    EMPRESA.LOCAL = {
        kdc = servidor.empresa.local
        admin_server = servidor.empresa.local
    }

[domain_realm]
    .empresa.local = EMPRESA.LOCAL
    empresa.local = EMPRESA.LOCAL
EOF
```

Se comprueba que el cliente llega al KDC pidiendo un ticket de prueba:

```bash
usuario@cliente:~$ kinit pepe
Password for pepe@EMPRESA.LOCAL:
usuario@cliente:~$ klist
...
Default principal: pepe@EMPRESA.LOCAL
...  krbtgt/EMPRESA.LOCAL@EMPRESA.LOCAL
usuario@cliente:~$ kdestroy
```

4. Se fija el mismo dominio en `/etc/idmapd.conf`:

```bash
usuario@cliente:~$ sudo nano /etc/idmapd.conf
```

```ini
[General]
Domain = empresa.local
```

5. Se comprueba que el equipo se llama `cliente` y que su nombre completo es `cliente.empresa.local`. Es imprescindible para el paso siguiente: `rpc.gssd` busca en el keytab la clave `host/<nombre completo del equipo>`, y si el equipo conserva el nombre que puso el instalador (por ejemplo `debian`), buscará `host/debian…`, no la encontrará y el montaje fallará:

```bash
usuario@cliente:~$ hostname -f
cliente.empresa.local
```

Si sale otro nombre, se repite el [apartado 9.2](#92-preparación-de-los-equipos) (`hostnamectl set-hostname cliente` y `/etc/hosts` sin la línea `127.0.1.1`) y se cierra la sesión para que el prompt lo refleje.

6. Se descarga la clave del equipo cliente a su keytab. Para ello se usa `kadmin` (el cliente remoto de administración, sin `.local`) autenticándose como `admin/admin`; el comando `ktadd` guarda la clave en el `/etc/krb5.keytab` **del equipo donde se ejecuta**, de modo que la clave nunca hay que copiarla a mano:

```bash
usuario@cliente:~$ sudo kadmin -p admin/admin -q "ktadd host/cliente.empresa.local"
Authenticating as principal admin/admin with password.
Password for admin/admin@EMPRESA.LOCAL:
Entry for principal host/cliente.empresa.local with kvno 2, encryption type aes256-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
Entry for principal host/cliente.empresa.local with kvno 2, encryption type aes128-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
usuario@cliente:~$ sudo klist -k
Keytab name: FILE:/etc/krb5.keytab
KVNO Principal
---- --------------------------------------------------------------------------
   2 host/cliente.empresa.local@EMPRESA.LOCAL
   2 host/cliente.empresa.local@EMPRESA.LOCAL
```

7. Se reinicia la parte cliente de NFS para que arranque `rpc.gssd` (también se activa automáticamente al existir `/etc/krb5.keytab`):

```bash
usuario@cliente:~$ sudo systemctl restart nfs-client.target
usuario@cliente:~$ systemctl is-active rpc-gssd
active
```

8. Se hace un montaje manual de prueba exigiendo `sec=krb5p`:

```bash
usuario@cliente:~$ sudo mount -t nfs4 -o sec=krb5p servidor.empresa.local:/srv/nfs/documentos /mnt/documentos
usuario@cliente:~$ nfsstat -m
/mnt/documentos from servidor.empresa.local:/srv/nfs/documentos
 Flags:	rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=krb5p,clientaddr=192.168.100.20,local_lock=none,addr=192.168.100.10
usuario@cliente:~$ sudo umount /mnt/documentos
```

> **Importante:** Con Kerberos el servidor se monta **siempre por su nombre completo** (`servidor.empresa.local`) y nunca por su IP: `rpc.gssd` construye el nombre del principal del servicio (`nfs/servidor.empresa.local`) a partir del nombre del servidor. Si se monta por IP o con un nombre que no coincide, el KDC responde que el principal no existe y el montaje falla con `access denied by server`.

**Si el montaje falla con `Operation not permitted`**

El mensaje es el mismo sea cual sea la causa, así que hay que averiguar primero **qué lado falla**. Al montar como root, `rpc.gssd` usa la clave del keytab del cliente para pedir el ticket de `nfs/servidor.empresa.local` y lo guarda en una caché especial para la máquina. Justo después del intento de montaje:

```bash
usuario@cliente:~$ sudo klist -c /tmp/krb5ccmachine_EMPRESA.LOCAL
Ticket cache: FILE:/tmp/krb5ccmachine_EMPRESA.LOCAL
Default principal: host/cliente.empresa.local@EMPRESA.LOCAL

Valid starting     Expires            Service principal
09/12/26 13:21:38  09/12/26 23:21:38  krbtgt/EMPRESA.LOCAL@EMPRESA.LOCAL
09/12/26 13:21:38  09/12/26 23:21:38  nfs/servidor.empresa.local@
        Ticket server: nfs/servidor.empresa.local@EMPRESA.LOCAL
```

- Si **aparece el ticket `nfs/servidor.empresa.local`**, el cliente ha hecho bien su parte y el problema está en el **servidor**.
- Si **no aparece**, o la caché no existe, el problema está en el **cliente**: se mira el registro con `sudo journalctl -u rpc-gssd -n 30`.

| Lado | Comprobación | Orden | Qué debe salir |
|---|---|---|---|
| Cliente | Nombre del equipo | `hostname -f` | `cliente.empresa.local` |
| Cliente | Clave del equipo en el keytab | `sudo klist -k` | `host/cliente.empresa.local@EMPRESA.LOCAL` |
| Cliente | `rpc.gssd` en marcha | `systemctl is-active rpc-gssd` | `active` |
| Servidor | Exportación aplicada con Kerberos | `sudo exportfs -v` | `sec=krb5p` (y no `sec=sys`) |
| Servidor | Verificador de tickets en marcha | `systemctl is-active gssproxy` y `cat /proc/net/rpc/use-gss-proxy` | `active` y `1` |
| Servidor | Clave del servicio en el keytab, con la misma versión que en el KDC | `sudo klist -k` y `sudo kadmin.local -q "getprinc nfs/servidor.empresa.local" \| grep vno` | Mismo KVNO en ambas |

> **Importante:** Cada comprobación hay que hacerla **en la máquina que indica la tabla**. Fíjate en el prompt antes de ejecutar: `gssproxy` y `rpc-svcgssd` aparecen parados o inexistentes en el cliente, y es normal, porque solo trabajan en el servidor.

### 9.15. Fase 2: montaje permanente con /etc/fstab

**CLIENTE**

1. Se hace una copia de seguridad de `/etc/fstab`:

```bash
usuario@cliente:~$ sudo cp -pv /etc/fstab /etc/fstab.orig
'/etc/fstab' -> '/etc/fstab.orig'
```

2. Se añade al final la línea del recurso NFS:

```bash
usuario@cliente:~$ sudo nano /etc/fstab
```

```bash
# Documentos de la empresa por NFSv4 con Kerberos
servidor.empresa.local:/srv/nfs/documentos   /mnt/documentos   nfs4   sec=krb5p,_netdev,nofail   0   0
```

| Campo | Valor | Motivo |
|---|---|---|
| Origen | `servidor.empresa.local:/srv/nfs/documentos` | Nombre completo, imprescindible con Kerberos |
| Punto de montaje | `/mnt/documentos` | Creado en la fase 1 |
| Tipo | `nfs4` | Se exige NFSv4 |
| Opciones | `sec=krb5p` | Se exige Kerberos con cifrado; el cliente nunca aceptará un nivel más débil |
| | `_netdev` | El montaje espera a que la red esté disponible |
| | `nofail` | Si el servidor no responde, el cliente arranca igualmente |
| `dump` y `pass` | `0 0` | Un recurso remoto nunca se comprueba con `fsck` |

3. Se prueba la línea sin reiniciar y, si no hay errores, se reinicia el cliente para comprobar el montaje automático:

```bash
usuario@cliente:~$ sudo systemctl daemon-reload
usuario@cliente:~$ sudo mount -a
usuario@cliente:~$ findmnt /mnt/documentos
TARGET          SOURCE                                     FSTYPE OPTIONS
/mnt/documentos servidor.empresa.local:/srv/nfs/documentos nfs4   rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=krb5p,clientaddr=192.168.100.20,local_lock=none,addr=192.168.100.10
usuario@cliente:~$ sudo reboot
```

> **Nota:** El montaje al arrancar lo hace root, que no tiene ticket de usuario. Para eso sirve la clave `host/cliente.empresa.local` del keytab: `rpc.gssd` la usa como **credencial de máquina** para montar el recurso. Después, cada usuario accederá a los ficheros con **su propio** ticket.

### 9.16. Verificación final

**CLIENTE**

1. Tras el reinicio, se inicia sesión como `pepe` y se intenta acceder a su carpeta **sin ticket**:

```bash
usuario@cliente:~$ su - pepe
Contraseña:
pepe@cliente:~$ ls /mnt/documentos/alumnos
ls: no se puede acceder a '/mnt/documentos/alumnos': Permiso denegado
```

Sin ticket de Kerberos, el servidor no acepta ninguna petición de pepe: ya no basta con **decir** que se es el UID 1001.

2. Se obtiene el ticket con `kinit` y se repite el acceso:

```bash
pepe@cliente:~$ kinit
Password for pepe@EMPRESA.LOCAL:
pepe@cliente:~$ ls -l /mnt/documentos/alumnos
total 4
-rw-r--r-- 1 pepe alumnos 37 dic  7 10:20 apuntes_pepe.txt
pepe@cliente:~$ echo "Tema 3: Kerberos" >> /mnt/documentos/alumnos/apuntes_pepe.txt
pepe@cliente:~$ ls /mnt/documentos/profesores
ls: no se puede abrir el directorio '/mnt/documentos/profesores': Permiso denegado
```

`kinit` sin argumentos pide el ticket para el principal con el mismo nombre que el usuario local (`pepe@EMPRESA.LOCAL`). Ahora pepe accede a su carpeta, puede escribir en ella y sigue sin poder entrar en la de los profesores.

3. Se consultan los tickets de pepe:

```bash
pepe@cliente:~$ klist
Ticket cache: FILE:/tmp/krb5cc_1001
Default principal: pepe@EMPRESA.LOCAL

Valid starting       Expires              Service principal
07/12/26 11:02:10  07/12/26 21:02:10  krbtgt/EMPRESA.LOCAL@EMPRESA.LOCAL
	renew until 08/12/26 11:02:06
07/12/26 11:02:25  07/12/26 21:02:10  nfs/servidor.empresa.local@
	Ticket server: nfs/servidor.empresa.local@EMPRESA.LOCAL
pepe@cliente:~$ exit
```

Aparecen los dos tickets del [apartado 8.4](#84-funcionamiento-paso-a-paso): el **TGT** (`krbtgt/EMPRESA.LOCAL`), obtenido con `kinit`, y el **ticket de servicio** para `nfs/servidor.empresa.local`, que `rpc.gssd` pidió automáticamente al acceder a la carpeta.

4. Se repite el intento de suplantación del [apartado 9.10](#910-problema-3-cualquiera-puede-hacerse-pasar-por-otro):

```bash
usuario@cliente:~$ sudo useradd -M -o -u 1003 intruso
usuario@cliente:~$ sudo -u intruso -g profesores cat /mnt/documentos/profesores/examen.txt
cat: /mnt/documentos/profesores/examen.txt: Permiso denegado
usuario@cliente:~$ sudo userdel intruso
```

El ataque **ya no funciona**: el UID 1003 no tiene ningún ticket de Kerberos y, para conseguir el de `martin`, haría falta conocer su contraseña.

5. Por último, se comprueba que `martin` sí accede a su carpeta con su ticket:

```bash
usuario@cliente:~$ su - martin
Contraseña:
martin@cliente:~$ kinit
Password for martin@EMPRESA.LOCAL:
martin@cliente:~$ cat /mnt/documentos/profesores/examen.txt
Examen de redes: soluciones
martin@cliente:~$ kdestroy
martin@cliente:~$ exit
```

> **Nota:** Con Kerberos, el servidor identifica a cada usuario por su **principal** (`pepe@EMPRESA.LOCAL`) y lo traduce a **su propio** usuario local `pepe`, con el UID y los grupos que tiene **en el servidor**. Los nombres de los propietarios viajan como `pepe@empresa.local` y el cliente los traduce gracias a `idmapd`. Por eso, con Kerberos, que los UID coincidan en todos los equipos deja de ser imprescindible para la seguridad: lo que importa es que el **nombre** del usuario exista en ambos y que el `Domain` de `idmapd.conf` coincida.

> **Advertencia:** Kerberos protege frente a quien se hace pasar por otro **desde fuera** de su sesión, pero no frente al root de un equipo en el que la víctima **tenga una sesión abierta con ticket válido**: root puede leer la caché `/tmp/krb5cc_UID` de cualquier usuario y utilizar su ticket hasta que caduque. Por eso conviene ejecutar `kdestroy` al terminar y que los tickets no tengan una duración excesiva.

6. **Ticket automático al iniciar sesión.** Hasta ahora cada usuario tenía que ejecutar `kinit` después de entrar, y si se le olvidaba, se encontraba con `Permiso denegado` en `/mnt/documentos` aunque tuviera permisos. En un entorno real esto se automatiza con el **módulo PAM de Kerberos** (`pam_krb5`): al iniciar sesión, la contraseña que escribe el usuario se envía al KDC y, si es correcta, el ticket se obtiene en ese mismo momento.

```bash
usuario@cliente:~$ sudo apt install -y libpam-krb5
```

El paquete se añade solo a la configuración de PAM (`/etc/pam.d/common-auth` y `common-session`) mediante `pam-auth-update`. Se comprueba que aparece el módulo `pam_krb5.so`:

```bash
usuario@cliente:~$ grep krb5 /etc/pam.d/common-auth /etc/pam.d/common-session
/etc/pam.d/common-auth:auth	[success=2 default=ignore]	pam_krb5.so minimum_uid=1000
/etc/pam.d/common-session:session	optional			pam_krb5.so minimum_uid=1000
```

Si no aparece, se activa a mano con `sudo pam-auth-update`, marcando la opción *Kerberos authentication*.

Se iguala la contraseña local de cada usuario con su contraseña de Kerberos (la que se puso con `addprinc` en el [apartado 9.12](#912-fase-2-principales-y-keytab-del-servidor)), para que siempre que entre obtenga ticket:

```bash
usuario@cliente:~$ sudo passwd ana
```

A partir de ahí, al iniciar sesión **con la contraseña de Kerberos** se obtiene el ticket. La prueba se hace desde `usuario` y no desde root, porque root no escribe contraseña al hacer `su`:

```bash
usuario@cliente:~$ su - ana
Contraseña:
ana@cliente:~$ klist
Ticket cache: FILE:/tmp/krb5cc_1002_hT3kQp
Default principal: ana@EMPRESA.LOCAL

Valid starting       Expires              Service principal
09/12/26 13:40:12  09/12/26 23:40:12  krbtgt/EMPRESA.LOCAL@EMPRESA.LOCAL
	renew until 10/12/26 13:40:12
ana@cliente:~$ ls -l /mnt/documentos/alumnos
total 4
-rw-r--r-- 1 pepe alumnos 54 dic  7 11:03 apuntes_pepe.txt
ana@cliente:~$ exit
```

ana ya tiene su TGT sin haber escrito `kinit`. Al cerrar la sesión, el módulo borra la caché de tickets automáticamente. Funciona igual al entrar por consola, por SSH o en el escritorio gráfico.

| Situación | Qué ocurre |
|---|---|
| El usuario escribe su contraseña **de Kerberos** | `pam_krb5` la valida contra el KDC, deja entrar y obtiene el ticket |
| El usuario escribe su contraseña **local** (si es distinta) | `pam_krb5` falla, PAM prueba con `pam_unix` y deja entrar, pero **sin ticket**: el recurso NFS seguirá denegando el acceso |
| Root hace `su - ana` | Root no escribe ninguna contraseña, así que no se obtiene ticket |

> **Importante:** Para evitar confusiones, la contraseña local de cada usuario en el cliente debe ser **la misma** que su contraseña de Kerberos, o bien bloquearse la local (`sudo passwd -l ana`) para que solo sirva la de Kerberos. No debe **borrarse** con `passwd -d`, porque la cuenta quedaría sin contraseña y se podría entrar sin escribir nada. Lo ideal, y es lo que se hace en el escenario LDAP + Kerberos del documento de seguridad, es que las contraseñas **solo** estén en el KDC y que todos los equipos las comprueben contra él.

> **Nota:** `rpc.gssd` encuentra el ticket aunque la caché tenga un nombre con sufijo aleatorio (`krb5cc_1002_hT3kQp`): busca en `/tmp` los ficheros `krb5cc*` cuyo propietario es el usuario que accede al recurso.

---

## 10. Resumen: problemas y soluciones

| Fase | Configuración | Problema detectado | Solución |
|---|---|---|---|
| 1 | Exportación con `sec=sys` | Root del cliente no puede escribir ni entrar en las carpetas | Ninguna: es el efecto deseado de `root_squash`. Se trabaja con los usuarios, no con root. |
| 1 | Usuarios creados por separado en cada equipo | Los UID/GID no coinciden: pepe no entra en su carpeta y lee el examen del profesor | Igualar los UID/GID en todos los equipos (a mano o con un directorio centralizado). |
| 1 | UID/GID iguales en todos los equipos | Cualquier root de un cliente puede suplantar a otro usuario creando una cuenta con su UID | Exigir autenticación real: Kerberos. |
| 2 | Kerberos con `sec=krb5p` y montaje con `/etc/fstab` | Ninguno: cada usuario demuestra su identidad con un ticket y el tráfico viaja cifrado | Solución óptima. |

```mermaid
flowchart LR
    A["sec=sys<br>UID distintos"] -- "Permisos cruzados" --> B["sec=sys<br>UID iguales"]
    B -- "Suplantación posible" --> C["sec=krb5p<br>Kerberos"]
    C --> D["Identidad demostrada<br>Integridad<br>Cifrado"]
```

---

## 11. Ejercicios propuestos

1. Crea en el servidor un nuevo alumno, `lucia`, y su principal de Kerberos. Crea también la cuenta en el cliente **con un UID distinto** del que tiene en el servidor. Comprueba si puede trabajar en la carpeta `alumnos` tras hacer `kinit`. Razona el resultado.
2. Cambia en el cliente el valor de `Domain` de `/etc/idmapd.conf` a `otro.local`, reinicia el cliente y observa qué propietario muestra `ls -l /mnt/documentos/alumnos` cuando pepe tiene ticket. Vuelve a dejar el valor correcto.
3. Retrasa 10 minutos el reloj del cliente (`sudo timedatectl set-ntp false` y `sudo date -s "-10 min"`) e intenta obtener un ticket con `kinit`. Anota el error obtenido y explícalo. Restablece la sincronización con `sudo timedatectl set-ntp true`.
4. Captura con `tcpdump` el tráfico del puerto 2049 mientras pepe lee su fichero de apuntes, primero con `sec=krb5` y después con `sec=krb5p` (cambiando la exportación y el montaje). Comprueba en qué caso puede leerse el contenido del fichero en la captura.
5. Añade una segunda exportación, `/srv/nfs/publico`, en la que cualquier usuario del cliente pueda dejar ficheros y todos queden a nombre de un usuario `publico` del servidor. Indica la línea de `/etc/exports` y comprueba el resultado.
