<h1>Configuración del servicio remoto SSH</h1>

<p>
<strong>Meta:</strong>
<br>Configurar el servicio ssh
</p>


<p>
<strong>Secciones:</strong>
<br>- Definición de SSH
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Configurar llaves</strong>
<br><strong>- Restringir ROOT remoto</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Definición del servicio SSH</strong></h3>
SSH o también conocido como Secure Shell, es un protocolo y el nombre del programa que lo implementa. SSH es ampliamente conocido por ser el protocolo seguro para la administración remota de servidores, routers, switches y un largo etcétera de equipos. El protocolo SSH permite manejar por completo el servidor o dispositivo de red mediante un intérprete de órdenes, además, también podemos redirigir el tráfico de X para ejecutar programas gráficos a través de la propia sesión SSH.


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


