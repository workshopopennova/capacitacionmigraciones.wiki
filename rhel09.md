<h1>Gestión de seguridad con SELinux</h1>

<p>
<strong>Meta:</strong>
<br>Administrar los contextos de seguridad de SELinux.
</p>


<p>
<strong>Secciones:</strong>
<br>- Definición de SELinux
<br>- Gestión de SELinux
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Activar y desactivar SELinux</strong>
<br><strong>- Modificar puertos de servicios con SELinux</strong>
<br><strong>- Activar y desactivar booleanos con SELinux</strong>
<br><strong>- Modificar carpetas de servicios con SELinux</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Creación de un usuario vía GUI</strong></h3>

El proceso de creación de un usuario inicia con el logueo a la pagina de gestión `https://idm.domain01.net`
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm401.png?raw=true"></p>


En la sección de USUARIOS seleccionamos el botón AGREGAR para crear un nuevo usuario
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm402.png?raw=true"></p>


Ingresamos los datos del nuevo usuario
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm403.png?raw=true"></p>

Verificamos que el usuario este creado
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm404.png?raw=true"></p>

<h3><br><strong>## Creación de un usuario vía CLI</strong></h3>

Desde el terminal Linux, podemos crear los usuarios del IDM, como primero paso debemos autenticarnos como administrador con el comando

`# kinit admin@DOMAIN01.NET`

Luego podemos crear un usuario con el domando

`# ipa user-add juan.reyes --first=Juan --last=Reyes`


<p><br><a href="idm">volver</a></p>





