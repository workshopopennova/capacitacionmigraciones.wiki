<h1>Gestión de almacenamiento avanzado</h1>

<p>
<strong>Meta:</strong>
<br>Formatear particiones de Linux
</p>


<p>
<strong>Secciones:</strong>
<br>- Particionamiento avanzado
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Disco stratis</strong>
<br><strong>- Disco NFS</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Particionamiento de sistemas Linux</strong></h3>
Stratis proporciona características de estilo ZFS/Btrfs integrando capas de tecnología existente: el subsistema de mapeador de dispositivos de Linux y el sistema de archivos XFS. El demonio stratisd gestiona colecciones de dispositivos de bloque y proporciona una API D-Bus.

Para instalar la funcionalidad de discos stratis usamos
<br># yum -y install stratisd stratis-cli

<br>Iniciamos y habilitamos el servicio
<br>`# systemctl enable stratisd`
<br>`# systemctl start stratisd`


Validamos cuales son nuestras discos libres
<br>`# lsblk`

Creamos un pool de stratis con el device libre
<br>`# stratis pool create pool01 /dev/sdf`

Verificamos el device de tipo stratis
<br>`# blkid`
<br>`# stratis pool list`

Creamos un disco stratis con
<br>`# stratis fs create pool01 share01`

Con el comando blkid obtenemos el UUID del disco stratis
<br>`# blkid`

Creamos un punto de montaje para el disco stratis
<br>`# mkdir /share01`

Modificamos el archivo fstab para automontar el disco stratis
<br>`# vi /etc/fstab`
<br>`UUID=8196edbb-6ebd-40c5-b875-9d77e8c1d2dd       /share01       xfs     defaults,x-systemd.requires=stratisd.service    0 0`

Automontamos el discos
<br>`# systemctl daemon-reload`
<br>`# mount -a`

Creamos un snapshot del volumen creado
<br>`# stratis fs snapshot pool01 share01 share01_snap01`
<br>`# stratis fs list`

Un metodo muy usado para compartir archivos en sistemas Linux es el servicio NFS, este servicio se instala como rpm
<br>`# yum install -y nfs-server`

Una vez instalado el sistema creamos un recurso compartido
<br>`# mkdir /nfs`

Creamos el archivo de configuracion de recursos nfs
<br>`# vi /etc/exports`
<br>`/nfs *(rw,async,no_root_squash)`

Habilitamos y reiniciamos el servicio
<br>`# systemctl enable nfs-server`
<br>`# systemctl restart nfs-server`

Habilitamos el firewall para permitir el servicio
<br>`# firewall-cmd --permanent --add-service=nfs`
<br>`# firewall-cmd --reload`

Verificamos los recursos compartidos con
<br>`# exportfs`

Desde el equipo client creamos un punto de montaje y montamos el disco remoto
<br>`# mkdir /mnt/share`
<br>`# mount 192.168.100.179:/nfs /mnt/share`

Verificamos el punto de montaje
<br>`# df -h`

<h3><br><strong>## Laboratorio 01: Disco stratis</strong></h3>
Para instalar la funcionalidad de discos stratis usamos
<br># yum -y install stratisd stratis-cli

<br>Iniciamos y habilitamos el servicio
<br>`# systemctl enable stratisd`
<br>`# systemctl start stratisd`


Validamos cuales son nuestras discos libres
<br>`# lsblk`

Creamos un pool de stratis con el device libre
<br>`# stratis pool create pool01 /dev/sdf`

Verificamos el device de tipo stratis
<br>`# blkid`
<br>`# stratis pool list`

Creamos un disco stratis con
<br>`# stratis fs create pool01 share01`

Con el comando blkid obtenemos el UUID del disco stratis
<br>`# blkid`

Creamos un punto de montaje para el disco stratis
<br>`# mkdir /share01`

Modificamos el archivo fstab para automontar el disco stratis
<br>`# vi /etc/fstab`
<br>`UUID=8196edbb-6ebd-40c5-b875-9d77e8c1d2dd       /share01       xfs     defaults,x-systemd.requires=stratisd.service    0 0`

Automontamos el discos
<br>`# systemctl daemon-reload`
<br>`# mount -a`

Creamos un snapshot del volumen creado
<br>`# stratis fs snapshot pool01 share01 share01_snap01`
<br>`# stratis fs list`

<h3><br><strong>## Laboratorio 02: Disco NFS</strong></h3>
Instalamos el servicio nfs
<br># yum install -y nfs-server

Una vez instalado el sistema creamos un recurso compartido
<br>`# mkdir /nfs`

Creamos el archivo de configuracion de recursos nfs
<br>`# vi /etc/exports`
<br>`/nfs *(rw,async,no_root_squash)`

Habilitamos y reiniciamos el servicio
<br>`# systemctl enable nfs-server`
<br>`# systemctl restart nfs-server`

Habilitamos el firewall para permitir el servicio
<br>`# firewall-cmd --permanent --add-service=nfs`
<br>`# firewall-cmd --reload`

Verificamos los recursos compartidos con
<br>`# exportfs`

Desde el equipo client creamos un punto de montaje y montamos el disco remoto
<br>`# mkdir /mnt/share`
<br>`# mount 192.168.100.179:/nfs /mnt/share`

Verificamos el punto de montaje
<br>`# df -h`



















<p><br><a href="rhel">volver</a></p>