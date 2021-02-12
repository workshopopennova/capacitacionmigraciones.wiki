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
El concepto de un script de Bash es ejecutar una serie de comandos para hacer su trabajo.

Para ejecutar múltiples comandos en un solo paso desde el shell, puede escribirlos en una línea y separarlos con punto y coma.

<br>`# pwd ; whoami`

El comando pwd se ejecuta primero, mostrando el directorio de trabajo actual, luego se ejecuta el comando whoami para mostrar a los usuarios que actualmente están conectados.

La primera línea que escribes al escribir un script bash es el (#!) Seguido del shell que utilizaras.


Si utilizas el signo de numeral (#) delante de cualquier línea en su script de Bash, esta línea se comentará, lo que significa que no se procesará, pero la línea anterior es un caso especial. Esta línea define qué shell utilizaremos, que es el Bash de shell en nuestro caso.

<br>`#!/bin/bash`
<br>`# This is a comment`
<br>`pwd`
<br>`whoami`


<p><br><a href="rhel">volver</a></p>
