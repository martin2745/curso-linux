# Instalación de Ubuntu Server

## Índice

1. [Introducción](#1-introducción)
2. [Requisitos y descarga](#2-requisitos-y-descarga)
3. [Máquina virtual para Ubuntu Server](#3-máquina-virtual-para-ubuntu-server)
4. [Proceso de instalación paso a paso](#4-proceso-de-instalación-paso-a-paso)
5. [Primer arranque del sistema](#5-primer-arranque-del-sistema)
6. [Instalación del servicio SSH](#6-instalación-del-servicio-ssh)

---

## 1. Introducción

En esta parte de la unidad se instalará **Ubuntu Server 26.04 LTS**, la versión con soporte extendido (*Long Term Support*) más reciente de la distribución de Canonical.

> **Nota:** Las versiones LTS de Ubuntu se publican cada dos años (en abril de los años pares) y reciben soporte y actualizaciones de seguridad durante cinco años, por lo que son las recomendadas para servidores.

El instalador de Ubuntu Server (denominado *Subiquity*) no utiliza entorno gráfico: se maneja con el teclado, usando las flechas para desplazarse, la barra espaciadora para marcar opciones y la tecla Intro para confirmar.

---

## 2. Requisitos y descarga

La imagen ISO puede descargarse desde la página oficial:

- <https://ubuntu.com/download/server>
- <https://releases.ubuntu.com/26.04/>

Los requisitos mínimos orientativos para Ubuntu Server son muy inferiores a los de Windows Server:

- CPU de 64 bits a 1 GHz (1 núcleo).
- 1 GB de memoria RAM (se recomiendan 2 GB o más).
- 5 GB de espacio en disco (se recomiendan 25 GB o más).

> **Nota:** Al no incluir entorno gráfico, Ubuntu Server puede funcionar en hardware muy modesto. Para las prácticas se asignarán recursos holgados a la máquina virtual (4 GB de RAM y 50 GB de disco), de modo que el rendimiento no sea un problema.

---

## 3. Máquina virtual para Ubuntu Server

Al igual que con cualquier otra instalación en este curso, se crea primero una máquina virtual en VirtualBox indicando el nombre, la imagen ISO de Ubuntu Server, 4096 MB de memoria, 2 CPU y un disco de 50 GB. El resumen de la configuración es el siguiente:

![Figura 1](../imagenes/recursos/instalacion_ubuntu_server/figura-01.jpg)

*Figura 1. Resumen de la máquina virtual para instalar Ubuntu Server.*

> **Importante:** Conviene marcar la opción **Skip Unattended Installation** al crear la máquina, para que VirtualBox no automatice la instalación y podamos configurar cada paso manualmente.

---

## 4. Proceso de instalación paso a paso

El proceso completo de instalación sigue estas fases:

```mermaid
flowchart LR
    A["Idioma y teclado"] --> B["Tipo de instalación"]
    B --> C["Red y repositorio (mirror)"]
    C --> D["Particionado del disco"]
    D --> E["Perfil de usuario"]
    E --> F["Paquetes adicionales"]
    F --> G["Instalación y reinicio"]
```

La primera pantalla permite seleccionar el idioma del sistema:

![Figura 2](../imagenes/recursos/instalacion_ubuntu_server/figura-02.jpg)

*Figura 2. Selección de idioma.*

Tras el idioma y la disposición del teclado, se elige la base de la instalación: **Ubuntu Server** (instalación estándar con el conjunto habitual de paquetes) o **Ubuntu Server (minimized)**, una versión reducida pensada para sistemas donde no se va a iniciar sesión interactivamente:

![Figura 3](../imagenes/recursos/instalacion_ubuntu_server/figura-03.jpg)

*Figura 3. Elección de los componentes a instalar.*

En los pasos siguientes se configura la conexión de red y el repositorio (*mirror*) desde el que se descargarán los paquetes. El instalador comprueba que el repositorio es accesible:

![Figura 4](../imagenes/recursos/instalacion_ubuntu_server/figura-04.jpg)

*Figura 4. Configuración del repositorio.*

> **Nota:** Un *mirror* o réplica es un servidor que aloja una copia de los repositorios oficiales de paquetes de Ubuntu. Por defecto se utiliza `http://archive.ubuntu.com/ubuntu/` y no es necesario cambiarlo.

A continuación se configura el almacenamiento. La opción guiada **Use an entire disk** utiliza el disco completo y configura **LVM** (*Logical Volume Manager*), que facilita redimensionar los volúmenes en el futuro:

![Figura 5](../imagenes/recursos/instalacion_ubuntu_server/figura-05.jpg)

*Figura 5. Selección del disco durante el proceso de instalación.*

El instalador muestra entonces un resumen del sistema de archivos que se va a crear: la partición de arranque `/boot`, el grupo de volúmenes LVM y el volumen lógico montado en la raíz `/` con formato `ext4`:

![Figura 6](../imagenes/recursos/instalacion_ubuntu_server/figura-06.jpg)

*Figura 6. Resumen del sistema de archivos.*

Antes de escribir los cambios en el disco, el instalador pide una confirmación final, ya que a partir de este punto se formatea el disco y se pierden los datos que contuviera:

![Figura 7](../imagenes/recursos/instalacion_ubuntu_server/figura-07.jpg)

*Figura 7. Comienzo de la instalación.*

> **Advertencia:** Esta es la última oportunidad para retroceder. Una vez pulsado **Continuar**, el particionado se aplica sobre el disco y no es posible volver a las pantallas anteriores.

Mientras se instala el sistema, se configura el perfil del usuario: nombre real, nombre del servidor (*hostname*), nombre de usuario y contraseña. En este ejemplo se utiliza el usuario `usuario` en el equipo `servidor` con la contraseña `abc123.`:

![Figura 8](../imagenes/recursos/instalacion_ubuntu_server/figura-08.jpg)

*Figura 8. Configuración del perfil.*

> **Importante:** En Ubuntu Server la cuenta `root` permanece deshabilitada por defecto. El usuario creado durante la instalación podrá ejecutar tareas administrativas mediante el comando `sudo`, por lo que su contraseña debe ser robusta en una instalación real.

El instalador ofrece también instalar el servidor **OpenSSH** (recomendable para administrar el equipo de forma remota) y una lista de paquetes *snap* populares en servidores, como Docker, Nextcloud o PowerShell. Para esta instalación básica no se selecciona ninguno:

![Figura 9](../imagenes/recursos/instalacion_ubuntu_server/figura-09.jpg)

*Figura 9. Lista de elementos que se pueden instalar.*

El sistema se instala mostrando el registro detallado de las operaciones que va realizando (particionado, copia del sistema, instalación del núcleo y del cargador de arranque GRUB):

![Figura 10](../imagenes/recursos/instalacion_ubuntu_server/figura-10.jpg)

*Figura 10. Instalación del sistema.*

Una vez finalizada la instalación y descargadas las actualizaciones de seguridad, se reinicia la máquina y el sistema queda listo para iniciar sesión desde la consola:

![Figura 11](../imagenes/recursos/instalacion_ubuntu_server/figura-11.jpg)

*Figura 11. Instalación terminada.*

---

## 5. Primer arranque del sistema

Tras el reinicio, el sistema muestra la consola de inicio de sesión en modo texto. Se accede con el usuario y la contraseña definidos durante la instalación.

Conviene realizar una primera actualización del sistema. Para ello se actualizan la lista de paquetes y los paquetes instalados:

```bash
sudo apt update
sudo apt upgrade
```

| Comando | Descripción |
|---|---|
| `sudo` | Ejecuta el comando con privilegios de administrador. |
| `apt update` | Descarga la lista actualizada de paquetes disponibles en los repositorios. |
| `apt upgrade` | Instala las nuevas versiones de los paquetes ya instalados. |

> **Recuerda:** La administración de Ubuntu Server se realizará siempre desde la línea de comandos. En las siguientes unidades se profundizará en la gestión del sistema y de sus servicios.

---

## 6. Instalación del servicio SSH

**SSH** (*Secure Shell*) es un protocolo que permite acceder a la línea de comandos de un equipo remoto de forma segura, ya que toda la comunicación (incluida la contraseña) viaja cifrada. Es el método estándar de administración de servidores Linux: el administrador trabaja desde el terminal de su propio equipo sin necesidad de estar delante del servidor. Utiliza por defecto el **puerto 22**.

En el servidor se instala el paquete `openssh-server` y se comprueba que el servicio está activo:

```bash
sudo apt install openssh-server
systemctl status ssh
```

> **Nota:** Si durante la instalación de Ubuntu Server se marcó la opción **Install OpenSSH server**, el servicio ya estará instalado y en ejecución. La orden `systemctl status ssh` debe mostrar el estado `active (running)`.

### Conexión desde el equipo anfitrión con reenvío de puertos

La máquina virtual utiliza el modo de red **NAT** de VirtualBox, por lo que no es accesible directamente desde el equipo anfitrión. Para poder conectarnos se configura un **reenvío de puertos** (*port forwarding*): las conexiones al puerto 2222 del anfitrión se redirigen al puerto 22 de la máquina virtual.

```mermaid
flowchart LR
    T["Terminal del anfitrión"] -->|"puerto 2222"| NAT["NAT de VirtualBox"]
    NAT -->|"puerto 22"| VM["Ubuntu Server (servicio SSH)"]
```

En VirtualBox, con la máquina seleccionada, se accede a **Configuración > Red > Adaptador 1 > Avanzado > Reenvío de puertos** y se crea esta regla:

| Nombre | Protocolo | IP anfitrión | Puerto anfitrión | IP invitado | Puerto invitado |
|---|---|---|---|---|---|
| SSH | TCP | (vacío) | 2222 | (vacío) | 22 |

![Figura 12](../imagenes/recursos/instalacion_ubuntu_server/figura-12.jpg)

*Figura 12. Regla de reenvío de puertos en VirtualBox.*

Con la regla creada y la máquina virtual encendida, desde el terminal del equipo anfitrión (PowerShell en Windows o un terminal en Linux) se establece la conexión:

```bash
ssh -p 2222 usuario@localhost
```

| Parámetro | Descripción |
|---|---|
| `-p 2222` | Puerto al que conectarse (por defecto SSH usa el 22; aquí usamos el 2222 redirigido). |
| `usuario` | Nombre de usuario del servidor con el que se inicia sesión. |
| `localhost` | Dirección del propio anfitrión siendo `localhost` un alias de `127.0.0.1`, cuyo puerto 2222 reenvía VirtualBox a la máquina virtual. |

La primera vez que se conecta, SSH pregunta si se confía en la huella (*fingerprint*) del servidor; se responde `yes` y a continuación se introduce la contraseña del usuario. Si la conexión es correcta, el símbolo del sistema cambia a `usuario@servidor`, indicando que ya estamos trabajando dentro de la máquina virtual:

![Figura 13](../imagenes/recursos/instalacion_ubuntu_server/figura-13.jpg)

*Figura 13. Conexión SSH desde el terminal del anfitrión.*

> **Recuerda:** Para cerrar la sesión remota basta con ejecutar `exit`. Puedes ampliar el uso de SSH (y de los comandos `scp` y `sftp` para transferir ficheros) en los [apuntes SSH complementarios](https://github.com/martin2745/curso-linux/blob/main/apuntes/34_Comando_ssh_scp_y_sftp.md).
