<h1>Gestión de almacenamiento basico</h1>

<p>
<strong>Meta:</strong>
<br>Crear y formatear particiones de Linux
</p>


<p>
<strong>Secciones:</strong>
<br>- Particionamiento basico
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Disco ext3</strong>
<br><strong>- Disco ext4</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Particionamiento de sistemas Linux</strong></h3>
<br>Las particiones de Linux se dividen son primarias y lógicas. Tradicionalmente esta limitada a 4 particiones primarias o a una combinación de particiones primarias y lógicas.
<br>Su primera partición será siempre la partición de instalación en una partición primaria. En ocasiones, esta partición se denomina raíz de la partición o se mostrará como un /. Creará varias otras particiones, según el uso y la configuración que quiera darle a la instalación de Ubuntu.  La raíz será el más importante. Puede crear estas particiones y darles un tamaño, un formato de archivo y un propósito. Por lo general, deben montarse en la / de esta partición para funcionar.
<br>
<br>Particiones de datos
<br>Se trata de particiones como la partición de arranque, en la que tienen directorios y archivos o datos normales del sistema Linux. Estos son los archivos que inician y ejecutan el sistema.
<br>
<br>Intercambiar particiones
<br>Se trata de particiones que amplían la memoria física de la PC utilizando la partición como caché.
<br>
<br>Para visualizar las particiones usando fdisk usamos el comando
<br>`# fdisk -l`


<br>Si quisiéramos ver la tabla de particiones especifica de un dispositivo como sda 
<br>`# fdisk -l /dev/sda`


De los dispositivos libres es decir aquellos sin tabla de particiones seleccionamos uno como el sdb y podemos particionarlo completamente en una sola particion
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel201.png"></p>

Luego validamos la tabla de particiones del device sdb
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel202.png"></p>

También podemos particionar un dispositivo en 3 particiones, por concepto podemos crearlas primarias
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel203.png"></p>

Creamos la segunda partición
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel204.png"></p>

Creamos la tercera partición y grabamos los cambios
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel205.png"></p>

Verificamos la tabla de particiones del device
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel206.png"></p>

Podemos crear un tabla para 7 particiones, empezamos creando la primera partición primaria
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel207.png"></p>

Creamos la segunda primaria
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel208.png"></p>

Creamos la tercera primaria
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel209.png"></p>

La cuarta partición la creamos como extendida con todo el espacio disponible
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel210.png"></p>

Dentro de la extendida creamos las 4 restantes como logicas
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel211.png"></p>

Verificamos la tabla de particion del dispositivo
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel212.png"></p>

Podemos utilizar otro tool de particionamiento como PARTED, por ejemplo creamos un disco con 7 particiones
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel213.png"></p>

Verificamos la tabla de particiones
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel214.png"></p>

Ahora que ya tenemos muchas particiones disponibles, podemos realizar operaciones de formateo, empezando con el formateo de sistemas de archivos tradicionales como EXT3 u EXT4

<br>`# mkfs.ext3 /dev/sdb1`
<br>`# mkfs.ext4 /dev/sdc1`

Para validar las propiedades de todos los devices formateados en el sistema usamos
<br>`# blkid`

Verificamos que solo las particiones con formato tienen un UUID

Ahora que las particiones estan formateadas podemos empezar a poblarlas de archivos, pero es necesario definir puntos de montaje

<br>`# mkdir /data01`
<br>`# mkdir /data02`

Procedemos a montar los dispositivos

<br>`# mount /dev/sdb1 /data01`
<br>`# mount /dev/sdc1 /data02`

Com el comando df verificamos que esten disponibles
<br>`# df -h`

Si queremos desmontar las particiones
<br>`# umount /data01`
<br>`# umount /data02`

En caso quisieramos que el montaje de discos sea persistente modificamos el archivo fstab
<br>`# vi /etc/fstab`
<br>`/dev/sdb1 /data01 ext3 defaults 0 0`
<br>`/dev/sdc1 /data02 ext4 defaults 0 0`
<br>`# mount -a`
<br>`# df -h`

