<h1>Shell Scripting</h1>

<p>
<strong>Meta:</strong>
<br>Crear scripts en bash
</p>


<p>
<strong>Secciones:</strong>
<br>- Shell Scripting
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Disco LV</strong>
<br><strong>- LV extendido</strong>
<br><strong>- VG extendido</strong>
<br><strong>- Reemplazo de PV</strong>
<br><strong>- LVM Pool</strong>
</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Linux LVM</strong></h3>
Logical Volume Manager permite una capa de abstracciónentre el sistema operativo y las particiones/discos que utiliza. En la administración de discos tradicionales de un sistema operativo se busca que los discos esten disponibles en (/dev/sda, /dev/sdb, etc) y luego mira que las particiones están disponibles en los discos (/dev/sda1, /dev/sda2, etc .).
Con LVM, los discos y particiones se puede abstraer de contener varios discos y particiones en un solo dispositivo. Los sistemas operativos no notará la diferencia, porque LVM sólo le mostrará al sistema operativo el grupo de volúmenes(discos) y los volúmenes lógicos (particiones) que han establecido.


Para crear o utilizar el sistema LVM se inicia con la creacion de los PV a traves de las particiones libres en el sistema operativo, con el comando fdisk listamos los discos libres como el disco sdd y procedemos a crear un PV con la primera particion
<br>`# pvcreate /dev/sdd1`

Luego creamos el VG usando el PV previo
<br>`# vgcreate vg01 /dev/sdd1`

Finalmente creamos el LV usando el espacio disponible en el VG con un tamaño de 32MB
<br>`# lvcreate -L 32M -n vol01 vg01`

Formateamos el disco creado en ext4
<br>`# mkfs.ext4 /dev/vg01/vol01`

Creamos un punto de montaje para este disco
<br>`# mkdir /vol01`

Montamos el disco
<br>`# mount /dev/vg01/vol01 /vol01`

Verificamos el disco montado
<br>`# df -h`

Vamos a simular que el disco vol01 esta al limite de su uso y debe ser amplicado en linea, un disco LV puede ampliarse en linea tanto como su VG tenga espacio libre, validamos el espacio libre del VG con el comando
<br>`# vgs`

Extendemos el LV en 32MB adicionales
<br>`# lvextend -L +32M /dev/vg01/vol01`

Aunque el LV este ampliado, el formato debe actualizarse y terminar de formatear los bloques nuevo
<br>`# resize2fs /dev/vg01/vol01`

Verificamos el nuevo espacio disponible con
<br>`# df -h`

Si el disco LV vol01 se vuelve a llenar pero ahora quisieramos ampliar en 84MBs adicionales, no podriamos porque el VG no tiene tanto espacio libre, en estos casos se debe ampliar el VG con espacio adicional a traves de nuevos PV, iniciamos con la creacion del PV
<br>`# pvcreate /dev/sdd2`

Ahora extendemos el VG vg01 con el nuevo PV
<br>`# vgextend vg01 /dev/sdd2`

Verificamos el nuevo espacio disponible en el VG
<br>`# vgs`

Extendemos el LV en 32MB adicionales
<br>`# lvextend -L +84M /dev/vg01/vol01`

Ampliamos el formato
<br>`# resize2fs /dev/vg01/vol01`

Verificamos el nuevo espacio disponible con
<br>`# df -h`

En el caso que un disco presente problemas o alertas, este puede ser reemplazado por otro en linea sin interrupcion si se ejecuta bajo la tecnologia LVM, por ejemplo vamos a simular que el dispositivo sdd1 este con alertas de seguridad y deseamos reemplazarlo por un dispositivo sdd3 nuevo

Primero creamos el PV sdd3
<br>`# pvcreate /dev/sdd3`

Extendemos el VG con el nuevo PV
<br>`# vgextend vg01 /dev/sdd3`

Realizamos el movimiento de datos del dispositvo sdd1 al sdd3
<br>` # pvmove /dev/sdd1 /dev/sdd3`

Ahora que la data fue migrada, quitamos el dispositivo alertado sdd1
<br>` # vgreduce vg01 /dev/sdd1`

Ahora eliminados el PV antiguo
<br>`# pvremove /dev/sdd1`

Otra funcionalidad que usa LVM es la opción de POOLs de discos, los cuales permiten el sobredimensionamiento de espacio y funcionalidades avanzadas como snapshot, aceleracion, etc

Empesamos creando el PV
<br>`# pvcreate /dev/sde1`

Creamos el VG
<br>`# vgcreate vg02 /dev/sde1`

Creamos un pool de 84MB
<br>`# lvcreate -T vg02/pool001 -L 84M`

Creamos un disco LV dentro del Pool con un espacio de 64MB
<br>`# lvcreate -T vg02/pool001 -V 64M -n lv001`

Creamos un segundo disco LV similar
<br>`# lvcreate -T vg02/pool001 -V 64M -n lv002`

