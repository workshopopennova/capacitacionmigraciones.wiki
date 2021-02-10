<h1>Gestión de redes y firewall</h1>

<p>
<strong>Meta:</strong>
<br>Configurar interfaces de redes
</p>


<p>
<strong>Secciones:</strong>
<br>- Configuración de redes
<br>- Configuración de firewall
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Configurar una interface de red</strong>
<br><strong>- Configurar un bonding de red</strong>
<br><strong>- Crear zonas de firewall</strong>
<br><strong>- Crear reglas de acceso de firewall</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Definición de redes de Linux</strong></h3>
La consola o terminal de Linux es una de las fuentes más útiles de información, además, de permitirnos realizar tareas y acciones que, en ocasiones, están ocultas a través de los menús y ventanas de configuración del sistema operativo.

Con netstat podremos localizar problemas de red y comprobar si las conexiones se han realizado correctamente o si alguien algún socket o conexión se encuentran parados. Además de la lista por defecto, netstat se puede acompañar de diferentes opciones, como netstat -r para ver la tabla de enrutamiento o netstat -p para ver qué programas están conectados a sockets abiertos.
<br>`# netstat -p`
<br>`# netstat -r`

El comando host nos dice el nombre de una IP o viceversa, así como la información de una dirección DNS.
A partir de una IP cualquiera, sabremos cuál es su nombre de dominio, y a partir del nombre de dominio, obtendremos la IP o direcciones IP asociadas.
<br>`# host satellite.opennova.pe`

El comando ifconfig es uno de los más versátiles y completos en relación a redes, ya que entre otras cosas nos dice qué dirección IP tenemos asignada, cuál es la dirección MAC de nuestro dispositivo, etc.
<br>`# ifconfig`

El comando traceroute nos indicará esa ruta a partir de un enlace o dirección.
<br>`# yum install -y traceroute`
<br>`# traceroute www.google.com`

<h3><br><strong>## Gestión de redes</strong></h3>
Para asignar una IP a una interface libre del sistema operativo primero debemos revisar nuestras interfaces libres con el comando
<br>`# ip addr show`

Identificamos una interface libre (sin IP asignada) y ejecutamos el comando nmtui
<br>`# nmtui`

Ingresamos a la sección de editar conexiones de red
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel102.png"></p>

Seleccionamos la interface libre y le damos editar
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel101.png"></p>

Ingresamos los datos de red que deseamos, en este caso ingresar la IP 192.168.X.1 donde X es el numero de alumno
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel103.png"></p>

Regresamos a la ventana anterior
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel104.png"></p>

Aceptamos los cambios
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel105.png"></p>

Volvemos a verificar la configuración de red
<br>`# ip addr show`

En caso la configuración no aplique, podemos forzar el reinicio de la interfaces
<br>`# systemctl restart NetworkManager`

Poddemos usar las redes disponibles para crear un bonding de redes, primero identificamos 2 redes disponibles, en este caso la interface ens224 y ens256, verifique cuales son sus redes disponibles

Para crear una interface virtual usamos el siguiente procedimiento
<br>`# nmcli con add type bond ifname bond0`

Podemos elegir las opciones del bonding, como el protocolo de alta disponibilidad y el tiempo de verificación de enlace en milisengundos
<br>`# nmcli con add type bond ifname bond0 bond.options "mode=balance-rr,miimon=100"`

Ahora ingresamos a este bonding interfaces de redes libres como la ens224 y la ens256
<br>`# nmcli con add type ethernet ifname ens256 master bond0`
<br>`# nmcli con add type ethernet ifname ens224 master bond0`

Verificamos la disponibilidad del bonding con el comando
<br>`# ethtool bond0`
<br>`# ip addr show`

También podemos tratar este bonding como interface ethernet con opciones configurables con el comando
<br>`# mntui`

<h4>Firewalld</h4>
Firewalld es un software de administración de firewalls disponible para muchas distribuciones de Linux que funciona como front-end para los sistemas de filtrado de paquetes en kernel nftables o iptables de Linux.

<h5>Zonas</h5>
El demonio firewalld gestiona grupos de reglas usando entidades denominadas zonas. Las zonas son conjuntos de reglas que determinan el tráfico que debe permitirse según el nivel de confianza en la red. Se asignan interfaces de red a las zonas para indicar qué comportamientos debe permitir el firewall.

