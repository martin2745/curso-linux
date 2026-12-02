# Enrutamiento y SNAT con nftables

## Índice

1. [Objetivo](#1-objetivo)
2. [Conceptos de red](#2-conceptos-de-red)
   - 2.1. [NAT: traducción de direcciones](#21-nat-traducción-de-direcciones)
   - 2.2. [SNAT y PAT: salir a Internet](#22-snat-y-pat-salir-a-internet)
   - 2.3. [DNAT: publicar un servicio](#23-dnat-publicar-un-servicio)
   - 2.4. [nftables](#24-nftables)
3. [El servidor como router](#3-el-servidor-como-router)
   - 3.1. [Activar el reenvío de paquetes](#31-activar-el-reenvío-de-paquetes)
   - 3.2. [Instalar nftables](#32-instalar-nftables)
   - 3.3. [Tabla, cadena y regla de SNAT](#33-tabla-cadena-y-regla-de-snat)
   - 3.4. [Hacer persistentes las reglas](#34-hacer-persistentes-las-reglas)
4. [Configuración de los clientes](#4-configuración-de-los-clientes)
   - 4.1. [Ubuntu Desktop](#41-ubuntu-desktop)
   - 4.2. [Windows 10](#42-windows-10)
   - 4.3. [Comprobación](#43-comprobación)
5. [Problema de las aplicaciones Snap en Ubuntu Desktop](#5-problema-de-las-aplicaciones-snap-en-ubuntu-desktop)
   - 5.1. [Qué ocurre y por qué](#51-qué-ocurre-y-por-qué)
   - 5.2. [Soluciones](#52-soluciones)
   - 5.3. [Script de aprovisionamiento sin Snap](#53-script-de-aprovisionamiento-sin-snap)

---

## 1. Objetivo

Hasta ahora, los clientes solo están conectados a la red interna y no tienen salida a Internet. En este documento el controlador de dominio se convierte también en su **router**: recibe el tráfico de los clientes por la red interna y lo reenvía hacia Internet por su adaptador NAT, sustituyendo la IP privada de cada cliente por la suya propia.

```mermaid
flowchart LR
    subgraph LAN["Red interna 192.168.100.0/24"]
        UD["ud101<br>192.168.100.7"]
        W["w101<br>192.168.100.8"]
    end
    subgraph DC["dc · router"]
        IN["enp0s8<br>192.168.100.6"]
        FW["Reenvío de paquetes<br>y SNAT con nftables"]
        OUT["enp0s3<br>10.0.2.15"]
        IN --> FW --> OUT
    end
    UD --> IN
    W --> IN
    OUT --> INET(("Internet"))
```

---

## 2. Conceptos de red

### 2.1. NAT: traducción de direcciones

Las IP de la red interna (`192.168.100.x`) son **privadas**: no son válidas en Internet, y un servidor de Internet no sabría adónde enviar sus respuestas. **NAT** (*Network Address Translation*) es la técnica por la que un router **modifica las direcciones de los paquetes** mientras los atraviesa, cambiando su IP de origen o su IP de destino.

| Tipo | Significado | Sentido del tráfico | Qué cambia | Para qué sirve |
|------|-------------|---------------------|------------|----------------|
| **SNAT** | *Source NAT* | Salida: de la red interna a Internet | La IP de **origen** | Que los equipos de la red privada naveguen |
| **DNAT** | *Destination NAT* | Entrada: de Internet a la red interna | La IP de **destino** | Publicar un servidor interno (web, SSH...) |

### 2.2. SNAT y PAT: salir a Internet

Cuando un cliente envía un paquete a Internet, el router **sustituye la IP privada de origen por la suya** y anota la conexión en su **tabla de conexiones**. Cuando llega la respuesta, consulta la tabla, deshace el cambio y la entrega al cliente que la pidió. Para Internet, el único equipo que navega es el router.

Como el router tiene una sola IP para todos los clientes, los distingue por el **puerto** de origen de cada conexión: es lo que se llama **PAT** (*Port Address Translation*). Si dos clientes usan el mismo puerto, el router cambia también el puerto de uno de ellos.

```mermaid
sequenceDiagram
    participant W as w101 (192.168.100.8)
    participant R as dc (router)
    participant G as Servidor de Internet
    W->>R: Origen 192.168.100.8:10500 · destino 142.250.185.3:443
    Note over R: SNAT: cambia el origen por 10.0.2.15<br>y anota la conexión en su tabla
    R->>G: Origen 10.0.2.15:10500 · destino 142.250.185.3:443
    G-->>R: Respuesta al destino 10.0.2.15:10500
    Note over R: Consulta la tabla: la conexión es de 192.168.100.8
    R-->>W: Respuesta al destino 192.168.100.8:10500
```

> **Recuerda:** Es como la recepción de un edificio de oficinas. Todos los empleados dejan sus cartas en recepción, que las envía con la dirección del edificio, pero anota en un cuaderno, la tabla NAT, de qué oficina era cada una. Cuando llega la respuesta, sabe a quién entregársela.

> **Nota:** En este escenario hay dos traducciones seguidas: el servidor `dc` cambia la IP del cliente por `10.0.2.15`, y después el NAT de VirtualBox cambia `10.0.2.15` por la IP del equipo anfitrión.

### 2.3. DNAT: publicar un servicio

El tráfico de las respuestas entra sin problema porque pertenece a conexiones que salieron desde dentro. Pero si alguien de fuera quiere **iniciar** una conexión con un equipo interno, por ejemplo con un servidor web en la `192.168.100.50`, el router no sabe a qué equipo entregarla. Con **DNAT**, también llamado **redirección de puertos** (*port forwarding*), se le indica: «todo lo que llegue a mi puerto 80, envíalo a la `192.168.100.50`».

En este escenario no se publica ningún servicio, así que solo se configura SNAT.

### 2.4. nftables

**nftables** es el sistema de cortafuegos del núcleo de Linux que sustituye a `iptables`: filtra los paquetes y también hace NAT, con una sintaxis más clara y con IPv4 e IPv6 en una sola herramienta. Es el sistema recomendado en las versiones actuales de Ubuntu y Debian. Se explica en detalle en el documento 44 de los apuntes de Linux.

Los paquetes que atraviesan el router pasan por varios puntos de control (*hooks*), y en cada uno se pueden aplicar reglas:

```mermaid
flowchart LR
    E["Entra el paquete<br>por enp0s8"] --> PRE["prerouting<br>aquí se hace DNAT"]
    PRE --> RT{"¿Es para el<br>propio router?"}
    RT -->|"No"| FWD["forward<br>filtrado del tránsito"]
    RT -->|"Sí"| LOC["input<br>proceso local"]
    FWD --> POST["postrouting<br>aquí se hace SNAT"]
    POST --> S["Sale el paquete<br>por enp0s3"]
```

El SNAT se hace en **postrouting**, el último punto antes de que el paquete salga, cuando ya se sabe por qué interfaz va a salir.

---

## 3. El servidor como router

**SERVIDOR**

### 3.1. Activar el reenvío de paquetes

Por defecto, Linux descarta los paquetes que no van dirigidos a él. Para que actúe como router hay que activar el **reenvío de paquetes** (*IP forwarding*). Se consulta su valor y se activa:

```bash
root@dc:~# cat /proc/sys/net/ipv4/ip_forward
0
root@dc:~# echo 1 > /proc/sys/net/ipv4/ip_forward
root@dc:~# cat /proc/sys/net/ipv4/ip_forward
1
```

> **Advertencia:** El cambio en `/proc/sys/` es inmediato, pero se pierde al reiniciar.

Para que sea permanente, se escribe en un fichero de `/etc/sysctl.d/`, que se lee en cada arranque, y se aplica con `sysctl --system`:

```bash
root@dc:~# echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/99-ip-forward.conf
root@dc:~# sysctl --system
root@dc:~# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
```

> **Nota:** En versiones antiguas de Ubuntu se descomentaba la línea `net.ipv4.ip_forward=1` del fichero `/etc/sysctl.conf`. Ese fichero ya no existe en las versiones más recientes de Ubuntu y Debian, mientras que `/etc/sysctl.d/` funciona en todas.

### 3.2. Instalar nftables

```bash
root@dc:~# apt update && apt install -y nftables
```

### 3.3. Tabla, cadena y regla de SNAT

Las reglas de `nftables` se organizan en **tablas**, que contienen **cadenas**, que contienen **reglas**.

**Tabla.** Se crea la tabla `nat` en la familia `ip` (IPv4), la que se usa por defecto:

```bash
root@dc:~# nft add table nat
root@dc:~# nft list tables
table ip nat
```

**Cadena.** Se crea en ella la cadena `postrouting`, enganchada al punto de control *postrouting*:

```bash
root@dc:~# nft add chain nat postrouting { type nat hook postrouting priority 100 \; }
root@dc:~# nft list chains
table ip nat {
        chain postrouting {
                type nat hook postrouting priority srcnat; policy accept;
        }
}
```

| Parte | Descripción |
|-------|-------------|
| `type nat` | La cadena hace traducción de direcciones |
| `hook postrouting` | Se aplica justo antes de que el paquete salga del router |
| `priority 100` | Prioridad estándar para SNAT; `nft` la muestra con su nombre, `srcnat` |
| `\;` | Se escapa el `;` para que la shell no lo interprete como fin de orden |

**Regla.** Se añade la regla de **enmascaramiento** (*masquerade*):

```bash
root@dc:~# nft add rule ip nat postrouting oifname "enp0s3" ip saddr 192.168.100.0/24 counter masquerade
root@dc:~# nft list table nat
table ip nat {
        chain postrouting {
                type nat hook postrouting priority srcnat; policy accept;
                oifname "enp0s3" ip saddr 192.168.100.0/24 counter packets 0 bytes 0 masquerade
        }
}
```

| Parte de la regla | Descripción |
|-------------------|-------------|
| `oifname "enp0s3"` | Solo los paquetes que **salen** por la interfaz NAT, la de Internet |
| `ip saddr 192.168.100.0/24` | Solo los que vienen de la red interna |
| `counter` | Cuenta los paquetes y bytes que cumplen la regla, útil para comprobar que se usa |
| `masquerade` | SNAT con la IP que tenga en ese momento la interfaz de salida |

> **Nota:** `masquerade` es una forma de SNAT que toma automáticamente la IP de la interfaz de salida. Es la adecuada cuando esa IP se obtiene por DHCP y puede cambiar, como ocurre con `enp0s3`. Si fuera fija, se podría usar `snat to 10.0.2.15`.

> **Nota:** `nft -a list ruleset` muestra todas las reglas con su número de *handle*, que permite borrar una concreta con `nft delete rule nat postrouting handle N`. La tabla entera se borra con `nft delete table nat`.

### 3.4. Hacer persistentes las reglas

Las reglas creadas con `nft` se pierden al reiniciar. El servicio `nftables` carga en cada arranque el fichero `/etc/nftables.conf`, así que se vuelcan en él las reglas actuales, precedidas de las dos líneas de cabecera que lleva ese fichero:

```bash
root@dc:~# nft list ruleset
table ip nat {
        chain postrouting {
                type nat hook postrouting priority srcnat; policy accept;
                oifname "enp0s3" ip saddr 192.168.100.0/24 counter packets 0 bytes 0 masquerade
        }
}
root@dc:~# (echo '#!/usr/sbin/nft -f'; echo 'flush ruleset'; nft list ruleset) > /etc/nftables.conf
```

| Línea de cabecera | Para qué sirve |
|-------------------|----------------|
| `#!/usr/sbin/nft -f` | Indica que el fichero es un *script* de `nft` |
| `flush ruleset` | Borra todas las reglas antes de cargar las del fichero, para que no se dupliquen si se carga varias veces |

Se habilita el servicio para que cargue las reglas en cada arranque y se reinicia para comprobar que el fichero es correcto:

```bash
root@dc:~# systemctl enable nftables
Created symlink /etc/systemd/system/sysinit.target.wants/nftables.service → /usr/lib/systemd/system/nftables.service.
root@dc:~# systemctl restart nftables
root@dc:~# nft list ruleset
```

---

## 4. Configuración de los clientes

Para que los clientes envíen su tráfico de Internet al servidor, este tiene que ser su **puerta de enlace** (*gateway*). Y para que encuentren el dominio y resuelvan los nombres de Internet, su **DNS** tiene que ser el controlador de dominio.

### 4.1. Ubuntu Desktop

**CLIENTE UBUNTU**

Se añaden a su fichero de Netplan la ruta por defecto y el DNS:

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s3:
      renderer: networkd
      dhcp4: no
      addresses:
        - 192.168.100.7/24
      routes:
        - to: default
          via: 192.168.100.6
      nameservers:
        addresses: [192.168.100.6]
        search: [instituto.local]
```

| Opción | Descripción |
|--------|-------------|
| `routes: to: default via: 192.168.100.6` | Todo el tráfico que no es de la red interna se envía al controlador de dominio |
| `nameservers: addresses: [192.168.100.6]` | El DNS es el controlador de dominio, que resuelve el dominio y reenvía el resto a Internet |
| `nameservers: search: [instituto.local]` | Dominio que se añade a los nombres cortos: `ping dc` busca `dc.instituto.local` |

```bash
root@ud101:~# netplan apply
```

> **Advertencia:** No conviene añadir `8.8.8.8` como segundo DNS. El resolvedor de Ubuntu puede usar cualquiera de los dos, y si pregunta a `8.8.8.8` por un nombre del dominio, la respuesta será que no existe. Las consultas de Internet ya las reenvía el controlador de dominio.

### 4.2. Windows 10

**CLIENTE WINDOWS**

En las propiedades del adaptador de red (*Protocolo de Internet versión 4 (TCP/IPv4)*) se completa la configuración:

| Campo | Valor |
|-------|-------|
| Dirección IP | `192.168.100.8` |
| Máscara de subred | `255.255.255.0` |
| Puerta de enlace predeterminada | `192.168.100.6` |
| Servidor DNS preferido | `192.168.100.6`, configurado ya en el documento 03 |

### 4.3. Comprobación

Desde los clientes se comprueba la salida a Internet y la resolución de nombres:

```bash
root@ud101:~# ping -c 2 8.8.8.8
root@ud101:~# ping -c 2 google.es
```

```bat
C:\Users\alumno>ping -n 2 8.8.8.8
C:\Users\alumno>ping -n 2 google.es
```

Si el `ping` a `8.8.8.8` funciona pero el de `google.es` no, el enrutamiento es correcto y falla el DNS: hay que revisar el DNS del cliente y el *forwarder* del servidor.

En el servidor, el contador de la regla de SNAT debe haber aumentado:

```bash
root@dc:~# nft list table nat
```

---

## 5. Problema de las aplicaciones Snap en Ubuntu Desktop

**CLIENTE UBUNTU**

### 5.1. Qué ocurre y por qué

Con salida a Internet, los usuarios del dominio pueden abrir el navegador. Pero en Ubuntu Desktop, Firefox se instala por defecto como **Snap**, y al abrirlo con un usuario del dominio se cierra inmediatamente, con errores de *Permission denied* o de montaje de directorios.

| Concepto | Qué es |
|----------|--------|
| **Snap** | Sistema de paquetes de Canonical. Cada aplicación se ejecuta en un entorno aislado (*sandbox*) con reglas muy estrictas, que por defecto suponen que los directorios personales están directamente en `/home/usuario` |
| **AppArmor** | Módulo de seguridad del núcleo que aplica esas reglas: si la aplicación intenta acceder a una ruta no permitida, la bloquea |

El problema es la ruta de los homes de los usuarios del dominio: con `template homedir = /home/%D/%U` (documento 04), quedan en `/home/INSTITUTO/usuario`, un nivel más abajo de lo que espera Snap, y AppArmor bloquea el acceso.

### 5.2. Soluciones

| Solución | Cómo | Cuándo usarla |
|----------|------|---------------|
| Homes directamente en `/home` | `template homedir = /home/%U` en el `smb.conf` del cliente | La más sencilla, si se decide antes de que los usuarios empiecen a crear sus homes |
| Indicar a Snap la ruta de los homes | `snap set system homedirs=/home/INSTITUTO` | Si se quiere mantener `/home/INSTITUTO`. Está disponible desde la versión 2.59 de `snapd` |
| Prescindir de Snap | *Script* del apartado 5.3: Firefox en `.deb` y Flatpak para el resto | Si se prefiere no depender de Snap en los equipos del aula |

### 5.3. Script de aprovisionamiento sin Snap

Este *script* elimina Snap, impide que se reinstale, instala Firefox como paquete `.deb` desde el repositorio del equipo de Mozilla, y deja **Flatpak**, un sistema de aplicaciones aisladas más flexible con las rutas, como alternativa para el resto del software:

```bash
#!/bin/bash

# Comprobar que se ejecuta como root
if [ "$EUID" -ne 0 ]; then
  echo "Por favor, ejecuta este script como root (sudo)."
  exit 1
fi

echo "--- INICIANDO APROVISIONAMIENTO PARA ENTORNO AD (SIN SNAP) ---"

# 1. ELIMINAR SNAP COMPLETAMENTE
# Snap da problemas con carpetas home no estándar (/home/INSTITUTO)
echo "[1/5] Eliminando paquetes Snap y el demonio snapd..."
snap remove firefox 2>/dev/null
apt purge -y snapd
rm -rf /root/snap /home/*/snap /home/INSTITUTO/*/snap
rm -rf /var/cache/snapd
apt-mark hold snapd # Evita que se reinstale con las actualizaciones

# 2. BLOQUEAR LA REINSTALACIÓN AUTOMÁTICA DE SNAP
# Prioridad negativa: APT nunca instalará snapd
echo "[2/5] Bloqueando la reinstalación de Snap..."
cat <<EOF > /etc/apt/preferences.d/nosnap.pref
Package: snapd
Pin: release a=*
Pin-Priority: -10
EOF

# 3. INSTALAR FIREFOX NATIVO (.DEB)
# Repositorio oficial del equipo de Mozilla (PPA), con prioridad sobre el de Ubuntu
echo "[3/5] Configurando Firefox nativo (.deb)..."
add-apt-repository -y ppa:mozillateam/ppa
echo '
Package: *
Pin: release o=LP-PPA-mozillateam
Pin-Priority: 1001
' > /etc/apt/preferences.d/mozilla-firefox

apt update
apt install -y firefox

# 4. HABILITAR FLATPAK (ALTERNATIVA A SNAP)
echo "[4/5] Instalando Flatpak y el repositorio Flathub..."
apt install -y flatpak gnome-software-plugin-flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# 5. PERMISOS DE FLATPAK PARA LOS HOMES DEL DOMINIO
# Cualquier aplicación Flatpak podrá leer y escribir en /home/INSTITUTO
echo "[5/5] Aplicando permisos globales para los usuarios del dominio..."
flatpak override --system --filesystem=/home/INSTITUTO

echo "--- APROVISIONAMIENTO COMPLETADO ---"
echo "Firefox está instalado como aplicación nativa."
echo "Snap se ha eliminado por completo."
echo "Flatpak tiene permisos sobre los homes del dominio en /home/INSTITUTO."
echo "Es recomendable reiniciar el equipo: sudo reboot"
```

| Bloque | Qué hace |
|--------|----------|
| 1 | Desinstala Firefox Snap y `snapd`, borra los restos y marca `snapd` como retenido con `apt-mark hold` |
| 2 | Crea una preferencia de APT con prioridad negativa para `snapd`: aunque otro paquete lo pida como dependencia, no se instalará |
| 3 | Añade el repositorio PPA de Mozilla y le da prioridad `1001`, para que su Firefox `.deb` se prefiera al paquete de Ubuntu, que solo instala el Snap |
| 4 y 5 | Instala Flatpak con el repositorio Flathub y da a todas sus aplicaciones permiso sobre `/home/INSTITUTO` |