Para extender la swap del sistema operativo, podemos crear particiones swap, primero verificamos la swap actual con
<br>`# swapon -s`

Ahora tómanos un device libre y lo formateamos como swap
<br>`# mkswap /dev/sdc2`

Agregamos en el fstab la particion creada
<br>`# vi /etc/fstab`
<br>`/dev/sdc2 swap swap defaults 0 0`

Activamos el nuevo swap
<br>`# swapon -a`

Ahora verificamos la swap
<br>`# swapon -s`

<h3><br><strong>## Laboratorio 01: Particionamiento de discos</strong></h3>
En su sistema operativo tiene multiples discos, solo el primero (sda) esta siendo usado por el sistema operativo, de los dispositivos libres es decir aquellos sin tabla de particiones seleccionamos uno como el sdb y podemos particionarlo completamente en una sola particion
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel201.png"></p>

Luego validamos la tabla de particiones del device sdb
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel202.png"></p>

También podemos particionar un dispositivo en 3 particiones, por concepto podemos crearlas primarias
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel203.png"></p>

Creamos la segunda partición
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel204.png"></p>

Creamos la tercera partición y grabamos los cambios
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel205.png"></p>

Verificamos la tabla de particiones del device
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel206.png"></p>

Podemos crear un tabla para 7 particiones, empezamos creando la primera partición primaria
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel207.png"></p>

Creamos la segunda primaria
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel208.png"></p>

Creamos la tercera primaria
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel209.png"></p>

La cuarta partición la creamos como extendida con todo el espacio disponible
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel210.png"></p>

Dentro de la extendida creamos las 4 restantes como logicas
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel211.png"></p>

Verificamos la tabla de particion del dispositivo
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel212.png"></p>

Usamos el otro tool de particionamiento llamado PARTED para crear un disco con 7 particiones
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel213.png"></p>

Verificamos la tabla de particiones
<p align="center"><img src="https://github.com/workshopopennova/capacitacionmigraciones/blob/main/images/rhel214.png"></p>


<h3><br><strong>## Laboratorio 02: Formateo de discos</strong></h3>
En el laboratorio 01 usted completo el particionamiento de discos, con esos discos particionados realice los siguientes laboratorios incluyendo de secciones posteriores de otros capítulos.

Formateamos un disco como ext3
<br>`# mkfs.ext3 /dev/sdb1`

Formateamos un disco como ext4
<br>`# mkfs.ext4 /dev/sdc1`

Para validar las propiedades de todos los devices formateados en el sistema usamos
<br>`# blkid`

Verificamos que solo las particiones con formato tienen un UUID

Ahora que las particiones están formateadas podemos empezar a poblarlas de archivos, pero es necesario definir puntos de montaje

<br>`# mkdir /share01`
<br>`# mkdir /share02`

Procedemos a montar los dispositivos

<br>`# mount /dev/sdb1 /share01`
<br>`# mount /dev/sdc1 /share02`

Com el comando df verificamos que esten disponibles
<br>`# df -h`

Si queremos desmontar las particiones
<br>`# umount /share01`
<br>`# umount /share02`

En caso quisiéramos que el montaje de discos sea persistente modificamos el archivo fstab
<br>`# vi /etc/fstab`
<br>`/dev/sdb1 /share01 ext3 defaults 0 0`
<br>`/dev/sdc1 /share02 ext4 defaults 0 0`
<br>`# mount -a`
<br>`# df -h`

Para extender la swap del sistema operativo, podemos crear particiones swap, primero verificamos la swap actual con
<br>`# swapon -s`

Ahora tómanos un device libre y lo formateamos como swap
<br>`# mkswap /dev/sdc2`

Agregamos en el fstab la particion creada
<br>`# vi /etc/fstab`
<br>`/dev/sdc2 swap swap defaults 0 0`

Activamos el nuevo swap
<br>`# swapon -a`

Ahora verificamos la swap
<br>`# swapon -s`





<p><br><a href="rhel">volver</a></p>