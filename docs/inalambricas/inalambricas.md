# Redes inalámbricas: puntos de acceso y routers Wi-Fi

## 1. Introducción a las redes inalámbricas

Una red inalámbrica permite conectar dispositivos a una red local sin necesidad de utilizar cables de red. Para ello utiliza ondas de radio, principalmente en las bandas de frecuencia de 2,4 GHz, 5 GHz y 6 GHz.

La tecnología más utilizada para crear redes inalámbricas locales es **Wi-Fi**, basada en los estándares IEEE 802.11.

Entre los dispositivos que pueden conectarse a una red Wi-Fi encontramos:
- Ordenadores portátiles y de sobremesa con adaptador inalámbrico.
- Teléfonos móviles y tabletas.
- Impresoras inalámbricas.
- Televisores y otros dispositivos inteligentes.
- Cámaras IP y dispositivos IoT.

### 1.1. Elementos de una red inalámbrica

Los principales elementos son:

- **Punto de acceso (AP):** dispositivo que permite conectar equipos inalámbricos a una red local cableada.
- **Adaptador inalámbrico:** tarjeta o dispositivo que permite a un equipo conectarse mediante Wi-Fi.
- **Router inalámbrico:** dispositivo que integra las funciones de router, punto de acceso y, habitualmente, switch y servidor DHCP.
- **Antena:** elemento encargado de transmitir y recibir las señales de radio.

## 2. El punto de acceso inalámbrico

Un punto de acceso (Access Point o AP) permite conectar dispositivos inalámbricos a una red local. Su función principal es comunicar los equipos conectados por Wi-Fi con los dispositivos de la red cableada.

Por ejemplo, podemos instalar un punto de acceso conectado a un switch para que los ordenadores portátiles puedan acceder a los servidores y demás equipos de la red.

### 2.1. Funcionamiento

El punto de acceso crea una red inalámbrica identificada mediante un nombre llamado **SSID**.

Los dispositivos que quieran conectarse deben disponer de un adaptador Wi-Fi, seleccionar la red e introducir las credenciales de acceso si la red está protegida.

El punto de acceso recibe las comunicaciones inalámbricas y las transmite a la red local a través de su conexión Ethernet, y viceversa.

**Ejemplo de una red con punto de acceso:**

```mermaid
flowchart TD
    A["Red local cableada"]
    A --- B["Switch"]
    B --- C["Servidor"]
    B --- D["Ordenador"]
    B --- E["Punto de acceso Wi-Fi"]
    E -. "Wi-Fi" .-> F["Portátil"]
    E -. "Wi-Fi" .-> G["Móvil"]
    E -. "Wi-Fi" .-> H["Tablet"]
```

En este escenario, el punto de acceso no tiene por qué realizar las funciones de router ni proporcionar acceso a Internet. Simplemente permite incorporar dispositivos inalámbricos a la red local.

### 2.2. Modos de funcionamiento

Los puntos de acceso pueden trabajar en diferentes modos, dependiendo de su configuración y de las funciones que admita el dispositivo.

| Modo | Descripción |
|---|---|
| Access Point (AP) | Crea una red Wi-Fi para conectar dispositivos inalámbricos a una red cableada. |
| Repetidor | Recibe una señal Wi-Fi y la vuelve a transmitir para ampliar la cobertura. |
| Bridge (puente) | Conecta dos segmentos de red, normalmente mediante un enlace inalámbrico. |
| Cliente inalámbrico | Se conecta a otro punto de acceso como si fuera un dispositivo cliente. |
| Mesh | Forma parte de un sistema de varios nodos que colaboran para proporcionar cobertura inalámbrica. |

No todos los puntos de acceso admiten todos estos modos.

## 3. Estándares y protocolos Wi-Fi

Las redes Wi-Fi siguen los estándares de la familia **IEEE 802.11**.

Estos estándares determinan aspectos como la frecuencia de funcionamiento, la velocidad de transmisión y las características de la comunicación inalámbrica.

### 3.1. Principales estándares

| Estándar | Nombre comercial | Frecuencia |
|---|---|---|
| 802.11b | Wi-Fi 1 | 2,4 GHz |
| 802.11g | Wi-Fi 3 | 2,4 GHz |
| 802.11n | Wi-Fi 4 | 2,4 y 5 GHz |
| 802.11ac | Wi-Fi 5 | 5 GHz |
| 802.11ax | Wi-Fi 6 / 6E | 2,4, 5 y 6 GHz |
| 802.11be | Wi-Fi 7 | 2,4, 5 y 6 GHz |

