<h1>Gestión de seguridad con SELinux</h1>

<p>
<strong>Meta:</strong>
<br>Administrar los contextos de seguridad de SELinux.
</p>


<p>
<strong>Secciones:</strong>
<br>- Definición de SELinux
<br>- Gestión de SELinux
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Activar y desactivar SELinux</strong>
<br><strong>- Modificar puertos de servicios con SELinux</strong>
<br><strong>- Activar y desactivar booleanos con SELinux</strong>
<br><strong>- Modificar carpetas de servicios con SELinux</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Definición de SELinux</strong></h3>

<p align=justify>Security-Enhanced Linux (SELinux) es una arquitectura de seguridad para los sistemas Linux® que otorga a los administradores mayor control sobre las personas que pueden acceder al sistema. Originalmente, la Agencia de Seguridad Nacional (NSA) de Estados Unidos desarrolló este producto como una serie de parches para el kernel de Linux utilizando los módulos de seguridad de Linux (LSM).</p>

<p align=justify>SELinux se puso a disposición de la comunidad open source en el año 2000, y se integró al kernel upstream de Linux en 2003.</p>

<h4><strong>¿Cómo funciona SELinux?</strong></h4>
<p align=justify>SELinux define los controles de acceso para las aplicaciones, los procesos y los archivos dentro de un sistema. Utiliza las políticas de seguridad, que consisten en un conjunto de reglas que indican a SELinux a qué se puede acceder.</p>

<p align=justify>Cuando una aplicación o un proceso, conocidos como sujetos, solicitan acceso a algún objeto, por ejemplo un archivo, SELinux consulta la caché de vector de acceso (AVC), donde se almacenan los permisos de los objetos y los sujetos.</p>

<p align=justify>En caso de que SELinux no pueda tomar una decisión en función de los permisos almacenados en la caché, envía la solicitud al servidor de seguridad, que analiza el contexto de seguridad de la aplicación o del proceso y del archivo. El contexto de seguridad se aplica desde la base de datos de políticas de SELinux. Luego, se otorga o se niega el permiso.</p>

<h4><strong>Aplicación de tipo y etiquetado de SELinux</strong></h4>
<p align=justify>La aplicación de tipo y el etiquetado son los conceptos más importantes de SELinux.</p>


<p align=justify>Este producto trabaja como sistema de etiquetado, lo cual significa que hay una etiqueta de SELinux asociada a cada archivo, proceso y puerto del sistema. Las etiquetas son un método lógico para agrupar elementos, y el kernel las gestiona durante el proceso de arranque.</p>


<p align=justify>El formato de las etiquetas es user:role:type:level (el nivel es opcional). El usuario, la función y el nivel se utilizan en implementaciones más avanzadas de SELinux, como la MLS. El tipo de la etiqueta es el aspecto más importante de la política específica.</p>


<p align=justify>SELinux utiliza la aplicación del tipo de etiqueta para aplicar cierta política definida en el sistema; es decir, las políticas de SELinux definen si un proceso que se ejecuta con cierto tipo de etiqueta puede acceder a un archivo que tiene determinado tipo de etiqueta.</p>

<h3><br><strong>## Gestión de SELinux</strong></h3>
<p align=justify>SELinux por default esta habilitado en los sistemas Red Hat Enterprise Linux, para verificar el estado actual de SELInux usamos el comando
<br>`# getenforce`</br>

Obteniendo como salida
<br>`Enforcing`</br>

Existen 3 niveles de SELinux:
<br>enforcing - SELinux security policy is enforced.
<br>permissive - SELinux prints warnings instead of enforcing.
<br>disabled - No SELinux policy is loaded.

Con el comando setenforce podemos cambiar al nivel enforcing (setenforce 1) o al nivel permissive (setenforce 0)
<br>`# setenforce 0`
<br>`# getenforce`

<br>`# setenforce 1`
<br>`# getenforce`

Sin embargo para cambiar al nivel disabled debemos modificar el archivo de configuración y reiniciar el sistema
<br>`# vi /etc/selinux/config`
<br>`SELINUX=disabled`
<br>`# init 6`
<br>`# getenforce`

En el nivel disable el comando setenforce sera desactivado
<br>`# setenforce 0`
<br>`# setenforce 1`

Para salir del nivel disabled debemos volver a cambiar el archivo de configuración y reiniciar el sistema
<br>`# vi /etc/selinux/config`
<br>`SELINUX=enforcing`
<br>`# init 6`
<br>`# getenforce`

SELinux permite proteger servicios, primero regresamos el nivel de SELinux al nivel enforcing
<br>`# setenforce 1`

A continuación se presenta la instalación de un servicio básico
<br>`# yum install -y httpd` Validar que se tenga un repositorio activado
<br>`# systemctl enable httpd` 
<br>`# systemctl start httpd` 
<br>`# firewall-cmd --permanent --add-service=http` 
<br>`# firewall-cmd --permanent --add-service=https` 
<br>`# firewall-cmd --reload` 

Con un navegador validamos la correcta ejecución del servicio

Con el servicio en funcionamiento, intentemos cambiar el puerto de servicios de apache de 80 a 3180, para ello modificamos el archivo de configuración
<br>`# vi /etc/httpd/conf/httpd.conf` 
<br>Cambiamos `Listen 80` por `Listen 3180`
Intentamos reiniciar el servicio
<br>`# systemctl restart httpd` 

El sistema nos mostrara un error al reiniciar el servicio, esto ocurre porque SELinux previene que el servicio sea iniciado en un puerto no registrado
Intentemos reducir el nivel de SELinux a permissive y reniciar el servicio apache
<br>`# setenforce 0` 
<br>`# systemctl restart httpd` 

En este caso si se puede reiniciar el servicio apache y ahora si escucha en el puerto 3180, sin embargo esto no es una solución ya que estamos reduciendo la seguridad del sistema, la solución es registrar el puerto 3180 en el servicio apache

Regresamos el SELinux al nivel enforcing
<br>`# setenforce 1` 

Verificamos el servicio apache desde SELinux
<br>`# semanage port -l | grep http` 

Podemos validar que http_port_t muestra los puertos permitidos por el servicio, a esta lista le agregamos el puerto 3180
<br>`# semanage port -a -t http_port_t -p tcp 3180`

Volvemos a validar los puertos
<br>`# semanage port -l | grep http` 

Ahora podemos reiniciar el servicio apache
<br>`# systemctl restart httpd` 












<p><br><a href="idm">volver</a></p>