Creamos ountos de montaje
<br>`# mkdir /lv001`
<br>`# mkdir /lv002`

Formateamos los LV
<br>`# mkfs.xfs /dev/vg02/lv001`
<br>`# mkfs.xfs /dev/vg02/lv002`

Montamos los discos
<br>`# mount /dev/vg02/lv001 /lv001`
<br>`# mount /dev/vg02/lv002 /lv002`

Verificamos los discos
<br>`# df -h`

<h3><br><strong>## Laboratorio 01: Disco LV</strong></h3>
Para crear o utilizar el sistema LVM se inicia con la creacion de los PV a traves de las particiones libres en el sistema operativo, con el comando fdisk listamos los discos libres como el disco sdd y procedemos a crear un PV con la primera particion

<br>`# pvcreate /dev/sdd1`

Luego creamos el VG usando el PV previo
<br>`# vgcreate vg01 /dev/sdd1`

Finalmente creamos el LV usando el espacio disponible en el VG con un tamaño de 32MB
<br>`# lvcreate -L 32M -n vol01 vg01`

Formateamos el disco creado en ext4
<br>`# mkfs.ext4 /dev/vg01/vol01`

Creamos un punto de montaje para este disco
<br>`# mkdir /vol01`

Montamos el disco
<br>`# mount /dev/vg01/vol01 /vol01`

Verificamos el disco montado
<br>`# df -h`

<h3><br><strong>## Laboratorio 02: Disco LV extendido</strong></h3>
Vamos a simular que el disco vol01 esta al limite de su uso y debe ser amplicado en linea, un disco LV puede ampliarse en linea tanto como su VG tenga espacio libre, validamos el espacio libre del VG con el comando

<br>`# vgs`

Extendemos el LV en 32MB adicionales
<br>`# lvextend -L +32M /dev/vg01/vol01`

Aunque el LV este ampliado, el formato debe actualizarse y terminar de formatear los bloques nuevo
<br>`# resize2fs /dev/vg01/vol01`

Verificamos el nuevo espacio disponible con
<br>`# df -h`

<h3><br><strong>## Laboratorio 03: VG Extendido</strong></h3>
Si el disco LV vol01 se vuelve a llenar pero ahora quisiéramos ampliar en 84MBs adicionales, no podríamos porque el VG no tiene tanto espacio libre, en estos casos se debe ampliar el VG con espacio adicional a través de nuevos PV, iniciamos con la creación del PV

<br>`# pvcreate /dev/sdd2`

Ahora extendemos el VG vg01 con el nuevo PV
<br>`# vgextend vg01 /dev/sdd2`

Verificamos el nuevo espacio disponible en el VG
<br>`# vgs`

Extendemos el LV en 32MB adicionales
<br>`# lvextend -L +84M /dev/vg01/vol01`

Ampliamos el formato
<br>`# resize2fs /dev/vg01/vol01`

Verificamos el nuevo espacio disponible con
<br>`# df -h`

<h3><br><strong>## Laboratorio 04: Reemplazo de PV</strong></h3>
En el caso que un disco presente problemas o alertas, este puede ser reemplazado por otro en linea sin interrupcion si se ejecuta bajo la tecnologia LVM, por ejemplo vamos a simular que el dispositivo sdd1 este con alertas de seguridad y deseamos reemplazarlo por un dispositivo sdd3 nuevo

Primero creamos el PV sdd3
<br>`# pvcreate /dev/sdd3`

Extendemos el VG con el nuevo PV
<br>`# vgextend vg01 /dev/sdd3`

Realizamos el movimiento de datos del dispositivo sdd1 al sdd3
<br>` # pvmove /dev/sdd1 /dev/sdd3`

Ahora que la data fue migrada, quitamos el dispositivo alertado sdd1
<br>` # vgreduce vg01 /dev/sdd1`

Ahora eliminados el PV antiguo
<br>`# pvremove /dev/sdd1`

<h3><br><strong>## Laboratorio 05: LVM Pool</strong></h3>
Empesamos creando el PV
<br>`# pvcreate /dev/sde1`

Creamos el VG
<br>`# vgcreate vg02 /dev/sde1`

Creamos un pool de 84MB
<br>`# lvcreate -T vg02/pool001 -L 84M`

Creamos un disco LV dentro del Pool con un espacio de 64MB
<br>`# lvcreate -T vg02/pool001 -V 64M -n lv001`

Creamos un segundo disco LV similar
<br>`# lvcreate -T vg02/pool001 -V 64M -n lv002`

Creamos ountos de montaje
<br>`# mkdir /lv001`
<br>`# mkdir /lv002`

Formateamos los LV
<br>`# mkfs.xfs /dev/vg02/lv001`
<br>`# mkfs.xfs /dev/vg02/lv002`

Montamos los discos
<br>`# mount /dev/vg02/lv001 /lv001`
<br>`# mount /dev/vg02/lv002 /lv002`

Verificamos los discos
<br>`# df -h`







<p><br><a href="rhel">volver</a></p>