La compatibilidad depende del dispositivo y del punto de acceso. Un equipo antiguo puede no ser compatible con los estándares más recientes.

### 3.2. Bandas de frecuencia

Las bandas de frecuencia más habituales son:

**2,4 GHz**
- Mayor alcance y mejor capacidad para atravesar obstáculos.
- Menor velocidad máxima que las bandas más recientes.
- Más interferencias, porque es utilizada por numerosos dispositivos.
- Dispone de pocos canales que no se solapan entre sí.

**5 GHz**
- Permite velocidades superiores.
- Suele tener menos interferencias.
- Tiene menor alcance que 2,4 GHz y atraviesa peor los obstáculos.
- Dispone de más canales.

**6 GHz**
- Disponible con Wi-Fi 6E y Wi-Fi 7.
- Ofrece más canales y menos interferencias de dispositivos antiguos.
- Permite velocidades elevadas.
- Tiene un alcance más limitado que 2,4 GHz en condiciones similares.
- Necesita dispositivos compatibles.

### 3.3. Canales inalámbricos

Dentro de cada banda de frecuencia existen diferentes canales. Los puntos de acceso utilizan estos canales para transmitir información.

Si varios puntos de acceso cercanos utilizan canales que se solapan, pueden producirse interferencias y reducirse el rendimiento de la red.

En la banda de 2,4 GHz, los canales 1, 6 y 11 son una combinación habitual de canales no solapados cuando se utiliza una anchura de 20 MHz.

En las bandas de 5 y 6 GHz existen más canales disponibles.

El administrador de la red debe seleccionar los canales teniendo en cuenta las redes cercanas y las posibles interferencias.

### 3.4. Anchura del canal

La anchura del canal determina la cantidad de espectro utilizado para transmitir información.

Las anchuras habituales son 20, 40, 80 y 160 MHz, dependiendo de la banda y del estándar.

Una mayor anchura permite alcanzar velocidades superiores, pero también puede aumentar las interferencias y reducir el número de canales disponibles.

## 4. Parámetros de configuración de un punto de acceso

Para instalar y configurar un punto de acceso es necesario conocer sus principales parámetros.

| Parámetro | Función |
|---|---|
| SSID | Nombre de la red inalámbrica que se muestra a los usuarios. |
| Banda | Frecuencia utilizada: 2,4, 5 o 6 GHz. |
| Canal | Canal de radio utilizado para transmitir. |
| Anchura del canal | Espectro utilizado para la transmisión. |
| Seguridad | Sistema de protección de la red inalámbrica. |
| Contraseña | Clave necesaria para conectarse a la red. |
| Dirección IP | Dirección que permite administrar el punto de acceso. |
| DHCP | Permite asignar automáticamente direcciones IP a los clientes, si el AP dispone de esta función y está habilitada. |
| Potencia de transmisión | Nivel de potencia utilizado para emitir la señal inalámbrica. |

### 4.1. SSID

El SSID es el nombre que identifica una red Wi-Fi.

Por ejemplo:

- Aula_SM R
- Red_Alumnos
- Empresa_WiFi

Podemos configurar el punto de acceso para que muestre el SSID o para que permanezca oculto.

Ocultar el SSID no proporciona una protección de seguridad real, ya que existen herramientas que permiten descubrir redes ocultas.

### 4.2. Dirección IP de administración

El punto de acceso necesita una dirección IP para poder acceder a su configuración desde un ordenador de la red.

Por ejemplo:

- Dirección IP del AP: 192.168.20.10
- Máscara: 255.255.255.0
- Puerta de enlace: 192.168.20.1

El ordenador desde el que queremos configurarlo debe tener conectividad con esa dirección IP.

Normalmente, accedemos a la administración desde un navegador web introduciendo su dirección IP.

### 4.3. Selección de la configuración adecuada

La configuración depende del entorno en el que se instale el punto de acceso.

Algunos ejemplos:

