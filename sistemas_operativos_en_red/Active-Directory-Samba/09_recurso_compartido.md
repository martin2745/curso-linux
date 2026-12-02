# Carpetas compartidas y permisos

## Índice

1. [Objetivo](#1-objetivo)
2. [Creación del recurso en el servidor](#2-creación-del-recurso-en-el-servidor)
3. [Permisos desde Windows con las RSAT](#3-permisos-desde-windows-con-las-rsat)
4. [Asignación de la unidad de red por GPO](#4-asignación-de-la-unidad-de-red-por-gpo)
5. [Acceso desde Ubuntu Desktop](#5-acceso-desde-ubuntu-desktop)
   - 5.1. [Paquetes necesarios](#51-paquetes-necesarios)
   - 5.2. [Acceso con smbclient](#52-acceso-con-smbclient)
   - 5.3. [Acceso desde el explorador de archivos](#53-acceso-desde-el-explorador-de-archivos)
   - 5.4. [Montaje permanente en /etc/fstab](#54-montaje-permanente-en-etcfstab)

---

## 1. Objetivo

En este documento se crea en el controlador de dominio una carpeta compartida, `recursos`, para los usuarios del dominio. Se asignan sus permisos desde Windows, se hace que los clientes Windows la vean automáticamente como la unidad `R:` mediante una directiva de grupo, y se accede a ella desde el cliente Ubuntu.

```mermaid
flowchart LR
    subgraph DC["dc · Samba AD DC"]
        R["Recurso [recursos]<br>carpeta /recursos"]
    end
    subgraph W["w101 · Windows 10"]
        GPO["Directiva de grupo<br>asigna la unidad R:"]
    end
    subgraph U["ud101 · Ubuntu Desktop"]
        M["smbclient, explorador<br>o montaje en /mnt/recursos"]
    end
    GPO -->|"SMB: \\dc\recursos"| R
    M -->|"SMB: //dc/recursos"| R
```

> **Recuerda:** El acceso a un recurso compartido pasa por **dos capas de permisos**: los del recurso compartido en Samba y los del sistema de ficheros del servidor (las ACL). Siempre manda la más restrictiva. La relación entre las dos capas se explica en detalle en el [documento 05](../05_samba.md) de *Sistemas operativos en red*.

---

## 2. Creación del recurso en el servidor

**SERVIDOR**

Se crea la carpeta que se va a compartir, con permisos de lectura y entrada para todos:

```bash
root@dc:~# mkdir /recursos
root@dc:~# chmod 755 /recursos/
root@dc:~# ls -ld /recursos/
drwxr-xr-x 2 root root 4096 ene 23 09:06 /recursos/
```

Se le asigna como grupo propietario el de todos los usuarios del dominio, `domain users`:

```bash
root@dc:~# chown root:"domain users" /recursos/
root@dc:~# ls -ld /recursos/
drwxr-xr-x 2 root users 4096 ene 23 09:06 /recursos/
```

> **Nota:** El grupo aparece como `users` y no como `domain users`. En el controlador de dominio, Samba hace corresponder el grupo `Domain Users` del dominio con el grupo `users` de Linux (GID `100`), como se vio en el apartado 6.5 del [documento 08](./08_administrar_servidor_samba.md). Es el mismo grupo.

Se declara el recurso compartido al final de `/etc/samba/smb.conf`:

```bash
root@dc:~# tail -3 /etc/samba/smb.conf
[recursos]
        path = /recursos
        read only = no
```

| Directiva | Descripción |
|-----------|-------------|
| `[recursos]` | Nombre del recurso. Se accede a él como `\\dc\recursos` |
| `path = /recursos` | Carpeta del servidor que se comparte |
| `read only = no` | El recurso admite escritura. Quién puede escribir realmente lo deciden los permisos de la carpeta |

Se reinicia el servicio para que publique el nuevo recurso:

```bash
root@dc:~# systemctl restart samba-ad-dc
```

> **Nota:** En un controlador de dominio, los permisos de las carpetas compartidas se gestionan con **ACL de Windows**, que Samba guarda en atributos extendidos del sistema de ficheros (`vfs objects = acl_xattr`, documento 02). Por eso se asignan desde Windows, como se ve en el apartado siguiente, y no con `chmod`.

---

## 3. Permisos desde Windows con las RSAT

**CLIENTE WINDOWS**

Desde un equipo Windows del dominio, al abrir la ruta del servidor (`\\dc` o `\\192.168.100.1`) en el Explorador de archivos, aparece el recurso compartido:

![01](./imagenes/09/01.png)
![02](./imagenes/09/02.png)

Con la sesión iniciada como `Administrator`, o con otro administrador del dominio, se modifican sus permisos desde la pestaña *Seguridad* de sus propiedades. El objetivo es:

| Grupo | Permiso |
|-------|---------|
| `Domain Users` | Lectura y ejecución, en la carpeta, sus subcarpetas y sus archivos |
| `Domain Admins` | Control total |

![03](./imagenes/09/03.png)
![04](./imagenes/09/04.png)
![05](./imagenes/09/05.png)
![06](./imagenes/09/06.png)

Los recursos compartidos del servidor también se pueden gestionar desde la consola **Administración de equipos**, conectándose remotamente al servidor:

![07](./imagenes/09/07.png)
![08](./imagenes/09/08.png)
![09](./imagenes/09/09.png)
![10](./imagenes/09/10.png)

---

## 4. Asignación de la unidad de red por GPO

**CLIENTE WINDOWS**

Para que los equipos Windows del dominio conecten automáticamente el recurso como una **unidad de red** al iniciar sesión, se crea una **directiva de grupo** (GPO) con la consola de *Administración de directivas de grupo* de las RSAT ([documento 06](./06_rsat_administrar_servidor_samba.md)). Para comprobarlo después, se ha creado dentro de la carpeta un fichero de prueba, `EXAMEN.txt`.

Se crea un nuevo objeto de directiva de grupo:

![11](./imagenes/09/11.png)

En *Configuración de usuario* > *Preferencias* > *Configuración de Windows* > *Asignaciones de unidades*, se crea una asignación nueva:

| Campo | Valor |
|-------|-------|
| Acción | Crear o Actualizar |
| Ubicación | `\\dc\recursos` |
| Etiqueta | `RECURSOS` |
| Letra de unidad | `R:` |

![12](./imagenes/09/12.png)

Para que el cliente aplique la directiva en el momento, sin esperar al siguiente inicio de sesión, se ejecuta en él:

```bat
C:\> gpupdate /force
Actualizando directiva...
La actualización de la directiva de usuario se completó correctamente.
```

| Orden | Descripción |
|-------|-------------|
| `gpupdate` | Descarga y aplica las directivas de grupo del dominio |
| `/force` | Vuelve a aplicar todas, también las que no han cambiado |

La unidad `R:` aparece en el Explorador de archivos, con el fichero `EXAMEN.txt`:

![13](./imagenes/09/13.png)

---

## 5. Acceso desde Ubuntu Desktop

**CLIENTE UBUNTU**

### 5.1. Paquetes necesarios

```bash
root@ud101:~# apt update && apt install -y smbclient cifs-utils
```

| Paquete | Para qué sirve |
|---------|----------------|
| `smbclient` | Cliente SMB de línea de órdenes, interactivo, parecido a un cliente FTP |
| `cifs-utils` | Permite montar un recurso SMB en el sistema de ficheros, como si fuera una carpeta local |

### 5.2. Acceso con smbclient

Se listan los recursos del servidor sin usuario ni contraseña:

```bash
root@ud101:~# smbclient -L dc.instituto.local -U%

	Sharename       Type      Comment
	---------       ----      -------
	sysvol          Disk
	netlogon        Disk
	recursos        Disk
	IPC$            IPC       IPC Service (Samba 4.19.5-Ubuntu)
SMB1 disabled -- no workgroup available
```

| Parámetro | Descripción |
|-----------|-------------|
| `-L servidor` | Lista los recursos compartidos del servidor |
| `-U%` | Usuario vacío y contraseña vacía (lo que va antes y después del `%`): conexión anónima |

Se conecta al recurso con un usuario del dominio y se descarga el fichero de prueba:

```bash
root@ud101:~# smbclient //dc/recursos -U administrator
Password for [INSTITUTO\administrator]:
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Fri Jan 23 10:13:27 2026
  ..                                  D        0  Fri Jan 23 10:13:27 2026
  EXAMEN.txt                          A       29  Fri Jan 23 10:14:19 2026

		24590672 blocks of size 1024. 16204456 blocks available
smb: \> get EXAMEN.txt
getting file \EXAMEN.txt of size 29 as EXAMEN.txt (0,5 KiloBytes/sec) (average 0,3 KiloBytes/sec)
smb: \> exit
root@ud101:~# cat EXAMEN.txt
Aprendiendo sobre Dominios :)
```

### 5.3. Acceso desde el explorador de archivos

Para los usuarios, lo más cómodo es acceder desde el explorador de archivos (*Archivos*). En *Otras ubicaciones* se conecta al servidor con la dirección `smb://dc.instituto.local/recursos`:

![14](./imagenes/09/14.png)
![15](./imagenes/09/15.png)
![16](./imagenes/09/16.png)

### 5.4. Montaje permanente en /etc/fstab

Para que el recurso esté siempre disponible en el sistema de ficheros, sin depender del entorno gráfico y también después de reiniciar, se monta desde `/etc/fstab`.

Se crea el punto de montaje:

```bash
root@ud101:~# mkdir -p /mnt/recursos
```

`/etc/fstab` lo puede leer cualquier usuario, así que las credenciales no se escriben en él, sino en un fichero aparte que solo puede leer `root`:

```bash
root@ud101:~# nano /etc/samba/.smbcredentials
root@ud101:~# cat /etc/samba/.smbcredentials
username=administrator
password=abc123.
domain=INSTITUTO
root@ud101:~# chmod 600 /etc/samba/.smbcredentials
```

> **Advertencia:** En el ejemplo se usa el administrador del dominio por sencillez, pero en un equipo real las credenciales de montaje deben ser de un usuario sin privilegios, con acceso solo a ese recurso: cualquiera que consiguiera leer el fichero obtendría el control del dominio.

Se añade al final de `/etc/fstab` la línea de montaje:

```text
//dc/recursos  /mnt/recursos  cifs  credentials=/etc/samba/.smbcredentials,_netdev,nofail  0  0
```

| Parte | Descripción |
|-------|-------------|
| `//dc/recursos` | Recurso que se monta |
| `/mnt/recursos` | Punto de montaje |
| `cifs` | Tipo de sistema de ficheros: SMB |
| `credentials=...` | Fichero con el usuario, la contraseña y el dominio |
| `_netdev` | Indica que es un recurso de red: no se intenta montar hasta que la red está disponible |
| `nofail` | Si el servidor no responde, el equipo arranca igualmente |
| `0 0` | Sin copia con `dump` y sin comprobación con `fsck`, que no tienen sentido en un recurso de red |

Se prueba el montaje, que monta todo lo indicado en `/etc/fstab`, y se comprueba que no da errores:

```bash
root@ud101:~# mount -a
root@ud101:~# ls /mnt/recursos
EXAMEN.txt
```

> **Nota:** Al montar como `root`, los ficheros aparecen a nombre de `root` en el cliente. Para que aparezcan a nombre de un usuario concreto, se añaden las opciones `uid=` y `gid=`. Los permisos reales siguen siendo los del servidor, aplicados al usuario de las credenciales.
