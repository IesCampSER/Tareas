# **RA8. Acceso desde redes locales a redes públicas**

## **1. Introducción**

> **Nota sobre los diagramas:** los cuatro esquemas de la carpeta `imagenes/` se han creado expresamente para estos apuntes y utilizan los ejemplos de direccionamiento del tema.


En este tema vamos a estudiar cómo permitir que los equipos de una **red
privada local (LAN)** puedan comunicarse con otras redes, especialmente
con Internet, utilizando un dispositivo que actúa como pasarela.

También veremos cómo controlar el tráfico que atraviesa esa pasarela,
mejorar el rendimiento de las comunicaciones y permitir que usuarios
externos puedan acceder a servicios que se encuentran dentro de nuestra
red privada.

Al finalizar el tema deberás saber:

-   Configurar un equipo con dos interfaces de red.
-   Convertir un equipo Linux en una pasarela o router.
-   Permitir que los equipos de una red privada accedan a Internet.
-   Configurar NAT y reglas básicas de cortafuegos.
-   Conocer los mecanismos de caché y proxy.
-   Permitir el encaminamiento de paquetes entre diferentes redes.
-   Publicar un servicio interno para que pueda utilizarse desde una red
    externa.

## **2. Redes privadas y redes públicas**

Una **red privada** es una red que utiliza direcciones IP reservadas
para redes internas. Se utilizan habitualmente en viviendas, centros
educativos y empresas.

Los rangos de direcciones IPv4 privadas son:

  Rango privado    Ejemplo
  ---------------- --------------
  10.0.0.0/8       10.0.0.10
  172.16.0.0/12    172.16.5.20
  192.168.0.0/16   192.168.20.7

Estas direcciones no se encaminan directamente por Internet. Por eso,
los equipos que utilizan direcciones privadas necesitan algún mecanismo
para comunicarse con redes públicas.

Una **dirección IP pública** es una dirección que puede utilizarse para
identificar un dispositivo o interfaz en Internet y que es encaminable
en la red pública.

Normalmente, el proveedor de Internet asigna una dirección pública al
router de la organización o vivienda.

### **Ejemplo de una red privada**

En nuestro laboratorio podemos tener una red con esta configuración:

  Dispositivo            Dirección IP
  ---------------------- ---------------
  Pasarela               192.168.20.1
  Equipo cliente 1       192.168.20.10
  Equipo cliente 2       192.168.20.11
  Servidor web interno   192.168.20.5

Todos los equipos pertenecen a la red `192.168.20.0/24`.

La dirección `192.168.20.1` será la puerta de enlace predeterminada de
los equipos clientes.

## **3. La pasarela o gateway**

Una **pasarela (gateway)** es un dispositivo que conecta dos o más redes
diferentes y permite que los equipos de una red puedan comunicarse con
equipos de otras redes.

Puede ser un router físico o un ordenador que disponga de varias
interfaces de red y tenga habilitado el encaminamiento de paquetes.

En este tema utilizaremos un ordenador Linux como pasarela.

Para ello necesitará:

-   Una interfaz de red conectada a la red privada.
-   Otra interfaz de red conectada a la red externa o pública.

### **3.1. Esquema de funcionamiento**

![Esquema de una pasarela Linux entre la LAN privada e Internet](imagenes/01-pasarela-linux.png)