| Escenario | Configuración recomendable |
|---|---|
| Aula pequeña con pocos equipos | 2,4 o 5 GHz, canal poco saturado y WPA2/WPA3. |
| Oficina con muchos dispositivos | Preferiblemente 5 GHz, planificación de canales y varios AP si es necesario. |
| Zona con muchas redes cercanas | Analizar las interferencias y seleccionar canales adecuados. |
| Zona amplia con obstáculos | Instalar varios puntos de acceso correctamente distribuidos. |
| Equipos antiguos | Comprobar la compatibilidad con los estándares y bandas disponibles. |

No existe una configuración universal: hay que valorar el número de dispositivos, la cobertura necesaria, las interferencias y la seguridad.

## 5. Seguridad en las redes inalámbricas

Las comunicaciones inalámbricas necesitan mecanismos de seguridad porque cualquier dispositivo situado dentro del alcance de la señal puede intentar detectar la red y comunicarse con ella.

Los principales mecanismos de seguridad son:

| Sistema | Características |
|---|---|
| WEP | Sistema antiguo e inseguro. No debe utilizarse. |
| WPA | Sustituyó a WEP, pero está obsoleto. |
| WPA2 | Utiliza cifrado AES-CCMP y sigue siendo ampliamente utilizado. |
| WPA3 | Sistema más moderno y seguro, con mejoras en el proceso de autenticación. |

Siempre que sea posible, utilizaremos WPA3. Si hay dispositivos que no lo admiten, podemos utilizar WPA2-AES o un modo de compatibilidad WPA2/WPA3.

### 5.1. Medidas de seguridad recomendadas

Para proteger una red Wi-Fi debemos:

- Utilizar WPA2-AES o WPA3.
- Configurar una contraseña larga y difícil de adivinar.
- Cambiar las contraseñas de administración predeterminadas.
- Desactivar WPS cuando no sea necesario.
- Mantener actualizado el firmware del punto de acceso.
- Utilizar una red de invitados para dispositivos que no deban acceder a la red interna.
- Separar, cuando sea necesario, los dispositivos de invitados de los equipos de la red local.

**Importante:** el filtrado de direcciones MAC no es un mecanismo de seguridad suficiente. Las direcciones MAC pueden ser suplantadas.

### 5.2. Autenticación mediante contraseña

En una red Wi-Fi doméstica o pequeña empresa es habitual utilizar WPA2-Personal o WPA3-Personal.

Todos los usuarios necesitan conocer la contraseña para conectarse.

En redes empresariales también se puede utilizar WPA2/WPA3-Enterprise, que permite autenticar individualmente a los usuarios mediante un servidor RADIUS.

## 6. Cobertura de una red inalámbrica

La cobertura es la zona en la que los dispositivos pueden recibir correctamente la señal del punto de acceso.

La cobertura depende de varios factores:

- Potencia de transmisión del punto de acceso.
- Tipo y orientación de las antenas.
- Distancia entre el punto de acceso y los dispositivos.
- Paredes, muebles y otros obstáculos.
- Interferencias de otras redes y dispositivos.
- Banda de frecuencia utilizada.
- Calidad del adaptador inalámbrico del dispositivo cliente.

### 6.1. Influencia de los obstáculos

Los materiales pueden reducir la intensidad de la señal.

Por ejemplo:
- Las paredes de ladrillo reducen la señal.
- El hormigón y las estructuras metálicas pueden reducirla considerablemente.
- Los muebles y otros objetos también pueden afectar a la cobertura.

Las frecuencias más altas suelen verse más afectadas por los obstáculos.

### 6.2. Comprobación de la cobertura

Para comprobar la cobertura de una red inalámbrica podemos utilizar distintos dispositivos y adaptadores:

- Ordenadores portátiles con tarjetas Wi-Fi diferentes.
- Adaptadores Wi-Fi USB.
- Teléfonos móviles.
- Tabletas.

Podemos desplazarnos por diferentes zonas y comprobar si la señal se mantiene estable.

También podemos utilizar programas que muestran las redes cercanas, los canales utilizados y la intensidad de la señal.

En Linux podemos utilizar:

```bash
nmcli device wifi list
```

Este comando muestra las redes inalámbricas detectadas, su canal, seguridad e intensidad de señal.

También podemos consultar las características de nuestra conexión:

```bash
iw dev
```

La intensidad de señal suele expresarse en dBm. Es un valor negativo:

