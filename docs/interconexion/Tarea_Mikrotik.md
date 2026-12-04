# Configuración básica de un router MikroTik

En esta práctica vas a conocer la configuración básica de un router de MikroTik.

MikroTik es una compañía letona proveedora de tecnología de hardware y software para la creación de redes. Se dedica principalmente a la venta de hardware de red, como routers (denominados *RouterBOARD*) y switches, y también es conocida por el software que los integra: RouterOS y SwOS.

Desde la página oficial de MikroTik puedes descargar software para probar el funcionamiento de sus dispositivos. En esta práctica vamos a probar una máquina virtual que contiene un router MikroTik.

## Actividad 1. Configuración del router MikroTik

La máquina que vamos a utilizar es **MikroTik RouterOS CHR**. Tienes disponible la OVA para importarla en VirtualBox.

Una vez importada, el usuario es `admin` y la contraseña se deja en blanco.

![Terminal del router MikroTik](../../img/inter_terminal-mikrotik.png)

Si has llegado a esta pantalla, ya estás en la terminal del router.

Vamos a averiguar qué IP tiene el router. Introduce los siguientes comandos:

```routeros
ip
address
print
```

En el ejemplo aparecen dos tarjetas de red porque el router ya está configurado. En vuestro caso, inicialmente solo aparecerá una.

![Direcciones IP de las interfaces](../../img/inter_direcciones-ip.png)

Cuando veas la IP que tiene tu router, ya puedes acceder a él desde el navegador. La IP que haya obtenido dependerá de cómo tengas configurado el adaptador de red de la máquina virtual en VirtualBox. Si lo tienes en modo puente, habrá recibido una IP de la red de tu casa.

En el ejemplo, la IP es `192.168.10.237`. Al introducirla en el navegador aparece la pantalla de configuración rápida del router.

![Pantalla de configuración rápida de MikroTik](../../img/inter_QuickSet.png)

En la parte superior derecha aparecen varios modos de configuración:

- **Quick Set**
- **WebFig**
- **Terminal**

Ya has visto el primero y el tercero. Puedes pulsar en **WebFig** para observar que este router tiene muchas posibilidades y que la máquina virtual es una herramienta que nos permite simular cómo se comportaría el dispositivo físico.

Dicho esto, nos vamos a ceñir a la configuración más básica: utilizar el router para conectar dos redes haciendo NAT.

### Configuración de los adaptadores de red

Para comenzar, vuestro router solo tiene una tarjeta de red. Lo primero que haremos será apagar la máquina virtual que contiene el router y añadirle un adaptador de red más.

Configura los adaptadores de la siguiente manera:

- **Primer adaptador:** modo puente.
- **Segundo adaptador:** red interna.

Nuestro objetivo es que este router conecte la red interna de VirtualBox con nuestra red de casa.

Una vez tengamos los dos adaptadores de red en la máquina virtual, volvemos a entrar en el router. Esta vez aparecerán dos tarjetas de red que tendremos que configurar.

En el ejemplo, el escenario tiene esta configuración:

- Red interna: `192.168.3.0/24`
- IP interna del router: `192.168.3.3`
- Red externa: `192.168.10.0/24`
- IP externa del router: `192.168.10.237`
- NAT: activado

Ahora piensa cuál es la configuración que debes poner según la red que tienes en casa y tu red interna, y completa la configuración del router MikroTik.

### Comprobación

Una vez hecho esto, y con el router MikroTik encendido, inicia otra máquina virtual con una tarjeta de red configurada en **red interna**.

Esta máquina virtual tiene que poder salir a Internet a través del router que acabas de configurar.

### Para entregar

- Detalle de los pasos realizados.
- Captura de pantalla que demuestre que tu máquina virtual está configurada en red interna y es capaz de salir a Internet.

**Nota:** Con este ejercicio estamos simulando el escenario más común: una red privada que se conecta con una red pública (Internet). En nuestro caso, la red privada es la red interna de VirtualBox y la red «pública» es la red externa, que corresponde a la red de nuestra casa.

Como la red de casa tiene salida a Internet, a nuestra red de VirtualBox le deben llegar los parámetros necesarios para que también pueda conectarse: puerta de enlace y DNS.  

**Licencia:** Lourdes Tamarit. Esta obra está bajo una licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0).
