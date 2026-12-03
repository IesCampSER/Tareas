# Configuración del router para acceder a los servidores de nuestra red

## Objetivo

Durante el curso hemos configurado distintos servicios de red. Si queremos que un equipo externo a nuestra red doméstica pueda acceder a uno de esos servicios, no basta con instalarlo y configurarlo en el servidor: también tenemos que configurar el router para que las peticiones que llegan desde Internet se envíen al equipo adecuado de nuestra red local.

En esta práctica configuraremos la **redirección de puertos (Port Forwarding o NAT)** para permitir el acceso desde el exterior a un servicio instalado en un equipo de nuestra red privada.

## 1. Escenario de red  

![Esquema de red de ejemplo](../../img/interT_esquema_red.png)  


## Alternativa 1. Realizar la práctica en el router de casa  

> **Importante:** las pantallas, los nombres de los menús y la forma de introducir los datos cambian según la marca y el modelo del router. Las imágenes de esta práctica muestran un único ejemplo de router. En vuestro domicilio debéis localizar la opción equivalente en vuestro propio router. Puede aparecer como *Port Forwarding*, *Redirección de puertos*, *NAT*, *Servidor virtual* o *Virtual Server*.

## 1. Escenario de red

Imaginad que tenemos varios equipos conectados a nuestro router doméstico. Uno de ellos ejecuta un servidor web y queremos que se pueda acceder a él desde Internet.

El router tiene dos interfaces:

- **Interfaz WAN:** conectada al proveedor de Internet. Es la interfaz por la que llegan las conexiones desde el exterior.
- **Interfaz LAN:** conectada a nuestra red privada, donde están los ordenadores y servidores de casa.

El objetivo es que una petición que llegue desde Internet a la dirección IP pública del router y a un puerto determinado sea redirigida a la dirección IP privada y al puerto del servidor correspondiente.

![Esquema de red de ejemplo](../../img/interT_esquema_red.png)

En el esquema original se utilizan dos routers para simular Internet y la red doméstica. Si se dispone de dos routers, se puede reproducir ese escenario. Si solo se dispone de un router, este será el router doméstico y la red exterior se simulará mediante un equipo conectado desde otra red.

Los equipos y direcciones del esquema son únicamente un ejemplo. En vuestra casa tendréis que utilizar las direcciones IP reales de vuestra red.

## 2. Antes de configurar la redirección

Antes de crear la regla, debemos conocer los siguientes datos:

1. **Dirección IP privada del servidor:** es la dirección del equipo de nuestra red local donde está instalado el servicio. En el ejemplo utilizaremos `192.168.0.8`.
2. **Puerto del servicio:** es el puerto TCP o UDP en el que escucha el servicio. Para un servidor web HTTP utilizaremos TCP 80.
3. **Dirección IP pública del router:** es la dirección que el proveedor de Internet asigna a la interfaz WAN del router. Es la dirección a la que se conectarán los equipos externos.

La dirección IP del servidor debe mantenerse fija. Para ello podemos configurarla manualmente en el equipo o crear una **reserva DHCP** en el router. Si cambia la IP privada del servidor, la regla de redirección dejará de apuntar al equipo correcto.

En el ejemplo de esta práctica:

| Dato | Valor de ejemplo |
|---|---|
| Servicio | Servidor web HTTP |
| Protocolo | TCP |
| Puerto externo del router | 80 |
| IP privada del servidor | `192.168.0.8` |
| Puerto interno del servidor | 80 |

## 3. Configuración en el router doméstico

Accedemos a la página de administración del router desde un navegador. La dirección de acceso, el usuario y la contraseña dependen del router y de la configuración del proveedor.

En primer lugar, localizamos la dirección IP asignada a la interfaz WAN o de Internet. 

### 3.1. Localizar la opción de redirección de puertos

En el ejemplo utilizado, la opción se encuentra en:

**Forwarding → Virtual Servers**

![Menú Virtual Servers](../../img/interT_menu_virtual_servers.png)

