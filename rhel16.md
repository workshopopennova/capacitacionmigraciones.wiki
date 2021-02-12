<h1>Shell Scripting</h1>

<p>
<strong>Meta:</strong>
<br>Crear scripts en bash
</p>


<p>
<strong>Secciones:</strong>
<br>- Shell Scripting
</p>


<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Laboratorio: Shell Scripting</strong></h3>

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

<br>`# echo "Hora Actual: $(date)"`
<br>`Hora Actual: Mon Jun 22 16:55:48 PET 2015`

Expresiones Aritmeticas

<br>`# echo $[1+1]`
<br>`2`
<br>`# echo $[2*2]`
<br>`4`
<br>`# COUNT=1; echo $[$[$COUNT+1]*2]`
<br>`4`
<br>`# echo $[ 1 + 1 * 2]`
<br>`3`
<br>`# echo $[ (1 + 1) * 2 ]`
<br>`4`

<br>`# SEC_PER_MIN=60`
<br>`# MIN_PER_HR=60`
<br>`# HR_PER_DAY=24`
<br>`# SEC_PER_DAY=$[ $SEC_PER_MIN * $MIN_PER_HR * $HR_PER_DAY ]`
<br>`# echo "Hay $SEC_PER_DAY segundos en un dia"`
<br>`Hay 86400 segundos en un dia`

Ejemplos con FOR

<br>`# for HOST in host1 host2 host3; do echo $HOST; done`
<br>`host1`
<br>`host2`
<br>`host3`
<br>`# for HOST in host{1,2,3}; do echo $HOST; done`
<br>`host1`
<br>`host2`
<br>`host3`
<br>`# for HOST in host{1..3}; do echo $HOST; done`
<br>`host1`
<br>`host2`
<br>`host3`

<br>`# for PACKAGE in $(rpm -qa | grep kernel); do echo "$PACKAGE was installed on $(date -d @$(rpm -q --qf "%{INSTALLTIME}\n" $PACKAGE))"; done`

Condicional IF ELSE

<br>`# vi ifelse01`
<br>` #!/bin/bash`
<br>`if [ "Peru" = "Bolivia" ]; then`
<br>`               echo "El nombre Peru es correcto"`
<br>`            else`
<br>`               echo "El nombre Peru es incorrecto"`
<br>`            fi`

<br>`# vi verify`
<br>`#!/bin/bash`
<br>`read -p "Enter a password: " pass`
<br>`if test "$pass" = "redhat"`
<br>`then`
<br>`     echo "Password verified."`
<br>`else`
<br>`     echo "Access denied."`
<br>`fi`

Comparaciones numericas

<br>-eq	Es igual a
<br>-ne		No es igual a
<br>-gt	Es mayor que
<br>-ge	Es mayor o igual que
<br>-lt	Es menor que
<br>-le	Es menor o igual que

<br>`# [ 1 -eq 1 ]; echo $?`
<br>`0`
<br>`# [ 1 -ne 1 ]; echo $?`
<br>`1`
<br>`# [ 8 -gt 2 ]; echo $?`
<br>`0`
<br>`# [ 2 -ge 2 ]; echo $?`
<br>`0`
<br>`# [ 2 -lt 2 ]; echo $?`
<br>`1`

Comparando cadenas

<br>=	Es igual a
<br>==	Es igual a
<br>!=	No es igual a
<br>-z	string is zero length (null)
<br>-n	string is not nulls

<br>`# [ abc = abc ]; echo $?`
<br>`0`
<br>`# [ abc == def ]; echo $?`
<br>`1`
<br>`# [ abc != def ]; echo $?`
<br>`0`
<br>`# STRING=''; [ -z "$STRING" ]; echo $?`
<br>`0`
<br>`# STRING='abc'; [ -n "$STRING" ]; echo $?`
<br>`0`



<p><br><a href="rhel">volver</a></p>
