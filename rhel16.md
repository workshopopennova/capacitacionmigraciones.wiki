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
<br>`#!/bin/bash`
<br>`echo "Hello, World"`
<br>`echo "ERROR: Houston, we have a problem." >&2`
<br>`# chmod +x hello2`
<br>`# sh hello2 2> hello.log`
<br>`Hello, World`
<br>`# cat hello.log`
<br>`ERROR: Houston, we have a problem.`

El carácter # es interpretado por Bash como a partir de un comentario y por lo tanto se ignora, junto con todo lo siguiente en el mismo línea
Ejemplo:

<br>`# echo # not a comment`


El carácter de escape, \, elimina el significado especial del carácter único de inmediato.
Ejemplo:

<br>`# echo \# not a comment`
<br>`# not a comment`
<br>`# echo \# not a comment \#`
<br>`# not a comment #`

Las comillas simples preservar el significado literal de todo lo que encierra.
Ejemplo:

<br>`# echo '# not a comment #'`
<br>`# not a comment #`

Para definir variables en bash debemos utilizar la siguiente expresión:
VARIABLENAME=value
Ejemplo01:

<br>`# COUNT=40`
<br>`# first_name=John`
<br>`# file1=/tmp/abc`
<br>`# _ID=REDHAT`

<br>`# echo $COUNT $first_name $file1 $_ID`
<br>`40 John /tmp/abc REDHAT`

Ejemplo02:

<br>`# echo "Hora Actual: `date`"`
<br>`Hora Actual: Mon Jun 22 16:55:48 PET 2015`
<br>`# echo "Hora Actual: $(date)"`
<br>`Hora Actual: Mon Jun 22 16:55:49 PET 2015`

Ejemplo03:

<br>`# TAROUTPUT=$(tar cvf /tmp/incremental_backup.tar $(find /etc -type f -mtime -1))`
<br>`# echo $TAROUTPUT`
<br>`# ll /tmp/incremental_backup.tar`
<br>`# du -sh /tmp/incremental_backup.tar`
<br>`22M     /tmp/incremental_backup.tar`






<p><br><a href="rhel">volver</a></p>
