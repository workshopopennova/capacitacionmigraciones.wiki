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






























<h3><br><strong>## COnfiguracion del servicio SSH</strong></h3>
Aunque el servicio ssh ya viene instalado en perfil minimal del sistema operativo, podemos instalarlo con el comando
<br>`# yum install -y openssh-server`

Podemos crear llaves ssh para autenticarse en servidores de forma remota independiente de la clave del usuario, para ellos desde su server cree una llave SSH, esta llave puede tener o no una clave personal
<br>`# ssh-keygen`

Luego copiamos esta llave en el client, recuerde que tiene un client personal asignado
<br>`# ssh-copy-id root@client09.opennova.pe`

La copia pedia la clave de root por unica vez, ahora intentamos ejecutar un comando remoto en el client desde el server
<br>`# ssh client09 "hostname"`
<br>` client09.opennova.pe`

Es comun deshabilitar el acceso remoto via root en los servidores, esto permite gestionar los accesos de forma correcta y fomentar la auditoria, pero al restringir el acceso root remoto debemos tener otro usuario de conexion, para ello creamos un usuario no_root en el equipo client
<br>`# useradd andy`
<br>`# passwd andy`

Configuramos el servicio SSH del equipo client para que se deshabilite el acceso remoto ssh modificando el archivo de configuracion
<br>`# vi /etc/ssh/sshd_config`

Cambiamos la directiva `PermitRootLogin yes` por `PermitRootLogin no`

Reiniciamos el servicio
<br>`# systemctl restart sshd`

Con un terminal putty intentamos iniciar sesión como root en el client

Al no poder iniciar sesión como root intentemos iniciar sesión con el usuario nuevo y luego cambiamos a root con el comando
<br>`# su - root`

Regresemos al server e intentemos ejecutar un comando remoto via ssh, no podrá hacerlos porque esa sesión se basa en la autenticación remota

Otra forma de asegurar el servicio SSH en configurar el bloqueo de cuenta por sesion SSH despues de 3 intentos por 300 segundos, con el modulo pam_faillock.so podemos realizar esta configuración, ejecutamos en el client
<br>`# vi /etc/pam.d/password-auth`
modificamos toda la seccion auth para que sea de la siguiente forma
<br>`auth        required      pam_env.so`
<br>`auth        required      pam_faillock.so preauth silent audit deny=3 unlock_time=300`
<br>`auth        sufficient    pam_fprintd.so`
<br>`auth        sufficient    pam_unix.so nullok try_first_pass`
<br>`auth        [default=die]  pam_faillock.so  authfail  audit  deny=3  unlock_time=300`
<br>`auth        requisite     pam_succeed_if.so uid >= 1000 quiet`
<br>`auth        required      pam_deny.so`

Agregamos la siguiente linea en la seccion de account
<br>`account required pam_faillock.so`

Repetimos la configuracion con el archivo
<br>`# vi /etc/pam.d/system-auth`
modificamos toda la seccion auth para que sea de la siguiente forma
<br>`auth        required      pam_env.so`
<br>`auth        required      pam_faillock.so preauth silent audit deny=3 unlock_time=300`
<br>`auth        sufficient    pam_fprintd.so`
<br>`auth        sufficient    pam_unix.so nullok try_first_pass`
<br>`auth        [default=die]  pam_faillock.so  authfail  audit  deny=3  unlock_time=300`
<br>`auth        requisite     pam_succeed_if.so uid >= 1000 quiet`
<br>`auth        required      pam_deny.so`

Agregamos la siguiente linea en la seccion de account
<br>`account required pam_faillock.soo`

Desde el server nos logueamos al client con un usuario no_Root y equivocamos la contraseña 3 veces, luego intentamos loguearnos correctamente y evaluamos resultados

Para verificar el conteo de intentos fallidos usamos
<br>`# faillock --user andy`

Para resetear el conteo y desblquear cuentas de forma inmediata usamos
<br>`# faillock --user andy --reset`

<h3><br><strong>## Laboratorio 01: Configuración de llaves SSH</strong></h3>

Instalamos el servicio SSH
<br>`# yum install -y openssh-server`

Creamos una llave de autenticacion con una contraseña personal
<br>`# ssh-keygen`

Luego copiamos esta llave en el client, recuerde que tiene un client personal asignado
<br>`# ssh-copy-id root@client09.opennova.pe`

La copia pedira la clave de root por unica vez, ahora intentamos ejecutar un comando remoto en el client desde el server
<br>`# ssh client09 "hostname"`
<br>` client09.opennova.pe`

Validar la conexión remota y comandos remotos por la llave de autenticación, puede cambiar la clave de root de su cliente pero la conexion via certificado se mantendra

<h3><br><strong>## Laboratorio 02: Desactivar la sesión de root por SSH</strong></h3>
Primero creamos un usuario no_root
<br>`# useradd -u 10799 jperez`
<br>`# passwd jperez`

Configuramos el servicio SSH del equipo client para que se deshabilite el acceso remoto ssh modificando el archivo de configuración
<br>`# vi /etc/ssh/sshd_config`

Cambiamos la directiva `PermitRootLogin yes` por `PermitRootLogin no`

Reiniciamos el servicio
<br>`# systemctl restart sshd`

Con un terminal putty intentamos iniciar sesión como root en el client

Al no poder iniciar sesión como root intentemos iniciar sesión con el usuario nuevo y luego cambiamos a root con el comando
<br>`# su - root`

<h3><br><strong>## Laboratorio 03: Bloqueo de sesión SSH por intentos repetitivos</strong></h3>
Modificamos el archivo de configuracion
<br>`# vi /etc/pam.d/password-auth`
modificamos toda la sección auth para que sea de la siguiente forma
<br>`auth        required      pam_env.so`
<br>`auth        required      pam_faillock.so preauth silent audit deny=3 unlock_time=300`
<br>`auth        sufficient    pam_fprintd.so`
<br>`auth        sufficient    pam_unix.so nullok try_first_pass`
<br>`auth        [default=die]  pam_faillock.so  authfail  audit  deny=3  unlock_time=300`
<br>`auth        requisite     pam_succeed_if.so uid >= 1000 quiet`
<br>`auth        required      pam_deny.so`

Agregamos la siguiente linea en la sección de account
<br>`account required pam_faillock.so`

Repetimos la configuracion con el archivo
<br>`# vi /etc/pam.d/system-auth`
modificamos toda la seccion auth para que sea de la siguiente forma
<br>`auth        required      pam_env.so`
<br>`auth        required      pam_faillock.so preauth silent audit deny=3 unlock_time=300`
<br>`auth        sufficient    pam_fprintd.so`
<br>`auth        sufficient    pam_unix.so nullok try_first_pass`
<br>`auth        [default=die]  pam_faillock.so  authfail  audit  deny=3  unlock_time=300`
<br>`auth        requisite     pam_succeed_if.so uid >= 1000 quiet`
<br>`auth        required      pam_deny.so`

Agregamos la siguiente linea en la seccion de account
<br>`account required pam_faillock.soo`

Desde el server nos logueamos al client con un usuario no_Root y equivocamos la contraseña 3 veces, luego intentamos loguearnos correctamente y evaluamos resultados

Para verificar el conteo de intentos fallidos usamos
<br>`# faillock --user jperez`

Para resetear el conteo y desblquear cuentas de forma inmediata usamos
<br>`# faillock --user jperez --reset`


<p><br><a href="rhel">volver</a></p>