- Entre -30 y -50 dBm: señal excelente.
- Entre -50 y -60 dBm: señal buena.
- Entre -60 y -70 dBm: señal aceptable.
- Por debajo de -70 dBm: señal débil, con posibles problemas de conexión.

Estos valores son orientativos y la calidad real también depende de las interferencias y del rendimiento de los dispositivos.

### 6.3. Herramientas para analizar la cobertura

Podemos utilizar aplicaciones como:
- WiFi Analyzer (Android).
- WiFi Explorer.
- inSSIDer.
- Herramientas de análisis inalámbrico de Linux.

Estas aplicaciones permiten comprobar la intensidad de señal y detectar redes que utilizan los mismos canales.

## 7. El router inalámbrico

Un router inalámbrico integra varias funciones en un único dispositivo:

- **Router:** conecta redes diferentes y permite comunicar la red local con otras redes.
- **Punto de acceso:** proporciona conectividad inalámbrica a los dispositivos.
- **Switch:** permite conectar dispositivos mediante cables Ethernet.
- **Servidor DHCP:** asigna automáticamente direcciones IP a los dispositivos de la red local.
- **NAT:** permite que varios dispositivos de la red local compartan una dirección IP pública para acceder a Internet.
- **Firewall:** permite controlar las comunicaciones que entran y salen de la red.

### 7.1. Conexión del router a Internet

El router suele disponer de dos interfaces de red principales:

- **WAN:** interfaz que conecta el router con la red pública o con el equipo del proveedor de Internet.
- **LAN:** interfaz que conecta los dispositivos de la red local.

La interfaz WAN puede obtener su configuración mediante DHCP, utilizar una dirección IP estática o establecer una conexión PPPoE, dependiendo del proveedor.

### 7.2. Esquema de funcionamiento

```mermaid
flowchart TD
    A["Internet"]
    A --- B["Router inalámbrico"]
    B --- C["Interfaz WAN"]
    B --- D["Red LAN"]
    D --- E["Switch integrado"]
    D --- F["Punto de acceso Wi-Fi"]
    E --- G["PC cableado"]
    E --- H["Servidor"]
    F -. "Wi-Fi" .-> I["Portátil"]
    F -. "Wi-Fi" .-> J["Móvil"]
```

El router permite que todos los dispositivos de la red local puedan comunicarse entre sí y acceder a Internet, según las reglas de configuración y seguridad establecidas.

### 7.3. Ejemplo de configuración de un router

Supongamos que tenemos que configurar un router para una pequeña red doméstica.

**Interfaz WAN:**

La interfaz WAN se conecta al router o equipo del proveedor de Internet y obtiene su configuración mediante DHCP.

**Interfaz LAN:**

| Parámetro | Valor |
|---|---|
| Dirección IP | 192.168.1.1 |
| Máscara | 255.255.255.0 |
| Servidor DHCP | Activado |
| Rango DHCP | 192.168.1.100 - 192.168.1.200 |

**Red inalámbrica:**

| Parámetro | Valor |
|---|---|
| SSID | Casa_WiFi |
| Banda | 2,4 y 5 GHz |
| Seguridad | WPA2-AES o WPA3 |
| Contraseña | Una clave segura |
| Canal | Seleccionado según las interferencias detectadas |

Los dispositivos conectados a la red local recibirán automáticamente una dirección IP mediante DHCP.

Por ejemplo:

| Dispositivo | Dirección IP |
|---|---|
| Router | 192.168.1.1 |
| PC | 192.168.1.100 |
| Portátil | 192.168.1.101 |
| Móvil | 192.168.1.102 |

### 7.4. NAT y acceso a Internet

Los dispositivos de la red local utilizan direcciones IP privadas, que no son directamente accesibles desde Internet.

El router realiza una traducción de direcciones llamada NAT (Network Address Translation).

De esta forma, varios dispositivos pueden compartir la dirección IP de la interfaz WAN para acceder a Internet.

```mermaid
flowchart LR
    A["PC<br/>192.168.1.100"]
    B["Portátil<br/>192.168.1.101"]
    C["Router<br/>NAT"]
    D["Internet"]
    A --> C
    B --> C
    C -->|"IP WAN"| D
```

Cuando los dispositivos envían información a Internet, el router realiza la traducción necesaria para que las respuestas puedan regresar al dispositivo correspondiente.

## 8. Configuración y comprobación del router

La mayoría de routers permiten realizar su configuración mediante una interfaz web de administración.

