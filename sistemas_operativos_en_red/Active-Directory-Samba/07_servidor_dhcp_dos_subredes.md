# Servicio DHCP para varias subredes

## Índice

1. [Objetivo y escenario](#1-objetivo-y-escenario)
2. [División de la red en dos subredes](#2-división-de-la-red-en-dos-subredes)
3. [Nuevas IP del servidor](#3-nuevas-ip-del-servidor)
4. [Resolución de nombres del controlador de dominio](#4-resolución-de-nombres-del-controlador-de-dominio)
   - 4.1. [Ficheros /etc/hosts y /etc/resolv.conf](#41-ficheros-etchosts-y-etcresolvconf)
   - 4.2. [Registros DNS del dominio](#42-registros-dns-del-dominio)
5. [Servidor DHCP](#5-servidor-dhcp)
   - 5.1. [Cómo funciona DHCP](#51-cómo-funciona-dhcp)
   - 5.2. [Instalación e interfaces](#52-instalación-e-interfaces)
   - 5.3. [Fichero dhcpd.conf](#53-fichero-dhcpdconf)
   - 5.4. [Arranque del servicio](#54-arranque-del-servicio)
6. [Configuración de los clientes](#6-configuración-de-los-clientes)
   - 6.1. [Ubuntu Desktop](#61-ubuntu-desktop)
   - 6.2. [Windows 10](#62-windows-10)
7. [NAT y servidor de hora](#7-nat-y-servidor-de-hora)
8. [Zonas DNS con las RSAT](#8-zonas-dns-con-las-rsat)
9. [Comprobación final](#9-comprobación-final)

---

## 1. Objetivo y escenario

Hasta ahora, las tres máquinas compartían la red `192.168.100.0/24` con IP fijas. En este documento la red se divide en **dos subredes**, una para cada cliente, y el servidor pasa a repartir las IP por **DHCP** en las dos:

| Equipo | Antes | Después |
|--------|-------|---------|
| `dc` (Ubuntu Server) | `enp0s8`: `192.168.100.6/24` | `enp0s8`: `192.168.100.1/25` (subred 1) · `enp0s9`: `192.168.100.129/25` (subred 2) |
| `ud101` (Ubuntu Desktop) | `192.168.100.7/24` fija | Subred 1, por DHCP (`.10` a `.110`) |
| `w101` (Windows 10) | `192.168.100.8/24` fija | Subred 2, por DHCP (`.140` a `.240`) |

```mermaid
flowchart TB
    INET(("Internet"))
    subgraph DC["dc · Samba AD DC, DHCP, DNS, NTP y router"]
        NAT["enp0s3 · NAT · 10.0.2.15"]
        E8["enp0s8 · 192.168.100.1/25"]
        E9["enp0s9 · 192.168.100.129/25"]
    end
    subgraph S1["Subred 1 · 192.168.100.0/25 · red interna «subred1»"]
        UD["ud101 · DHCP: .10 a .110"]
    end
    subgraph S2["Subred 2 · 192.168.100.128/25 · red interna «subred2»"]
        W["w101 · DHCP: .140 a .240"]
    end
    INET --- NAT
    E8 --- UD
    E9 --- W
```

En VirtualBox, el servidor necesita un **tercer adaptador** conectado a una segunda red interna, y cada cliente debe estar conectado a la red interna de su subred.

> **Nota:** Separar los equipos en subredes distintas es habitual para aislar grupos de equipos (aulas, departamentos) y aplicar a cada uno su propia configuración. El servidor, que está en las dos, hace de router entre ellas.

---

## 2. División de la red en dos subredes

La red `192.168.100.0/24` tiene 256 direcciones. Con la máscara `/25` (`255.255.255.128`) se divide en dos subredes de 128 direcciones:

| | Subred 1 | Subred 2 |
|--|----------|----------|
| Dirección de red | `192.168.100.0/25` | `192.168.100.128/25` |
| Máscara | `255.255.255.128` | `255.255.255.128` |
| Direcciones útiles | `.1` a `.126` | `.129` a `.254` |
| Difusión (*broadcast*) | `.127` | `.255` |
| Puerta de enlace (el servidor) | `.1` | `.129` |
| Rango del DHCP | `.10` a `.110` | `.140` a `.240` |
| Cliente | `ud101` | `w101` |

> **Recuerda:** La primera dirección de cada subred identifica la red y la última es la de difusión: ninguna de las dos se puede asignar a un equipo. Por eso la subred 1 termina en la `.126` y la 2 empieza en la `.129`.

---

## 3. Nuevas IP del servidor

**SERVIDOR**

Se cambia el fichero de Netplan del servidor con las dos nuevas interfaces:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 192.168.100.1/25
    enp0s9:
      addresses:
        - 192.168.100.129/25
```

Tras aplicarlo con `netplan apply`, se comprueban las IP:

```bash
root@dc:~# ip -c a
...
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:a0:71:dc brd ff:ff:ff:ff:ff:ff
    inet 192.168.100.1/25 brd 192.168.100.127 scope global enp0s8
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fea0:71dc/64 scope link
       valid_lft forever preferred_lft forever
4: enp0s9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:bc:38:14 brd ff:ff:ff:ff:ff:ff
    inet 192.168.100.129/25 brd 192.168.100.255 scope global enp0s9
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:febc:3814/64 scope link
       valid_lft forever preferred_lft forever
```

La dirección de difusión (`brd`) de cada interfaz confirma la máscara `/25`: `.127` en la subred 1 y `.255` en la 2.

Si el dominio se aprovisionó limitando Samba a la red interna (documento 02, apartado 5.1), hay que añadir la nueva interfaz a la directiva `interfaces` de `/etc/samba/smb.conf` y reiniciar el servicio:

```ini
[global]
        interfaces = lo enp0s8 enp0s9
        bind interfaces only = yes
```

```bash
root@dc:~# systemctl restart samba-ad-dc
```

---

## 4. Resolución de nombres del controlador de dominio

**SERVIDOR**

El servidor ya no tiene la IP `192.168.100.6`, pero tanto sus ficheros de configuración como el DNS del dominio siguen apuntando a ella. Hay que actualizarlos **antes** de pasar los clientes a DHCP: si no, recibirán del DNS una dirección del controlador de dominio que ya no existe.

### 4.1. Ficheros /etc/hosts y /etc/resolv.conf

En `/etc/hosts`, la línea del controlador de dominio pasa a la nueva IP de la subred 1:

```bash
root@dc:~# grep dc /etc/hosts
192.168.100.1 dc.instituto.local dc
```

`/etc/resolv.conf` tiene el atributo inmutable (documento 02, apartado 2.3), así que hay que quitárselo para editarlo y volver a ponérselo después:

```bash
root@dc:~# lsattr /etc/resolv.conf
----i---------e------- /etc/resolv.conf
root@dc:~# chattr -i /etc/resolv.conf
root@dc:~# nano /etc/resolv.conf
root@dc:~# cat /etc/resolv.conf
nameserver 192.168.100.1
search instituto.local
root@dc:~# chattr +i /etc/resolv.conf
```

| Orden | Descripción |
|-------|-------------|
| `lsattr` | Muestra los atributos del fichero: la `i` indica que es inmutable |
| `chattr -i` | Quita el atributo inmutable para poder editarlo |
| `chattr +i` | Lo vuelve a poner al terminar |

### 4.2. Registros DNS del dominio

Al reiniciarse, Samba registra automáticamente en el DNS las IP de sus interfaces, pero la antigua puede quedarse en la zona. Se comprueba qué direcciones devuelve el DNS para el controlador de dominio y para el dominio:

```bash
root@dc:~# host -t A dc.instituto.local
root@dc:~# host -t A instituto.local
```

Las dos consultas deben devolver `192.168.100.1` y `192.168.100.129`. Si falta alguna de las nuevas, se añade, y si sigue apareciendo la `192.168.100.6`, se borra con `samba-tool dns`:

```bash
root@dc:~# samba-tool dns add 127.0.0.1 instituto.local dc A 192.168.100.129 -U administrator
root@dc:~# samba-tool dns delete 127.0.0.1 instituto.local dc A 192.168.100.6 -U administrator
root@dc:~# samba-tool dns delete 127.0.0.1 instituto.local @ A 192.168.100.6 -U administrator
```

| Parte de la orden | Descripción |
|-------------------|-------------|
| `add` / `delete` | Añade o borra un registro |
| `127.0.0.1` | Servidor DNS al que se conecta: el propio servidor |
| `instituto.local` | Zona DNS |
| `dc` o `@` | Nombre del registro dentro de la zona. `@` es la propia zona, es decir, `instituto.local` |
| `A 192.168.100.129` | Tipo del registro y dirección |
| `-U administrator` | Usuario del dominio con permiso para modificar el DNS |

> **Nota:** Estos mismos registros se pueden modificar de forma gráfica con el Administrador de DNS de las RSAT, como se ve en el apartado 8.

---

## 5. Servidor DHCP

### 5.1. Cómo funciona DHCP

**DHCP** (*Dynamic Host Configuration Protocol*) asigna automáticamente a cada equipo su configuración de red. El intercambio tiene cuatro mensajes, conocidos por sus iniciales como **DORA**:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor DHCP (dc)
    C->>S: DHCPDISCOVER (difusión): ¿hay algún servidor DHCP?
    S-->>C: DHCPOFFER: te ofrezco la 192.168.100.10
    C->>S: DHCPREQUEST (difusión): acepto la 192.168.100.10
    S-->>C: DHCPACK: confirmada, con máscara, puerta de enlace, DNS y dominio
```

Como los primeros mensajes son de **difusión**, no atraviesan routers: el servidor DHCP recibe las peticiones de cada subred por la interfaz conectada a ella, y así sabe de qué rango debe darle la IP.

### 5.2. Instalación e interfaces

**SERVIDOR**

Se instala el servidor DHCP de ISC:

```bash
root@dc:~# apt update && apt install -y isc-dhcp-server
```

> **Nota:** `isc-dhcp-server` dejó de mantenerse en 2022, aunque sigue en los repositorios y es el más extendido en la documentación. Su sustituto, del mismo fabricante, es **Kea** (paquete `kea-dhcp4-server`).

En `/etc/default/isc-dhcp-server` se indican las interfaces por las que debe atender peticiones:

```bash
root@dc:~# grep INTERFACESv4 /etc/default/isc-dhcp-server
INTERFACESv4="enp0s8 enp0s9"
```

Las dos interfaces de la red interna, una por subred. La interfaz NAT, `enp0s3`, no se incluye: no debe repartir IP hacia la red de VirtualBox.

### 5.3. Fichero dhcpd.conf

La configuración del servicio está en `/etc/dhcp/dhcpd.conf`. Al principio del fichero se ponen las **opciones globales**, que se aplican a todas las subredes:

```text
option domain-name "instituto.local";

default-lease-time 3600;
max-lease-time 7200;

authoritative;
```

| Directiva | Descripción |
|-----------|-------------|
| `option domain-name "instituto.local"` | Dominio que se entrega a los clientes |
| `default-lease-time 3600` | Tiempo de concesión de la IP, en segundos (1 hora), si el cliente no pide otro |
| `max-lease-time 7200` | Tiempo máximo de concesión (2 horas): después, el cliente debe renovarla |
| `authoritative` | El servidor es el DHCP oficial de estas redes: si un cliente pide renovar una IP que no corresponde a su subred, le responde con un rechazo (`DHCPNAK`) y le obliga a pedir una nueva |

Después se define cada subred:

```text
# Subred 1: 192.168.100.0/25
subnet 192.168.100.0 netmask 255.255.255.128 {
    option routers 192.168.100.1;
    option subnet-mask 255.255.255.128;
    option domain-search "instituto.local";
    option domain-name-servers 192.168.100.1;
    range 192.168.100.10 192.168.100.110;
}

# Subred 2: 192.168.100.128/25
subnet 192.168.100.128 netmask 255.255.255.128 {
    option routers 192.168.100.129;
    option subnet-mask 255.255.255.128;
    option domain-search "instituto.local";
    option domain-name-servers 192.168.100.129;
    range 192.168.100.140 192.168.100.240;
}
```

| Directiva | Descripción |
|-----------|-------------|
| `subnet ... netmask ...` | La subred y su máscara. Debe coincidir con la IP de una de las interfaces del servidor |
| `option routers` | Puerta de enlace: la IP del servidor en esa subred |
| `option subnet-mask` | Máscara que se entrega a los clientes |
| `option domain-search` | Dominio que se añade a los nombres cortos: `ping dc` busca `dc.instituto.local` |
| `option domain-name-servers` | Servidor DNS: el controlador de dominio, con su IP en esa subred. Es imprescindible para que los clientes encuentren el dominio |
| `range` | Rango de IP que se reparten. Debe estar dentro de la subred y no incluir la IP del servidor |

> **Advertencia:** El servidor DNS se indica con una **IP**, no con un nombre como `dc.instituto.local`. Con un nombre, `dhcpd` lo resuelve al arrancar y entrega la dirección que obtenga, que podría ser la de otra subred o la del adaptador NAT.

### 5.4. Arranque del servicio

```bash
root@dc:~# systemctl restart isc-dhcp-server
root@dc:~# systemctl status isc-dhcp-server
● isc-dhcp-server.service - ISC DHCP IPv4 server
     Loaded: loaded (/usr/lib/systemd/system/isc-dhcp-server.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-01-21 19:48:57 CET; 3s ago
...
ene 21 19:48:57 dc dhcpd[1480]: Listening on LPF/enp0s9/08:00:27:bc:38:14/192.168.100.128/25
ene 21 19:48:57 dc dhcpd[1480]: Listening on LPF/enp0s8/08:00:27:a0:71:dc/192.168.100.0/25
ene 21 19:48:57 dc dhcpd[1480]: Server starting service.
```

Las líneas `Listening on` confirman que atiende en las dos interfaces, cada una con su subred. Si el servicio no arranca, los errores de sintaxis de `dhcpd.conf` aparecen en `journalctl -u isc-dhcp-server`.

---

## 6. Configuración de los clientes

### 6.1. Ubuntu Desktop

**CLIENTE UBUNTU**

En VirtualBox, el adaptador del cliente se conecta a la red interna de la subred 1. En su fichero de Netplan se sustituye la configuración fija por DHCP, y se quitan la ruta y el DNS, que ahora llegan del servidor:

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s3:
      renderer: networkd
      dhcp4: true
```

Tras `netplan apply`, el cliente recibe una IP del rango `.10` a `.110`. Se comprueba la conexión con su puerta de enlace:

```bash
root@ud101:~# ping -c 4 192.168.100.1
PING 192.168.100.1 (192.168.100.1) 56(84) bytes of data.
64 bytes from 192.168.100.1: icmp_seq=1 ttl=64 time=2.77 ms
64 bytes from 192.168.100.1: icmp_seq=2 ttl=64 time=1.28 ms
64 bytes from 192.168.100.1: icmp_seq=3 ttl=64 time=1.13 ms
64 bytes from 192.168.100.1: icmp_seq=4 ttl=64 time=0.903 ms

--- 192.168.100.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
```

Las entradas fijas del controlador de dominio que se añadieron a `/etc/hosts` en el documento 04 ya no hacen falta, porque el DNS entregado por DHCP resuelve el dominio. Se borran, y queda solo:

```bash
root@ud101:~# cat /etc/hosts
127.0.0.1 localhost
127.0.1.1 ud101

# The following lines are desirable for IPv6 capable hosts
...
```

Se comprueba que el DHCP ha entregado el dominio de búsqueda y que el dominio se resuelve por DNS:

```bash
root@ud101:~# tail -1 /etc/resolv.conf
search instituto.local
root@ud101:~# ping -c 3 dc.instituto.local
...
64 bytes from instituto.local (192.168.100.1): icmp_seq=1 ttl=64 time=5.59 ms
```

### 6.2. Windows 10

**CLIENTE WINDOWS**

En VirtualBox, el adaptador se conecta a la red interna de la subred 2. En las propiedades del adaptador de red se selecciona obtener la IP y el DNS automáticamente:

![01](./imagenes/07/01.png)

Se comprueba la configuración recibida:

```bat
C:\Users\usuario>ipconfig /all

Configuración IP de Windows
   ...
   Sufijo DNS principal  . . . . . : instituto.local

Adaptador de Ethernet Ethernet:
   ...
   Dirección IPv4. . . . . . . . . . . . . . : 192.168.100.140(Preferido)
   Máscara de subred . . . . . . . . . . . . : 255.255.255.128
   Puerta de enlace predeterminada . . . . . : 192.168.100.129
   Servidor DHCP . . . . . . . . . . . . . . : 192.168.100.129
   Servidores DNS. . . . . . . . . . . . . . : 192.168.100.129
```

La IP es la primera del rango de la subred 2, y la puerta de enlace, el servidor DHCP y el DNS son la `192.168.100.129`, la IP del servidor en esa subred. Se comprueba la conexión:

```bat
C:\Users\usuario>ping 192.168.100.129

Haciendo ping a 192.168.100.129 con 32 bytes de datos:
Respuesta desde 192.168.100.129: bytes=32 tiempo=1ms TTL=64
...
```

---

## 7. NAT y servidor de hora

**SERVIDOR**

**NAT.** La regla de SNAT del [documento 05](./05_snat_con_nftables_ubuntu_server.md) enmascara el tráfico que sale de `192.168.100.0/24`, y las dos subredes `/25` están dentro de ese rango, así que **no hay que cambiar nada**: los clientes de las dos subredes ya tienen salida a Internet. Se puede comprobar en el contador de la regla:

```bash
root@dc:~# nft list table nat
table ip nat {
        chain postrouting {
                type nat hook postrouting priority srcnat; policy accept;
                oifname "enp0s3" ip saddr 192.168.100.0/24 counter packets 88 bytes 4752 masquerade
        }
}
```

> **Nota:** Si se prefiere que la regla refleje las dos subredes, se puede sustituir por `ip saddr { 192.168.100.0/25, 192.168.100.128/25 }`. El resultado es el mismo.

**Servidor de hora.** En la configuración de `chrony` del [documento 02](./02_promover_samba_AD.md), la directiva `allow 192.168.100.0/24` también incluye las dos subredes. La que hay que revisar es `bindcmdaddress 192.168.100.6`: esa IP ya no existe, y `chronyd` no podrá usarla. Se quita, o se cambia por la nueva IP del servidor:

```bash
root@dc:~# tail -4 /etc/chrony/chrony.conf
# Configuración para NTP del AD
bindcmdaddress 192.168.100.1
allow 192.168.100.0/24
ntpsigndsocket /var/lib/samba/ntp_signd
root@dc:~# systemctl restart chrony
```

> **Advertencia:** Si los clientes no pueden sincronizar la hora con el servidor, en cuanto sus relojes se desvíen más de 5 minutos Kerberos rechazará los inicios de sesión.

---

## 8. Zonas DNS con las RSAT

**CLIENTE WINDOWS**

Además de los registros del apartado 4.2, conviene crear la **zona de búsqueda inversa**, que permite resolver una IP a su nombre. Se hace con el Administrador de DNS de las RSAT ([documento 06](./06_rsat_administrar_servidor_samba.md)).

| Zona | Pregunta que responde | Ejemplo |
|------|----------------------|---------|
| Búsqueda **directa** | Tengo el nombre: ¿cuál es su IP? | `dc.instituto.local` → `192.168.100.1` |
| Búsqueda **inversa** | Tengo la IP: ¿qué nombre tiene? | `192.168.100.1` → `dc.instituto.local` |

> **Nota:** La zona inversa no es imprescindible para el dominio, pero la usan muchas herramientas de diagnóstico y de auditoría para mostrar nombres en lugar de IP.

**Registros directos.** Si los registros del controlador de dominio no se actualizaron con `samba-tool` en el apartado 4.2, se hace aquí: se edita el host `dc`, que apuntaba a `192.168.100.6`, con la IP de la subred 1, marcando *Actualizar registro del puntero (PTR) asociado*:

![02](./imagenes/07/02.png)

Y se añade un **nuevo host (A)** `dc` con la IP de la subred 2, `192.168.100.129`, para que los clientes de cualquiera de las dos subredes encuentren el controlador de dominio:

![03](./imagenes/07/03.png)

**Zona inversa.** Se crea la zona de búsqueda inversa de la red `192.168.100.x` con el asistente: zona principal, replicada en todos los servidores DNS del dominio:

![04](./imagenes/07/04.png)
![05](./imagenes/07/05.png)
![06](./imagenes/07/06.png)
![07](./imagenes/07/07.png)
![08](./imagenes/07/08.png)
![09](./imagenes/07/09.png)
![10](./imagenes/07/10.png)

Por último, se crean los registros **puntero (PTR)** de las dos IP del servidor, `192.168.100.1` y `192.168.100.129`, hacia `dc.instituto.local`:

![11](./imagenes/07/11.png)
![12](./imagenes/07/12.png)
![13](./imagenes/07/13.png)
![14](./imagenes/07/14.png)

> **Nota:** La zona inversa y sus registros también se pueden crear desde el servidor con `samba-tool dns zonecreate 127.0.0.1 100.168.192.in-addr.arpa -U administrator` y `samba-tool dns add 127.0.0.1 100.168.192.in-addr.arpa 1 PTR dc.instituto.local -U administrator`.

---

## 9. Comprobación final

**CLIENTE WINDOWS**

Se comprueba con `nslookup` que el cliente resuelve el controlador de dominio:

```bat
C:\Users\alumno>nslookup dc
Servidor:  dc.instituto.local
Address:  192.168.100.129

Nombre:  dc.instituto.local
Addresses:  192.168.100.1
          10.0.2.15
          192.168.100.129
```

> **Importante:** En esta salida aparece también la `10.0.2.15`, la IP del adaptador NAT del servidor: el dominio se aprovisionó sin limitar Samba a la red interna. Un cliente que recibiera esa dirección no podría llegar al controlador de dominio. Se elimina como se explica en el apartado 7.1 del [documento 02](./02_promover_samba_AD.md).

**CLIENTE UBUNTU**

```bash
alumno@ud101:~$ nslookup dc.instituto.local
Server:		127.0.0.53
Address:	127.0.0.53#53

dc.instituto.local	canonical name = instituto.local.
Name:	instituto.local
Address: 192.168.100.1

alumno@ud101:~$ nslookup 192.168.100.1
1.100.168.192.in-addr.arpa	name = instituto.local.
1.100.168.192.in-addr.arpa	name = dc.instituto.local.
1.100.168.192.in-addr.arpa	name = dc.
1.100.168.192.in-addr.arpa	name = instituto.

alumno@ud101:~$ ping -c3 google.es
...
64 bytes from mad41s11-in-f3.1e100.net (142.250.185.3): icmp_seq=1 ttl=116 time=55.7 ms
```

| Prueba | Qué demuestra |
|--------|---------------|
| `nslookup dc.instituto.local` | La zona directa resuelve el controlador de dominio. El servidor `127.0.0.53` es el resolvedor local de Ubuntu, que reenvía la consulta al DNS recibido por DHCP |
| `nslookup 192.168.100.1` | La zona inversa funciona: devuelve los nombres asociados a esa IP |
| `ping -c3 google.es` | El *forwarder* del DNS y el NAT siguen funcionando tras los cambios |

**SERVIDOR**

Por último, el servidor resuelve por nombre al cliente Windows, que se ha registrado en el DNS del dominio con su nueva IP:

```bash
root@dc:~# ping -c3 w101
PING w101.instituto.local (192.168.100.140) 56(84) bytes of data.
...
--- w101.instituto.local ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2069ms
```
