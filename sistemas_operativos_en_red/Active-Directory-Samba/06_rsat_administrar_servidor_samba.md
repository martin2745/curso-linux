# Gestión remota con las herramientas RSAT

## Índice

1. [Qué son las RSAT](#1-qué-son-las-rsat)
2. [Ventajas de administrar con las RSAT](#2-ventajas-de-administrar-con-las-rsat)
3. [Instalación de las RSAT](#3-instalación-de-las-rsat)
4. [Uso de las herramientas administrativas](#4-uso-de-las-herramientas-administrativas)
   - 4.1. [Usuarios y equipos de Active Directory](#41-usuarios-y-equipos-de-active-directory)
   - 4.2. [Administrador de DNS](#42-administrador-de-dns)
   - 4.3. [Administración de directivas de grupo](#43-administración-de-directivas-de-grupo)

---

## 1. Qué son las RSAT

Las **RSAT** (*Remote Server Administration Tools*, herramientas de administración remota del servidor) son un conjunto de consolas de Microsoft para gestionar de forma gráfica, desde un equipo Windows, los roles de un servidor: Active Directory, DNS, directivas de grupo... Se usan exactamente igual con un dominio de Samba que con uno de Windows Server, porque Samba ofrece los mismos protocolos: para las RSAT, el servidor `dc` es un controlador de dominio equivalente a un `Windows Server 2008 R2` (el nivel funcional del documento 02).

```mermaid
flowchart LR
    subgraph W["Windows 10 · w101<br>sesión de INSTITUTO\Administrator"]
        U["Usuarios y equipos<br>de Active Directory"]
        D["Administrador de DNS"]
        G["Administración de<br>directivas de grupo"]
    end
    subgraph DC["dc · Samba AD DC"]
        LDAP["Directorio LDAP"]
        DNS["DNS interno"]
        SYS["sysvol: GPO"]
    end
    U -->|"LDAP"| LDAP
    D -->|"RPC"| DNS
    G -->|"LDAP y SMB"| SYS
```

Se necesitan tres herramientas:

| Herramienta | Para qué sirve |
|-------------|----------------|
| **Usuarios y equipos de Active Directory** (*Active Directory Users and Computers*) | Crear y modificar usuarios, grupos, unidades organizativas y equipos del dominio |
| **Administrador de DNS** (*DNS Manager*) | Gestionar las zonas y los registros del DNS interno de Samba |
| **Administración de directivas de grupo** (*Group Policy Management Console*, GPMC) | Crear las directivas de grupo (GPO) y vincularlas para que se apliquen a los equipos y usuarios |

> **Importante:** Para administrar el dominio, la sesión en Windows debe iniciarse con un usuario administrador del dominio, como `INSTITUTO\Administrator`, y no con un usuario local.

---

## 2. Ventajas de administrar con las RSAT

| Ventaja | Descripción |
|---------|-------------|
| Administración gráfica | Operaciones que con `samba-tool` serían largas (permisos, unidades organizativas, directivas) se hacen desde consolas visuales |
| Sin acceso al servidor | No hace falta iniciar sesión en el servidor Linux ni por consola ni por SSH |
| Herramientas estándar | Un administrador acostumbrado a Windows Server puede gestionar el dominio de Samba sin conocimientos de Linux |

> **Nota:** Las RSAT y `samba-tool` trabajan sobre la misma base de datos: un usuario creado desde una de las dos herramientas aparece inmediatamente en la otra. Las órdenes de `samba-tool` se explican en el [documento 08](./08_administrar_servidor_samba.md).

---

## 3. Instalación de las RSAT

**CLIENTE WINDOWS**

En Windows 10, las RSAT son **características opcionales**. Se instalan desde *Configuración* > *Aplicaciones* > *Características opcionales* > *Agregar una característica*, buscando las que empiezan por «RSAT»:

![01](./imagenes/06/01.png)
![02](./imagenes/06/02.png)
![03](./imagenes/06/03.png)
![04](./imagenes/06/04.png)

Las tres que hacen falta son *RSAT: Herramientas de Active Directory Domain Services y Lightweight Directory Services*, *RSAT: Herramientas del servidor DNS* y *RSAT: Herramientas de administración de directivas de grupo*.

> **Importante:** Windows descarga las RSAT de los servidores de Microsoft, así que el equipo necesita **salida a Internet**, configurada en el [documento 05](./05_snat_con_nftables_ubuntu_server.md).

---

## 4. Uso de las herramientas administrativas

**CLIENTE WINDOWS**

Una vez instaladas, las consolas aparecen en *Herramientas administrativas de Windows*, en el menú Inicio:

![05](./imagenes/06/05.png)

También están integradas en el **Administrador del servidor** (*Server Manager*), que las reúne en un panel central.

### 4.1. Usuarios y equipos de Active Directory

Desde esta consola se estructura el dominio en **unidades organizativas** (OU), que permiten organizar las cuentas, por ejemplo por cursos o departamentos, y aplicar directivas distintas a cada una. También se crean y modifican los usuarios y grupos:

![06](./imagenes/06/06.png)

### 4.2. Administrador de DNS

Al abrirla, se conecta al servidor DNS por la IP del controlador de dominio. En la **zona de búsqueda directa** `instituto.local` se ven los equipos registrados y los registros que necesita el dominio: los SRV de los servicios, el SOA de la zona y los NS de sus servidores:

![07](./imagenes/06/07.png)
![08](./imagenes/06/08.png)

### 4.3. Administración de directivas de grupo

Con esta consola se crean **directivas de grupo** (GPO) que configuran automáticamente los equipos Windows del dominio: un fondo de pantalla común, el bloqueo del panel de control, la restricción de las unidades locales... Las directivas se guardan en el recurso `sysvol` del servidor, y los clientes las descargan al iniciar sesión:

![09](./imagenes/06/09.png)
![10](./imagenes/06/10.png)
![11](./imagenes/06/11.png)
![12](./imagenes/06/12.png)
![13](./imagenes/06/13.png)

> **Nota:** Un cliente comprueba si hay directivas nuevas al arrancar, al iniciar sesión y cada 90 minutos aproximadamente. Para aplicarlas en el momento se ejecuta `gpupdate /force` en el cliente, como se hace en el [documento 09](./09_recurso_compartido.md).
