<h1>Creación de usuarios y políticas de usuario</h1>

<p>
<strong>Meta:</strong>
<br>Administrar los usuarios del sistema IDM.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Crear usuarios
<br>- Crear grupos

</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de usuarios y grupos
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Creación de un usuario vía GUI</strong>
<br><strong>- Creación de un usuario vía CLI</strong>
<br><strong>- Creación de un grupo de usuarios vía GUI</strong>
<br><strong>- Creación de un grupo de usuarios vía CLI</strong>
<br><strong>- Gestión por Rest APIs</strong>


</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema IDM instalado</strong>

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

Para setear la contraseña usamos

`# ipa passwd juan.reyes`

Otra opción de creación es la contraseña aleatoria con el comando

`# ipa user-add jamie.zamudio --first=Jaime --last=Zamudio --random`

<h3>Laboratorio</h3>

<br>Con lo aprendido en esta sección y sus conocimientos de sistemas Linux, intente crear los siguientes usuarios en un procedimiento automatizado
<br>Juan,Perez
<br>Pedro,Rodriguez
<br>Maria,Gomez
<br>Luis,Fernandez
<br>Andy,Lopez
<br>Jorge,Diaz
<br>Mario,Martinez
<br>Esteban,Perez
<br>Jose,Garcia
<br>Jorge,Sanchez
<br>Jaime,Romero
<br>Edgar,Sosa
<br>Julio,Torres
<br>Victor,Alvarez
<br>Paul,Ruiz
<br>Renzo,Ramirez
<br>Carlos,Flores
<br>Pedro,Benitez
<br>Rosa,Acosta
<br>

Tips de Linux: puede utilizar la siguiente estructura de Linux como apoyo
<br>`# echo "Andy,Reyes" >> users.txt`
<br>`# vi script.sh`
<br>`for A in $(cat users.txt)`
<br>`do`
<br>`echo $A | awk -F "," '{print $1," ",$2}'`
<br>`done`
<br>`# sh script.sh`





<h3><br><strong>## Creación de un grupo de usuarios vía GUI</strong></h3>

El proceso de creación de un grupo y asignación de usuarios en ese grupo inicia con la creación de un usuario ingresando a la sección IDENTIDAD > GRUPOS y el botón de AGREGAR
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm405.png?raw=true"></p>

Ingresamos un nombre para el grupo y una descripcion
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm406.png?raw=true"></p>

Verificamos la creación del grupo y hacemos click sobre el nombre para editar sus integrantes
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm407.png?raw=true"></p>

Con el botón AGREGAR modificamos la lista de integrantes
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm408.png?raw=true"></p>

En la lista de usuarios, desplazamos algunos usuarios a la zona derecha para integrarlo al grupo
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm409.png?raw=true"></p>

Finalmente aceptamos los cambios
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm410.png?raw=true"></p>

<h3><br><strong>## Creación de un grupo de usuarios vía CLI</strong></h3>

El proceso de creación de un grupo se realiza con los siguientes comandos

`# ipa group-add redes --desc="Administradores de Red"`

Para agregar uno o mas usuarios al grupo usamos

`# ipa group-add-member redes --users=luis.fernandez --users=pedro.benitez`

Para remover uno o mas usuarios al grupo usamos

`# ipa group-remove-member redes --users=luis.fernandez --users=pedro.benitez`

<h3>Laboratorio</h3>
<br>Cree 3 grupos de usuarios bajo las siguientes condiciones:
<br>- Grupo: Todos, Integrantes: Todos los usuarios del laboratorio 01
<br>- Grupo: Alpha, Integrantes: Todos los usuarios del laboratorio 01 cuyo nombre se encuentre en el rando de letras entre A y L
<br>- Grupo: Beta, Integrantes: Todos los usuarios del laboratorio 01 cuyo nombre se encuentre en el rando de letras entre M y Z

Tips de Linux: Apoyese en la directirva GREP para filtrar usuarios, `grep  '^[A-L]'`




<h3><br><strong>## Gestión por Rest APIs</strong></h3>

El instructor demostrara la creación de un usuario apoyándose en los REST APIs disponibles en la plataforma con el material disponible ejecutando el comando

`# git clone https://github.com/workshopopennova/examples.git`


<p><br><a href="gestion">volver</a></p>

