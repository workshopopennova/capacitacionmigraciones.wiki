<h1>Ajuste de rendimiento del sistema</h1>

<p>
<strong>Meta:</strong>
<br>Modificar los parametros de afinamiento del sistema
</p>


<p>
<strong>Secciones:</strong>
<br>- Tunning
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Ajustar sysctl</strong>
<br><strong>- Perfiles de tuned</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Definición de sysctl</strong></h3>
<br>El comando /sbin/sysctl es usado para visualizar, configurar y automatizar configuraciones del kernel en el directorio /proc/sys/
<br>Cada vez que el sistema arranque, el programa init ejecuta el script /etc/rc.d/rc.sysinit. Este script contiene un comando para ejecutar sysctl mediante el uso de /etc/sysctl.conf para determinar los valores pasados al kernel.Cualquier valor añadido a /etc/sysctl.conf surtirá efecto cada vez que el sistema arranque.

Para visualizar los parametros actuales del sysctl usamos el comando
<br>`# sysctl -a`

Para configurar los parámetros de sysctl modificamos el archivo de configuración
<br>`# vi /etc/sysctl.conf`
Forzamos la sincronización con el comando
<br>`# sysctl -p`



Algunos parámetros de ejemplo que se pueden customizar

Para que reinicie a los 10 segundos de entrar en un temido «kernel panic«.
<br>`kernel.panic=10`
 
Para aleatorizar las direcciones «mmap» y la VDSO.
<br>`kernel.randomize_va_space=2`

Ignorar errores malignos ICMP.
<br>`net.ipv4.icmp_ignore_bogus_error_responses=1`
 
Protegerte contra la creación o seguimiento de los enlaces.
<br>`fs.protected_hardlinks=1`
<br>`fs.protected_symlinks=1`




<p><br><a href="rhel">volver</a></p>
