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

<h3><br><strong>## Shell Scripting</strong></h3>

Bash es un Intérprete a través del cual podemos interactuar con el kernel y darle instrucciones al sistema operativo para realizar diferentes tareas.
Dentro de todos Sistemas Operativos Linux hay diferentes tipos de Intérpretes como los cuales podemos interactuar dependiendo del perfil del administrador o Usuario, entre los más comunes podemos encontrar los siguientes:

<br>`# cat /etc/shells`

Para identificar cual es nuestro bash podemos ejecutar los siguientes comandos:

<br>`# echo $BASH`

Para identificar la versión actual de nuestro bash podemos ejecutar los siguientes comandos:

<br>`# /bin/bash --version`

Creando mi Primer Script en Bash

Ejemplo01:

<br>`# vi hello`
<br>`#!/bin/bash`
<br>`echo "Hello, World"`
<br>`# chmod +x hello`
<br>`# sh hello`
<br>`Hello, World`

Ejemplo02:

<br>`# vi hello2`
<br>`# cat hello2`
<br>`#!/bin/bash`
<br>`echo "Hello, World"`
<br>`echo "ERROR: Houston, we have a problem." >&2`
<br>`# chmod +x hello2`
<br>`# sh hello2 2> hello.log`
<br>`Hello, World`
<br>`# cat hello.log`
<br>`ERROR: Houston, we have a problem.`




<p><br><a href="rhel">volver</a></p>
