# Instalación de Ubuntu Desktop 26.04 LTS Paso a Paso

## Índice

1. [Introducción](#1-introducción)
   1. [Qué es Ubuntu Desktop 26.04 LTS](#11-qué-es-ubuntu-desktop-2604-lts)
   2. [Preparación de la máquina virtual](#12-preparación-de-la-máquina-virtual)
2. [Menú de arranque del instalador](#2-menú-de-arranque-del-instalador)
3. [Idioma, accesibilidad y teclado](#3-idioma-accesibilidad-y-teclado)
   1. [Selección de idioma](#31-selección-de-idioma)
   2. [Opciones de accesibilidad](#32-opciones-de-accesibilidad)
   3. [Disposición del teclado](#33-disposición-del-teclado)
4. [Conexión a la red y actualización del instalador](#4-conexión-a-la-red-y-actualización-del-instalador)
   1. [Conexión a Internet](#41-conexión-a-internet)
   2. [Actualización del instalador](#42-actualización-del-instalador)
5. [Modo de uso e instalación](#5-modo-de-uso-e-instalación)
   1. [Probar o instalar Ubuntu](#51-probar-o-instalar-ubuntu)
   2. [Tipo de instalación](#52-tipo-de-instalación)
6. [Selección de software](#6-selección-de-software)
   1. [Aplicaciones iniciales](#61-aplicaciones-iniciales)
   2. [Programas privativos recomendados](#62-programas-privativos-recomendados)
7. [Configuración del disco](#7-configuración-del-disco)
   1. [Método de instalación en el disco](#71-método-de-instalación-en-el-disco)
   2. [Cifrado y sistema de archivos](#72-cifrado-y-sistema-de-archivos)
8. [Cuenta de usuario y zona horaria](#8-cuenta-de-usuario-y-zona-horaria)
   1. [Creación de la cuenta](#81-creación-de-la-cuenta)
   2. [Zona horaria](#82-zona-horaria)
9. [Resumen e instalación](#9-resumen-e-instalación)
   1. [Revisión de las elecciones](#91-revisión-de-las-elecciones)
   2. [Copia de archivos](#92-copia-de-archivos)
   3. [Fin de la instalación](#93-fin-de-la-instalación)
10. [Primeros pasos tras la instalación](#10-primeros-pasos-tras-la-instalación)
    1. [Instalación de las actualizaciones](#101-instalación-de-las-actualizaciones)
    2. [Instalación del servidor SSH](#102-instalación-del-servidor-ssh)
    3. [Redirección de puertos para conectarse por SSH desde el anfitrión](#103-redirección-de-puertos-para-conectarse-por-ssh-desde-el-anfitrión)
    4. [Instalación de las Guest Additions](#104-instalación-de-las-guest-additions)
    5. [Portapapeles compartido y arrastrar y soltar](#105-portapapeles-compartido-y-arrastrar-y-soltar)
    6. [Carpeta compartida con el anfitrión](#106-carpeta-compartida-con-el-anfitrión)

---

## 1. Introducción

### 1.1 Qué es Ubuntu Desktop 26.04 LTS

**Ubuntu** es una distribución de Linux basada en Debian y desarrollada por la empresa Canonical. Se publica una versión nueva cada seis meses, en abril y en octubre, y su número indica el año y el mes de publicación: **26.04** es la de abril de 2026.

Las versiones de abril de los años pares son **LTS** (*Long Term Support*, soporte a largo plazo): reciben actualizaciones de seguridad durante al menos 5 años, frente a los 9 meses de las versiones intermedias. Por eso son las que se usan en centros educativos, empresas y servidores. El `.1` de **26.04.1** indica la primera revisión de la versión: la misma 26.04, con todas las actualizaciones publicadas hasta ese momento ya incluidas en la imagen.

Ubuntu se distribuye en dos ediciones principales, con imágenes ISO e instaladores distintos:

| Edición | Instalador | Entorno | Uso |
|---------|-----------|---------|-----|
| **Ubuntu Desktop** | Gráfico, el que se ve en este documento | Escritorio GNOME | Equipos de usuario: el cliente de las prácticas |
| **Ubuntu Server** | En modo texto (*Subiquity*) | Sin entorno gráfico | Servidores: el servidor LDAP, NFS o Samba de las prácticas |

### 1.2 Preparación de la máquina virtual

Antes de arrancar el instalador se crea la máquina virtual en VirtualBox. Estos valores son suficientes para trabajar con fluidez en el aula:

| Recurso | Valor recomendado | Motivo |
|---------|-------------------|--------|
| Memoria RAM | 4 GB | El entorno GNOME y el navegador necesitan bastante memoria. Con menos, el sistema funciona, pero lento |
| Procesadores | 2 | Mejora la respuesta del escritorio |
| Disco duro | 25 GB o más, de tamaño dinámico | El sistema ocupa unos 10 GB y hay que dejar margen para actualizaciones y programas |
| Vídeo | 128 MB de memoria de vídeo | Para que el escritorio gráfico funcione con soltura |
| Unidad óptica | La imagen ISO de Ubuntu Desktop 26.04.1 LTS | Es el medio desde el que arranca el instalador |

> **Nota:** Al crear la máquina, VirtualBox ofrece una **instalación desatendida** que rellena automáticamente las respuestas del instalador. Para seguir este documento hay que desmarcarla (opción *Omitir instalación desatendida*): si no, VirtualBox instala el sistema sin mostrar ninguna de las pantallas.

---

## 2. Menú de arranque del instalador

Al arrancar la máquina desde la imagen ISO aparece el menú del gestor de arranque **GRUB**, en este caso en su versión 2.14:

![Menú de arranque GRUB del instalador de Ubuntu](../imagenes/recursos/instalacion_ubuntu/001.png)

| Opción | Descripción |
|--------|-------------|
| `Try or Install Ubuntu` | Arranca Ubuntu desde la imagen, en modo *live*, y abre el instalador. Es la opción habitual |
| `Ubuntu (safe graphics)` | Igual que la anterior, pero con un controlador de vídeo genérico y básico (opción del núcleo `nomodeset`). Se usa cuando la pantalla se queda en negro o se ve mal con la tarjeta gráfica del equipo |

| Tecla | Acción |
|-------|--------|
| `↑` y `↓` | Mueven la selección entre las opciones |
| `Intro` | Arranca la opción seleccionada |
| `e` | Edita los parámetros de arranque de la opción antes de arrancarla, por ejemplo para añadir opciones al núcleo |
| `c` | Abre la línea de órdenes de GRUB |

Si no se pulsa ninguna tecla, la opción marcada con `*` arranca sola al acabar la cuenta atrás, en este caso de 23 segundos.

> **Nota:** A diferencia de Debian, Ubuntu no tiene opciones de instalación en el menú de arranque: siempre arranca primero un sistema completo en modo *live*, y el instalador es una aplicación más de ese sistema.

---

## 3. Idioma, accesibilidad y teclado

### 3.1 Selección de idioma

![Selección del idioma](../imagenes/recursos/instalacion_ubuntu/002.png)

Se elige el idioma del instalador, que será también el idioma del sistema instalado, en este caso `Español`. Los puntos de la parte inferior indican en qué paso del asistente se está y cuántos quedan.

### 3.2 Opciones de accesibilidad

![Opciones de accesibilidad](../imagenes/recursos/instalacion_ubuntu/003.png)

Antes de seguir, se pueden activar ayudas para adaptar el instalador y el sistema a las necesidades de cada usuario:

| Categoría | Qué permite configurar |
|-----------|------------------------|
| `Visión` | Alto contraste, texto grande, lector de pantalla y reducción de animaciones |
| `Audición` | Alertas visuales en lugar de sonoras |
| `Mecanografía` | Teclado en pantalla, repetición de teclas y teclas especiales, como las teclas persistentes, para pulsar combinaciones de una en una |
| `Señalar y pulsar` | Teclas del ratón (mover el puntero con el teclado numérico) y simulación del clic secundario |
| `Ampliación` | Lupa para ampliar una zona de la pantalla |

> **Nota:** Todas estas opciones se pueden cambiar después en la aplicación *Configuración* del sistema, apartado *Accesibilidad*. En una instalación habitual se pasa directamente a la pantalla siguiente.

### 3.3 Disposición del teclado

![Disposición del teclado](../imagenes/recursos/instalacion_ubuntu/004.png)

Se elige la distribución de las teclas del teclado físico. Para un teclado de España se selecciona `Español`, con la variante `Español`.

| Elemento | Descripción |
|----------|-------------|
| Disposición | El idioma o país del teclado. `Español` es el teclado de España, con la `ñ` y la `ç`. `Español (latinoamericano)` es el de Latinoamérica, con los símbolos en otras posiciones |
| Variante | Pequeñas diferencias dentro de una misma disposición, por ejemplo sin teclas muertas o con la distribución de Mac |
| `Detectar` | Averigua la disposición pidiendo que se pulsen algunas teclas concretas |
| `Escriba aquí para probar el teclado` | Campo para comprobar que los símbolos que se escriben coinciden con los de las teclas: conviene probar la `ñ`, la `@` y los acentos |

> **Importante:** Si la disposición del teclado es incorrecta, la contraseña que se escriba más adelante no será la que se cree, y después no se podrá iniciar sesión. Por eso conviene probar el teclado en este paso.

---

## 4. Conexión a la red y actualización del instalador

### 4.1 Conexión a Internet

![Conexión a Internet](../imagenes/recursos/instalacion_ubuntu/005.png)

| Opción | Descripción |
|--------|-------------|
| `Utilizar conexión por cable` | Usa la tarjeta de red cableada. En VirtualBox es la que aparece, porque la máquina virtual tiene un adaptador de red Ethernet |
| Red wifi | Permite elegir una red inalámbrica y escribir su contraseña. En la captura aparece desactivada: `No se han detectado dispositivos Wi-Fi` |
| `No quiero conectarme a internet ahora mismo` | Instala solo con lo que contiene la imagen ISO |

Con conexión a Internet, el instalador puede descargar actualizaciones, controladores y programas adicionales durante la instalación. Sin ella, el sistema se instala igualmente y se puede actualizar después.

### 4.2 Actualización del instalador

![Actualización disponible para el instalador](../imagenes/recursos/instalacion_ubuntu/006.png)

Si hay conexión, el instalador comprueba si existe una versión más reciente de sí mismo y, si la hay, lo avisa:

| Opción | Descripción |
|--------|-------------|
| `Actualizar ahora` | Descarga la nueva versión del instalador y vuelve a empezar el asistente con ella. Recomendable: suele corregir errores de la versión incluida en la imagen |
| `Omitir` | Continúa con el instalador incluido en la imagen ISO |

> **Nota:** Lo que se actualiza en este paso es solo el **programa instalador**, no el sistema que se va a instalar. Las actualizaciones del sistema se aplican después, con `apt` o con el *Actualizador de software*.

---

## 5. Modo de uso e instalación

### 5.1 Probar o instalar Ubuntu

![Probar o instalar Ubuntu](../imagenes/recursos/instalacion_ubuntu/007.png)

| Opción | Descripción |
|--------|-------------|
| `Instalar Ubuntu` | Continúa el asistente para instalar Ubuntu en el disco, junto al sistema operativo que haya o sustituyéndolo |
| `Probar Ubuntu` | Cierra el instalador y deja usar Ubuntu en modo *live*, desde la memoria RAM, sin modificar nada en el disco. Sirve para comprobar si el hardware funciona antes de instalar. El instalador sigue disponible en el escritorio |

> **Importante:** En el modo *live* todo se guarda en la memoria RAM: los ficheros y los cambios de configuración se pierden al apagar el equipo.

### 5.2 Tipo de instalación

![Tipo de instalación](../imagenes/recursos/instalacion_ubuntu/008.png)

| Opción | Descripción | Cuándo usarla |
|--------|-------------|---------------|
| `Instalación interactiva` | El asistente pregunta cada opción, pantalla a pantalla | Una instalación individual, como la de este documento |
| `Automatizada con archivo autoinstall` | Toma todas las respuestas de un fichero `autoinstall.yaml` (idioma, particionado, usuarios, paquetes...) y no pregunta nada | Instalar muchos equipos iguales, por ejemplo todo un aula, con una configuración idéntica y repetible |
| `Automatizada con Landscape` | Igual que la anterior, pero el fichero `autoinstall` lo proporciona **Landscape**, la herramienta de Canonical para gestionar los equipos Ubuntu de una organización | Organizaciones que administran todos sus equipos de forma centralizada con Landscape |

> **Nota:** El fichero `autoinstall.yaml` cumple la misma función que los ficheros *preseed* de la instalación automatizada de Debian: describir de antemano todas las respuestas del instalador.

---

## 6. Selección de software

### 6.1 Aplicaciones iniciales

![Selección de aplicaciones](../imagenes/recursos/instalacion_ubuntu/009.png)

| Opción | Qué instala |
|--------|-------------|
| `Selección predeterminada` | Lo esencial: el escritorio, el navegador web y las utilidades básicas. Ocupa menos espacio y se instala antes |
| `Selección ampliada` | Además, la suite ofimática LibreOffice y otras utilidades, que se pueden usar sin conexión a Internet |

> **Nota:** Elegir la selección predeterminada no impide tener después el resto de programas: se pueden instalar en cualquier momento con `apt` o desde el *Centro de aplicaciones* de Ubuntu.

### 6.2 Programas privativos recomendados

![Programas privativos recomendados](../imagenes/recursos/instalacion_ubuntu/010.png)

Ubuntu no incluye por defecto programas privativos, es decir, aquellos cuyo código no es libre. En esta pantalla se puede pedir que se instalen:

| Opción | Qué instala | Cuándo marcarla |
|--------|-------------|-----------------|
| `Instalar software de terceros para gráficos y dispositivos de Wi-Fi` | Controladores privativos, como los de las tarjetas gráficas NVIDIA o los de algunas tarjetas wifi | En un equipo físico con una tarjeta gráfica o wifi que lo necesite. En VirtualBox no hace falta |
| `Descargar e instalar compatibilidad para más formatos multimedia` | Códecs para reproducir formatos como MP3, MP4 o MOV, cuyo uso tiene restricciones de patentes o de licencia | Si el equipo se va a usar para reproducir audio y vídeo |

> **Nota:** En una máquina virtual de prácticas se dejan las dos sin marcar. Si hicieran falta más adelante, los controladores se instalan con la orden `ubuntu-drivers` o desde la aplicación *Software y actualizaciones*, y los códecs con el paquete `ubuntu-restricted-extras`.

---

## 7. Configuración del disco

### 7.1 Método de instalación en el disco

![Configuración del disco](../imagenes/recursos/instalacion_ubuntu/011.png)

| Opción | Descripción |
|--------|-------------|
| `Borrar disco e instalar Ubuntu` | Elimina todas las particiones y todos los datos del disco, incluido cualquier sistema operativo, y crea automáticamente las particiones que necesita Ubuntu |
| `Instalación manual` | Permite crear, modificar y elegir las particiones a mano: su tamaño, su sistema de ficheros y su punto de montaje. Es la opción para esquemas personalizados, por ejemplo con `/home` en una partición aparte (documento 01) |

> **Nota:** Si el disco ya tuviera otro sistema operativo, aparecería además la opción de instalar Ubuntu **junto a** él, sin borrarlo, para elegir uno u otro al arrancar (arranque dual). En la máquina virtual, el disco está vacío y esa opción no aparece.

> **Advertencia:** `Borrar disco e instalar Ubuntu` destruye todo el contenido del disco seleccionado. En una máquina virtual con un disco nuevo no hay ningún riesgo, pero en un equipo real hay que asegurarse antes de que no contiene nada que se quiera conservar.

### 7.2 Cifrado y sistema de archivos

![Cifrado y sistema de archivos](../imagenes/recursos/instalacion_ubuntu/012.png)

El instalador permite **cifrar** el disco: así, si alguien se lleva el disco o el equipo, no puede leer los datos sin la clave.

| Opción | Descripción |
|--------|-------------|
| `Sin cifrado` | Los datos se guardan sin cifrar. Es la opción más sencilla y la habitual en las máquinas virtuales de prácticas |
| `Cifrado con frase contraseña` | El disco se cifra con LUKS, el sistema de cifrado de discos de Linux. Al encender el equipo, antes de arrancar el sistema, hay que escribir una frase de paso. Si se olvida, los datos son irrecuperables |
| `Utilizar cifrado con backend en hardware` | El disco se cifra, pero la clave la guarda el chip **TPM** (*Trusted Platform Module*) de la placa base, que la entrega automáticamente al arrancar si el equipo no ha sido manipulado. Requiere un equipo con TPM |
| `Opciones avanzadas` | Despliega opciones adicionales sobre cómo se organizan las particiones y el sistema de ficheros |

> **Importante:** El cifrado protege los datos cuando el equipo está **apagado**, por ejemplo ante el robo de un portátil. Con el sistema en marcha y la sesión iniciada, los datos se leen con normalidad.

---

## 8. Cuenta de usuario y zona horaria

### 8.1 Creación de la cuenta

![Creación de la cuenta de usuario](../imagenes/recursos/instalacion_ubuntu/013.png)

| Campo | Valor del ejemplo | Descripción |
|-------|-------------------|-------------|
| `Su nombre` | `usuario` | Nombre completo de la persona. Se guarda en el campo GECOS de `/etc/passwd` y es el que aparece en la pantalla de inicio de sesión |
| `El nombre del equipo` | `ubuntu` | Nombre del equipo en la red (*hostname*). Se puede cambiar después con `hostnamectl set-hostname` |
| `Elija un nombre de usuario` | `usuario` | Nombre de la cuenta con el que se inicia sesión. Solo admite letras minúsculas, números y guiones, y debe empezar por una letra |
| `Elija una contraseña` y `Confirme su contraseña` | `abc123.` | Contraseña de la cuenta. El texto de la derecha indica su fortaleza (`Contraseña aceptable`), y `Ocultar` o `Mostrar` permite verla para comprobar que se ha escrito bien |
| `Solicitar mi contraseña para acceder` | Marcada | El sistema pide la contraseña al iniciar sesión. Si se desmarca, la sesión se abre automáticamente al encender el equipo (inicio de sesión automático), lo que no es recomendable |
| `Utilizar Active Directory` | Sin marcar | Une el equipo a un dominio de Active Directory durante la instalación, para iniciar sesión con usuarios del dominio. En las prácticas, la unión se hace a mano después (serie *Active-Directory-Samba* de *Sistemas operativos en red*) |

> **Importante:** Ubuntu **no pide contraseña de `root`**. La cuenta `root` queda bloqueada, y el usuario que se crea aquí se añade al grupo `sudo`, así que puede ejecutar cualquier orden de administración anteponiendo `sudo` e introduciendo **su propia contraseña** (documento 28).

### 8.2 Zona horaria

![Selección de la zona horaria](../imagenes/recursos/instalacion_ubuntu/014.png)

Se elige la ubicación, en este caso `Madrid (Madrid, Spain)`, y con ella la zona horaria `Europe/Madrid`. Se puede escribir en los campos o pulsar sobre el mapa, en el que se resalta la franja horaria elegida.

> **Nota:** La zona horaria determina la hora local y el cambio automático entre horario de verano e invierno. Se puede consultar y cambiar después con `timedatectl` (documento 30).

---

## 9. Resumen e instalación

### 9.1 Revisión de las elecciones

![Revisión de las elecciones](../imagenes/recursos/instalacion_ubuntu/015.png)

Antes de modificar el disco, el instalador muestra un resumen de todo lo elegido. Es el último momento para volver atrás:

| Elemento | Valor | Corresponde a |
|----------|-------|---------------|
| `Tipo de instalación` | `Borrar disco e instalar Ubuntu` | Apartado 7.1 |
| `Disco de instalación` | `VBOX HARDDISK sda` | El disco virtual de VirtualBox, que Linux llama `sda` |
| `Aplicaciones` | `Selección predeterminada` | Apartado 6.1 |
| `Cifrado del disco` | `Ninguna` | Apartado 7.2 |
| `Software propietario` | `None` | Apartado 6.2 |
| Particiones | `sda1` y `sda2` | El esquema que creará el instalador |

En el apartado *Particiones* se ve el esquema que crea automáticamente la opción *Borrar disco e instalar Ubuntu*:

| Partición | Uso |
|-----------|-----|
| `sda1` | Partición pequeña para el arranque: la partición de sistema EFI (montada en `/boot/efi`) si la máquina arranca en modo UEFI, o una partición de arranque de BIOS si arranca en modo BIOS |
| `sda2` | El resto del disco, formateado como `ext4` y montado en `/`: contiene todo el sistema, incluido `/home` |

> **Nota:** Ubuntu no crea una partición de intercambio (*swap*): usa un **fichero** de intercambio, `/swap.img`, dentro de la partición raíz. Se comprueba con `swapon --show`.

Al pulsar `Instalar` empieza la instalación, y desde ese momento se modifica el disco.

### 9.2 Copia de archivos

![Copia de archivos durante la instalación](../imagenes/recursos/instalacion_ubuntu/016.png)

Mientras se copian los archivos y se configura el sistema, el instalador muestra una presentación de Ubuntu. En la parte inferior aparecen la fase en curso (`Copiando archivos...`) y la barra de progreso.

> **Nota:** El icono de terminal de la esquina inferior derecha muestra el registro detallado de la instalación. Si la instalación falla o se queda detenida, ahí aparece el motivo.

### 9.3 Fin de la instalación

![Instalación finalizada](../imagenes/recursos/instalacion_ubuntu/017.png)

| Opción | Descripción |
|--------|-------------|
| `Reiniciar ahora` | Reinicia el equipo para arrancar el sistema recién instalado |
| `Continuar probando` | Sigue en el modo *live*. Los cambios que se hagan en él no se guardan en el sistema instalado |

Al reiniciar, el sistema pide que se retire el medio de instalación y que se pulse `Intro`. En VirtualBox, la imagen ISO se suele retirar sola; si no, se quita desde *Dispositivos* > *Unidades ópticas*. Si se dejara, el equipo volvería a arrancar el instalador en lugar del sistema instalado.

Tras el reinicio aparece la pantalla de inicio de sesión, donde se entra con el usuario y la contraseña creados en el apartado 8.1. La primera vez, un asistente de bienvenida ofrece algunas opciones finales, como conectar cuentas en línea o compartir información de uso con Canonical.

---

## 10. Primeros pasos tras la instalación

### 10.1 Instalación de las actualizaciones

La imagen ISO se generó en un momento concreto, y desde entonces se han publicado actualizaciones de seguridad y correcciones de errores. Lo primero que hay que hacer en un sistema recién instalado es instalarlas.

Se hace con la aplicación **Actualizador de software**:

1. Se abre el menú de aplicaciones (botón *Mostrar aplicaciones*, en la esquina inferior izquierda) y se busca *Actualizador de software*. Si el sistema detecta actualizaciones pendientes, a veces lo abre él solo al poco de iniciar sesión.
2. La aplicación comprueba qué actualizaciones hay disponibles y muestra cuántas son y cuánto ocupan. Con *Detalles de las actualizaciones* se puede ver la lista de paquetes.
3. Se pulsa *Instalar ahora* y se introduce la contraseña del usuario: instalar actualizaciones es una tarea de administración.
4. Al terminar, si la aplicación lo pide (por ejemplo, porque se ha actualizado el núcleo), se reinicia el equipo con *Reiniciar ahora*.

Las aplicaciones instaladas como paquetes Snap, como Firefox, no se actualizan desde ahí, sino desde el **Centro de aplicaciones**, en el apartado *Gestionar* > *Buscar actualizaciones*. De todas formas, Snap las actualiza automáticamente varias veces al día.

> **Nota:** Lo mismo se puede hacer desde la terminal, con el gestor de paquetes `apt` que se estudia en el documento 27:
>
> ```bash
> usuario@ubuntu:~$ sudo apt update && sudo apt upgrade -y
> ```
>
> `apt update` descarga la lista actualizada de paquetes de los repositorios, y `apt upgrade` instala las versiones nuevas de los paquetes que ya están instalados. Las aplicaciones Snap se actualizan con `sudo snap refresh`.

### 10.2 Instalación del servidor SSH

El servidor **SSH** permite conectarse al equipo desde otro y trabajar en su terminal a través de la red, de forma cifrada. Ubuntu Desktop no lo trae instalado, así que hay que instalar el paquete `openssh-server`. Se abre una terminal (`Ctrl+Alt+T`) y se ejecuta:

```bash
usuario@ubuntu:~$ sudo apt update
usuario@ubuntu:~$ sudo apt install openssh-server -y
```

| Orden | Descripción |
|-------|-------------|
| `sudo` | Ejecuta la orden con permisos de administración. Pide la contraseña del propio usuario (apartado 8.1) |
| `apt update` | Actualiza la lista de paquetes disponibles en los repositorios |
| `apt install openssh-server -y` | Instala el servidor SSH. `-y` responde «sí» a la confirmación |

El servicio queda activo y habilitado al instalarse. Se comprueba que el servidor está esperando conexiones en el puerto **22**, el de SSH:

```bash
usuario@ubuntu:~$ systemctl status ssh
usuario@ubuntu:~$ ss -tln | grep :22
LISTEN 0      4096         0.0.0.0:22        0.0.0.0:*
LISTEN 0      4096            [::]:22           [::]:*
```

> **Nota:** En Ubuntu, SSH funciona con **activación por *socket***: el que escucha en el puerto 22 es `ssh.socket`, de `systemd`, y el servicio `ssh` arranca solo cuando llega la primera conexión. Por eso, nada más instalarlo, `systemctl status ssh` puede aparecer como inactivo aunque todo funcione: lo que hay que comprobar es `ssh.socket` o que el puerto 22 esté en escucha.

Para probarlo, se averigua la IP del equipo con `ip a` y se conecta desde otro equipo de la misma red:

```bash
alumno@otroequipo:~$ ssh usuario@IP_DEL_EQUIPO
```

Si la máquina virtual tiene el adaptador de red en modo **NAT**, que es el que VirtualBox pone por defecto, todavía no se puede conectar a ella: falta la redirección de puertos del apartado siguiente.

El uso de SSH, `scp` y `sftp` se explica en detalle en el documento 34.

### 10.3 Redirección de puertos para conectarse por SSH desde el anfitrión

Con el adaptador de red en modo **NAT**, la máquina virtual está dentro de una pequeña red privada que crea VirtualBox solo para ella. Su IP, normalmente `10.0.2.15`, solo existe dentro de esa red: VirtualBox hace de router y la deja salir a Internet, pero no deja entrar ninguna conexión desde fuera, ni siquiera desde el propio equipo anfitrión. Si desde el anfitrión se intenta `ssh usuario@10.0.2.15`, la conexión no llega.

La solución es una **regla de reenvío de puertos** (*port forwarding*): se le dice a VirtualBox que escuche en un puerto del anfitrión y que todo lo que llegue a él lo reenvíe a un puerto de la máquina virtual. En este caso, el puerto **2222** del anfitrión se reenvía al puerto **22** de Ubuntu, en el que escucha el servidor SSH.

La regla se crea en la configuración de la máquina virtual, que puede estar encendida:

1. *Configuración* > *Red* > *Adaptador 1* (el que está *Conectado a: NAT*).
2. Se despliega *Avanzado* y se pulsa *Reenvío de puertos*.
3. Se añade una regla con el botón `+`:

| Campo | Valor | Significado |
|-------|-------|-------------|
| Nombre | `ssh` | Nombre descriptivo de la regla |
| Protocolo | `TCP` | SSH funciona sobre TCP |
| IP anfitrión | `127.0.0.1` | La regla solo atiende conexiones del propio anfitrión. Si se deja vacía, atiende también las que lleguen al anfitrión desde otros equipos de su red |
| Puerto anfitrión | `2222` | Puerto del anfitrión en el que escucha VirtualBox |
| IP invitado | Vacía | VirtualBox usa la IP que tenga la máquina virtual en la red NAT |
| Puerto invitado | `22` | Puerto del servidor SSH dentro de Ubuntu |

> **Nota:** Se usa el puerto `2222` y no el `22` porque el anfitrión puede tener su propio servidor SSH escuchando en el 22, y en anfitriones Linux o macOS los puertos menores de 1024 solo los puede abrir el administrador. Cualquier puerto libre por encima de 1024 sirve; `2222` es el habitual porque recuerda al 22.

Así queda el camino de la conexión al ejecutar `ssh -p 2222 usuario@localhost` desde una terminal del anfitrión:

```mermaid
flowchart LR
    subgraph HOST["Equipo anfitrión (Windows, Linux o macOS)"]
        T["Terminal<br>ssh -p 2222 usuario@localhost"]
        VB["VirtualBox<br>escucha en 127.0.0.1:2222"]
        T -->|"1. Conexión a<br>localhost:2222"| VB
    end
    subgraph NAT["Red NAT privada de la máquina virtual"]
        subgraph VM["Máquina virtual Ubuntu · 10.0.2.15"]
            SSHD["Servidor SSH<br>puerto 22"]
        end
    end
    VB -->|"2. Regla de reenvío:<br>2222 del anfitrión → 22 del invitado"| SSHD
    SSHD -.->|"3. Las respuestas vuelven<br>por el mismo camino"| T
```

1. La terminal del anfitrión se conecta a `localhost`, el propio anfitrión, en el puerto `2222`.
2. VirtualBox, que escucha en ese puerto, reenvía la conexión al puerto `22` de la máquina virtual, aunque desde fuera no se pueda llegar a ella.
3. El servidor SSH de Ubuntu responde, y VirtualBox devuelve las respuestas al anfitrión.

Desde una terminal del anfitrión (PowerShell o `cmd` en Windows, o la terminal en Linux y macOS) se conecta así:

```bash
ssh -p 2222 usuario@localhost
```

| Parte | Descripción |
|-------|-------------|
| `-p 2222` | Puerto al que se conecta. Sin esta opción, `ssh` usaría el 22, el del propio anfitrión |
| `usuario` | Usuario de **Ubuntu** con el que se inicia sesión, el creado en el apartado 8.1 |
| `localhost` | El propio anfitrión, donde escucha VirtualBox. Equivale a `127.0.0.1` |

La primera vez, `ssh` muestra la huella digital (*fingerprint*) del servidor y pregunta si se confía en él. Se responde `yes`, se escribe la contraseña de `usuario` y se abre una terminal de Ubuntu dentro de la del anfitrión.

> **Nota:** Otra opción es cambiar el adaptador a modo *Adaptador puente*, *Red NAT* o *Solo anfitrión*, en los que la máquina virtual tiene una IP accesible desde el anfitrión y no hace falta redirigir puertos. Con NAT y la regla de reenvío, en cambio, la máquina virtual sigue aislada de la red del aula, y solo se abre el puerto que se necesita.

### 10.4 Instalación de las Guest Additions

Las **Guest Additions** (complementos del invitado) son un conjunto de controladores y servicios de VirtualBox que se instalan **dentro** del sistema de la máquina virtual para que se integre con el anfitrión:

| Función | Qué aporta |
|---------|------------|
| Ajuste de la resolución | La pantalla de la máquina virtual se adapta automáticamente al tamaño de la ventana |
| Integración del ratón | El puntero pasa de la máquina virtual al anfitrión sin tener que pulsar la tecla anfitrión (`Ctrl` derecho) |
| Portapapeles compartido | Copiar en un sistema y pegar en el otro (apartado 10.5) |
| Arrastrar y soltar | Arrastrar ficheros entre el anfitrión y la máquina virtual (apartado 10.5) |
| Carpetas compartidas | Acceder desde Ubuntu a una carpeta del anfitrión (apartado 10.6) |
| Sincronización de la hora | El reloj de la máquina virtual se mantiene en hora con el del anfitrión |

**Preparación.** El instalador de las Guest Additions **compila** módulos del núcleo de Linux (como `vboxguest` o `vboxsf`) a la medida del núcleo que tiene instalado Ubuntu. Para poder compilarlos, antes hay que instalar las herramientas necesarias:

```bash
usuario@ubuntu:~$ sudo apt install -y gcc make perl bzip2 tar
```

| Paquete | Para qué lo necesita el instalador |
|---------|-----------------------------------|
| `gcc` | El compilador de C, con el que se compilan los módulos del núcleo |
| `make` | Organiza la compilación siguiendo las instrucciones de los ficheros `Makefile` |
| `perl` | Lenguaje en el que están escritos algunos de los *scripts* que se usan al compilar módulos del núcleo |
| `bzip2` y `tar` | Descomprimen y extraen los ficheros del instalador, que vienen empaquetados en un archivo comprimido |

> **Nota:** Para compilar módulos hacen falta también las **cabeceras del núcleo** (paquete `linux-headers` de la versión en uso). Ubuntu Desktop suele traerlas instaladas; si el instalador avisa de que faltan, se instalan con `sudo apt install -y linux-headers-$(uname -r)`.

**Insertar el CD de las Guest Additions.** Desde el menú de la ventana de VirtualBox, *Dispositivos* > *Insertar imagen de CD de los complementos del invitado*. VirtualBox introduce en la unidad óptica virtual la imagen `VBoxGuestAdditions.iso`, como se ve marcado en *Dispositivos* > *Unidades ópticas*:

![Menú Dispositivos de VirtualBox con la imagen de las Guest Additions insertada](../imagenes/recursos/instalacion_ubuntu/018.png)

**Ejecutar el instalador.** El CD aparece en el explorador de archivos de Ubuntu, con el nombre `VBox_GAs` seguido de la versión de VirtualBox (aquí, `VBox_GAs_7.2.22`). Se hace clic derecho sobre el fichero `autorun.sh` y se elige *Ejecutar como un programa*:

![Ejecución de autorun.sh desde el CD de las Guest Additions](../imagenes/recursos/instalacion_ubuntu/019.png)

El sistema pide la contraseña del usuario, porque la instalación necesita permisos de administración, y se abre una terminal que muestra el progreso de la compilación. Cuando termina, pide pulsar `Intro` para cerrarla.

> **Nota:** También se puede lanzar desde una terminal, ejecutando el instalador para Linux que hay en el CD: `sudo sh /media/$USER/VBox_GAs_7.2.22/VBoxLinuxAdditions.run`. Si falla, el motivo queda en el registro `/var/log/vboxadd-setup.log`.

Para que los módulos se carguen, se **reinicia** la máquina virtual. Después, la pantalla se adapta al cambiar el tamaño de la ventana, y se puede comprobar que los módulos están cargados:

```bash
usuario@ubuntu:~$ lsmod | grep vbox
```

> **Importante:** Las Guest Additions están compiladas para el núcleo concreto que hay instalado. Si una actualización instala un núcleo nuevo, normalmente se recompilan solas al arrancar; si alguna función deja de funcionar tras actualizar, basta con volver a ejecutar el instalador.

### 10.5 Portapapeles compartido y arrastrar y soltar

Con las Guest Additions instaladas, hay que **activar** el portapapeles compartido y el arrastrar y soltar, que por defecto están desactivados. Se hace desde el menú de la ventana de VirtualBox, con la máquina en marcha:

- *Dispositivos* > *Portapapeles compartido* > **Bidireccional**.
- *Dispositivos* > *Arrastrar y soltar* > **Bidireccional**.

| Modo | Qué permite |
|------|-------------|
| Desactivado | Nada: es el valor por defecto |
| Anfitrión a invitado | Solo copiar o arrastrar del anfitrión a la máquina virtual |
| Invitado a anfitrión | Solo copiar o arrastrar de la máquina virtual al anfitrión |
| **Bidireccional** | En los dos sentidos |

> **Importante:** Es muy recomendable dejar los dos en **bidireccional**: así se pueden copiar órdenes de los apuntes y pegarlas en la terminal de Ubuntu, y copiar salidas de la máquina virtual para documentar las prácticas. La opción se guarda en la configuración de la máquina virtual (*Configuración* > *General* > *Avanzado*) y se mantiene en los siguientes arranques.

> **Nota:** En una terminal de Ubuntu, pegar es `Ctrl+Mayús+V` y copiar es `Ctrl+Mayús+C`: `Ctrl+C` está reservado para interrumpir la orden en ejecución.

### 10.6 Carpeta compartida con el anfitrión

Una **carpeta compartida** es una carpeta del equipo anfitrión que se puede usar desde Ubuntu como si fuera una carpeta más de su sistema de ficheros. Los ficheros están físicamente en el disco del anfitrión, así que lo que se guarda en ella desde Ubuntu aparece al momento en el anfitrión, y al revés. Es la forma más cómoda de pasar ficheros entre los dos sistemas.

**Crear la carpeta compartida.** Primero se crea la carpeta en el anfitrión, en este caso `D:\carpeta_compartida_ubuntu`. Después, en VirtualBox, *Dispositivos* > *Carpetas compartidas* > *Preferencias de carpetas compartidas* (o *Configuración* > *Carpetas compartidas*), se pulsa el botón de añadir y se rellenan los datos:

![Creación de la carpeta compartida en VirtualBox](../imagenes/recursos/instalacion_ubuntu/020.png)

| Campo | Valor | Significado |
|-------|-------|-------------|
| Ruta de la carpeta | `D:\carpeta_compartida_ubuntu` | Carpeta del **anfitrión** que se comparte |
| Nombre de la carpeta | `carpeta_compartida_ubuntu` | Nombre con el que la conoce Ubuntu |
| Mount Point | `/home/usuario/carpeta_compartida_ubuntu` | Ruta de **Ubuntu** en la que aparecerá la carpeta. Si se deja vacío, se monta en `/media/sf_` seguido del nombre de la carpeta |
| Sólo lectura | Sin marcar | Si se marca, desde Ubuntu se puede leer pero no modificar |
| Automontar | Marcada | Ubuntu monta la carpeta automáticamente en cada arranque |
| Make Machine-permanent | Ver la advertencia | Guarda la carpeta en la configuración de la máquina. Sin marcar, la carpeta es **transitoria** |
| Make Global | Sin marcar | Comparte la carpeta con todas las máquinas virtuales, no solo con esta |

La carpeta aparece en la lista de carpetas compartidas, con acceso *Completo* y automontada en la ruta indicada:

![Lista de carpetas compartidas de la máquina virtual](../imagenes/recursos/instalacion_ubuntu/021.png)

> **Advertencia:** En la lista, la carpeta aparece en el grupo *Carpetas transitorias*, porque se creó con la máquina encendida y sin marcar *Make Machine-permanent*. Una carpeta transitoria **desaparece al apagar la máquina virtual**. Para conservarla, hay que marcar *Make Machine-permanent* al crearla, o crearla con la máquina apagada, en cuyo caso aparece en *Carpetas de la máquina*.

**Dar permiso al usuario.** VirtualBox monta la carpeta compartida con el propietario `root` y el grupo **`vboxsf`**, y solo con permisos para ellos. El usuario de Ubuntu no pertenece a ese grupo, así que no puede entrar en ella. Se le añade:

```bash
usuario@ubuntu:~$ sudo usermod -aG vboxsf $USER
```

| Parte | Descripción |
|-------|-------------|
| `usermod -aG vboxsf` | Añade (`-a`) el usuario al grupo secundario (`-G`) `vboxsf`, conservando sus demás grupos (documento 28) |
| `$USER` | Variable con el nombre del usuario que ejecuta la orden, en este caso `usuario` |

> **Importante:** Los grupos de un usuario se cargan al iniciar sesión, así que el cambio no tiene efecto hasta **cerrar la sesión y volver a entrar**, o reiniciar.

Al volver a entrar, se comprueba que el usuario pertenece al grupo y que puede usar la carpeta:

```bash
usuario@ubuntu:~$ groups
usuario@ubuntu:~$ ls -ld ~/carpeta_compartida_ubuntu
usuario@ubuntu:~$ echo "Hola desde Ubuntu" > ~/carpeta_compartida_ubuntu/prueba.txt
```

`groups` debe incluir `vboxsf`, y `ls -ld` muestra que la carpeta pertenece al grupo `vboxsf`. El fichero `prueba.txt` aparece en el anfitrión, en `D:\carpeta_compartida_ubuntu`.