[How To Setup A Linux Server: Linux Internet Gateway Server
La pasarela dispone de dos interfaces de red:

-   **Interfaz LAN:** conectada a la red privada.
-   **Interfaz WAN:** conectada a la red externa.

Cuando un equipo de la red privada quiere comunicarse con Internet,
envía sus paquetes a la pasarela. Esta se encarga de encaminarlos hacia
la red externa.

### **3.2. Hardware necesario**

Para montar una pasarela necesitaremos:

-   Un ordenador o máquina virtual.
-   Dos tarjetas de red o interfaces de red virtuales.
-   Un sistema operativo que permita configurar el encaminamiento y el
    cortafuegos.

Por ejemplo, en VirtualBox podemos configurar dos adaptadores de red:

  Adaptador     Conexión            Dirección
  ------------- ------------------- -----------------
  Adaptador 1   NAT o red externa   DHCP
  Adaptador 2   Red interna         192.168.20.1/24

En Linux podemos consultar las interfaces disponibles mediante:

    ip -br address

Y consultar la tabla de rutas:

    ip route

## **4. Cómo se comunican las redes a través de una pasarela**

Cuando un ordenador quiere enviar información a otro equipo, primero
comprueba si el destino pertenece a su misma red.

-   Si pertenece a su misma red, envía los paquetes directamente al
    equipo de destino.
-   Si pertenece a otra red, envía los paquetes a su puerta de enlace
    predeterminada.

Por ejemplo, tenemos un ordenador con IP `192.168.20.10/24` que quiere
acceder a un servidor de Internet.

Como el servidor no pertenece a la red `192.168.20.0/24`, el ordenador
enviará los paquetes a la pasarela `192.168.20.1`.

La pasarela consultará su tabla de rutas para decidir por qué interfaz
debe enviar los paquetes.

[How the Internet Works: Explained Simply for
### **4.1. Puerta de enlace predeterminada**

La **puerta de enlace predeterminada** es la dirección IP del
dispositivo al que un equipo envía los paquetes destinados a redes
diferentes de la suya.

En nuestro ejemplo, los clientes tendrán esta configuración:

  Parámetro          Valor
  ------------------ -------------------------
  Dirección IP       192.168.20.10
  Máscara            255.255.255.0
  Puerta de enlace   192.168.20.1
  DNS                Servidor DNS disponible

En Linux podemos consultar la puerta de enlace mediante:

    ip route

Una ruta predeterminada aparece de forma similar a esta:

    default via 192.168.20.1 dev enp0s3

Esto significa que los paquetes cuyo destino no coincide con ninguna
ruta más específica se enviarán a `192.168.20.1`.

## **5. Activar el reenvío de paquetes en Linux**

Por defecto, Linux funciona como un equipo final: recibe y envía sus
propios paquetes, pero no reenvía automáticamente los paquetes que
recibe de una interfaz hacia otra.

Para que Linux pueda funcionar como router o pasarela debemos activar el
**reenvío IP (IP forwarding)**.

### **5.1. Activación temporal**

Podemos activar el reenvío IPv4 mediante:

    sudo sysctl -w net.ipv4.ip_forward=1

Para comprobar si está activado:

    sysctl net.ipv4.ip_forward

Los valores posibles son:

-   `1`: reenvío activado.
-   `0`: reenvío desactivado.

### **5.2. Activación permanente**

Si queremos que el reenvío continúe activado después de reiniciar el
equipo, editaremos el archivo:

    sudo nano /etc/sysctl.conf

Buscaremos o añadiremos la siguiente línea:

    net.ipv4.ip_forward=1

Guardamos los cambios y aplicamos la configuración:

    sudo sysctl -p

**Importante:** activar el reenvío IP no es suficiente para tener una
pasarela completamente operativa. También necesitamos configurar
correctamente las rutas, el NAT cuando sea necesario y las reglas del
cortafuegos.

## **6. NAT: compartir una conexión a Internet**

Los equipos de una red privada utilizan direcciones IP que no son
encaminables directamente por Internet.

Para permitir que varios equipos privados accedan a Internet utilizando
una única dirección pública se utiliza habitualmente **NAT (Network
Address Translation)**, o traducción de direcciones de red.

NAT modifica la información de direccionamiento de los paquetes para
permitir su comunicación entre redes.

### **6.1. NAT de salida o masquerading**

![Funcionamiento del NAT de salida o masquerading](imagenes/02-nat-masquerading.png)


En las redes domésticas y pequeñas empresas se utiliza habitualmente una
modalidad de NAT denominada **masquerading**.

Consiste en sustituir la dirección IP de origen de los paquetes por la
dirección IP de la interfaz externa de la pasarela.

Veamos un ejemplo.

Un ordenador de nuestra red privada tiene la dirección:

`192.168.20.10`

Quiere acceder a un servidor de Internet.

1.  El ordenador envía un paquete con origen `192.168.20.10`.
2.  La pasarela recibe el paquete.
3.  NAT sustituye la dirección de origen por la dirección de la interfaz
    externa.
4.  El servidor de Internet recibe el paquete y responde a esa dirección
    externa.
5.  La pasarela identifica la conexión y entrega la respuesta al
    ordenador original.

[IPv4 Addressing and Subnetting Fundamentals \| by Adem Dikkaya \| Apr,
2026 \|
De esta forma, varios equipos de la red privada pueden compartir una
misma conexión a Internet.

### **6.2. Configurar NAT con nftables**

En las distribuciones Linux actuales podemos utilizar `nftables` para
configurar la traducción de direcciones.

Supongamos que:

-   La interfaz externa es `enp0s3`.
-   La interfaz privada es `enp0s8`.

Podemos crear una regla básica de NAT de salida:

    sudo nft add table ip nat

Creamos una cadena para la traducción de direcciones:

    sudo nft 'add chain ip nat postrouting { type nat hook postrouting priority 100; }'

Añadimos la regla de masquerading:

    sudo nft add rule ip nat postrouting oifname "enp0s3" masquerade

Esta regla indica que los paquetes que salgan por la interfaz `enp0s3`
utilizarán la dirección IP de dicha interfaz como dirección de origen.

Para consultar las reglas configuradas:

    sudo nft list ruleset

**Importante:** los nombres de las interfaces deben adaptarse a cada
equipo. Además, esta configuración de NAT debe complementarse con reglas
de filtrado que permitan el tráfico necesario.

### **6.3. Diferencia entre NAT y cortafuegos**

Aunque suelen utilizarse conjuntamente, NAT y cortafuegos realizan
funciones diferentes.

  -----------------------------------------------------------------------
  NAT                                     Cortafuegos
  --------------------------------------- -------------------------------
  Modifica direcciones IP y, en           Controla qué tráfico se permite
  ocasiones, puertos.                     y cuál se bloquea.

  Permite que equipos privados compartan  Protege la red frente a
  una dirección pública.                  comunicaciones no autorizadas.

  Facilita la comunicación entre redes    Aplica reglas de seguridad.
  con direccionamiento diferente.         
  -----------------------------------------------------------------------

## **7. Control de acceso: el cortafuegos**

La pasarela es un punto estratégico de la red, ya que por ella circula
el tráfico entre la red privada y las redes externas.

Por este motivo, debemos controlar qué comunicaciones están permitidas.

Un **cortafuegos (firewall)** es un sistema que permite o bloquea el
tráfico de red siguiendo un conjunto de reglas.

Las reglas pueden tener en cuenta:

-   Dirección IP de origen.
-   Dirección IP de destino.
-   Puerto de origen o destino.
-   Protocolo utilizado (TCP, UDP, ICMP...).
-   Interfaz por la que entra o sale el paquete.
-   Estado de la conexión.

### **7.1. Políticas de seguridad**

Una configuración habitual consiste en bloquear por defecto las
conexiones no autorizadas y permitir únicamente el tráfico necesario.

Por ejemplo:

  -----------------------------------------------------------------------
  Tipo de tráfico                            Acción
  ------------------------------------------ ----------------------------
  Red privada → Internet                     Permitir

  Respuestas a conexiones iniciadas desde la Permitir
  red privada                                

  Internet → red privada, conexiones nuevas  Denegar

  Internet → servidor interno publicado      Permitir solo el servicio
                                             autorizado

  Acceso de administración desde equipos     Denegar
  desconocidos                               
  -----------------------------------------------------------------------

### **7.2. Seguimiento del estado de las conexiones**

Los cortafuegos modernos pueden realizar un seguimiento del estado de
las conexiones (*stateful firewall*).

Esto significa que recuerdan las conexiones que se han establecido y
pueden reconocer los paquetes que pertenecen a ellas.

Por ejemplo, si un ordenador de nuestra red privada inicia una conexión
con un servidor web de Internet, el cortafuegos permitirá las respuestas
correspondientes sin necesidad de permitir cualquier conexión nueva
procedente del exterior.

Algunos estados habituales son:

-   `new`: paquete que inicia una conexión nueva.
-   `established`: paquete perteneciente a una conexión ya establecida.
-   `related`: tráfico relacionado con una conexión existente.
-   `invalid`: paquete que no se corresponde con una conexión válida.

### **7.3. ¿Por qué es importante controlar el tráfico?**

Si permitimos cualquier comunicación entre Internet y nuestra red
privada, los equipos internos podrían quedar expuestos a accesos no
autorizados.

Por tanto, debemos:

-   Permitir únicamente los servicios necesarios.
-   Bloquear conexiones externas no solicitadas.
-   Limitar el acceso a los servicios de administración.
-   Revisar periódicamente las reglas.
-   Mantener actualizados los sistemas.

## **8. Acelerar las comunicaciones: caché y proxy**

Además de encaminar y filtrar el tráfico, algunas pasarelas pueden
incorporar mecanismos para mejorar el rendimiento de las comunicaciones.

Los más habituales son las cachés y los servidores proxy.

### **8.1. Caché**

Una **caché** es un sistema que almacena temporalmente información que
ya se ha solicitado para poder reutilizarla posteriormente.

Por ejemplo, cuando un ordenador consulta la dirección IP de un nombre
de dominio, un servidor DNS puede almacenar la respuesta durante un
tiempo.

Si otro equipo consulta ese mismo dominio y la información sigue siendo
válida, el servidor puede responder utilizando la información almacenada
sin tener que realizar una nueva consulta externa.

La duración de una respuesta DNS se controla mediante el parámetro TTL
(*Time To Live*).

[Panduan Dasar DNS untuk Pemula: Pengertian, Fungsi, dan Cara Kerjanya
\| Basis Pengetahuan
**Ventajas de la caché:**

-   Reduce las consultas repetidas.
-   Puede disminuir el tiempo de respuesta.
-   Reduce el tráfico hacia servidores externos.
-   Disminuye la carga de determinados servicios.

### **8.2. Servidor proxy**

![Recorrido de una petición a través de un proxy con caché](imagenes/03-proxy-cache.png)


Un **proxy** es un servidor intermediario entre los clientes de una red
y los servidores a los que desean acceder.

Por ejemplo, en un centro educativo podemos configurar un proxy para
centralizar el acceso web de los ordenadores del aula.

Cuando un alumno solicita una página web:

1.  El navegador envía la petición al proxy.
2.  El proxy realiza la petición al servidor de destino.
3.  El servidor devuelve la información al proxy.
4.  El proxy entrega la respuesta al navegador.

[何为"代理服务器"？代理服务器的主要功能有哪些？ - 新闻公告 -
Algunos proxies incorporan sistemas de caché. Si un contenido puede
almacenarse y reutilizarse, el proxy puede servirlo directamente sin
tener que descargarlo otra vez.

### **8.3. Ventajas y limitaciones**

  -----------------------------------------------------------------------------
  Mecanismo    Ventajas                      Limitaciones
  ------------ ----------------------------- ----------------------------------
  Caché DNS    Reduce consultas repetidas y  La información almacenada puede
               agiliza la resolución de      caducar.
               nombres.                      

  Proxy con    Puede reutilizar contenidos y No todos los contenidos se pueden
  caché        centralizar el acceso web.    almacenar.

  Compresión   Reduce el volumen de datos    Consume recursos del sistema y no
               transmitidos en determinados  resulta útil para datos ya
               casos.                        comprimidos.

  QoS          Permite priorizar             No aumenta el ancho de banda
               determinados tipos de         disponible.
               tráfico.                      
  -----------------------------------------------------------------------------

### **8.4. Escenarios de aplicación**

Estos mecanismos pueden resultar útiles en:

-   Centros educativos con muchos ordenadores.
-   Empresas donde numerosos trabajadores consultan los mismos recursos.
-   Redes con conexiones a Internet limitadas.
-   Organizaciones que quieren centralizar y controlar el acceso web.
-   Redes donde se realizan muchas consultas DNS repetidas.

## **9. Encaminamiento: reexpedir tráfico entre interfaces**

Una pasarela debe poder reenviar los paquetes que recibe por una
interfaz hacia otra interfaz.

Esta función se denomina **encaminamiento (routing)**.

Para decidir por dónde debe enviar cada paquete, el sistema consulta su
tabla de rutas.

En Linux podemos consultarla mediante:

    ip route

Por ejemplo:

    192.168.20.0/24 dev enp0s8
    default via 192.168.1.1 dev enp0s3

Esta tabla indica:

-   Para llegar a la red `192.168.20.0/24`, utilizar la interfaz
    `enp0s8`.
-   Para llegar a cualquier otra red sin una ruta más específica,
    utilizar la puerta de enlace `192.168.1.1` a través de `enp0s3`.

### **9.1. Conectar varias redes**

Un ordenador puede disponer de tres o más interfaces y conectar varias
redes diferentes.

Por ejemplo:

[Connecting Three Different Networks with a
Para que la comunicación funcione:

-   El router debe tener una interfaz conectada a cada red.
-   Debe estar activado el reenvío IP.
-   Los equipos deben conocer las rutas necesarias.
-   Los cortafuegos deben permitir las comunicaciones.
-   Deben existir rutas de retorno para que las respuestas puedan llegar
    al origen.

### **9.2. Diferencia entre encaminamiento y NAT**

Es importante no confundir ambos conceptos.

  -----------------------------------------------------------------------
  Encaminamiento                       NAT
  ------------------------------------ ----------------------------------
  Decide por qué interfaz se envía un  Modifica direcciones IP y, en
  paquete.                             algunos casos, puertos.

  Permite comunicar redes diferentes.  Permite traducir direcciones entre
                                       redes.

  Consulta la tabla de rutas.          Utiliza reglas de traducción.

  No necesita modificar necesariamente Modifica la información de
  las direcciones IP.                  direccionamiento traducida.
  -----------------------------------------------------------------------

## **10. Publicar un servicio interno: redirección de puertos**

Hasta ahora hemos visto cómo los equipos de una red privada pueden
iniciar conexiones hacia Internet.

Pero ¿qué ocurre si queremos que una persona desde Internet pueda
acceder a un servidor que tenemos dentro de nuestra red privada?

Por ejemplo, tenemos un servidor web con dirección IP `192.168.20.5` y
queremos que cualquier usuario externo pueda consultar la página web que
contiene.

El problema es que las direcciones privadas no son accesibles
directamente desde Internet.

Para solucionar este problema podemos configurar una **redirección de
puertos (port forwarding)** en el router o pasarela.

### **10.1. ¿Cómo funciona la redirección de puertos?**

![Redirección de puertos mediante DNAT hacia un servidor interno](imagenes/04-redireccion-puertos-dnat.png)


Supongamos que tenemos esta configuración:

-   Pasarela: dirección privada `192.168.20.1`.
-   Servidor web: dirección privada `192.168.20.5`.
-   Servicio web: TCP, puerto 80.
-   Dirección pública: dirección externa de la pasarela.

Configuramos una regla para que todas las conexiones que lleguen a la
dirección pública de la pasarela por el puerto TCP 80 se envíen al
servidor `192.168.20.5`, puerto 80.

[What Is Port Forwarding? Why You Need It and How It Works ---
De esta forma, un usuario externo puede acceder al servidor web
utilizando la dirección pública de la pasarela.

### **10.2. DNAT**

La técnica utilizada para realizar esta operación se denomina **DNAT
(Destination Network Address Translation)**.

Consiste en modificar la dirección IP de destino de los paquetes.

En nuestro ejemplo:

  Antes de DNAT                        Después de DNAT
  ------------------------------------ -----------------------
  Destino: IP pública de la pasarela   Destino: 192.168.20.5
  Puerto: 80                           Puerto: 80
  Protocolo: TCP                       Protocolo: TCP

También podemos modificar el puerto de destino.

Por ejemplo, podríamos configurar que las conexiones que lleguen desde
Internet por el puerto 8080 se envíen al puerto 80 del servidor interno.

### **10.3. Configurar DNAT con nftables**

Suponiendo que:

-   La interfaz externa es `enp0s3`.
-   El servidor interno tiene la IP `192.168.20.5`.
-   Queremos publicar el puerto 80.

Creamos la tabla NAT:

    sudo nft add table ip nat

Creamos una cadena para las conexiones entrantes:

    sudo nft 'add chain ip nat prerouting { type nat hook prerouting priority -100; }'

Añadimos la regla de redirección:

    sudo nft add rule ip nat prerouting iifname "enp0s3" tcp dport 80 dnat to 192.168.20.5:80

Esta regla indica que las conexiones TCP que lleguen por el puerto 80 de
la interfaz externa deben dirigirse al servidor interno `192.168.20.5`.

**Importante:** esta regla únicamente realiza la traducción de destino.
Para que el servicio funcione correctamente también debemos:

-   Tener activado el reenvío IP.
-   Permitir el tráfico reenviado en el cortafuegos.
-   Comprobar que el servidor web está funcionando.
-   Configurar correctamente la puerta de enlace del servidor.
-   Asegurarnos de que el router externo permite que el tráfico llegue a
    nuestra pasarela.

### **10.4. ¿Qué ocurre si tenemos dos routers?**

En algunos escenarios tenemos dos routers:

-   El router del proveedor de Internet.
-   Una segunda pasarela que administra nuestra red privada.

En ese caso puede ser necesario configurar la redirección de puertos en
ambos dispositivos.

[networking - Webhosting on a "Double NAT" network behind Altice One
Gateway - Super
Si el primer router no reenvía el tráfico hacia el segundo, las
conexiones externas nunca llegarán al servidor interno.

### **10.5. Seguridad al publicar servicios**

Publicar un servicio significa permitir que usuarios externos intenten
conectarse a un equipo de nuestra red privada.

Por tanto, debemos tomar precauciones:

-   Publicar únicamente los puertos necesarios.
-   No exponer servicios de administración a Internet si no es
    imprescindible.
-   Mantener actualizado el servidor.
-   Utilizar HTTPS para proteger las comunicaciones web.
-   Configurar contraseñas seguras.
-   Revisar los registros del servidor y del cortafuegos.
-   Restringir el acceso cuando sea posible.

## **11. Comprobación del funcionamiento de la pasarela**

Una vez configurada la pasarela, debemos comprobar que los equipos de la
red privada pueden acceder a otras redes.

Es importante realizar las comprobaciones paso a paso para localizar
posibles errores.

### **11.1. Comprobar la configuración IP**

En el equipo cliente ejecutamos:

    ip -br address

Comprobamos que tiene una dirección IP correcta.

Después consultamos las rutas:

    ip route

Debemos comprobar que aparece la dirección de nuestra pasarela como
puerta de enlace predeterminada.

### **11.2. Comprobar la conexión con la pasarela**

Ejecutamos:

    ping -c 4 192.168.20.1

Si recibimos respuesta, existe conectividad IP con la pasarela.

Si no recibimos respuesta, debemos revisar:

-   La configuración IP.
-   La máscara de red.
-   La conexión de los adaptadores.
-   Las reglas del cortafuegos.

Hay que tener en cuenta que algunos equipos bloquean las peticiones
ICMP, por lo que un `ping` sin respuesta no demuestra necesariamente que
el equipo esté apagado.

### **11.3. Comprobar la salida a Internet**

Probamos la conexión con una dirección IP externa:

    ping -c 4 1.1.1.1

Si funciona, tenemos conectividad IP hacia ese destino.

Si no funciona, puede existir un problema de:

-   Encaminamiento.
-   Reenvío IP.
-   NAT.
-   Reglas del cortafuegos.
-   Conexión externa.

### **11.4. Comprobar la resolución DNS**

Para comprobar que funciona la resolución de nombres:

    nslookup www.google.com

También podemos utilizar:

    getent hosts www.google.com

Si podemos acceder a una dirección IP externa pero no resolver nombres
de dominio, probablemente tengamos un problema de configuración DNS.

### **11.5. Comprobar el acceso web**

Podemos comprobar el acceso a un servidor web externo mediante:

    curl -I https://www.google.com

El comando `curl` realiza una petición HTTP. La opción `-I` solicita
únicamente las cabeceras de respuesta.

### **11.6. Comprobar el acceso al servidor interno desde el exterior**

Para verificar la redirección de puertos debemos realizar la prueba
desde un equipo que esté realmente fuera de nuestra red privada.

Por ejemplo:

    curl -I http://IP_PUBLICA

Sustituiremos `IP_PUBLICA` por la dirección pública de nuestra pasarela.

Si la configuración es correcta, recibiremos una respuesta del servidor
web interno.

**Atención:** probar desde la propia red privada utilizando la dirección
pública puede no funcionar si el router no admite NAT loopback o hairpin
NAT. Por eso es importante realizar la prueba desde una red externa.

### **11.7. Diagnóstico de problemas**

  -----------------------------------------------------------------------
  Problema                             Posibles causas
  ------------------------------------ ----------------------------------
  El cliente no llega a la pasarela    Error de IP, máscara o adaptadores
                                       de red.

  Llega a la pasarela, pero no a otras Reenvío IP desactivado o rutas
  redes                                incorrectas.

  Hay conexión por IP, pero no         Problemas de DNS.
  funcionan los nombres                

  Los clientes salen a Internet, pero  Error en DNAT, cortafuegos o ruta
  no se accede al servidor interno     de retorno.

  El servidor interno recibe la        Servicio detenido, puerto
  petición, pero no responde           incorrecto o cortafuegos del
                                       servidor.
  -----------------------------------------------------------------------

## **12. Resumen de conceptos**

  -----------------------------------------------------------------------
  Concepto               Función
  ---------------------- ------------------------------------------------
  Pasarela o gateway     Conecta redes diferentes.

  Puerta de enlace       Router al que un equipo envía el tráfico
  predeterminada         destinado a otras redes.

  Encaminamiento         Decide por dónde se envían los paquetes.
  (routing)              

  Reenvío IP             Permite que un equipo Linux reenvíe paquetes
                         entre interfaces.

  NAT                    Traduce direcciones IP.

  Masquerading           NAT de salida que utiliza la dirección de la
                         interfaz externa.

  Cortafuegos (firewall) Controla qué tráfico se permite y cuál se
                         bloquea.

  Proxy                  Servidor intermediario entre clientes y
                         servidores.

  Caché                  Almacena temporalmente información para
                         reutilizarla.

  DNAT                   Modifica la dirección IP de destino.

  Redirección de puertos Envía conexiones recibidas en un puerto hacia un
                         servicio interno.
  -----------------------------------------------------------------------

## **13. Actividades de repaso**

Responde a las siguientes cuestiones utilizando tus propias palabras.
Cuando sea necesario, incluye ejemplos o esquemas.

1.  ¿Qué diferencia existe entre una dirección IP privada y una
    dirección IP pública?
2.  ¿Por qué necesita una pasarela al menos dos interfaces de red para
    conectar dos redes diferentes?
3.  ¿Qué función tiene la puerta de enlace predeterminada de un equipo?
4.  ¿Qué ocurriría si un equipo tiene configurada una puerta de enlace
    que no pertenece a su red local?
5.  ¿Qué parámetro de Linux permite activar el reenvío de paquetes IPv4?
6.  Explica qué problema resuelve NAT cuando varios equipos privados
    acceden a Internet.
7.  ¿En qué se diferencian NAT y un cortafuegos?
8.  ¿Qué ventaja puede aportar una caché DNS?
9.  ¿Qué es un proxy? Pon un ejemplo de utilización en un centro
    educativo.
10. ¿Qué información utiliza un router para decidir por qué interfaz
    debe enviar un paquete?
11. ¿Qué diferencia existe entre NAT de salida y DNAT?
12. ¿Para qué sirve una redirección de puertos?
13. ¿Por qué no basta con configurar DNAT para publicar un servidor
    interno?
14. ¿Por qué es necesario comprobar el acceso a un servicio publicado
    desde una red externa?
15. Un cliente puede hacer ping a `1.1.1.1`, pero no puede acceder a
    `www.google.com`. ¿Qué elemento revisarías primero y por qué?

## **14. Vocabulario básico**

-   **LAN:** red de área local.
-   **WAN:** red de área extensa; en este tema, la conexión hacia una
    red externa.
-   **Gateway:** pasarela o puerta de enlace.
-   **Router:** dispositivo que conecta redes y encamina paquetes.
-   **Routing:** encaminamiento de paquetes.
-   **NAT:** traducción de direcciones de red.
-   **Masquerading:** modalidad de NAT que utiliza la dirección de la
    interfaz de salida.
-   **DNAT:** traducción de la dirección de destino.
-   **Port forwarding:** redirección de puertos.
-   **Firewall:** cortafuegos.
-   **Proxy:** servidor intermediario.
-   **Caché:** almacenamiento temporal de información para reutilizarla.
-   **IP forwarding:** reenvío de paquetes IP entre interfaces.
-   **TTL:** tiempo de vida; en DNS indica durante cuánto tiempo puede
    considerarse válida una respuesta almacenada en caché.

**Relación con los criterios de evaluación del RA8:** el tema aborda la
instalación y configuración del hardware de la pasarela, la instalación
y características del software de encaminamiento, la configuración de
los clientes, el control del tráfico, los mecanismos de mejora del
rendimiento, el reenvío entre interfaces, la comprobación de la
conectividad y la publicación de servicios internos.