Explorar las zonas predeterminadas
<br>`# firewall-cmd --get-default-zone`

Verificar las zonas
<br>`# firewall-cmd --get-active-zones`

Detalles de la zona default
<br>`# firewall-cmd --list-all`

Verificar servicios permitidos en el firewall
<br>`# firewall-cmd --list-services`

Verificar puertos permitidos en el firewall
<br>`# firewall-cmd --list-ports`

Agregar el servicio http al firewall
<br>`# firewall-cmd --add-service=http --permanent`

Agregar el puerto 80 tcp al firewall
<br>`# firewall-cmd --add-port=80/tcp --permanent`

Agregar un rango de puertos udp al firewall
<br>`# firewall-cmd --permanent --add-port=4990-4999/udp`

Grabar los cambios
<br>`# firewall-cmd --runtime-to-permanent`

Podríamos copiar la definición del servicio SSH para usarla en nuestra definición de servicio example de la siguiente manera: El nombre del archivo sin el sufijo .xml será el nombre del servicio en la lista de servicios del firewall:

Copiamos el servicio ssh como plantilla para el nuevo servicio example
<br>`# cp /usr/lib/firewalld/services/ssh.xml /usr/lib/firewalld/services/example.xml`

Editamos los parámetros del servicios
<br>`# vi /usr/lib/firewalld/services/example.xml`

Modificamos el parámetro PORT de 22 al puerto 1122 y si deseamos la descripción del servicio

Agregamos el servicio al firewall
<br>`# firewall-cmd --permanent --add-service=example`
<br>`# firewall-cmd --reload`

Validamos el servicio
<br>`# firewall-cmd --list-services`

<h3><br><strong>## Laboratorio: Gestión de redes</strong></h3>
Identificamos las interfaces libres del servidor
<br>`# ip addr show`

Identificamos una interface libre (sin IP asignada) y ejecutamos el comando nmtui
<br>`# nmtui`

Ingresamos a la sección de editar conexiones de red
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel102.png"></p>

Seleccionamos la interface libre y le damos editar
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel101.png"></p>

Ingresamos los datos de red que deseamos, en este caso ingresar la IP 192.168.X.3 donde X es el numero de alumno
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel103.png"></p>

Regresamos a la ventana anterior
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel104.png"></p>

Aceptamos los cambios
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel105.png"></p>

Volvemos a verificar la configuración de red
<br>`# ip addr show`

En caso la configuración no aplique, podemos forzar el reinicio de la interfaces
<br>`# systemctl restart NetworkManager`

Creamos un bonding con 2 interfaces libres del servidor
<br>`# nmcli con add type bond ifname bond0`

Podemos elegir las opciones del bonding, como el protocolo de alta disponibilidad round-robin y el tiempo de verificación de enlace a 100 milisengundos
<br>`# nmcli con add type bond ifname bond0 bond.options "mode=balance-rr,miimon=100"`

Ahora ingresamos a este bonding interfaces de redes libres como la ens224 y la ens256
<br>`# nmcli con add type ethernet ifname ens256 master bond0`
<br>`# nmcli con add type ethernet ifname ens224 master bond0`

Verificamos la disponibilidad del bonding con el comando
<br>`# ethtool bond0`
<br>`# ip addr show`

También podemos tratar este bonding como interface ethernet con opciones configurables con el comando
<br>`# mntui`

<h3><br><strong>## Laboratorio: Gestión de firewall</strong></h3>

Instalamos el servicio ftp
<br>`# yum install -y vsftpd`

Configuramos el servicio
<br>`# vi /etc/vsftpd/vsftpd.conf`
Cambiamos el argumento anonymous_enable=NO por anonymous_enable=YES

Creamos un contenido ftp
<br>`# cd /var/ftp/`
<br>`# touch file01 file02 file03`

Iniciamos y habilitamos el servicio
<br>`# systemctl enable vsftpd`
<br>`# systemctl start vsftpd`

Configuramos el firewall
<br>`# firewall-cmd --permanent --add-service=ftp`
<br>`# firewall-cmd --reload`

Abrimos un navegador web y validamos el servicio ftp


<p><br><a href="rhel">volver</a></p>