En otros routers puede encontrarse en apartados como:

- NAT / Redirección de puertos.
- Port Forwarding.
- Servidores virtuales.
- Firewall / Reglas NAT.

### 3.2. Crear una regla

Añadimos una nueva regla para el servidor web. Introducimos los datos siguientes:

| Campo | Valor del ejemplo | Significado |
|---|---|---|
| Service Port / Puerto externo | `80` | Puerto al que llegará la conexión desde Internet |
| Internal Port / Puerto interno | `80` | Puerto del servicio en el servidor |
| IP Address / Dirección IP | `192.168.0.8` | IP privada del servidor |
| Protocol / Protocolo | `TCP` | Protocolo utilizado por HTTP |
| Status / Estado | `Enabled` | Regla habilitada |

![Ejemplo de regla Virtual Server](../../img/interT_regla_virtual_server.png)

Guardamos los cambios. A partir de ese momento, las conexiones que lleguen desde Internet a la IP pública del router por el puerto TCP 80 se enviarán al equipo `192.168.0.8`, puerto 80.

En general, el puerto externo y el puerto interno pueden ser diferentes. Por ejemplo, podríamos utilizar el puerto externo `8080` y redirigirlo al puerto interno `80`. En ese caso, desde el exterior accederíamos utilizando:

`http://IP_PUBLICA:8080`

## 4. Comprobar el funcionamiento

Para comprobar la regla debemos realizar la conexión **desde fuera de nuestra red local**.

Podemos hacerlo de alguna de estas formas:

- Desde un ordenador conectado a otra red.
- Desde un teléfono móvil, desactivando previamente la conexión Wi-Fi para que utilice los datos móviles.
- Desde otra conexión a Internet disponible.

En el navegador del equipo externo escribimos la dirección IP pública del router y el puerto configurado. Si hemos utilizado el puerto 80, sería:

`http://IP_PUBLICA`

Si hemos utilizado el puerto externo 8080:

`http://IP_PUBLICA:8080`

Si la configuración es correcta, se mostrará la página web del servidor.

> **Atención:** probar la IP pública desde un equipo conectado a la misma red local puede no funcionar. Algunos routers no permiten este tipo de acceso desde dentro de la propia red (NAT loopback o NAT hairpin). Para comprobar la redirección, utilizad una conexión externa.

También hay que tener en cuenta que algunos proveedores utilizan CG-NAT o no asignan una dirección IPv4 pública directamente al router. En ese caso, la redirección de puertos puede no funcionar desde Internet aunque la regla esté correctamente configurada.

---

## Alternativa 2: realizar la práctica con un router virtual MikroTik

Si no podéis configurar el router de vuestra casa, podéis realizar la práctica utilizando un router virtual MikroTik en VirtualBox.

En este escenario se utiliza una máquina MikroTik con dos interfaces de red:

- Una interfaz conectada a la red puente, que representa la conexión hacia el exterior.
- Otra interfaz conectada a una red interna, donde estarán los servidores y clientes virtuales.

Los equipos virtuales de la red local se conectan a la misma red interna. El router MikroTik será el único equipo con dos adaptadores de red.

### 1. Escenario de ejemplo

| Equipo | Dirección IP | Función |
|---|---:|---|
| PC Windows de la red exterior | `10.0.0.107` | Equipo desde el que se realizan las pruebas |
| MikroTik, interfaz WAN | `10.0.0.149` | Conexión hacia la red exterior |
| MikroTik, interfaz LAN | `192.168.1.254` | Puerta de enlace de la red interna |
| Servidor Ubuntu | `192.168.1.100` | Servidor HTTP, TCP 80 |
| Equipo Ubuntu | `192.168.1.99` | Servidor FTP, TCP 21 |
| Equipo Windows | `192.168.1.98` | Escritorio remoto, TCP 3389 |

