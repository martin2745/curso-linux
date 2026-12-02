# Configuración de red estática y Netplan

## Índice

1. [Objetivo](#1-objetivo)
2. [Escenario de red](#2-escenario-de-red)
3. [Configuración del cliente Windows 10](#3-configuración-del-cliente-windows-10)
   - 3.1. [IP estática](#31-ip-estática)
   - 3.2. [Permitir el ping en el cortafuegos](#32-permitir-el-ping-en-el-cortafuegos)
4. [Configuración del cliente Ubuntu Desktop](#4-configuración-del-cliente-ubuntu-desktop)
5. [Configuración del servidor Ubuntu Server](#5-configuración-del-servidor-ubuntu-server)
6. [Comprobación de la conectividad](#6-comprobación-de-la-conectividad)

---

## 1. Objetivo

Antes de promocionar el servidor a controlador de dominio, las tres máquinas deben tener una **IP fija** en la red interna y deben poder comunicarse entre sí. Un controlador de dominio con una IP que cambia deja de ser localizable por los clientes, y sin conectividad básica no tiene sentido seguir con ningún otro paso.

Los conceptos del dominio (Samba, LDAP, Kerberos y DNS) se explican en el [documento 00](./00_consideraciones.md).

---

## 2. Escenario de red

Las tres máquinas virtuales están conectadas a una **red interna** de VirtualBox. Solo el servidor tiene, además, un adaptador **NAT** para salir a Internet:

| Equipo | Sistema | Adaptadores en VirtualBox | IP en la red interna |
|--------|---------|---------------------------|----------------------|
| Servidor | Ubuntu Server | Adaptador 1: NAT · Adaptador 2: red interna | `192.168.100.6/24` |
| Cliente Linux | Ubuntu Desktop | Adaptador 1: red interna | `192.168.100.7/24` |
| Cliente Windows | Windows 10 | Adaptador 1: red interna | `192.168.100.8/24` |

```mermaid
flowchart LR
    INET(("Internet"))
    subgraph SRV["Ubuntu Server"]
        A1["enp0s3 · NAT<br>10.0.2.15 por DHCP"]
        A2["enp0s8 · 192.168.100.6/24"]
    end
    UD["Ubuntu Desktop<br>enp0s3 · 192.168.100.7/24"]
    W["Windows 10<br>Ethernet · 192.168.100.8/24"]
    INET --- A1
    A2 --- UD
    A2 --- W
```

> **Nota:** De momento, los clientes no tienen salida a Internet: solo están en la red interna. En el [documento 05](./05_snat_con_nftables_ubuntu_server.md) el servidor se convierte en su router.

---

## 3. Configuración del cliente Windows 10

**CLIENTE WINDOWS**

### 3.1. IP estática

Desde un `cmd` se comprueba la configuración de red actual:

```bat
C:\Users\usuario>ipconfig

Configuración IP de Windows


Adaptador de Ethernet Ethernet:

   Sufijo DNS específico para la conexión. . :
   Vínculo: dirección IPv6 local. . . : fe80::e087:def7:7334:dea7%4
   Dirección IPv4 de configuración automática: 169.254.177.199
   Máscara de subred . . . . . . . . . . . . : 255.255.0.0
   Puerta de enlace predeterminada . . . . . :
```

La dirección `169.254.177.199` es una dirección **APIPA** (*Automatic Private IP Addressing*): Windows se la asigna a sí mismo cuando no encuentra ningún servidor DHCP. Se sustituye por la IP fija `192.168.100.8/24` desde las propiedades del adaptador (*Protocolo de Internet versión 4 (TCP/IPv4)* > *Usar la siguiente dirección IP*):

![01](./imagenes/01/01.png)

Una vez aplicados los cambios, se verifica de nuevo:

```bat
C:\Users\usuario>ipconfig

Configuración IP de Windows


Adaptador de Ethernet Ethernet:

   Sufijo DNS específico para la conexión. . :
   Vínculo: dirección IPv6 local. . . : fe80::e087:def7:7334:dea7%4
   Dirección IPv4. . . . . . . . . . . . . . : 192.168.100.8
   Máscara de subred . . . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . :
```

> **Nota:** El servidor DNS de Windows se configura en el [documento 03](./03_unir_windows10_dominio.md), justo antes de unir el equipo al dominio, porque tiene que ser el propio controlador de dominio, que todavía no existe.

### 3.2. Permitir el ping en el cortafuegos

El cortafuegos de Windows bloquea por defecto los `ping` entrantes (mensajes ICMP *echo request*). Para poder comprobar la conectividad desde el servidor y desde el cliente Ubuntu, se crea una **regla de entrada** en el *Firewall de Windows Defender con seguridad avanzada*:

![02](./imagenes/01/02.png)
![03](./imagenes/01/03.png)
![04](./imagenes/01/04.png)
![05](./imagenes/01/05.png)
![06](./imagenes/01/06.png)
![07](./imagenes/01/07.png)
![08](./imagenes/01/08.png)

La misma regla se puede crear desde PowerShell, ejecutado como administrador:

```powershell
New-NetFirewallRule -DisplayName "Permitir ping ICMPv4" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

> **Importante:** Permitir el `ping` es fundamental para diagnosticar la red entre el cliente y el servidor durante todo el despliegue.

---

## 4. Configuración del cliente Ubuntu Desktop

**CLIENTE UBUNTU**

La IP fija `192.168.100.7/24` se configura de forma persistente con **Netplan**, editando su fichero en `/etc/netplan/` y aplicando los cambios:

```bash
root@ubuntu:~# cat /etc/netplan/01-network-manager-all.yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s3:
      renderer: networkd
      dhcp4: no
      addresses:
        - 192.168.100.7/24
root@ubuntu:~# chmod 600 /etc/netplan/01-network-manager-all.yaml
root@ubuntu:~# netplan apply
```

| Opción | Descripción |
|--------|-------------|
| `renderer: NetworkManager` | En Ubuntu Desktop, por defecto, NetworkManager gestiona todas las interfaces |
| `renderer: networkd` en `enp0s3` | Esta interfaz concreta la gestiona `systemd-networkd`, de modo que su configuración la fija el fichero y no se puede cambiar por error desde el entorno gráfico |
| `dhcp4: no` | Desactiva el DHCP en la interfaz |
| `addresses` | IP fija con su máscara en notación CIDR |

> **Nota:** Netplan avisa si su fichero lo pueden leer otros usuarios; por eso se le dan permisos `600`. Si en `/etc/netplan/` hay otro fichero que también configura `enp0s3`, Netplan combina los dos. Se explica en detalle en el apartado 2.1 del [documento 01](../01_ldap-slapd.md) de *Sistemas operativos en red*.

Se comprueba la IP asignada:

```bash
root@ubuntu:~# ip -c a show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:93:c8:a9 brd ff:ff:ff:ff:ff:ff
    inet 192.168.100.7/24 brd 192.168.100.255 scope global noprefixroute enp0s3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe93:c8a9/64 scope link
       valid_lft forever preferred_lft forever
```

---

## 5. Configuración del servidor Ubuntu Server

**SERVIDOR**

El servidor tiene **dos interfaces**: `enp0s3`, conectada al NAT de VirtualBox y configurada por DHCP para salir a Internet, y `enp0s8`, con la IP fija `192.168.100.6/24` en la red interna:

```bash
root@ubuntuserver:~# cat /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 192.168.100.6/24
root@ubuntuserver:~# chmod 600 /etc/netplan/50-cloud-init.yaml
root@ubuntuserver:~# netplan apply
```

| Interfaz | Configuración | Por qué |
|----------|---------------|---------|
| `enp0s3` | `dhcp4: true` | Recibe IP, puerta de enlace y DNS del NAT de VirtualBox. Es la única salida a Internet |
| `enp0s8` | Solo `addresses` | La red interna no tiene puerta de enlace propia: si se pusiera una, el servidor intentaría salir a Internet por una red aislada |

> **Advertencia:** El fichero `50-cloud-init.yaml` lo genera cloud-init. En algunas instalaciones se regenera al arrancar y se pierden los cambios. Para evitarlo, se desactiva la configuración de red de cloud-init con `echo 'network: {config: disabled}' > /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`.

Se comprueban las dos interfaces:

```bash
root@ubuntuserver:~# ip -c a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:26:d3:d7 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic enp0s3
       valid_lft 86399sec preferred_lft 86399sec
    inet6 fe80::a00:27ff:fe26:d3d7/64 scope link
       valid_lft forever preferred_lft forever
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:a0:71:dc brd ff:ff:ff:ff:ff:ff
    inet 192.168.100.6/24 brd 192.168.100.255 scope global enp0s8
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fea0:71dc/64 scope link
       valid_lft forever preferred_lft forever
```

`enp0s3` tiene la IP `10.0.2.15`, que reparte el NAT de VirtualBox (por eso aparece `dynamic`), y `enp0s8` la IP fija `192.168.100.6`.

---

## 6. Comprobación de la conectividad

Desde el cliente Ubuntu se hace `ping` al cliente Windows, que ya admite los `ping` entrantes:

```bash
root@ubuntu:~# ping -c 4 192.168.100.8
PING 192.168.100.8 (192.168.100.8) 56(84) bytes of data.
64 bytes from 192.168.100.8: icmp_seq=1 ttl=128 time=2.17 ms
64 bytes from 192.168.100.8: icmp_seq=2 ttl=128 time=1.50 ms
64 bytes from 192.168.100.8: icmp_seq=3 ttl=128 time=0.876 ms
64 bytes from 192.168.100.8: icmp_seq=4 ttl=128 time=2.05 ms

--- 192.168.100.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3008ms
```

| Parámetro | Descripción |
|-----------|-------------|
| `-c 4` | Envía 4 paquetes y termina. Sin esta opción, `ping` no se detiene hasta pulsar `Ctrl+C` |

> **Nota:** El valor `ttl=128` de las respuestas indica que contesta un equipo Windows, que envía sus paquetes con un TTL inicial de 128. Los equipos Linux usan 64.

Hay que repetir la prueba entre todas las parejas de equipos:

| Desde | Hacia | Orden |
|-------|-------|-------|
| Servidor | Ubuntu Desktop y Windows | `ping -c 2 192.168.100.7` y `ping -c 2 192.168.100.8` |
| Ubuntu Desktop | Servidor y Windows | `ping -c 2 192.168.100.6` y `ping -c 2 192.168.100.8` |
| Windows | Servidor y Ubuntu Desktop | `ping -n 2 192.168.100.6` y `ping -n 2 192.168.100.7` |

Cuando todas las máquinas responden, la conectividad básica de red está comprobada, y se puede pasar a promocionar el servidor a controlador de dominio en el [documento 02](./02_promover_samba_AD.md).
