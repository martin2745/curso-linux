# Consideraciones iniciales y preparación del entorno

## Índice

1. [Objetivo de la serie](#1-objetivo-de-la-serie)
2. [Escenario de trabajo](#2-escenario-de-trabajo)
   - 2.1. [Escenario inicial](#21-escenario-inicial)
   - 2.2. [Escenario final](#22-escenario-final)
   - 2.3. [Recorrido por los documentos](#23-recorrido-por-los-documentos)
3. [Conceptos técnicos](#3-conceptos-técnicos)
   - 3.1. [Samba y Samba 4](#31-samba-y-samba-4)
   - 3.2. [El controlador de dominio](#32-el-controlador-de-dominio)
   - 3.3. [LDAP: el directorio](#33-ldap-el-directorio)
   - 3.4. [Kerberos: la autenticación](#34-kerberos-la-autenticación)
   - 3.5. [DNS: el servicio crítico](#35-dns-el-servicio-crítico)
   - 3.6. [DHCP y enrutamiento](#36-dhcp-y-enrutamiento)
4. [Flujo de inicio de sesión en el dominio](#4-flujo-de-inicio-de-sesión-en-el-dominio)
5. [Vías de trabajo futuro](#5-vías-de-trabajo-futuro)

---

## 1. Objetivo de la serie

En esta serie de apuntes se monta, paso a paso, un **dominio de Active Directory** con software libre: un `Ubuntu Server` con **Samba 4** actúa como **controlador de dominio** (*Domain Controller*, DC), y dos clientes, uno `Windows 10` y otro `Ubuntu Desktop`, se unen a él. Al terminar, cualquier usuario creado en el servidor puede iniciar sesión en cualquiera de los dos clientes con la misma cuenta y contraseña.

Además del dominio, el servidor asume el resto de funciones que necesita la red: hace de **router** hacia Internet, reparte direcciones por **DHCP** y ofrece **recursos compartidos** a los clientes.

| Dato | Valor en la serie |
|------|-------------------|
| Dominio DNS | `instituto.local` |
| Reino (*realm*) de Kerberos | `INSTITUTO.LOCAL` |
| Nombre NetBIOS del dominio | `INSTITUTO` |
| Nombre del controlador de dominio | `dc` (`dc.instituto.local`) |
| Clientes | `w101` (Windows 10) y `ud101` (Ubuntu Desktop) |
| Contraseña de laboratorio | `abc123.` |

> **Advertencia:** Se usa el dominio `instituto.local` por sencillez, pero en una red real no conviene usar `.local`: ese sufijo está reservado para mDNS (Avahi en Linux, Bonjour en macOS) y algunos equipos intentan resolverlo por multidifusión en lugar de preguntar al DNS. La recomendación de Samba es usar un subdominio de un dominio propio, como `ad.ies-montedavila.es`.

---

## 2. Escenario de trabajo

Las tres máquinas son virtuales, en VirtualBox. El escenario evoluciona a lo largo de la serie: empieza con una sola red interna con IP fijas y termina con dos subredes, con las IP de los clientes repartidas por DHCP.

### 2.1. Escenario inicial

Es el escenario de los documentos 01 a 06. Las tres máquinas comparten la red interna `192.168.100.0/24` con IP fijas. El servidor tiene, además, un adaptador NAT para salir a Internet.

```mermaid
flowchart TB
    INET(("Internet"))
    subgraph SRV["Ubuntu Server · dc"]
        NAT["enp0s3 · NAT de VirtualBox<br>10.0.2.15 por DHCP"]
        INT["enp0s8 · 192.168.100.6/24"]
    end
    subgraph RED["Red interna 192.168.100.0/24"]
        UD["Ubuntu Desktop · ud101<br>192.168.100.7/24"]
        W["Windows 10 · w101<br>192.168.100.8/24"]
    end
    INET --- NAT
    INT --- UD
    INT --- W
```

### 2.2. Escenario final

Es el escenario a partir del documento 07. La red se divide en dos subredes `/25`, cada una conectada a una tarjeta distinta del servidor, que hace de puerta de enlace, DNS y servidor DHCP en las dos:

```mermaid
flowchart TB
    INET(("Internet"))
    subgraph SRV["Ubuntu Server · dc"]
        NAT["enp0s3 · NAT<br>10.0.2.15"]
        S1["enp0s8 · 192.168.100.1/25"]
        S2["enp0s9 · 192.168.100.129/25"]
        SVC["Samba AD DC · DNS · Kerberos<br>DHCP · NTP · NAT con nftables"]
    end
    subgraph R1["Subred 1 · 192.168.100.0/25"]
        UD["Ubuntu Desktop · ud101<br>DHCP: .10 a .110"]
    end
    subgraph R2["Subred 2 · 192.168.100.128/25"]
        W["Windows 10 · w101<br>DHCP: .140 a .240"]
    end
    INET --- NAT
    S1 --- UD
    S2 --- W
```

| Equipo | Interfaz | Escenario inicial | Escenario final |
|--------|----------|-------------------|-----------------|
| `dc` (Ubuntu Server) | `enp0s3` (NAT) | DHCP de VirtualBox | DHCP de VirtualBox |
| `dc` (Ubuntu Server) | `enp0s8` | `192.168.100.6/24` | `192.168.100.1/25` |
| `dc` (Ubuntu Server) | `enp0s9` | No existe | `192.168.100.129/25` |
| `ud101` (Ubuntu Desktop) | `enp0s3` | `192.168.100.7/24` | DHCP, rango `.10` a `.110` |
| `w101` (Windows 10) | `Ethernet` | `192.168.100.8/24` | DHCP, rango `.140` a `.240` |

> **Nota:** La IP pública del centro no aparece en el escenario porque la salida a Internet pasa por el adaptador NAT de VirtualBox: el servidor sale con la IP `10.0.2.15`, y es VirtualBox quien la traduce después a la IP del equipo anfitrión. Para los clientes, el router es el servidor `dc`.

### 2.3. Recorrido por los documentos

| Documento | Qué se hace |
|-----------|-------------|
| [01](./01_configuracion_red_interna.md) | IP fijas en las tres máquinas y comprobación de la conectividad |
| [02](./02_promover_samba_AD.md) | Instalación de Samba y promoción del servidor a controlador de dominio |
| [03](./03_unir_windows10_dominio.md) | Unión del cliente Windows 10 al dominio |
| [04](./04_unir_ubuntu_desktop_dominio.md) | Unión del cliente Ubuntu Desktop al dominio con Winbind |
| [05](./05_snat_con_nftables_ubuntu_server.md) | El servidor como router: salida a Internet con SNAT y `nftables` |
| [06](./06_rsat_administrar_servidor_samba.md) | Administración gráfica del dominio desde Windows con las RSAT |
| [07](./07_servidor_dhcp_dos_subredes.md) | División en dos subredes y servidor DHCP |
| [08](./08_administrar_servidor_samba.md) | Administración desde la línea de órdenes e inicio de sesión en el propio servidor |
| [09](./09_recurso_compartido.md) | Recurso compartido con permisos, asignado por GPO y montado en Linux |
| [10](./10_crear_usuarios.md) | Alta y baja masiva de usuarios con *scripts* |

---

## 3. Conceptos técnicos

### 3.1. Samba y Samba 4

**Samba** es una implementación libre del protocolo **SMB** (*Server Message Block*), el que utilizan los equipos Windows para compartir archivos e impresoras en red.

Hasta la versión 3, Samba solo podía ser un servidor de ficheros o, como mucho, un controlador de dominio al estilo de **Windows NT4**. **Samba 4** dio el salto: puede actuar como un **controlador de dominio de Active Directory** (*AD DC*) completo. Para un cliente Windows, un servidor Ubuntu con Samba 4 es indistinguible de un `Windows Server`, de modo que se puede gestionar una red corporativa con software libre y sin coste de licencias.

Un controlador de dominio Samba reúne en un solo servicio, `samba-ad-dc`, todas las piezas que necesita Active Directory:

```mermaid
flowchart TB
    subgraph DC["Servicio samba-ad-dc en el servidor dc"]
        LDAP["LDAP<br>directorio de usuarios, grupos y equipos"]
        KDC["Kerberos (KDC)<br>autenticación con tickets"]
        DNS["DNS interno<br>registros SRV del dominio"]
        SMB["SMB<br>recursos sysvol y netlogon"]
    end
    W["Clientes Windows"] --> DC
    U["Clientes Linux"] --> DC
```

### 3.2. El controlador de dominio

**Promocionar** un servidor a controlador de dominio significa convertirlo en la **autoridad central** de la red:

- **Gestión centralizada:** los usuarios no se crean en cada equipo, sino una sola vez en el DC, y pueden iniciar sesión en cualquier máquina unida al dominio. Las altas, bajas y cambios de contraseña se hacen en un único sitio.
- **Seguridad y políticas:** el DC mantiene la relación de confianza con cada equipo del dominio y permite aplicar **directivas de grupo** (*Group Policy Objects*, GPO) que configuran de forma automática todos los clientes Windows.

> **Nota:** En los dominios antiguos de Windows NT4 había un controlador principal (*PDC*, *Primary Domain Controller*) y otros de reserva. En Active Directory todos los controladores son iguales y se replican entre sí; el término PDC solo sobrevive como uno de los roles internos (el emulador de PDC) que asume uno de ellos.

### 3.3. LDAP: el directorio

**LDAP** (*Lightweight Directory Access Protocol*) es el protocolo con el que se consulta y modifica la **base de datos del directorio**: un árbol jerárquico, optimizado para lecturas, donde se guardan todos los objetos del dominio (usuarios, grupos, equipos) con sus atributos.

Cada objeto se identifica por su **DN** (*Distinguished Name*), por ejemplo `CN=Juan,OU=Ventas,DC=instituto,DC=local`. Los conceptos de DN, OU y DC son los mismos que en OpenLDAP ([documento 01](../01_ldap-slapd.md) de *Sistemas operativos en red*).

Samba 4 incluye su propio servidor LDAP, que ya trae cargado el **esquema de Active Directory**. Por eso las herramientas de administración de Windows (las RSAT del documento 06) pueden leer y escribir en él directamente.

### 3.4. Kerberos: la autenticación

**Kerberos** es el protocolo que **autentica** a usuarios y equipos mediante **tickets** cifrados, sin que la contraseña viaje nunca por la red. El servidor central es el **KDC** (*Key Distribution Center*), que en este escenario está dentro de Samba, en el servidor `dc`.

1. Al iniciar sesión, el cliente demuestra al KDC que conoce la contraseña del usuario: envía unos datos cifrados con una clave que se deriva de ella, pero no la contraseña.
2. Si son correctos, el KDC le entrega un **TGT** (*Ticket Granting Ticket*), el «ticket maestro».
3. Con el TGT, el cliente pide **tickets de servicio** para cada recurso que usa (una carpeta compartida, por ejemplo), sin volver a escribir la contraseña. Es lo que se conoce como inicio de sesión único (*Single Sign-On*, SSO).

> **Importante:** Los tickets llevan marca de tiempo y caducan. Si el reloj de un cliente y el del servidor difieren en más de **5 minutos**, Kerberos rechaza la autenticación. Por eso el servidor actúa también como servidor de hora (NTP) en el documento 02.

El funcionamiento detallado de Kerberos se explica en el [documento 04](../04_seguridad_del_escenario_y_kerberos.md) de *Sistemas operativos en red*.

### 3.5. DNS: el servicio crítico

En Active Directory, el **DNS** es imprescindible: los clientes no localizan el controlador de dominio por su IP, sino preguntando al DNS por unos registros especiales, los **registros SRV**, que indican qué equipo ofrece cada servicio:

| Registro | Qué indica |
|----------|------------|
| `_ldap._tcp.instituto.local` | Qué servidor ofrece LDAP en el dominio (puerto 389) |
| `_kerberos._udp.instituto.local` | Qué servidor es el KDC de Kerberos (puerto 88) |
| `dc.instituto.local` (registro A) | La IP del controlador de dominio |

Samba incluye un **DNS interno** que crea y mantiene estos registros. Para que todo funcione, **los clientes deben usar como DNS el controlador de dominio**: si preguntan a otro servidor DNS, como `8.8.8.8`, no encontrarán el dominio y no podrán unirse a él ni iniciar sesión. Las consultas de nombres de Internet que el DC no conoce, las reenvía a un DNS externo (*forwarder*).

### 3.6. DHCP y enrutamiento

En el escenario final, el servidor asume además dos funciones de red:

- **DHCP:** reparte automáticamente a cada cliente su IP, su máscara, su puerta de enlace y, sobre todo, su **servidor DNS**, que debe ser el propio controlador de dominio (documento 07).
- **Router con NAT:** los clientes solo están conectados a la red interna. El servidor reenvía su tráfico hacia Internet y sustituye su IP privada por la suya propia (SNAT) con `nftables` (documento 05).

---

## 4. Flujo de inicio de sesión en el dominio

Todo lo anterior se pone en juego cada vez que un usuario del dominio inicia sesión en un cliente:

```mermaid
sequenceDiagram
    participant C as Cliente (w101)
    participant D as DNS (dc)
    participant K as Kerberos KDC (dc)
    participant L as LDAP (dc)
    participant S as SMB sysvol (dc)
    C->>D: ¿Dónde está el DC de instituto.local? (registros SRV)
    D-->>C: dc.instituto.local, 192.168.100.6
    C->>K: Petición de TGT para alumno (puerto 88)
    K-->>C: TGT, si la contraseña es correcta
    C->>L: Datos de la cuenta: grupos, estado (puerto 389)
    L-->>C: Cuenta activa y grupos del usuario
    C->>S: Descarga de las directivas de grupo (puerto 445)
    S-->>C: GPO aplicadas: fondo, unidades de red, restricciones
```

1. **Localización (DNS):** el cliente pregunta al DNS dónde está el controlador del dominio `instituto.local`, y el DNS responde con los registros SRV.
2. **Autenticación (Kerberos):** el cliente contacta con el KDC en el puerto 88 y, si la contraseña es correcta, recibe un TGT.
3. **Autorización (LDAP):** se consulta en el directorio si la cuenta está activa y a qué grupos pertenece el usuario.
4. **Directivas (SMB):** el cliente descarga del recurso `sysvol` las directivas de grupo y las aplica.

---

## 5. Vías de trabajo futuro

- **Automatización con Ansible:** instalar software y realizar tareas de administración en todos los clientes a la vez desde el servidor reduce los errores manuales y estandariza los despliegues.
- **Contenedores con Docker:** desplegar servicios o probar configuraciones en los clientes sin afectar al sistema base.

> **Nota:** Esta serie se irá revisando para incorporar buenas prácticas de seguridad y escalabilidad, como el cifrado de LDAP con TLS o la gestión de cuentas mediante unidades organizativas.