La red interna del ejemplo es `192.168.1.0/24`. Se configuran los equipos virtuales con el adaptador de red en modo **Red interna** y se selecciona el mismo nombre de red. El router MikroTik tendrá, además, el adaptador conectado a la red puente.

![Configuración de red y terminal MikroTik](../../img/interT_mikrotik_red_y_terminal.png)  

### 2. Crear las reglas de redirección en MikroTik  

Podemos acceder a MikroTik desde su interfaz web de gestión (WebFig) y abrir el apartado **Terminal**, o conectarnos directamente mediante SSH.

![Configuración de red y terminal MikroTik](../../img/interT_mikrotik_red_y_terminal2.png)  

Introducimos los siguientes comandos:

**Redirigir el puerto externo 8081 al servidor web `192.168.1.100`, puerto 80:**

```bash
ip firewall nat add chain=dstnat protocol=tcp dst-port=8081 action=dst-nat to-addresses=192.168.1.100 to-ports=80
```

**Redirigir el puerto externo 2121 al servidor FTP `192.168.1.99`, puerto 21:**

```bash
ip firewall nat add chain=dstnat protocol=tcp dst-port=2121 action=dst-nat to-addresses=192.168.1.99 to-ports=21
```

**Redirigir el puerto externo 3389 al equipo Windows `192.168.1.98`, puerto 3389:**

```bash
ip firewall nat add chain=dstnat protocol=tcp dst-port=3389 action=dst-nat to-addresses=192.168.1.98 to-ports=3389
```

Estas reglas indican a MikroTik que las conexiones TCP que lleguen a los puertos externos indicados deben enviarse a la dirección IP y al puerto del equipo interno correspondiente.

![Reglas de redirección en MikroTik](../../img/interT_mikrotik_reglas.png)  

En WebFig, las reglas aparecerán en **IP → Firewall → NAT**.

![Reglas de redirección en MikroTik](../../img/interT_mikrotik_webfig.png)

### 3. Comprobar las conexiones

Desde el PC Windows situado en la red exterior (`10.0.0.107`), probamos los servicios utilizando la dirección IP de la interfaz WAN de MikroTik y el puerto externo configurado:

| Servicio | Dirección a utilizar desde el equipo externo | Equipo interno |
|---|---|---|
| FTP | `10.0.0.149:2121` | `192.168.1.99:21` |
| Escritorio remoto (RDP) | `10.0.0.149:3389` | `192.168.1.98:3389` |
| HTTP | `http://10.0.0.149:8081` | `192.168.1.100:80` |

Para comprobar HTTP, introducimos `http://10.0.0.149:8081` en el navegador. Para FTP, utilizamos un cliente FTP como FileZilla indicando el servidor `10.0.0.149` y el puerto `2121`. Para RDP, nos conectamos a `10.0.0.149:3389`.

![Pruebas de conexión desde la red exterior](../../img/interT_mikrotik_pruebas.png)

---

## Trabajo que hay que entregar

Realizad la configuración utilizando **una de las dos opciones**:

- **Opción A: router doméstico.** Configurad una regla de redirección de puertos en vuestro router para permitir el acceso desde el exterior a uno de los servicios instalados durante el curso.
- **Opción B: router virtual MikroTik.** Reproducid el escenario del apartado **Alternativa 2** y configurad las reglas de redirección indicadas.

Entregad un documento o archivo PDF que incluya:

1. La opción elegida: router doméstico o MikroTik virtual.
2. Una captura de la configuración de la regla de redirección de puertos.
3. La dirección IP y el puerto del equipo servidor al que se redirige la conexión.
4. Una captura que demuestre que se puede acceder al servicio desde la red exterior.
5. Una breve explicación de qué hace la regla configurada: desde qué IP/puerto llega la conexión y a qué IP/puerto se redirige.

Si no podéis realizar la prueba desde el exterior por las características de vuestra conexión doméstica (por ejemplo, CG-NAT), indicadlo en la entrega y aportad las capturas de la configuración realizada. No afirméis que la conexión funciona si no habéis podido comprobarla.
