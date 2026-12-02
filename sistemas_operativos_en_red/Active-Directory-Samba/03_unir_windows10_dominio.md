# Unión de clientes Windows 10 al dominio

## Índice

1. [Qué ocurre al unir un equipo al dominio](#1-qué-ocurre-al-unir-un-equipo-al-dominio)
2. [Cambiar el nombre del equipo](#2-cambiar-el-nombre-del-equipo)
3. [Configurar el DNS del cliente](#3-configurar-el-dns-del-cliente)
4. [Unir el equipo al dominio](#4-unir-el-equipo-al-dominio)
5. [Comprobación desde el controlador de dominio](#5-comprobación-desde-el-controlador-de-dominio)
6. [Inicio de sesión con un usuario del dominio](#6-inicio-de-sesión-con-un-usuario-del-dominio)

---

## 1. Qué ocurre al unir un equipo al dominio

Al unir un equipo al dominio, el controlador de dominio crea para él una **cuenta de equipo** (en este caso `W101$`) con su propia contraseña, que solo conocen el equipo y el servidor. Con ella se establece una **relación de confianza**: a partir de ese momento, el equipo acepta a los usuarios del dominio y aplica sus directivas.

```mermaid
sequenceDiagram
    participant W as Windows 10 (w101)
    participant D as DNS (dc)
    participant K as Kerberos y LDAP (dc)
    W->>D: ¿Dónde está el DC de instituto.local?
    D-->>W: dc.instituto.local, 192.168.100.6
    W->>K: Autenticación con Administrator
    K-->>W: Credenciales correctas
    W->>K: Crear la cuenta de equipo W101$
    K-->>W: Cuenta creada y contraseña del equipo
    Note over W: Reinicio: el equipo ya pertenece al dominio
```

Para que todo esto funcione, el cliente debe cumplir tres condiciones:

| Requisito | Por qué |
|-----------|---------|
| Un nombre de equipo definitivo | La cuenta de equipo se crea con ese nombre. Cambiarlo después obliga a rehacer la unión |
| El controlador de dominio como **servidor DNS** | Es el único DNS que conoce los registros SRV del dominio |
| La hora sincronizada con el servidor | Kerberos rechaza la autenticación si la diferencia supera los 5 minutos. Windows suele tener la hora correcta; una vez unido, la sincroniza con el controlador de dominio |

---

## 2. Cambiar el nombre del equipo

**CLIENTE WINDOWS**

Antes de unir el equipo al dominio se le da un nombre que siga una nomenclatura clara. En este caso, `w101` (Windows 10, equipo 1). Se cambia desde *Configuración* > *Sistema* > *Acerca de* > *Cambiar el nombre de este equipo*:

![01](./imagenes/03/01.png)

Tras reiniciar, Windows vuelve a pedir el inicio de sesión:

![02](./imagenes/03/02.png)

Se comprueba el nuevo nombre desde un `cmd`. `whoami` muestra el usuario con el formato `equipo\usuario`:

```bat
C:\Users\usuario>whoami
w101\usuario
```

> **Importante:** El nombre del equipo debe fijarse **antes** de unirlo al dominio, para facilitar su identificación y gestión en el servidor.

---

## 3. Configurar el DNS del cliente

**CLIENTE WINDOWS**

En las propiedades del adaptador de red (*Protocolo de Internet versión 4 (TCP/IPv4)*), se pone como **servidor DNS preferido** la IP del controlador de dominio, `192.168.100.6`, y se deja en blanco el alternativo.

Se comprueba que el cliente encuentra el dominio y sus registros SRV antes de intentar unirlo:

```bat
C:\Users\usuario>nslookup instituto.local
C:\Users\usuario>nslookup -type=SRV _ldap._tcp.instituto.local
```

| Orden | Debe responder |
|-------|----------------|
| `nslookup instituto.local` | La IP del controlador de dominio, `192.168.100.6` |
| `nslookup -type=SRV _ldap._tcp.instituto.local` | Un registro SRV que apunte a `dc.instituto.local`, puerto 389 |

> **Advertencia:** No se debe añadir un DNS externo como `8.8.8.8` como servidor alternativo. Si Windows le pregunta por el dominio, la respuesta será que no existe, y la unión o los inicios de sesión fallarán de forma intermitente. Las consultas de Internet ya las reenvía el propio controlador de dominio.

---

## 4. Unir el equipo al dominio

**CLIENTE WINDOWS**

En las *Propiedades del sistema* (se abren con `sysdm.cpl`), en la pestaña *Nombre de equipo*, se pulsa *Cambiar* y se selecciona la pertenencia a un **dominio**:

![03](./imagenes/03/03.png)

Se escribe el nombre del dominio, `instituto.local`. Windows pide las credenciales de un usuario con permiso para unir equipos al dominio, en este caso el administrador del dominio, `Administrator`, con su contraseña:

![04](./imagenes/03/04.png)

Si todo es correcto, aparece el mensaje de bienvenida al dominio y se pide reiniciar el equipo para completar la unión:

![05](./imagenes/03/05.png)

> **Nota:** Si aparece un error del tipo «no se pudo contactar con un controlador de dominio», casi siempre es un problema de DNS: hay que repetir las comprobaciones del apartado 3.

---

## 5. Comprobación desde el controlador de dominio

**SERVIDOR**

Una vez reiniciado el cliente, se comprueba en el servidor que existe su cuenta de equipo:

```bash
root@dc:~# samba-tool computer list
W101$
DC$
```

| Cuenta | Qué es |
|--------|--------|
| `W101$` | La cuenta del cliente Windows recién unido |
| `DC$` | La cuenta del propio controlador de dominio |

> **Nota:** Los nombres de las cuentas de equipo terminan en `$`. Así se distinguen de las cuentas de usuario, que comparten el mismo directorio.

---

## 6. Inicio de sesión con un usuario del dominio

**CLIENTE WINDOWS**

A partir de ahora, en el cliente puede iniciar sesión cualquier usuario del dominio, no solo las cuentas locales. Los usuarios disponibles se consultan en el servidor:

```bash
root@dc:~# samba-tool user list
alumno
Guest
Administrator
krbtgt
```

En la pantalla de inicio de sesión de Windows se elige *Otro usuario* y se escriben las credenciales del usuario `alumno`, creado en el [documento 02](./02_promover_samba_AD.md):

![06](./imagenes/03/06.png)

| Formato del usuario | Ejemplo | Significado |
|---------------------|---------|-------------|
| `DOMINIO\usuario` | `INSTITUTO\alumno` | Usuario del dominio, con el nombre NetBIOS |
| `usuario@dominio` | `alumno@instituto.local` | Usuario del dominio, con el nombre DNS |
| `.\usuario` | `.\usuario` | Usuario **local** del propio equipo |

Una vez dentro, `whoami` lo confirma:

```bat
C:\Users\alumno>whoami
instituto\alumno
```