Para acceder a ella debemos conocer la dirección IP del router.

Por ejemplo:

```text
http://192.168.1.1
```

Una vez introducidas las credenciales de administración, podemos modificar los parámetros de configuración.

Las opciones disponibles dependen del fabricante y del modelo.

### 8.1. Principales tareas de configuración

Desde la interfaz de administración podemos:

1. Modificar el nombre de la red inalámbrica (SSID).
2. Seleccionar la banda y el canal de funcionamiento.
3. Configurar el sistema de seguridad y la contraseña.
4. Configurar la dirección IP de la LAN.
5. Activar y configurar el servidor DHCP.
6. Consultar los dispositivos conectados.
7. Modificar la configuración de la interfaz WAN.
8. Configurar reglas del firewall y otros servicios.

### 8.2. Comprobación desde un ordenador de la red local

Una vez configurado el router, debemos comprobar que los equipos pueden conectarse y acceder a los servicios de red.

En Windows podemos utilizar:

```cmd
ipconfig
```

En Linux podemos utilizar:

```bash
ip addr
```

Para consultar la puerta de enlace:

```bash
ip route
```

Comprobamos que el equipo ha recibido una dirección IP correcta y que tiene configurada la puerta de enlace del router.

A continuación, realizamos diferentes pruebas.

**1. Comprobar la conexión con el router:**

```bash
ping 192.168.1.1
```

**2. Comprobar la conexión a Internet mediante una dirección IP:**

```bash
ping 8.8.8.8
```

**3. Comprobar la resolución DNS:**

```bash
ping google.com
```

Si podemos comunicarnos con el router, pero no con una dirección IP externa, puede existir un problema en la conexión WAN o en el acceso a Internet.

Si podemos comunicarnos con una dirección IP externa, pero no resolver nombres de dominio, debemos revisar la configuración DNS.

También debemos comprobar que los dispositivos conectados por Wi-Fi pueden comunicarse con otros equipos de la red local, siempre que las reglas de seguridad lo permitan.

### 8.3. Comprobación de la conexión inalámbrica

Para verificar que la red Wi-Fi funciona correctamente debemos:

- Comprobar que el SSID aparece en los dispositivos.
- Conectarnos utilizando la contraseña configurada.
- Comprobar que el dispositivo recibe una dirección IP.
- Verificar que puede comunicarse con el router.
- Comprobar el acceso a Internet.
- Repetir las pruebas desde distintas zonas para comprobar la cobertura.

---

## 9. Resumen

Los puntos de acceso permiten incorporar dispositivos inalámbricos a una red local, mientras que los routers inalámbricos integran además funciones de encaminamiento y conexión entre redes.

Para instalar y configurar correctamente una red Wi-Fi es necesario conocer:

- Los estándares IEEE 802.11.
- Las bandas de frecuencia y los canales.
- Los modos de funcionamiento de los puntos de acceso.
- Los principales parámetros de configuración.
- Los mecanismos de seguridad inalámbrica.
- Los factores que afectan a la cobertura.
- Las funciones WAN, LAN, DHCP y NAT de un router.
- Los procedimientos de configuración y comprobación de la conectividad.

Una instalación correcta no consiste únicamente en conseguir que los dispositivos se conecten: también hay que garantizar una cobertura adecuada, un funcionamiento estable y unas comunicaciones seguras.

## 10. Relación con los criterios de evaluación

| Criterio | Contenidos del tema |
|---|---|
| a) Se ha instalado un punto de acceso inalámbrico dentro de una red local. | Apartados 2 y 4. |
| b) Se han reconocido los protocolos, modos de funcionamiento y principales parámetros de configuración del punto de acceso. | Apartados 2, 3 y 4. |
| c) Se ha seleccionado la configuración más idónea sobre diferentes escenarios de prueba. | Apartados 4.3 y 6. |
| d) Se ha establecido un mecanismo adecuado de seguridad para las comunicaciones inalámbricas. | Apartado 5. |
| e) Se han usado varios tipos de dispositivos y adaptadores inalámbricos para comprobar la cobertura. | Apartado 6. |
| f) Se ha instalado un router inalámbrico con conexión en red pública y servicios inalámbricos de red local. | Apartado 7. |
| g) Se ha configurado y probado el router desde los ordenadores de la red local. | Apartado 8. |
