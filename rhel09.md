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

Abrimos el puerto en el firewall
<br>`# firewall-cmd --permanent --add-port=3180/tcp`
<br>` # firewall-cmd --reload`

Abrimos un navegador y validamos el servicio en el nuevo puerto

Regresamos la configuracion del servicio al puerto 80
<br>`# vi /etc/httpd/conf/httpd.conf` 
<br>Cambiamos `Listen 3180` por `Listen 80`
<br>`# systemctl restart httpd` 

El instructor habilitara un contenido web via NFS para que pueda ser montado en el servidor 192.168.100.189

Montamos el contenido de ese web remoto en nuestro server
<br>`# mount 192.168.100.189:/var/www/html /var/www/html` 
Validamos el montaje con
<br>`# df -h` 

Abrimos un navegador y verificamos que la pagina default de apache cambie, en este caso no cambio, intetamos reducir el nivel de SELinux
<br>`# setenforce 0` 

Si volvemos a verificar, la pagina remota ya aparece, esto demuestra que falta configurar SELinux para que permita contenido remoto para el webserver, este nivel se llama booleanos, los cuales son reglas simples de ON y OFF que activan y desactivan caracteristicas, para verlos ejecutamos
<br>`# getsebool -a` 

Para revisar el booleano relacionado a apache y nfs usamos
<br>`# getsebool -a | grep http | grep nfs` 
<br>`httpd_use_nfs --> off`

Este parematro en OFF evita que el servicio web monte un recurso NFS, para permitir esta característica lo cambiamos a ON
<br>`setsebool -P httpd_use_nfs=on`

Volvemoa a verificar el booleano
<br>`# getsebool -a | grep http | grep nfs` 

Ahora verificamos el servicio web con un navegador y validamos que el contenido remoto esta disponible

Desmontamos el contenido web remoto con
<br>`# mount /var/www/html`
<br>`# systemctl restart httpd`  

Como siguiente procedimiento intentemos crear un contenido web en una carpeta personalizada, por ejemplo creamos la carpeta webserver
<br>`# mkdir /var/webserver`

Creamos un archivo index.html
<br>`# echo "Hola Andy" > /var/webserver/index.html`

Modificamos el archivo de configuración de apache para apuntar a esta nueva carpeta
<br>`# vi /etc/httpd/conf/httpd.conf`

Reemplazamos las directivas default 
DocumentRoot "/var/www"
<Directory "/var/www">
<Directory "/var/www/html">

Por la nueva carpeta /var/webserver

Reiniciamos el servicio apache
<br>`# systemctl restart httpd` 

Validamos la pagina de apache con un navegador

SELinux esta protegiendo que los contenidos no permitidos sean ingresados al servicio, intemos reducir el nivel de SELinux y verificar
<br>`# setenforce 0` 

Regresemos SELinux a enforcing
<br>`# setenforce 1` 

El motivo que SELinux bloquee el nuevo contenido es porque esa carpeta /var/webserver no esta etiquetado como servicio web, para realizar este procedimiento verificamos el contexto asociado al servicio web, podemos copiarlo de la carpeta /var/www/ con el comando
<br>`# ll -Z /var/www/`

La carpeta html esta etiquetada como httpd_sys_content_t, este parámetro nos ayudara a configurar la carpeta /var/webserver 
<br>`# semanage fcontext -a -t httpd_sys_content_t '/var/webserver(/.*)?'`
<br>`# restorecon -Rv /var/webserver`

Podemos verificar que la carpeta sea parte del contenido web con
<br>`# semanage fcontext -l | grep webserver`
<br>`# ll -Z /var/webserver/`

Volvemos a verificar el navegador web

<h3><br><strong>## Laboratorio 01: Activar SELinux</strong></h3>
Modificamos el archivo de configuración de SELinux para que este en nivel enforcing

Reiniciamos el sistema operativo
<br>`# init 6`

Validamos la ejecución de SELinux en el nivel enforcing
<br>`# getenforce`

<h3><br><strong>## Laboratorio 02: Cambiar el puerto de un servicio con SELinux</strong></h3>
Instalamos el servicio apache con los comandos
<br>`# yum install -y httpd`
<br>`# systemctl enable httpd` 
<br>`# systemctl start httpd` 
<br>`# firewall-cmd --permanent --add-service=http` 
<br>`# firewall-cmd --permanent --add-service=https` 
<br>`# firewall-cmd --reload` 

Cambiamos el puerto de apache modificando el archivo de configuración
<br>`# vi /etc/httpd/conf/httpd.conf` 
<br>Cambiamos `Listen 80` por `Listen 4180`

Agregamos el puerto 4180 al servicio
<br>`# semanage port -a -t http_port_t -p tcp 4180`

Validamos los puertos
<br>`# semanage port -l | grep http` 

Ahora podemos reiniciar el servicio apache
<br>`# systemctl restart httpd`

Abrimos el puerto en el firewall
<br>`# firewall-cmd --permanent --add-port=4180/tcp`
<br>` # firewall-cmd --reload`

Validamos el servicio a través del navegador

<h3><br><strong>## Laboratorio 03: Activar o desactivar booleanos</strong></h3>
Buscamos todos los booleanos relacionados al servicio TFTP
<br>`# getsebool -a | grep tftp`

Configuramos esos booleanos para que estén activados
<br>`# setsebool -P tftp_anon_write=on`
<br>`# setsebool -P ttftp_home_dir=on`

Validamos los booleanos
<br>`# getsebool -a | grep tftp`

Ahora configuramos el servicio web para que monte el directorio remoto del servidor web del instructor
<br>`# mount 192.168.100.189:/var/www/html /var/www/html` 
Validamos el montaje con
<br>`# df -h` 

Activamos el booleanos que permite montar el webcontent remoto
<br>`setsebool -P httpd_use_nfs=on`

Validamos el servicio con el navegador web

Desmontamos el punto de montaje para poder ejecutar el siguiente laboratorio
<br>`# umount /var/www/html` 
Validamos el desmontaje con
<br>`# df -h` 

<h3><br><strong>## Laboratorio 04: Configurar carpetas customizada de servicios con SELinux</strong></h3>
Creamos una carpeta destinada al nuevo contenido web
<br>`# mkdir /var/apache`

Creamos un archivo index.html
<br>`# echo "Mi WebServer" > /var/apache/index.html`

Modificamos el archivo de configuración de apache para apuntar a esta nueva carpeta
<br>`# vi /etc/httpd/conf/httpd.conf`

Reemplazamos las directivas default 
DocumentRoot "/var/www"
<Directory "/var/www">
<Directory "/var/www/html">

Por la nueva carpeta /var/apache

Creamos el contexto de seguridad asociado a la carpeta nueva
<br>`# semanage fcontext -a -t httpd_sys_content_t '/var/apache(/.*)?'`
<br>`# restorecon -Rv /var/apache`

Reiniciamos el servicio
<br>`# systemctl restart httpd`

Volvemos a verificar el navegador web


<p><br><a href="rhel">volver</a></p>






