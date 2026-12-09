# Seguridad del escenario LDAP + NFS: Kerberos y TLS

## Índice

1. [Introducción: un escenario que funciona no es un escenario seguro](#1-introducción-un-escenario-que-funciona-no-es-un-escenario-seguro)
2. [Debilidades del escenario](#2-debilidades-del-escenario)
   - [2.1. Suplantación de identidad por UID](#21-suplantación-de-identidad-por-uid)
   - [2.2. Por qué root_squash no protege de esto](#22-por-qué-root_squash-no-protege-de-esto)
   - [2.3. Tráfico sin cifrar](#23-tráfico-sin-cifrar)
   - [2.4. Confianza en la dirección IP](#24-confianza-en-la-dirección-ip)
   - [2.5. Resumen y plan de securización](#25-resumen-y-plan-de-securización)
3. [Diseño de la solución](#3-diseño-de-la-solución)
   - [3.1. Autenticar frente a confiar](#31-autenticar-frente-a-confiar)
   - [3.2. Reparto de funciones: LDAP, Kerberos y NFS](#32-reparto-de-funciones-ldap-kerberos-y-nfs)
   - [3.3. Qué ocurre al iniciar sesión](#33-qué-ocurre-al-iniciar-sesión)
   - [3.4. Las contraseñas pasan a Kerberos](#34-las-contraseñas-pasan-a-kerberos)
4. [Preparación del escenario](#4-preparación-del-escenario)
   - [4.1. Instantáneas](#41-instantáneas)
   - [4.2. Nombres de equipo y /etc/hosts](#42-nombres-de-equipo-y-etchosts)
   - [4.3. Sincronización horaria](#43-sincronización-horaria)
5. [LDAP con TLS](#5-ldap-con-tls)
   - [5.1. Autoridad certificadora y certificado del servidor](#51-autoridad-certificadora-y-certificado-del-servidor)
   - [5.2. Configuración de TLS en slapd](#52-configuración-de-tls-en-slapd)
   - [5.3. Exigir cifrado para las contraseñas](#53-exigir-cifrado-para-las-contraseñas)
   - [5.4. Confianza en la autoridad certificadora desde el cliente](#54-confianza-en-la-autoridad-certificadora-desde-el-cliente)
6. [KDC de Kerberos en el servidor](#6-kdc-de-kerberos-en-el-servidor)
   - [6.1. Instalación y /etc/krb5.conf](#61-instalación-y-etckrb5conf)
   - [6.2. Creación del reino](#62-creación-del-reino)
   - [6.3. Principales y keytab del servidor](#63-principales-y-keytab-del-servidor)
   - [6.4. Prueba del KDC](#64-prueba-del-kdc)
7. [El servidor NFS con Kerberos](#7-el-servidor-nfs-con-kerberos)
   - [7.1. El servidor tiene que conocer a los usuarios](#71-el-servidor-tiene-que-conocer-a-los-usuarios)
   - [7.2. Exportación de los homes con sec=krb5p](#72-exportación-de-los-homes-con-seckrb5p)
8. [El cliente con Kerberos](#8-el-cliente-con-kerberos)
   - [8.1. Paquetes y /etc/krb5.conf](#81-paquetes-y-etckrb5conf)
   - [8.2. Keytab del equipo](#82-keytab-del-equipo)
   - [8.3. SSSD: identidades por LDAP con TLS y autenticación con Kerberos](#83-sssd-identidades-por-ldap-con-tls-y-autenticación-con-kerberos)
   - [8.4. Montaje de los homes con sec=krb5p](#84-montaje-de-los-homes-con-seckrb5p)
9. [Cortafuegos y reducción de la superficie de ataque](#9-cortafuegos-y-reducción-de-la-superficie-de-ataque)
   - [9.1. NFS solo con la versión 4](#91-nfs-solo-con-la-versión-4)
   - [9.2. Cortafuegos del servidor](#92-cortafuegos-del-servidor)
10. [Verificación final](#10-verificación-final)
    - [10.1. El ataque de suplantación ya no funciona](#101-el-ataque-de-suplantación-ya-no-funciona)
    - [10.2. Inicio de sesión y tickets](#102-inicio-de-sesión-y-tickets)
    - [10.3. El tráfico viaja cifrado](#103-el-tráfico-viaja-cifrado)
    - [10.4. Movilidad con un segundo equipo](#104-movilidad-con-un-segundo-equipo)
    - [10.5. Lista de comprobación](#105-lista-de-comprobación)
11. [Alta de nuevos usuarios](#11-alta-de-nuevos-usuarios)
12. [Problemas frecuentes y diagnóstico](#12-problemas-frecuentes-y-diagnóstico)
13. [Riesgos que permanecen](#13-riesgos-que-permanecen)
14. [La solución integrada: Samba como controlador de dominio de Active Directory](#14-la-solución-integrada-samba-como-controlador-de-dominio-de-active-directory)
15. [Conclusión](#15-conclusión)
16. [Ejercicio 4.2](#16-ejercicio-42)

---

> **Convención de etiquetas usada en estos apuntes:**
>
> **SERVIDOR** — El paso se realiza en la máquina Ubuntu Server 26.04 LTS con `slapd` y NFS (`ldap.ies.local`, `192.168.100.10`). A partir de este documento será también el KDC de Kerberos.
>
> **CLIENTE** — El paso se realiza en la máquina Debian 13 del aula (`cliente.ies.local`, `192.168.100.20`), integrada en LDAP con SSSD y con los homes montados por NFS.
>
> **SEGUNDO CLIENTE** — El paso se realiza en el clon del cliente (`cliente2.ies.local`, `192.168.100.21`). Solo aparece en el [apartado 10.4](#104-movilidad-con-un-segundo-equipo).

---

## 1. Introducción: un escenario que funciona no es un escenario seguro

A lo largo de los documentos anteriores se ha construido una infraestructura completa: un servidor con **OpenLDAP** que centraliza las identidades ([documento 01](./01_ldap-slapd.md)), **NFS** para compartir ficheros ([documento 02](./02_NFS.md)) y los **perfiles móviles**, que permiten a cada alumno o profesor encontrar sus documentos en cualquier equipo ([documento 03](./03_perfiles_moviles.md)). Todo funciona.

Sin embargo, que un sistema funcione no significa que sea seguro. El escenario es válido para un **laboratorio**, donde el administrador gobierna todas las máquinas y los usuarios no tienen privilegios, pero contiene debilidades que lo hacen inadecuado para un entorno real.

Este documento tiene dos partes:

1. **Análisis**: se demuestran las debilidades del escenario, empezando por la más grave, que permite suplantar a cualquier usuario.
2. **Securización**: se corrigen una a una implantando **Kerberos** para autenticar a usuarios y equipos, **NFS con `sec=krb5p`** para cifrar los datos, **LDAP con TLS** para proteger el directorio y un **cortafuegos** para reducir la superficie de ataque.

> **Recuerda:** La teoría de Kerberos (reino, principal, KDC, TGT, tickets de servicio, keytab) y su funcionamiento paso a paso se explican en el [apartado 8 de los apuntes de NFS](./02_NFS.md#8-kerberos), donde además se hace una práctica completa en un escenario independiente. Este documento aplica esos conocimientos al escenario real del centro.

---

## 2. Debilidades del escenario

### 2.1. Suplantación de identidad por UID

Como se estudió en los apuntes de NFS ([apartado 7.1](./02_NFS.md#71-auth_sys-el-servidor-se-fía-del-cliente)), con el método de seguridad por defecto, `sec=sys`, el servidor **no autentica a las personas: se cree el UID que le declara el cliente**. Si el número coincide con el del propietario del fichero, concede el acceso, sin comprobar quién es realmente esa persona.

Esto abre un ataque directo. La alumna `a.garcia` tiene el UID 10001 y sus documentos están en el servidor. Cualquiera que sea **root en un equipo cliente**, o que conecte su propio portátil a la red, puede crear un usuario local con ese mismo UID:

```mermaid
sequenceDiagram
    participant R as root en el cliente
    participant C as Cliente (kernel NFS)
    participant S as Servidor NFS
    R->>C: su - intruso (UID 10001)
    C->>S: Petición de fichero como UID 10001
    Note over S: ¿El UID 10001 es el propietario?<br>Sí, coincide.
    S-->>C: Acceso concedido a los datos de a.garcia
    C-->>R: Documentos de a.garcia al descubierto
```

**Demostración: suplantar a la alumna a.garcia**

La alumna `a.garcia` (UID 10001, grupo principal `alumnos` con GID 10000) ha guardado un trabajo en su home con permisos `600`, de modo que **solo ella** puede leerlo:

```bash
a.garcia@cliente:~$ echo "Trabajo de SORE realizado en el cliente" > trabajo.txt
a.garcia@cliente:~$ ls -l
total 4
-rw------- 1 a.garcia alumnos 40 ago 19 18:20 trabajo.txt
a.garcia@cliente:~$ exit
```

En el servidor, el fichero pertenece al UID 10001, que es lo único que NFS comprueba:

**SERVIDOR**

```bash
root@ldap:~# ls -ln /home/alumnos/a.garcia/
total 4
-rw------- 1 10001 10000 40 ago 19 18:20 trabajo.txt
```

El atacante, con root en el cliente, crea un usuario local con **ese mismo UID** y se convierte en él:

**CLIENTE**

```bash
root@cliente:~# useradd -u 10001 -M -s /bin/bash intruso
useradd: el UID 10001 no es único
root@cliente:~# useradd -o -u 10001 -M -s /bin/bash intruso
```

> **Nota:** El primer intento falla con `el UID 10001 no es único` porque, al comprobar si el UID está libre, `useradd` consulta **todas las fuentes de NSS**, incluida LDAP, y encuentra que el 10001 ya pertenece a `a.garcia`. La opción `-o` (*non-unique*) fuerza la creación. En el portátil propio de un atacante, que no está unido al directorio, el UID 10001 estaría libre y el comando funcionaría sin `-o`.

Para NFS, ese usuario **es** `a.garcia`. El atacante lee sin dificultad el fichero que los permisos `600` deberían proteger, y puede también modificarlo o borrarlo:

```bash
root@cliente:~# su - intruso
su: atención: no se puede cambiar el directorio a /home/intruso: No existe el fichero o el directorio
intruso@cliente:/root$ cd /home/alumnos/a.garcia/
intruso@cliente:/home/alumnos/a.garcia$ cat trabajo.txt
Trabajo de SORE realizado en el cliente
intruso@cliente:/home/alumnos/a.garcia$ echo "Contenido manipulado por el intruso" > trabajo.txt
intruso@cliente:/home/alumnos/a.garcia$ exit
root@cliente:~# userdel intruso
```

> **Importante:** Los permisos `600` no han fallado: han hecho exactamente lo que se les pidió, conceder acceso solo al UID 10001. El problema es que el atacante **se ha convertido en el UID 10001**. Ningún esquema de permisos, ni siquiera las ACL, protege contra esto, porque todos se basan en la identidad numérica, y esa identidad es justamente lo que el atacante falsifica.

### 2.2. Por qué root_squash no protege de esto

Las exportaciones del [documento 03](./03_perfiles_moviles.md) usan `root_squash`, y podría pensarse que resuelve el problema. **No lo hace.** `root_squash` solo degrada a `nobody` las peticiones que llegan con UID 0. El ataque anterior **no usa el UID 0**: el atacante se convierte antes en un usuario normal y accede con esa identidad.

```mermaid
flowchart TB
    A["root en el cliente"] --> B{"¿Con qué UID<br>accede al recurso?"}
    B -->|"UID 0 (root)"| C["root_squash lo degrada<br>a nobody. Bloqueado."]
    B -->|"UID 10001 (a.garcia)"| D["root_squash no interviene.<br>Acceso concedido."]
    style C stroke:#2e7d32,stroke-width:2px
    style D stroke:#c62828,stroke-width:2px
```

`root_squash` impide que el administrador de un cliente sea root en el servidor, pero **no impide que suplante a un usuario normal**.

### 2.3. Tráfico sin cifrar

En el escenario actual, **NFS y LDAP viajan en texto plano**. Cualquiera que pueda capturar el tráfico de la red puede leer el contenido de los ficheros y, lo que es peor, **las contraseñas de los usuarios**: con `auth_provider = ldap`, SSSD comprueba cada contraseña haciendo un *bind* simple contra el servidor, y la contraseña viaja tal cual.

Se puede comprobar con `tcpdump` en el servidor mientras un alumno inicia sesión en el cliente:

**SERVIDOR**

```bash
root@ldap:~# tcpdump -l -A -n -i enp0s3 'tcp port 389' | grep -a "abc123"
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp0s3, link-type EN10MB (Ethernet), snapshot length 262144 bytes
....`...C...;uid=a.garcia,ou=SMR1,ou=alumnos,ou=usuarios,dc=ies,dc=local..abc123.
```

| Opción | Significado |
|---|---|
| `-l` | Salida sin búfer, para que `grep` reciba cada línea en el momento |
| `-A` | Muestra el contenido de cada paquete como texto (los caracteres no imprimibles aparecen como puntos) |
| `-n` | No resuelve nombres, muestra las IP |
| `-i enp0s3` | Interfaz en la que se escucha |
| `'tcp port 389'` | Solo el tráfico de LDAP |

En la captura aparecen, en claro, el DN de la alumna y su contraseña (`abc123.`). Del mismo modo, filtrando por el puerto 2049 se puede leer el contenido de cualquier fichero que se guarde o se abra a través de NFS.

> **Advertencia:** En una red de aula con un *switch* capturar el tráfico de otros equipos requiere alguna técnica adicional, pero en una red wifi o con un equipo comprometido en el camino, es inmediato. La seguridad no puede depender de que nadie esté escuchando.

### 2.4. Confianza en la dirección IP

Las exportaciones de NFS se restringen a la red `192.168.100.0/24` y SSSD localiza el directorio LDAP por su IP (`ldap_uri = ldap://192.168.100.10`), sin comprobar quién responde. Ambas cosas son barreras débiles:

- Basta con conectar un equipo a la red y asignarle una IP del rango para que el servidor NFS lo acepte como cliente legítimo.
- El cliente tampoco **comprueba la identidad del servidor**: si alguien suplantara la IP del servidor LDAP, el cliente aceptaría sus respuestas y podría recibir usuarios o UID falsos. Por eso SSSD está configurado con `ldap_tls_reqcert = never`.

### 2.5. Resumen y plan de securización

| Debilidad | Consecuencia | Medida | Apartado |
|---|---|---|---|
| Suplantación de identidad por UID | Un root de un cliente accede a los datos de cualquier usuario | NFS con Kerberos: el usuario tiene que demostrar quién es con un ticket | [7](#7-el-servidor-nfs-con-kerberos) y [8](#8-el-cliente-con-kerberos) |
| Contraseñas por la red en el *bind* LDAP | Captura de contraseñas | Autenticación con Kerberos: la contraseña nunca viaja | [6](#6-kdc-de-kerberos-en-el-servidor) y [8.3](#83-sssd-identidades-por-ldap-con-tls-y-autenticación-con-kerberos) |
| Tráfico NFS sin cifrar | Lectura y manipulación de ficheros en la red | `sec=krb5p`: integridad y cifrado | [7.2](#72-exportación-de-los-homes-con-seckrb5p) |
| Consultas LDAP sin cifrar ni verificar | Lectura del directorio, servidor LDAP falso | LDAP con TLS y verificación del certificado | [5](#5-ldap-con-tls) |
| Equipos no autenticados | Cualquier equipo de la red se hace pasar por cliente | Cada equipo tiene su propia clave Kerberos (keytab) | [8.2](#82-keytab-del-equipo) |
| Servicios innecesarios expuestos | Mayor superficie de ataque | NFS solo v4 y cortafuegos | [9](#9-cortafuegos-y-reducción-de-la-superficie-de-ataque) |

---

## 3. Diseño de la solución

### 3.1. Autenticar frente a confiar

Todas las debilidades anteriores comparten una causa: el sistema se basa en **confiar**. El servidor NFS confía en el UID que le llega, en la IP del cliente; el cliente confía en que quien responde en la IP del servidor LDAP es el servidor LDAP.

La seguridad real no se construye sobre la confianza, sino sobre la **autenticación**: en lugar de creer lo que dice la otra parte, se le exige que **demuestre criptográficamente** quién es.

```mermaid
flowchart LR
    subgraph AHORA["Modelo actual (confianza)"]
        A1["Cliente dice:<br>soy el UID 10001"] --> A2["Servidor responde:<br>te creo"]
    end
    subgraph KRB["Modelo con Kerberos y TLS (autenticación)"]
        K1["Cliente dice:<br>soy a.garcia y<br>aquí está mi ticket"] --> K2["Servidor comprueba<br>el ticket y responde:<br>demostrado"]
    end
```

### 3.2. Reparto de funciones: LDAP, Kerberos y NFS

En el escenario securizado cada servicio tiene una única responsabilidad:

| Servicio | Responde a la pregunta | Qué guarda o sirve |
|---|---|---|
| **LDAP** (con TLS) | ¿**Quién** es `a.garcia`? | Su UID, GID, grupos, nombre, shell y home. Ya no se usa para comprobar contraseñas. |
| **Kerberos** (KDC) | ¿**Es de verdad** `a.garcia`? | Las claves de usuarios, servicios y equipos. Emite los tickets. |
| **NFS** (`sec=krb5p`) | ¿Dónde están **sus ficheros**? | Los homes, accesibles solo con un ticket válido y con el tráfico cifrado. |

```mermaid
flowchart LR
    subgraph SRV["ldap.ies.local — 192.168.100.10"]
        LDAP["slapd<br>identidades<br>StartTLS 389 / LDAPS 636"]
        KDC["KDC IES.LOCAL<br>krb5kdc 88 / kadmind 749"]
        NFS["nfsd 2049<br>/home/alumnos, /home/profesores<br>sec=krb5p"]
        SSSDS["SSSD (solo identidades)"]
        KTS[("keytab<br>nfs/ldap.ies.local")]
        NFS --- KTS
        NFS --- SSSDS
        SSSDS -- "TLS" --> LDAP
    end
    subgraph CLI["cliente.ies.local — 192.168.100.20"]
        SSSDC["SSSD<br>id: LDAP / auth: Kerberos"]
        GSSD["rpc.gssd"]
        AUTOFS["autofs<br>homes con sec=krb5p"]
        KTC[("keytab<br>host/cliente.ies.local")]
        GSSD --- KTC
    end
    SSSDC -- "1. Identidad (TLS)" --> LDAP
    SSSDC -- "2. Contraseña → TGT" --> KDC
    GSSD -- "3. Ticket nfs/" --> KDC
    AUTOFS -- "4. Datos cifrados" --> NFS
```

### 3.3. Qué ocurre al iniciar sesión

Cuando `a.garcia` inicia sesión en el cliente securizado:

```mermaid
sequenceDiagram
    autonumber
    actor A as a.garcia
    participant P as PAM + SSSD (cliente)
    participant L as LDAP (TLS)
    participant K as KDC
    participant G as rpc.gssd (cliente)
    participant N as Servidor NFS
    A->>P: Usuario y contraseña
    P->>L: ¿Quién es a.garcia? (consulta cifrada)
    L-->>P: UID 10001, GID 10000, home /home/alumnos/a.garcia
    P->>K: AS-REQ para a.garcia@IES.LOCAL
    K-->>P: TGT (solo descifrable con la contraseña correcta)
    Note over P: Contraseña correcta.<br>El TGT se guarda en /tmp/krb5cc_10001_*
    A->>N: Acceso al home (autofs lo monta)
    G->>K: TGS-REQ: ticket para nfs/ldap.ies.local
    K-->>G: Ticket de servicio
    G->>N: Petición NFS con el ticket de a.garcia
    N-->>A: Ficheros del home, cifrados con krb5p
```

1. SSSD obtiene los **datos** de la alumna de LDAP, a través de una conexión cifrada con TLS y verificando el certificado del servidor.
2. SSSD comprueba la **contraseña** pidiendo un TGT al KDC. La contraseña no viaja por la red: si el cliente consigue descifrar la respuesta del KDC, la contraseña era correcta. El TGT queda guardado en la caché de la alumna.
3. Al acceder a su home, `rpc.gssd` usa ese TGT para obtener automáticamente un **ticket de servicio** para el NFS, y todas las peticiones viajan autenticadas y cifradas.

### 3.4. Las contraseñas pasan a Kerberos

Con este diseño, el KDC (MIT Kerberos) tiene **su propia base de datos de claves**, independiente de LDAP. Las consecuencias son:

- La contraseña de cada usuario se guarda en **Kerberos**. El atributo `userPassword` de LDAP deja de usarse para iniciar sesión.
- Cada usuario del directorio necesita, además de su entrada en LDAP y de su home, un **principal** en Kerberos con el mismo nombre (apartado [11](#11-alta-de-nuevos-usuarios)).
- Los cambios de contraseña (`passwd` en el cliente) se hacen en Kerberos.

> **Nota:** Existen dos alternativas que evitan tener las cuentas en dos sitios: que el KDC guarde sus datos **dentro del propio LDAP** (paquete `krb5-kdc-ldap`), o usar un servicio que integre directorio y Kerberos de fábrica, como un controlador de dominio de Active Directory ([apartado 14](#14-la-solución-integrada-samba-como-controlador-de-dominio-de-active-directory)). La primera es bastante más compleja de configurar; la segunda es la que se usa en la mayoría de organizaciones reales.

---

## 4. Preparación del escenario

### 4.1. Instantáneas

> **Snapshot:** Antes de empezar, crear una instantánea de ambas máquinas virtuales (por ejemplo, `perfiles-ok` y `cliente-perfiles-ok`). La securización modifica la configuración de LDAP, SSSD, PAM y NFS: un error puede dejar a los usuarios sin poder iniciar sesión y conviene poder volver atrás.

### 4.2. Nombres de equipo y /etc/hosts

Kerberos identifica a los equipos y servicios **por su nombre completo** (FQDN): el servicio NFS es `nfs/ldap.ies.local` y el cliente, `host/cliente.ies.local`. Ambos equipos deben resolver esos nombres a sus **IP reales**, en ambos sentidos.

Los nombres completos ya se configuraron en el [documento 03, apartado 2.4](./03_perfiles_moviles.md#24-nombres-de-equipo-y-etchosts). Aquí solo se comprueba que siguen bien, porque con Kerberos un error en este punto impide todo lo demás.

**SERVIDOR**

Se comprueba que el servidor se llama `ldap.ies.local`, que conoce al cliente y que `/etc/hosts` **no** contiene la línea `127.0.1.1` del instalador:

```bash
root@ldap:~# cat /etc/hosts
127.0.0.1       localhost
192.168.100.10  ldap.ies.local     ldap
192.168.100.20  cliente.ies.local  cliente
root@ldap:~# hostname -f
ldap.ies.local
```

> **Importante:** Si existe una línea `127.0.1.1 ldap.ies.local ldap`, hay que **eliminarla**. Con ella, el nombre del servidor resuelve a una dirección de *loopback* y Kerberos falla con errores difíciles de diagnosticar, como `Server not found in Kerberos database`.

**CLIENTE**

Se hace la misma comprobación en el cliente:

```bash
root@cliente:~# cat /etc/hosts
127.0.0.1       localhost
192.168.100.20  cliente.ies.local  cliente
192.168.100.10  ldap.ies.local     ldap

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
root@cliente:~# hostname -f
cliente.ies.local
root@cliente:~# getent hosts ldap.ies.local
192.168.100.10  ldap.ies.local ldap
```

> **Advertencia:** Si `hostname -f` en el cliente devuelve `cliente` (sin dominio) o el nombre que puso el instalador, falta el paso del documento 03: `hostnamectl set-hostname cliente.ies.local` y `/etc/hosts` sin la línea `127.0.1.1`. Kerberos construye el nombre de cada equipo a partir de `hostname -f`, y si no coincide con su principal, el montaje fallará.

> **Nota:** Si en el documento 03 se clonó un segundo equipo (`cliente2`), conviene apagarlo durante este documento. Se volverá a crear a partir del cliente ya securizado en el [apartado 10.4](#104-movilidad-con-un-segundo-equipo).

### 4.3. Sincronización horaria

Kerberos rechaza cualquier autenticación si los relojes del cliente y del KDC difieren **más de 5 minutos**. Se comprueba en ambos equipos:

```bash
root@ldap:~# timedatectl | grep synchronized
System clock synchronized: yes
root@cliente:~# timedatectl | grep synchronized
System clock synchronized: yes
```

> **Advertencia:** Al restaurar una instantánea de una máquina virtual, su reloj vuelve a la hora en que se tomó y puede tardar un rato en corregirse. Si tras restaurar aparece el error `Clock skew too great`, basta con forzar la sincronización con `systemctl restart systemd-timesyncd` y esperar unos segundos.

---

## 5. LDAP con TLS

**TLS** (*Transport Layer Security*) es el protocolo que cifra las conexiones y permite al cliente **comprobar la identidad del servidor** mediante un **certificado**. LDAP admite dos formas de usarlo:

| Forma | Puerto | Funcionamiento |
|---|---|---|
| **StartTLS** | 389 | La conexión empieza en claro y el cliente pide pasar a TLS con la operación `StartTLS` antes de enviar nada sensible. Es la forma recomendada. |
| **LDAPS** | 636 | La conexión es TLS desde el primer momento, como HTTPS. Es la forma clásica y la que esperan algunas aplicaciones. |

Para que el cliente pueda verificar el certificado del servidor, este tiene que estar firmado por una **autoridad certificadora** (CA) en la que el cliente confíe. En la práctica se crea una CA propia del centro.

### 5.1. Autoridad certificadora y certificado del servidor

**SERVIDOR**

1. Se crea la CA en un directorio protegido de root. Su clave privada es lo más valioso de todo el proceso: quien la tenga puede emitir certificados en los que confiarán todos los equipos:

```bash
root@ldap:~# mkdir -p /root/ca && chmod 700 /root/ca && cd /root/ca
root@ldap:~/ca# openssl req -x509 -newkey rsa:4096 -nodes -days 3650 \
    -keyout ca-ies.key -out ca-ies.crt -subj "/CN=CA ies.local"
```

| Opción | Significado |
|---|---|
| `req -x509` | Genera directamente un certificado autofirmado (el de la propia CA) |
| `-newkey rsa:4096` | Crea una clave RSA nueva de 4096 bits |
| `-nodes` | No cifra la clave privada con contraseña (en producción, sí debería cifrarse) |
| `-days 3650` | Validez de 10 años |
| `-subj "/CN=CA ies.local"` | Nombre de la CA |

2. Se crea la clave y la solicitud de certificado del servidor LDAP, y se firma con la CA. El certificado debe llevar el nombre `ldap.ies.local`, porque es el que usarán los clientes para conectarse:

```bash
root@ldap:~/ca# openssl req -newkey rsa:2048 -nodes \
    -keyout ldap.ies.local.key -out ldap.ies.local.csr -subj "/CN=ldap.ies.local"
root@ldap:~/ca# openssl x509 -req -in ldap.ies.local.csr -CA ca-ies.crt -CAkey ca-ies.key \
    -CAcreateserial -days 825 -out ldap.ies.local.crt \
    -extfile <(printf "subjectAltName=DNS:ldap.ies.local\nextendedKeyUsage=serverAuth")
Certificate request self-signature ok
subject=CN=ldap.ies.local
```

| Elemento | Significado |
|---|---|
| `.key` | Clave privada del servidor. Nunca sale del servidor |
| `.csr` | Solicitud de certificado (*Certificate Signing Request*): la clave pública más el nombre |
| `.crt` | Certificado firmado por la CA |
| `subjectAltName=DNS:ldap.ies.local` | Nombre para el que es válido el certificado. Los clientes modernos comprueban este campo |
| `extendedKeyUsage=serverAuth` | El certificado solo sirve para identificar a un servidor |

3. Se instala el certificado de la CA en el almacén del sistema, para que todas las herramientas del servidor confíen en ella:

```bash
root@ldap:~/ca# cp ca-ies.crt /usr/local/share/ca-certificates/
root@ldap:~/ca# update-ca-certificates
Updating certificates in /etc/ssl/certs...
1 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
```

`update-ca-certificates` añade la CA al fichero común `/etc/ssl/certs/ca-certificates.crt` y crea el enlace `/etc/ssl/certs/ca-ies.pem`.

4. Se copian el certificado y la clave del servidor a `/etc/ldap/` y se permite que `slapd`, que se ejecuta como el usuario `openldap`, lea la clave:

```bash
root@ldap:~/ca# cp ldap.ies.local.crt ldap.ies.local.key /etc/ldap/
root@ldap:~/ca# chgrp openldap /etc/ldap/ldap.ies.local.key
root@ldap:~/ca# chmod 640 /etc/ldap/ldap.ies.local.key
root@ldap:~/ca# ls -l /etc/ldap/ldap.ies.local.*
-rw-r--r-- 1 root root     1350 dic  7 10:20 /etc/ldap/ldap.ies.local.crt
-rw-r----- 1 root openldap 1704 dic  7 10:20 /etc/ldap/ldap.ies.local.key
```

### 5.2. Configuración de TLS en slapd

**SERVIDOR**

1. La configuración de `slapd` está en el propio directorio, en la rama `cn=config`. Se crea un LDIF que indica dónde están la CA, el certificado y la clave:

```bash
root@ldap:~# nano tls.ldif
```

```ldif
dn: cn=config
replace: olcTLSCACertificateFile
olcTLSCACertificateFile: /etc/ssl/certs/ca-ies.pem
-
replace: olcTLSCertificateFile
olcTLSCertificateFile: /etc/ldap/ldap.ies.local.crt
-
replace: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/ldap/ldap.ies.local.key
```

2. Se aplica con la autenticación `EXTERNAL` de root por el socket local, la misma que se usó para administrar `cn=config` en el [documento 01](./01_ldap-slapd.md):

```bash
root@ldap:~# ldapmodify -Y EXTERNAL -H ldapi:/// -f tls.ldif
SASL/EXTERNAL authentication started
SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
SASL SSF: 0
modifying entry "cn=config"
```

3. Para ofrecer también LDAPS (puerto 636), se añade `ldaps:///` a los servicios de `slapd` en `/etc/default/slapd` y se reinicia:

```bash
root@ldap:~# nano /etc/default/slapd
```

```text
SLAPD_SERVICES="ldap:/// ldapi:/// ldaps:///"
```

```bash
root@ldap:~# systemctl restart slapd
root@ldap:~# ss -tlnp | grep slapd
LISTEN 0      2048         0.0.0.0:389        0.0.0.0:*    users:(("slapd",pid=2311,fd=8))
LISTEN 0      2048         0.0.0.0:636        0.0.0.0:*    users:(("slapd",pid=2311,fd=10))
LISTEN 0      2048            [::]:389           [::]:*    users:(("slapd",pid=2311,fd=9))
LISTEN 0      2048            [::]:636           [::]:*    users:(("slapd",pid=2311,fd=11))
```

4. Se prueban las dos formas de conexión cifrada. La opción `-ZZ` exige StartTLS y falla si no se consigue:

```bash
root@ldap:~# ldapwhoami -x -ZZ -H ldap://ldap.ies.local
anonymous
root@ldap:~# ldapwhoami -x -H ldaps://ldap.ies.local
anonymous
```

> **Importante:** Con TLS hay que conectarse **siempre por el nombre** que figura en el certificado (`ldap.ies.local`), no por la IP ni por `localhost`. Si se usa otro nombre, la verificación del certificado falla, y es correcto que falle: es precisamente lo que impide que otro equipo se haga pasar por el servidor.

### 5.3. Exigir cifrado para las contraseñas

Tener TLS disponible no basta: hay que impedir que una contraseña pueda enviarse **sin** cifrar. La opción `olcSecurity: simple_bind=128` obliga a que toda autenticación simple (con DN y contraseña) se haga sobre una conexión cifrada con una fuerza de al menos 128 bits.

**SERVIDOR**

```bash
root@ldap:~# nano seguridad.ldif
```

```ldif
dn: cn=config
replace: olcSecurity
olcSecurity: simple_bind=128
```

```bash
root@ldap:~# ldapmodify -Y EXTERNAL -H ldapi:/// -f seguridad.ldif
SASL/EXTERNAL authentication started
SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
SASL SSF: 0
modifying entry "cn=config"
```

Se comprueba que una autenticación sin cifrar se rechaza y que con StartTLS funciona:

```bash
root@ldap:~# ldapwhoami -x -D "cn=admin,dc=ies,dc=local" -W -H ldap://localhost
Enter LDAP Password:
ldap_bind: Confidentiality required (13)
	additional info: confidentiality required
root@ldap:~# ldapwhoami -x -ZZ -D "cn=admin,dc=ies,dc=local" -W -H ldap://ldap.ies.local
Enter LDAP Password:
dn:cn=admin,dc=ies,dc=local
```

> **Importante:** A partir de ahora, las órdenes del [documento 01](./01_ldap-slapd.md) que se autentican como administrador (`ldapadd`, `ldapmodify`, `ldapdelete`, `ldappasswd` con `-x -D ... -H ldap://localhost`) deben usar **`-ZZ -H ldap://ldap.ies.local`**. Las que usan `-Y EXTERNAL -H ldapi:///` no cambian, porque el socket local no sale del equipo.

> **Nota:** Si se usa LAM, hay que modificar su perfil de servidor (*Configuración de LAM > Editar perfiles del servidor*): en *Dirección del servidor* se escribe `ldap://ldap.ies.local` y en *Activar TLS* se elige `sí`. LAM confiará en el certificado porque la CA ya está en el almacén del sistema. Conviene, además, servir LAM por HTTPS, ya que por HTTP la contraseña del administrador viaja en claro entre el navegador y el servidor.

### 5.4. Confianza en la autoridad certificadora desde el cliente

**CLIENTE**

1. El cliente necesita el certificado de la CA (no su clave, que nunca sale del servidor). Se copia desde el servidor con `scp`:

```bash
root@cliente:~# scp usuario@ldap.ies.local:/usr/local/share/ca-certificates/ca-ies.crt /usr/local/share/ca-certificates/
usuario@ldap.ies.local's password:
ca-ies.crt                                    100% 1801     1.2MB/s   00:00
root@cliente:~# update-ca-certificates
Updating certificates in /etc/ssl/certs...
1 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
```

> **Nota:** `scp` necesita el servidor SSH en `ldap.ies.local`. Si no está instalado, el certificado puede copiarse a mano: es un fichero de texto que empieza por `-----BEGIN CERTIFICATE-----`; basta con mostrarlo con `cat` en el servidor y pegarlo en el mismo fichero del cliente con `nano`.

2. Se comprueba la conexión cifrada desde el cliente:

```bash
root@cliente:~# ldapsearch -x -ZZ -LLL -H ldap://ldap.ies.local -b "dc=ies,dc=local" -s base dn
dn: dc=ies,dc=local

```

La configuración de SSSD para que use TLS se hace en el [apartado 8.3](#83-sssd-identidades-por-ldap-con-tls-y-autenticación-con-kerberos), junto con Kerberos.

---

## 6. KDC de Kerberos en el servidor

El procedimiento es el mismo que en la práctica de los apuntes de NFS ([apartado 9.11](./02_NFS.md#911-fase-2-instalación-del-kdc-en-el-servidor)), con el reino del centro: **`IES.LOCAL`**.

### 6.1. Instalación y /etc/krb5.conf

**SERVIDOR**

1. Se instalan el KDC, el servidor de administración y las herramientas de usuario:

```bash
root@ldap:~# apt install -y krb5-kdc krb5-admin-server krb5-user
```

| Pregunta del asistente | Respuesta |
|---|---|
| *Default Kerberos version 5 realm* | `IES.LOCAL` |
| *Kerberos servers for your realm* | `ldap.ies.local` |
| *Administrative server for your Kerberos realm* | `ldap.ies.local` |

> **Nota:** Es normal que al terminar la instalación aparezca un aviso de que `krb5-kdc` no ha podido arrancar: todavía no existe la base de datos del reino.

2. Se sustituye `/etc/krb5.conf` **entero** por una versión mínima. Se escribe de una vez con `tee`, que reemplaza todo el contenido del fichero:

```bash
root@ldap:~# cp -pv /etc/krb5.conf /etc/krb5.conf.orig
root@ldap:~# tee /etc/krb5.conf > /dev/null <<'EOF'
[libdefaults]
    default_realm = IES.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false

[realms]
    IES.LOCAL = {
        kdc = ldap.ies.local
        admin_server = ldap.ies.local
    }

[domain_realm]
    .ies.local = IES.LOCAL
    ies.local = IES.LOCAL
EOF
root@ldap:~# cat /etc/krb5.conf
```

> **Advertencia:** No basta con añadir este bloque al final del fichero original: quedarían dos secciones `[libdefaults]` y `[realms]`, y Kerberos podría quedarse con los valores antiguos. `cat /etc/krb5.conf` debe mostrar solo estas líneas.

### 6.2. Creación del reino

**SERVIDOR**

Se crea la base de datos del reino. La **contraseña maestra** que se pide cifra toda la base de datos y no es la de ningún usuario:

```bash
root@ldap:~# krb5_newrealm
...
Initializing database '/var/lib/krb5kdc/principal' for realm 'IES.LOCAL',
master key name 'K/M@IES.LOCAL'
You will be prompted for the database Master Password.
It is important that you NOT FORGET this password.
Enter KDC database master key:
Re-enter KDC database master key to verify:
root@ldap:~# systemctl restart krb5-kdc krb5-admin-server
root@ldap:~# systemctl is-active krb5-kdc krb5-admin-server
active
active
```

> **Advertencia:** Se deben respaldar en otro equipo la base de datos (`kdb5_util dump /root/kdc.dump`) y el fichero `/etc/krb5kdc/stash`. Si se pierden la contraseña maestra y el `stash`, la base de datos queda inservible y habría que crear el reino y todos los principales de nuevo.

> **Nota:** Si `kinit` responde `Cannot contact any KDC for realm 'IES.LOCAL'`, la petición no llega al KDC. Las causas habituales y cómo comprobarlas con `KRB5_TRACE` se explican en el [apartado 9.12 de los apuntes de NFS](./02_NFS.md#912-fase-2-principales-y-keytab-del-servidor).

### 6.3. Principales y keytab del servidor

**SERVIDOR**

1. Se crean el administrador remoto del reino, el servicio NFS del servidor y la identidad del equipo cliente:

```bash
root@ldap:~# kadmin.local
Authenticating as principal root/admin@IES.LOCAL with password.
kadmin.local:  addprinc admin/admin
No policy specified for admin/admin@IES.LOCAL; defaulting to no policy
Enter password for principal "admin/admin@IES.LOCAL":
Re-enter password for principal "admin/admin@IES.LOCAL":
Principal "admin/admin@IES.LOCAL" created.
kadmin.local:  addprinc -randkey nfs/ldap.ies.local
No policy specified for nfs/ldap.ies.local@IES.LOCAL; defaulting to no policy
Principal "nfs/ldap.ies.local@IES.LOCAL" created.
kadmin.local:  addprinc -randkey host/cliente.ies.local
No policy specified for host/cliente.ies.local@IES.LOCAL; defaulting to no policy
Principal "host/cliente.ies.local@IES.LOCAL" created.
kadmin.local:  ktadd nfs/ldap.ies.local
Entry for principal nfs/ldap.ies.local with kvno 2, encryption type aes256-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
Entry for principal nfs/ldap.ies.local with kvno 2, encryption type aes128-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
kadmin.local:  quit
```

| Principal | Para qué sirve |
|---|---|
| `admin/admin` | Administrar el reino desde otros equipos con `kadmin` |
| `nfs/ldap.ies.local` | Identidad del servicio NFS. Su clave se guarda en el keytab del servidor con `ktadd` |
| `host/cliente.ies.local` | Identidad del equipo cliente. Su clave se descargará desde el cliente (apartado [8.2](#82-keytab-del-equipo)). **Cada equipo cliente necesita el suyo** ([apartado 10.4](#104-movilidad-con-un-segundo-equipo)) |

2. Se crean los principales de **todos los usuarios del directorio**, con el mismo nombre que su `uid` de LDAP. Para no escribirlos uno a uno se usa un bucle con `kadmin.local -q`, que ejecuta una sola orden:

```bash
root@ldap:~# for u in a.garcia c.lopez l.moreno m.fernandez j.martin p.rodriguez l.sanchez; do
  kadmin.local -q "addprinc -pw abc123. $u"
done
Authenticating as principal root/admin@IES.LOCAL with password.
No policy specified for a.garcia@IES.LOCAL; defaulting to no policy
Principal "a.garcia@IES.LOCAL" created.
...
Principal "l.sanchez@IES.LOCAL" created.
```

> **Nota:** En la práctica se da a todos la misma contraseña que tenían en LDAP (`abc123.`) para no complicar las pruebas. En un entorno real cada usuario tendría la suya y se definirían **políticas de contraseñas** en Kerberos (longitud mínima, caducidad, historial) con la orden `addpol` de `kadmin`. Además, `-pw` deja la contraseña en el historial de la shell, así que solo es aceptable en un laboratorio.

> **Importante:** El nombre del principal **debe coincidir** con el `uid` del usuario en LDAP. Cuando `a.garcia@IES.LOCAL` accede al servidor NFS, este quita el reino y busca al usuario local `a.garcia` para saber su UID y sus grupos.

3. Se autoriza a `admin/admin` a administrar el reino de forma remota y se reinicia el servicio de administración:

```bash
root@ldap:~# echo '*/admin@IES.LOCAL    *' > /etc/krb5kdc/kadm5.acl
root@ldap:~# systemctl restart krb5-admin-server
```

4. Se comprueba el keytab del servidor:

```bash
root@ldap:~# klist -k
Keytab name: FILE:/etc/krb5.keytab
KVNO Principal
---- --------------------------------------------------------------------------
   2 nfs/ldap.ies.local@IES.LOCAL
   2 nfs/ldap.ies.local@IES.LOCAL
root@ldap:~# ls -l /etc/krb5.keytab
-rw------- 1 root root 180 dic  7 10:40 /etc/krb5.keytab
```

### 6.4. Prueba del KDC

**SERVIDOR**

```bash
root@ldap:~# kinit a.garcia
Password for a.garcia@IES.LOCAL:
root@ldap:~# klist
Ticket cache: FILE:/tmp/krb5cc_0
Default principal: a.garcia@IES.LOCAL

Valid starting       Expires              Service principal
07/12/26 10:45:02  07/12/26 20:45:02  krbtgt/IES.LOCAL@IES.LOCAL
	renew until 08/12/26 10:44:58
root@ldap:~# kdestroy
```

El KDC funciona: `a.garcia` obtiene su TGT. `kdestroy` borra el ticket de la caché de root.

---

## 7. El servidor NFS con Kerberos

### 7.1. El servidor tiene que conocer a los usuarios

En el [documento 03](./03_perfiles_moviles.md) el servidor no consultaba su propio LDAP: le bastaba con almacenar ficheros con UID numéricos, porque era el cliente quien declaraba los números. **Con Kerberos esto cambia.** Ahora el cliente no declara ningún UID: presenta el ticket de `a.garcia@IES.LOCAL`, y es el **servidor** quien tiene que saber que `a.garcia` es el UID 10001 y que pertenece a los grupos `alumnos` y `smr1`. Si no lo sabe, la trata como usuario anónimo y le deniega el acceso a su propio home.

Por tanto, el servidor debe ser cliente de su propio LDAP, pero **sin permitir que los usuarios del directorio inicien sesión en él**.

**SERVIDOR**

1. Se instala SSSD:

```bash
root@ldap:~# apt install -y sssd sssd-ldap libnss-sss libpam-sss
```

2. Se crea `/etc/sssd/sssd.conf`:

```bash
root@ldap:~# nano /etc/sssd/sssd.conf
```

```ini
[sssd]
domains = ies.local
services = nss, pam

[domain/ies.local]
id_provider = ldap
auth_provider = none
access_provider = deny
ldap_uri = ldap://ldap.ies.local
ldap_search_base = dc=ies,dc=local
ldap_schema = rfc2307
ldap_user_search_base = ou=usuarios,dc=ies,dc=local
ldap_group_search_base = ou=grupos,dc=ies,dc=local
ldap_id_use_start_tls = true
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/ssl/certs/ca-certificates.crt
```

| Opción | Motivo |
|---|---|
| `id_provider = ldap` | El servidor obtiene de LDAP los UID, GID y grupos de los usuarios. Es lo que necesita NFS |
| `auth_provider = none` | SSSD no comprueba contraseñas en el servidor |
| `access_provider = deny` | **Ningún** usuario del directorio puede iniciar sesión en el servidor. Las cuentas locales (`usuario`, `root`) no se ven afectadas |
| `ldap_id_use_start_tls = true` | Las consultas al directorio van cifradas con StartTLS |
| `ldap_tls_reqcert = demand` | Exige un certificado válido, firmado por una CA de confianza y con el nombre correcto. Si no lo es, no se conecta |
| `ldap_tls_cacert` | Almacén de CA de confianza, que ya incluye la CA del centro |

3. Se protegen los permisos del fichero, que SSSD exige, y se arranca el servicio:

```bash
root@ldap:~# chmod 600 /etc/sssd/sssd.conf
root@ldap:~# systemctl restart sssd
root@ldap:~# systemctl enable sssd
```

4. Se comprueba que el servidor ya conoce a los usuarios y que ahora ve los homes con nombres:

```bash
root@ldap:~# grep sss /etc/nsswitch.conf
passwd:         files systemd sss
group:          files systemd sss
shadow:         files systemd sss
...
root@ldap:~# id a.garcia
uid=10001(a.garcia) gid=10000(alumnos) grupos=10000(alumnos),30001(smr1)
root@ldap:~# ls -l /home/alumnos/
total 20
drwx------ 2 a.garcia    alumnos 4096 ago 19 18:02 a.garcia
drwx------ 2 c.lopez     alumnos 4096 ago 19 18:04 c.lopez
drwx------ 2 j.martin    alumnos 4096 ago 19 18:04 j.martin
drwx------ 2 l.moreno    alumnos 4096 ago 19 18:04 l.moreno
drwx------ 2 m.fernandez alumnos 4096 ago 19 18:04 m.fernandez
```

> **Nota:** Si `grep sss /etc/nsswitch.conf` no devuelve nada, hay que añadir `sss` al final de las líneas `passwd`, `group` y `shadow` del fichero, como se hizo en el cliente (apartado 10.5 del [documento 01](./01_ldap-slapd.md)).

### 7.2. Exportación de los homes con sec=krb5p

**SERVIDOR**

1. Se fija el dominio de traducción de identidades en `/etc/idmapd.conf` (sección `[General]`):

```bash
root@ldap:~# nano /etc/idmapd.conf
```

```ini
[General]
Domain = ies.local
```

2. Se añade `sec=krb5p` a las exportaciones del [documento 03](./03_perfiles_moviles.md) en `/etc/exports`. Se modifican las líneas existentes, sin añadir otras nuevas para los mismos directorios:

```bash
root@ldap:~# nano /etc/exports
```

```text
# Perfiles móviles - homes de los alumnos
/home/alumnos       192.168.100.0/24(rw,sync,no_subtree_check,root_squash,sec=krb5p)

# Perfiles móviles - homes de los profesores
/home/profesores    192.168.100.0/24(rw,sync,no_subtree_check,root_squash,sec=krb5p)
```

3. Se aplican las exportaciones, se reinicia el servidor NFS y se comprueba que la opción activa es `sec=krb5p`:

```bash
root@ldap:~# exportfs -ra
root@ldap:~# systemctl restart nfs-server
root@ldap:~# exportfs -v
/home/alumnos   192.168.100.0/24(sync,wdelay,hide,no_subtree_check,sec=krb5p,rw,secure,root_squash,no_all_squash)
/home/profesores
                192.168.100.0/24(sync,wdelay,hide,no_subtree_check,sec=krb5p,rw,secure,root_squash,no_all_squash)
```

> **Importante:** Si `exportfs -v` sigue mostrando `sec=sys`, el cambio no se ha aplicado y los clientes recibirán `Operation not permitted` al montar con `sec=krb5p`.

4. Se comprueba que **`gssproxy`**, el demonio que verifica los tickets de los clientes con la clave `nfs/ldap.ies.local` del keytab, está en marcha y que el kernel lo usa. En Ubuntu Server viene instalado y preconfigurado para NFS (`/etc/gssproxy/24-nfs-server.conf`):

```bash
root@ldap:~# systemctl is-active gssproxy
active
root@ldap:~# cat /proc/net/rpc/use-gss-proxy
1
```

> **Nota:** `systemctl status rpc-svcgssd` mostrará `inactive (dead)` con el aviso `ConditionPathExists=|!/run/gssproxy.pid was not met`. Es correcto: el demonio clásico `rpc.svcgssd` solo arranca cuando `gssproxy` no está funcionando. La explicación completa está en el [apartado 9.13 de los apuntes de NFS](./02_NFS.md#913-fase-2-exportación-con-seckrb5p).

> **Recuerda:** Los niveles `krb5`, `krb5i` y `krb5p` se explican en el [apartado 8.5 de los apuntes de NFS](./02_NFS.md#85-kerberos-aplicado-a-nfs). Se elige `krb5p` porque, además de autenticar, cifra el contenido de los ficheros en la red.

---

## 8. El cliente con Kerberos

### 8.1. Paquetes y /etc/krb5.conf

**CLIENTE**

1. Se instalan las herramientas de Kerberos y el proveedor de Kerberos para SSSD. El asistente hace las mismas preguntas que en el servidor y se responden igual:

```bash
root@cliente:~# apt install -y krb5-user sssd-krb5
```

2. Se deja `/etc/krb5.conf` **exactamente igual** que en el servidor ([apartado 6.1](#61-instalación-y-etckrb5conf)), con la misma orden `tee`:

```bash
root@cliente:~# cp -pv /etc/krb5.conf /etc/krb5.conf.orig
root@cliente:~# tee /etc/krb5.conf > /dev/null <<'EOF'
[libdefaults]
    default_realm = IES.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false

[realms]
    IES.LOCAL = {
        kdc = ldap.ies.local
        admin_server = ldap.ies.local
    }

[domain_realm]
    .ies.local = IES.LOCAL
    ies.local = IES.LOCAL
EOF
root@cliente:~# hostname -f
cliente.ies.local
```

> **Importante:** `hostname -f` debe devolver `cliente.ies.local` ([apartado 4.2](#42-nombres-de-equipo-y-etchosts)). `rpc.gssd` busca en el keytab la clave `host/<nombre completo del equipo>`: si el equipo conserva el nombre del instalador (por ejemplo `debian`), no la encuentra y el montaje falla con `Operation not permitted`.

3. Se fija el mismo dominio en `/etc/idmapd.conf`:

```bash
root@cliente:~# nano /etc/idmapd.conf
```

```ini
[General]
Domain = ies.local
```

### 8.2. Keytab del equipo

**CLIENTE**

1. Se descarga la clave del equipo a su keytab con `kadmin`, autenticándose como `admin/admin`. La clave se genera en el KDC y se guarda directamente en `/etc/krb5.keytab` del cliente, sin necesidad de copiar ficheros:

```bash
root@cliente:~# kadmin -p admin/admin -q "ktadd host/cliente.ies.local"
Authenticating as principal admin/admin with password.
Password for admin/admin@IES.LOCAL:
Entry for principal host/cliente.ies.local with kvno 2, encryption type aes256-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
Entry for principal host/cliente.ies.local with kvno 2, encryption type aes128-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
root@cliente:~# klist -k
Keytab name: FILE:/etc/krb5.keytab
KVNO Principal
---- --------------------------------------------------------------------------
   2 host/cliente.ies.local@IES.LOCAL
   2 host/cliente.ies.local@IES.LOCAL
```

2. Se reinicia la parte cliente de NFS para que arranque `rpc.gssd`:

```bash
root@cliente:~# systemctl restart nfs-client.target
root@cliente:~# systemctl is-active rpc-gssd
active
```

El keytab del equipo cumple dos funciones:

- **Montar los homes** como root (autofs o `/etc/fstab`), sin que haya ningún usuario con ticket.
- **Validar los tickets** de los usuarios al iniciar sesión (opción `krb5_validate` de SSSD, siguiente apartado): así el cliente comprueba que el KDC que le responde es el auténtico.

### 8.3. SSSD: identidades por LDAP con TLS y autenticación con Kerberos

**CLIENTE**

Se modifica `/etc/sssd/sssd.conf` del [documento 01](./01_ldap-slapd.md). Las identidades siguen saliendo de LDAP, ahora con TLS, y las contraseñas se comprueban con Kerberos:

```bash
root@cliente:~# cp -pv /etc/sssd/sssd.conf /etc/sssd/sssd.conf.orig
root@cliente:~# nano /etc/sssd/sssd.conf
```

```ini
[sssd]
domains = ies.local
services = nss, pam

[domain/ies.local]
id_provider = ldap
auth_provider = krb5
chpass_provider = krb5
ldap_uri = ldap://ldap.ies.local
ldap_search_base = dc=ies,dc=local
ldap_schema = rfc2307
ldap_user_search_base = ou=usuarios,dc=ies,dc=local
ldap_user_name = uid
ldap_group_search_base = ou=grupos,dc=ies,dc=local
ldap_id_use_start_tls = true
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/ssl/certs/ca-certificates.crt
krb5_server = ldap.ies.local
krb5_realm = IES.LOCAL
krb5_validate = true
cache_credentials = true
entry_cache_timeout = 300
enumerate = true
```

Cambios respecto a la configuración del documento 01:

| Opción | Antes | Ahora | Motivo |
|---|---|---|---|
| `auth_provider` | `ldap` | `krb5` | La contraseña se comprueba obteniendo un TGT del KDC. No viaja por la red y el usuario queda con su ticket para NFS |
| `chpass_provider` | `ldap` | `krb5` | `passwd` cambia la contraseña en Kerberos |
| `ldap_uri` | `ldap://192.168.100.10` | `ldap://ldap.ies.local` | TLS exige conectarse por el nombre del certificado |
| `ldap_id_use_start_tls` | `false` | `true` | Las consultas al directorio van cifradas |
| `ldap_tls_reqcert` | `never` | `demand` | Se verifica el certificado: un servidor LDAP falso sería rechazado |
| `ldap_tls_cacert` | — | Almacén del sistema | Incluye la CA del centro |
| `krb5_server`, `krb5_realm` | — | `ldap.ies.local`, `IES.LOCAL` | Dónde está el KDC y cuál es el reino |
| `krb5_validate` | — | `true` | Valida cada TGT con el keytab del equipo, para detectar un KDC falso |
| `ldap_chpass_uri`, `ldap_chpass_update_last_change`, `ldap_auth_disable_tls_never_use_in_production` | Presentes | **Eliminadas** | Ya no se envían contraseñas a LDAP |

Se vacía la caché, se reinicia SSSD y se comprueba que sigue resolviendo usuarios, ahora por TLS:

```bash
root@cliente:~# sss_cache -E
root@cliente:~# systemctl restart sssd
root@cliente:~# id a.garcia
uid=10001(a.garcia) gid=10000(alumnos) grupos=10000(alumnos),30001(smr1)
```

> **Nota:** No hay que tocar la configuración de PAM: el módulo `pam_sss` sigue siendo el mismo, solo cambia lo que SSSD hace por detrás con la contraseña. Por eso el inicio de sesión de los usuarios no cambia en absoluto para ellos.

### 8.4. Montaje de los homes con sec=krb5p

**CLIENTE**

Los montajes del [documento 03](./03_perfiles_moviles.md) ya usan el nombre del servidor (`ldap.ies.local`), que es imprescindible con Kerberos: `rpc.gssd` construye a partir de él el nombre del servicio (`nfs/ldap.ies.local`). Solo hay que añadir **`sec=krb5p`**.

**Con autofs** (configuración final del documento 03), se modifican los mapas `/etc/auto.alumnos` y `/etc/auto.profesores`:

```text
# /etc/auto.alumnos
*   -fstype=nfs4,rw,sec=krb5p   ldap.ies.local:/home/alumnos/&
```

```text
# /etc/auto.profesores
*   -fstype=nfs4,rw,sec=krb5p   ldap.ies.local:/home/profesores/&
```

```bash
root@cliente:~# systemctl restart autofs
```

**Con `/etc/fstab`** (si no se llegó a configurar autofs), las líneas quedan así:

```text
ldap.ies.local:/home/alumnos     /home/alumnos     nfs4  sec=krb5p,_netdev,x-systemd.automount,x-systemd.mount-timeout=10  0  0
ldap.ies.local:/home/profesores  /home/profesores  nfs4  sec=krb5p,_netdev,x-systemd.automount,x-systemd.mount-timeout=10  0  0
```

```bash
root@cliente:~# umount /home/alumnos /home/profesores
root@cliente:~# systemctl daemon-reload
root@cliente:~# mount -a
```

> **Importante:** Si en algún montaje se usara la IP (`192.168.100.10:/home/...`) en lugar del nombre, fallaría con `access denied by server`: el cliente pediría un ticket para un servicio con un nombre que no existe en el KDC.

> **Nota:** Si el montaje falla con `Operation not permitted`, el procedimiento para averiguar si el fallo está en el cliente o en el servidor es el del [apartado 9.14 de los apuntes de NFS](./02_NFS.md#914-fase-2-configuración-kerberos-del-cliente): se mira la caché de máquina con `klist -c /tmp/krb5ccmachine_IES.LOCAL` y, según aparezca o no el ticket `nfs/ldap.ies.local`, se revisa un lado u otro.

---

## 9. Cortafuegos y reducción de la superficie de ataque

### 9.1. NFS solo con la versión 4

Todos los montajes del escenario usan NFSv4. Mantener NFSv3 activo solo añade servicios expuestos (`rpc.mountd`, `rpc.statd`, `lockd`, con puertos dinámicos) que no se necesitan.

**SERVIDOR**

Se desactiva NFSv3 en `/etc/nfs.conf`, en la sección `[nfsd]`:

```ini
[nfsd]
vers3=n
```

```bash
root@ldap:~# systemctl restart nfs-server
root@ldap:~# cat /proc/fs/nfsd/versions
-3 +4 +4.1 +4.2
```

La salida indica las versiones desactivadas (`-`) y activas (`+`).

> **Nota:** Sin NFSv3, la orden `showmount -e` que se usaba en el [documento 03](./03_perfiles_moviles.md) deja de funcionar, porque consulta a `rpc.mountd` por la red. Es lo esperado. Para comprobar las exportaciones se usa `exportfs -v` en el servidor y `nfsstat -m` en el cliente.

### 9.2. Cortafuegos del servidor

El servidor solo debe aceptar conexiones en los puertos de los servicios que ofrece, y solo desde la red del aula:

| Puerto | Protocolo | Servicio |
|---|---|---|
| 22 | TCP | SSH (administración) |
| 88 | TCP y UDP | KDC de Kerberos |
| 464 | TCP y UDP | Cambio de contraseñas de Kerberos (`kpasswd`) |
| 749 | TCP | Administración remota de Kerberos (`kadmin`) |
| 389 | TCP | LDAP con StartTLS |
| 636 | TCP | LDAPS |
| 2049 | TCP | NFSv4 |
| 80 | TCP | LAM, si está instalado |

**SERVIDOR**

```bash
root@ldap:~# ufw allow 22/tcp
root@ldap:~# ufw allow from 192.168.100.0/24 to any port 88
root@ldap:~# ufw allow from 192.168.100.0/24 to any port 464
root@ldap:~# ufw allow from 192.168.100.0/24 to any port 749 proto tcp
root@ldap:~# ufw allow from 192.168.100.0/24 to any port 389 proto tcp
root@ldap:~# ufw allow from 192.168.100.0/24 to any port 636 proto tcp
root@ldap:~# ufw allow from 192.168.100.0/24 to any port 2049 proto tcp
root@ldap:~# ufw allow from 192.168.100.0/24 to any port 80 proto tcp
root@ldap:~# ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
root@ldap:~# ufw status numbered
```

> **Advertencia:** La regla del puerto 22 se añade **antes** de `ufw enable`. Si se activa el cortafuegos sin ella mientras se administra el servidor por SSH, la conexión se corta y solo se podrá recuperar desde la consola de la máquina virtual.

> **Nota:** El puerto 749 solo se necesita mientras se den de alta equipos desde otras máquinas con `kadmin`, como el segundo cliente del [apartado 10.4](#104-movilidad-con-un-segundo-equipo). Una vez configurados todos los clientes, puede cerrarse (`ufw delete allow from 192.168.100.0/24 to any port 749 proto tcp`) y administrar Kerberos solo desde el propio servidor con `kadmin.local`.

---

## 10. Verificación final

### 10.1. El ataque de suplantación ya no funciona

**CLIENTE**

Se reinicia antes el cliente, para partir de un equipo en el que nadie ha iniciado sesión ni tiene tickets:

```bash
root@cliente:~# reboot
```

1. Se repite el ataque del [apartado 2.1](#21-suplantación-de-identidad-por-uid):

```bash
root@cliente:~# useradd -o -u 10001 -M -s /bin/bash intruso
root@cliente:~# su - intruso
su: atención: no se puede cambiar el directorio a /home/intruso: No existe el fichero o el directorio
intruso@cliente:/root$ cat /home/alumnos/a.garcia/trabajo.txt
cat: /home/alumnos/a.garcia/trabajo.txt: Permiso denegado
intruso@cliente:/root$ exit
root@cliente:~# userdel intruso
```

El UID 10001 no tiene **ningún ticket** de Kerberos y, para obtener el de `a.garcia`, haría falta conocer su contraseña.

2. Ni siquiera root puede entrar convirtiéndose en la alumna, porque `su` ejecutado por root no pide contraseña y, por tanto, no obtiene ningún ticket:

```bash
root@cliente:~# su - a.garcia
su: atención: no se puede cambiar el directorio a /home/alumnos/a.garcia: Permiso denegado
a.garcia@cliente:/root$ exit
```

> **Importante:** Esta prueba se hace **antes** de que la alumna inicie sesión. Si `a.garcia` tuviera una sesión abierta en este mismo equipo, root podría usar su ticket, como se explica en los [riesgos que permanecen](#13-riesgos-que-permanecen). Kerberos protege frente a quien no tiene la contraseña, no frente al administrador del equipo en el que la víctima está trabajando.

```mermaid
flowchart TB
    A["root crea un usuario<br>con UID 10001"] --> B["Intenta acceder<br>al home por NFS"]
    B --> C{"¿Presenta un ticket<br>Kerberos válido<br>de a.garcia?"}
    C -->|"No lo tiene:<br>no conoce la contraseña"| D["Acceso denegado"]
    C -->|"Sí (imposible<br>sin la contraseña)"| E["Acceso concedido"]
    style D stroke:#2e7d32,stroke-width:2px
    style E stroke:#9e9e9e,stroke-width:1px,stroke-dasharray: 4 4
```

El UID pasa de ser una **credencial** (algo en lo que el servidor confía para dar acceso) a ser un simple **identificador** (una etiqueta para saber de quién es cada fichero).

### 10.2. Inicio de sesión y tickets

**CLIENTE**

1. Se inicia sesión como `a.garcia` **desde un usuario normal**, para que se le pida la contraseña:

```bash
usuario@cliente:~$ su - a.garcia
Contraseña:
a.garcia@cliente:~$ pwd
/home/alumnos/a.garcia
a.garcia@cliente:~$ cat trabajo.txt
Contenido manipulado por el intruso
a.garcia@cliente:~$ echo "Trabajo de SORE realizado en el cliente" > trabajo.txt
```

2. Se consultan sus tickets:

```bash
a.garcia@cliente:~$ klist
Ticket cache: FILE:/tmp/krb5cc_10001_rB4tQx
Default principal: a.garcia@IES.LOCAL

Valid starting       Expires              Service principal
07/12/26 11:30:04  07/12/26 21:30:04  krbtgt/IES.LOCAL@IES.LOCAL
07/12/26 11:30:05  07/12/26 21:30:04  nfs/ldap.ies.local@
	Ticket server: nfs/ldap.ies.local@IES.LOCAL
a.garcia@cliente:~$ kdestroy
a.garcia@cliente:~$ exit
```

La alumna no ha tenido que hacer nada especial: al iniciar sesión, SSSD obtuvo su **TGT** con la contraseña y, al acceder a su home, `rpc.gssd` pidió el **ticket de servicio** para el NFS.

> **Recuerda:** En la práctica de los apuntes de NFS, el ticket automático al iniciar sesión se conseguía instalando `libpam-krb5` ([apartado 9.16](./02_NFS.md#916-verificación-final)), y había que igualar la contraseña local con la de Kerberos. Aquí no hace falta ninguna de las dos cosas: **SSSD con `auth_provider = krb5` ya hace ese trabajo**, y los usuarios del directorio no tienen contraseña local, solo la de Kerberos. No debe instalarse `libpam-krb5` en este cliente: se pediría la contraseña dos veces o se obtendrían dos tickets.

> **Nota:** El nombre de la caché lleva un sufijo aleatorio (`_rB4tQx`) que añade SSSD. Puede aparecer también un ticket para `host/cliente.ies.local`, que SSSD utiliza para validar el TGT (`krb5_validate`).

3. Se comprueba el montaje:

```bash
root@cliente:~# nfsstat -m
/home/alumnos/a.garcia from ldap.ies.local:/home/alumnos/a.garcia
 Flags:	rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=krb5p,clientaddr=192.168.100.20,local_lock=none,addr=192.168.100.10
```

### 10.3. El tráfico viaja cifrado

Se repiten las capturas del [apartado 2.3](#23-tráfico-sin-cifrar) mientras `a.garcia` inicia sesión y guarda un fichero:

**SERVIDOR**

```bash
root@ldap:~# tcpdump -l -A -n -i enp0s3 'tcp port 389 or tcp port 2049' | grep -a -e "abc123" -e "SORE"
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp0s3, link-type EN10MB (Ethernet), snapshot length 262144 bytes
```

`grep` no encuentra nada: la contraseña ya no viaja (se usa Kerberos), las consultas LDAP van dentro de TLS y el contenido de los ficheros va cifrado con `krb5p`. Si se quita el `grep`, se ven pasar los paquetes, pero su contenido es ilegible.

### 10.4. Movilidad con un segundo equipo

En el [documento 03](./03_perfiles_moviles.md#63-prueba-de-movilidad-real) se demostró la movilidad clonando el cliente. Con Kerberos hay que tener en cuenta algo nuevo: **cada equipo es una identidad propia** en el reino. El clon hereda el keytab del original, que contiene la clave de `host/cliente.ies.local`; si se queda con él, su nombre (`cliente2.ies.local`) no coincide con ninguna clave del keytab y el montaje falla con `Operation not permitted`. Es el mismo error que aparece cuando un equipo conserva el nombre que le dio el instalador.

Para dar de alta un equipo nuevo hacen falta tres cosas: **su nombre**, **su principal** en el KDC y **su propio keytab**.

**CLIENTE**

1. Se apaga el cliente ya securizado y se **clona de nuevo** en VirtualBox, marcando *Generar nuevas direcciones MAC para todos los adaptadores de red*. Si existía el clon del documento 03, se elimina: es más sencillo partir de un cliente que ya tiene toda la configuración de este documento (CA, `krb5.conf`, SSSD, `idmapd.conf` y autofs) que repetirla.

**SEGUNDO CLIENTE**

2. Se arranca el clon, se le asigna la IP `192.168.100.21` en su configuración de red y se le da su nombre completo:

```bash
root@cliente:~# hostnamectl set-hostname cliente2.ies.local
root@cliente:~# nano /etc/hosts
root@cliente:~# cat /etc/hosts
127.0.0.1       localhost
192.168.100.21  cliente2.ies.local  cliente2
192.168.100.20  cliente.ies.local   cliente
192.168.100.10  ldap.ies.local      ldap
...
```

**SERVIDOR** y **CLIENTE**

3. En el servidor y en el cliente original debe estar el nuevo equipo en `/etc/hosts`. Si no se añadió ya en el documento 03, se añade ahora:

```text
192.168.100.21  cliente2.ies.local  cliente2
```

**SERVIDOR**

4. Se crea el principal del nuevo equipo:

```bash
root@ldap:~# kadmin.local -q "addprinc -randkey host/cliente2.ies.local"
Authenticating as principal root/admin@IES.LOCAL with password.
No policy specified for host/cliente2.ies.local@IES.LOCAL; defaulting to no policy
Principal "host/cliente2.ies.local@IES.LOCAL" created.
```

**SEGUNDO CLIENTE**

5. Se borra el keytab heredado del original y se descarga el propio:

```bash
root@cliente:~# rm /etc/krb5.keytab
root@cliente:~# kadmin -p admin/admin -q "ktadd host/cliente2.ies.local"
Authenticating as principal admin/admin with password.
Password for admin/admin@IES.LOCAL:
Entry for principal host/cliente2.ies.local with kvno 2, encryption type aes256-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
Entry for principal host/cliente2.ies.local with kvno 2, encryption type aes128-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
root@cliente:~# klist -k
Keytab name: FILE:/etc/krb5.keytab
KVNO Principal
---- --------------------------------------------------------------------------
   2 host/cliente2.ies.local@IES.LOCAL
   2 host/cliente2.ies.local@IES.LOCAL
root@cliente:~# reboot
```

> **Advertencia:** En el clon **nunca** debe ejecutarse `ktadd host/cliente.ies.local`. `ktadd` genera una clave nueva cada vez: el KDC pasaría a la versión 3 (KVNO) y el keytab del cliente original, que sigue con la versión 2, dejaría de valer. El original no podría montar los homes ni validar inicios de sesión.

6. Tras el reinicio, el prompt ya muestra `cliente2`. Se inicia sesión con la misma alumna desde un usuario normal:

```bash
usuario@cliente2:~$ hostname -f
cliente2.ies.local
usuario@cliente2:~$ su - a.garcia
Contraseña:
a.garcia@cliente2:~$ cat trabajo.txt
Trabajo de SORE realizado en el cliente
a.garcia@cliente2:~$ klist | grep -e Default -e nfs
Default principal: a.garcia@IES.LOCAL
07/12/26 11:52:40  07/12/26 21:52:30  nfs/ldap.ies.local@
a.garcia@cliente2:~$ exit
usuario@cliente2:~$ nfsstat -m | grep -o "sec=[a-z0-9]*"
sec=krb5p
```

El fichero guardado desde el primer equipo está disponible en el segundo, con la misma contraseña, un ticket propio en cada equipo y el tráfico cifrado: el perfil móvil funciona también en el escenario securizado.

> **Recuerda:** Cada equipo nuevo del aula necesita estos mismos pasos: nombre completo, entrada en `/etc/hosts` (o en el DNS, en una red real), principal `host/` en el KDC y su propio keytab. Un keytab nunca se copia de un equipo a otro: es la «contraseña» de ese equipo.

### 10.5. Lista de comprobación

| Comprobación | Dónde | Orden | Resultado esperado |
|---|---|---|---|
| LDAP con TLS | Cliente | `ldapsearch -x -ZZ -LLL -H ldap://ldap.ies.local -b dc=ies,dc=local -s base dn` | `dn: dc=ies,dc=local` |
| Contraseñas sin cifrar rechazadas | Servidor | `ldapwhoami -x -D cn=admin,dc=ies,dc=local -W -H ldap://localhost` | `Confidentiality required (13)` |
| KDC operativo | Cliente | `kinit a.garcia` y `klist` | TGT `krbtgt/IES.LOCAL` |
| Keytabs | Ambos | `klist -k` | `nfs/ldap.ies.local` en el servidor, `host/cliente.ies.local` en el cliente |
| Servidor conoce a los usuarios | Servidor | `id a.garcia` | UID 10001 |
| Usuarios del directorio no entran en el servidor | Servidor | `su - a.garcia` desde `usuario` | Acceso denegado |
| Exportación con Kerberos | Servidor | `exportfs -v` | `sec=krb5p` |
| Montaje con Kerberos | Cliente | `nfsstat -m` | `sec=krb5p` |
| Suplantación bloqueada | Cliente | Usuario con UID 10001 sin ticket | `Permiso denegado` |
| Solo NFSv4 | Servidor | `cat /proc/fs/nfsd/versions` | `-3 +4 +4.1 +4.2` |
| Cortafuegos | Servidor | `ufw status` | Solo los puertos de la tabla del apartado 9.2 |
| Segundo equipo | `cliente2` | `klist -k` y `su - a.garcia` desde `usuario` | `host/cliente2.ies.local`; la alumna ve sus ficheros con `sec=krb5p` |

---

## 11. Alta de nuevos usuarios

Con el escenario securizado, dar de alta un usuario requiere **tres pasos** en el servidor:

| Paso | Qué se hace | Dónde se explica |
|---|---|---|
| 1. Identidad | Crear su entrada en LDAP con su `uidNumber`, `gidNumber` y `homeDirectory`, con un LDIF o desde LAM | [Documento 01](./01_ldap-slapd.md) |
| 2. Home | Crear su directorio en el servidor, copiar `/etc/skel` y asignar su UID y GID | [Documento 03, apartado 3.2](./03_perfiles_moviles.md#32-creación-de-los-homes-en-el-servidor) |
| 3. Contraseña | Crear su principal en Kerberos con el mismo nombre que su `uid` | Este apartado |

Por ejemplo, para una nueva alumna `s.diaz`:

```bash
root@ldap:~# kadmin.local -q "addprinc s.diaz"
Authenticating as principal root/admin@IES.LOCAL with password.
No policy specified for s.diaz@IES.LOCAL; defaulting to no policy
Enter password for principal "s.diaz@IES.LOCAL":
Re-enter password for principal "s.diaz@IES.LOCAL":
Principal "s.diaz@IES.LOCAL" created.
```

Del mismo modo, al dar de **baja** a un usuario hay que eliminar también su principal (`kadmin.local -q "delprinc s.diaz"`); si no, podría seguir obteniendo tickets.

> **Importante:** Un usuario que exista en LDAP pero no en Kerberos aparecerá en el cliente (`id s.diaz` funciona), pero **no podrá iniciar sesión**. Y uno que exista en Kerberos pero no en LDAP podrá obtener tickets, pero ningún equipo sabrá cuál es su UID ni su home.

> **Nota:** Dar de alta un **equipo** nuevo es un procedimiento distinto: nombre completo, principal `host/` y keytab propio. Se explica en el [apartado 10.4](#104-movilidad-con-un-segundo-equipo).

---

## 12. Problemas frecuentes y diagnóstico

| Síntoma | Causa habitual | Comprobación y solución |
|---|---|---|
| `kinit: Cannot contact any KDC for realm 'IES.LOCAL'` | La petición no llega al KDC: `krb5.conf` con secciones duplicadas, el servidor no tiene realmente la IP `.10`, otra máquina con la misma IP o puerto 88 cerrado | `KRB5_TRACE=/dev/stdout kinit ...` (no aparece `Received answer`); `cat /etc/krb5.conf`, `ip -c a` en el servidor, `ufw status` |
| `kinit: Clock skew too great` | Los relojes difieren más de 5 minutos | `timedatectl` en ambos equipos; `systemctl restart systemd-timesyncd` |
| `Server not found in Kerberos database` | El nombre del servicio no coincide con un principal: montaje por IP, línea `127.0.1.1` en `/etc/hosts` o principal mal escrito | `getent hosts ldap.ies.local`, revisar `/etc/hosts` y `kadmin.local -q listprincs` |
| `mount.nfs4: access denied by server` | Falta el keytab del cliente, `rpc-gssd` no está activo o el montaje no indica `sec=krb5p` | `klist -k`, `systemctl status rpc-gssd`, `journalctl -u rpc-gssd` |
| `mount.nfs4: Operation not permitted` | El servidor rechaza el ticket o no ofrece Kerberos: exportación aún con `sec=sys`, `gssproxy` parado, KVNO distinto entre keytab y KDC, o el equipo no se llama como su principal (nombre del instalador, o un clon que conserva el nombre o el keytab de otro equipo) | En el cliente, `klist -c /tmp/krb5ccmachine_IES.LOCAL` (si aparece el ticket `nfs/...`, el fallo está en el servidor); en el servidor, `exportfs -v`, `systemctl is-active gssproxy`, `klist -k` |
| El usuario entra pero su home da `Permiso denegado` | No tiene ticket (por ejemplo, se usó `su` desde root) o caducó | `klist` como el usuario; `kinit` para obtenerlo de nuevo |
| Los ficheros aparecen como `nobody` | El `Domain` de `/etc/idmapd.conf` no coincide, o el servidor no conoce al usuario | Comparar `Domain` en ambos equipos; `id usuario` en el servidor |
| Nadie puede iniciar sesión en el cliente | SSSD no conecta con LDAP (certificado) o con el KDC | `journalctl -u sssd`, ficheros de `/var/log/sssd/`; `ldapsearch -x -ZZ ...` desde el cliente |
| `TLS: hostname does not match` o fallo de certificado | Se conecta por IP o por un nombre distinto del certificado, o falta la CA | Usar `ldap.ies.local`; comprobar que `ca-ies.crt` está en `/usr/local/share/ca-certificates/` |
| `ldap_bind: Confidentiality required (13)` | Autenticación simple sin cifrar | Añadir `-ZZ` y usar `-H ldap://ldap.ies.local` |
| `passwd` no cambia la contraseña | Puerto 464 cerrado o `chpass_provider` incorrecto | `ufw status`, revisar `sssd.conf` |

Herramientas de diagnóstico útiles:

```bash
root@ldap:~# journalctl -u krb5-kdc -f            # Peticiones que recibe el KDC
root@ldap:~# journalctl -u slapd -f               # Conexiones LDAP
root@cliente:~# journalctl -u rpc-gssd -f         # Obtención de tickets para NFS
root@cliente:~# journalctl -u sssd -f             # Inicio de sesión
root@cliente:~# KRB5_TRACE=/dev/stdout kinit a.garcia   # Traza detallada de Kerberos
```

> **Recuerda:** Cada vez que se cambia la configuración de SSSD conviene vaciar su caché con `sss_cache -E`, para no confundir los datos antiguos con los nuevos.

---

## 13. Riesgos que permanecen

Ninguna configuración es invulnerable. Tras la securización, el escenario sigue teniendo estos puntos débiles, que un administrador debe conocer:

| Riesgo | Explicación | Cómo mitigarlo |
|---|---|---|
| Root de un equipo con sesiones abiertas | Root puede leer las cachés de tickets (`/tmp/krb5cc_*`) de los usuarios que tengan sesión en **ese** equipo y usarlas hasta que caduquen. Además, el kernel del cliente conserva el contexto de seguridad NFS ya establecido para cada UID hasta que caduca el ticket, aunque el usuario haya cerrado la sesión o ejecutado `kdestroy` | Equipos de aula sin privilegios de administrador para los alumnos; tickets de duración moderada; `kdestroy` al cerrar la sesión |
| El servidor es un punto único | LDAP, KDC y NFS están en la misma máquina: si cae o se compromete, cae todo | En producción, separar servicios y tener un KDC secundario |
| Base de datos de Kerberos y keytabs | Quien obtenga `/etc/krb5.keytab` o la base de datos del KDC puede suplantar servicios o usuarios | Permisos `600`, copias de seguridad cifradas (`kdb5_util dump`), acceso restringido al servidor |
| Lectura anónima del directorio | Cualquier equipo puede seguir consultando LDAP de forma anónima, aunque sin contraseñas | Restringir con ACL la lectura anónima y dar a SSSD un usuario de consulta |
| LAM por HTTP | La contraseña del administrador viaja en claro hasta LAM | Servir LAM por HTTPS |
| Contraseñas débiles | Kerberos protege la contraseña en la red, pero no si es fácil de adivinar | Políticas de contraseñas en Kerberos (`addpol`) |

---

## 14. La solución integrada: Samba como controlador de dominio de Active Directory

A lo largo de estos documentos se han montado por separado las piezas que necesita una red bien administrada:

- **OpenLDAP** para centralizar las identidades ([documento 01](./01_ldap-slapd.md)).
- **NFS** para compartir ficheros y ofrecer perfiles móviles ([documentos 02](./02_NFS.md) y [03](./03_perfiles_moviles.md)).
- **Kerberos** y **TLS** para autenticar de forma fuerte y cifrar las comunicaciones (este documento).

Cada servicio resuelve su parte, pero **integrarlos y mantenerlos coordinados es laborioso**: como se ha visto, cada usuario necesita una entrada en LDAP, un home y un principal en Kerberos; hay que gestionar certificados, keytabs, SSSD y PAM en cada equipo. Y aún falta dar servicio a los equipos Windows, que se abordará con Samba en el [documento 05](./05_samba.md).

Existe una forma de tener **todas estas piezas trabajando juntas e integradas de fábrica**: un servidor **Samba como controlador de dominio de Active Directory** (AD DC). Desde la versión 4, Samba puede comportarse como un controlador de dominio de Windows, y lo consigue porque reúne en su interior los servicios estudiados:

```mermaid
flowchart TB
    subgraph ADDC["Samba como Controlador de Dominio de Active Directory"]
        K["Kerberos (KDC)<br>autenticación con tickets"]
        L["LDAP<br>directorio de usuarios y grupos"]
        S["Samba / SMB<br>compartición de archivos e impresoras"]
        D["DNS<br>localización de los servicios"]
    end
    W["Clientes Windows"] --> ADDC
    U["Clientes Linux"] --> ADDC
```

| Pieza montada por separado en el curso | Su equivalente dentro del dominio AD |
|---|---|
| OpenLDAP (documento 01) | El directorio interno del controlador de dominio |
| Kerberos (documentos 02 y 04) | La autenticación por defecto del dominio, con una única contraseña por usuario |
| Perfiles móviles con NFS (documento 03) | Los perfiles móviles y carpetas personales del dominio |
| Samba en grupo de trabajo (documento 05) | La compartición de recursos del dominio |

Haber montado cada servicio por separado tiene un enorme valor: permite **entender qué hace cada pieza por dentro**. Cuando después se administra un controlador de dominio, ya no es una caja negra, porque se sabe que ahí dentro hay un LDAP guardando los usuarios, un Kerberos emitiendo tickets y un servidor de ficheros sirviendo los datos.

> **Nota:** La instalación de un controlador de dominio con Samba se desarrolla en los [apuntes de ampliación de Samba como controlador de dominio](./ampliacion_samba/samba_ad_dc.md), y la de Active Directory con Windows Server es el contenido de las siguientes unidades del módulo.

---

## 15. Conclusión

El escenario de LDAP con NFS y perfiles móviles era funcional, pero descansaba sobre un modelo de **confianza**: el servidor creía lo que el cliente le decía sobre quién era cada usuario, y las contraseñas y los datos viajaban en claro.

Tras la securización:

- Los usuarios **demuestran** su identidad con Kerberos; la contraseña nunca viaja por la red.
- El servidor NFS solo atiende peticiones con un **ticket válido**, y los datos viajan **cifrados** con `krb5p`.
- El directorio LDAP se consulta por **TLS** y los clientes **verifican** el certificado del servidor.
- Solo están abiertos los servicios y puertos necesarios.

> **Recuerda:** La secuencia lógica al diseñar estos servicios es la que se ha seguido en la unidad: primero la **identidad** (LDAP), después los **datos** (NFS y perfiles móviles) y, finalmente, la **autenticación fuerte y el cifrado** que protegen ambos (Kerberos y TLS). Cada capa resuelve un problema distinto y las tres se complementan.

---

## 16. Ejercicio 4.2

> **Importante:** El retraso sobre la fecha estimada de entrega supone la anulación de la misma.

Partiendo del escenario de perfiles móviles del [documento 03](./03_perfiles_moviles.md), demuestra sus debilidades y securízalo con Kerberos y TLS. En todo el ejercicio se deben realizar las pertinentes capturas de pantalla que justifiquen cada uno de los pasos.

El ejercicio debe realizarse en un documento que posteriormente debe ser convertido a formato `.pdf`, con el nombre `securizaciontunombretusapellidos.pdf`.

El documento debe constar de los siguientes elementos:

- Portada con el nombre del alumno, asignatura y curso.
- Índice de contenidos autogenerado.
- Índice de figuras autogenerado.
- Contenido propiamente dicho justificado con las capturas de pantalla.
- Bibliografía y referencias.

Pasos a realizar:

- a) Demuestra las debilidades del escenario: suplanta a `a.garcia` desde el cliente con un usuario local de UID 10001 y captura con `tcpdump` su contraseña durante un inicio de sesión. Explica por qué `root_squash` no lo impide.
- b) Configura LDAP con TLS: crea la autoridad certificadora y el certificado del servidor, activa StartTLS y LDAPS, exige cifrado para las autenticaciones simples y comprueba que una autenticación sin cifrar se rechaza.
- c) Instala el KDC, crea el reino `IES.LOCAL` y los principales del servicio NFS, del equipo cliente y de todos los usuarios del directorio.
- d) Configura el servidor NFS con Kerberos: SSSD con el inicio de sesión bloqueado, exportaciones con `sec=krb5p` y comprobación de `gssproxy`. Justifica por qué el servidor necesita conocer a los usuarios.
- e) Configura el cliente: keytab del equipo, SSSD con identidades por LDAP con TLS y autenticación con Kerberos, y montajes de los homes con `sec=krb5p`.
- f) Reduce la superficie de ataque: desactiva NFSv3 y configura el cortafuegos del servidor.
- g) Verifica la securización: el ataque del apartado a) ya no funciona, la alumna obtiene sus tickets al iniciar sesión y `tcpdump` ya no muestra ni la contraseña ni el contenido de los ficheros.
- h) Da de alta un segundo equipo (`cliente2.ies.local`) con su propio principal y keytab, y demuestra que la alumna accede a sus ficheros desde ambos.

**Ponderación de la corrección:**

| Apartado | Puntuación |
|---|---|
| a) Demostración de las debilidades | 1 punto |
| b) LDAP con TLS | 1,25 puntos |
| c) KDC, reino y principales | 1 punto |
| d) Servidor NFS con Kerberos | 1 punto |
| e) Cliente con Kerberos y TLS | 1,25 puntos |
| f) NFSv4 y cortafuegos | 0,5 puntos |
| g) Verificación de la securización | 1 punto |
| h) Segundo equipo | 0,5 puntos |
| Limpieza, orden y claridad | 2,5 puntos |
| **Total** | **10 puntos** |
