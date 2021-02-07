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

<p align=justify>Security-Enhanced Linux (SELinux) es una arquitectura de seguridad para los sistemas Linux® que otorga a los administradores mayor control sobre las personas que pueden acceder al sistema. Originalmente, la Agencia de Seguridad Nacional (NSA) de Estados Unidos desarrolló este producto como una serie de parches para el kernel de Linux utilizando los módulos de seguridad de Linux (LSM).</p>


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







