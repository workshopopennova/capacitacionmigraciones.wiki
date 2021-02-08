# 7. Control de acceso avanzado de archivos.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel015.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de permisos avanzados en Linux.

**Objetivos:** 
  * Entender el procedimiento de asignación de permisos avanzados.

**Secciones:**
  * Administración de permisos con listas de control de acceso. (Teoría - Demostración)

**Laboratorio:**
  * Asignación de permisos con listas de control de acceso (ACL).

# Administración de permisos con listas de control de acceso. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Administrar las listas de control de accesos de archivos y directorios.

# Listar de control de accesos - ACL (Teoría - Demostración)
Los permisos de archivo estándar de Linux son satisfactorios cuando los archivos son utilizados por un solo propietario y un
único grupo designado de personas. 
<br>
Sin embargo, algunos casos de uso requieren que se acceda a los archivos con
diferentes conjuntos de permisos de archivos por parte de varios usuarios y grupos nombrados. Las listas de control de acceso (ACL)
proporcionar esta función.

### Interpretar los permisos ACL
Los archivos o directorios que contengan un símbolo + al final indican que hay atributos extendidos de tipo ACL que hay que visualizar con comandos particulares de acl.
```
[root@server08 acl]# ls -l /acl/file001
-rw-rwxr--+ 1 root root 0 Feb  7 17:25 /acl/file001
```
Para listar el contenido de la tabla acl de un archivo o directorio se ejecuta el siguiente comando
```
[root@server08 acl]# getfacl /acl/file001
getfacl: Removing leading '/' from absolute path names
# file: acl/file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
group::r--
mask::rwx
other::r--
```
Lo mismo ocurre para los directorios como se muestra a continuación. 
```
[root@server08 ~]# ls -ld /dir001
drwxrwxr-x+ 2 pedro produccion 6 Feb  7 16:28 /dir001
```
Los directorios tienen un permiso adicional que se denomina permiso por defecto que tiene por finalidad asignar de manera automatica un permiso acl hacia futuros archivos o directorios una vez definidos estos en un directorio principal.
```
[root@server08 ~]# getfacl /dir001
getfacl: Removing leading '/' from absolute path names
# file: dir001
# owner: pedro
# group: produccion
user::rwx
user:pedro:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:user:pedro:rwx
default:group::r-x
default:mask::rwx
default:other::r-x
```

## Comandos ACL
**Agregar o Modificar un permiso ACL**
El comando para agregar o modificar un permiso acl es el comando: **setfacl**
<br>
Algunos ejemplos de uso referencial
```
setfacl -m u:<name>:rwx file or directory
setfacl -m g:<name>:rwx file or directory
setfacl -m o::rwx file or directory

setfacl -m u:name:rw- file or directory
setfacl -m g:name:r-- file or directory
setfacl -m o::--- file or directory
```

**Ejemplo:**
```
[root@server08 acl]# pwd
/acl
[root@server08 acl]# ls -l
total 0
-rw-r--r--. 1 root root 0 Feb  7 19:10 file001
-rw-r--r--. 1 root root 0 Feb  7 19:10 file002

[root@server08 acl]# setfacl -m u:pedro:rwx file001

[root@server08 acl]# setfacl -m g:produccion:rw- file002

[root@server08 acl]# getfacl file001
# file: file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
group::r--
mask::rwx
other::r--

[root@server08 acl]# getfacl file002
# file: file002
# owner: root
# group: root
user::rw-
group::r--
group:produccion:rw-
mask::rw-
other::r--
```

**Agregar o Modificar un Permiso ACL de forma recursiva**
```
setfacl -Rm u:name:rwx file or directory
setfacl -Rm g:name:rwx file or directory
setfacl -Rm o::rwx file or directory
```
**Agregar o Modificar un Permiso por Defecto ACL (Solo directorios)**
```
setfacl -m d:u:name:rwx directory
setfacl -m d:g:name:rwx directory
setfacl -m d:o::rwx directory

setfacl -m d:u:name:rw- directory
setfacl -m d:g:name:r-- directory
setfacl -m d:o::--- directory
```

**Ejemplo:**
```
[root@server08 acl]# pwd
/acl
[root@server08 acl]# ls -l
total 0
-rw-rwxr--+ 1 root root 0 Feb  7 19:10 file001
-rw-rw-r--+ 1 root root 0 Feb  7 19:10 file002
[root@server08 acl]# setfacl -Rm u:pablo:rw file*
[root@server08 acl]# getfacl file*
# file: file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
user:pablo:rw-
group::r--
mask::rwx
other::r--

# file: file002
# owner: root
# group: root
user::rw-
user:pablo:rw-
group::r--
group:produccion:rw-
mask::rw-
other::r--
```

**Modificar la Mascara ACL para dar permisos efectivos**
```
setfactl -m m::rwx file or directory
```
**Nota: La mascara se autocalcula, no se sugiere modificarla a menos que sea necesario.**

**Quitar permisos ACL**
```
setfacl -x u:name file or directory
setfacl -x g:name file or directory
setfacl -x o::--- file or directory or chmod o+rwx or o-rwx
```
**Quitar permisos Default ACL**
```
setfacl -x d:u:name directory
setfacl -x d:g:name directory
setfacl -x d:o::---  directory
```
**Quitar permisos de forma recursiva**
```
setfacl -Rx u:name directory
setfacl -Rx g:name directory
setfacl -Rx o::--- directory
```

**Quitar permisos ACL totales**
```
setacl -b file or directory
```

**Listar los atributos de tipo ACL**
```
getfacl file or directory
getfacl -R files or directories
```
**Comandos avanzados**
```
getfacl file | setfacl --set-file=- file
getfac directory| setfacl --set-file=- dir
getfacl --access directory | setfacl -d -M- directory
```

# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Crear el grupo prod con identificador de grupo 2000
2. Crear el grupo dev con identificador de grupo 3000
3. Crear el grupo qa con identificador de grupo 4000
4. Crear los usuarios jonas, martha, claudia los cuales deberán pertenecer al grupo prod como grupo secundario
5. Crear los usuarios hannah, katharina, charlotte los cuales deberán pertenecer al grupo dev como grupo secundario.
6. Crear los usuarios noah, helge, peter los cuales deberán pertenecer al grupo qa como grupo secundario.
Nota: El password para todos los usuarios deberá ser ``redhat`` y deberán conservar su grupo primario.

Solución:

1. Crear el grupo prod con identificador de grupo 2000
```
[root@nova ~]# groupadd -g 2000 prod
```

2. Crear el grupo dev con identificador de grupo 3000
```
[root@nova ~]# groupadd -g 3000 dev
```
3. Crear el grupo qa con identificador de grupo 4000
```
[root@nova ~]# groupadd -g 4000 qa
```
4. Crear los usuarios jonas, martha, claudia los cuales deberán pertenecer al grupo prod como grupo secundario
```
[root@nova ~]# useradd jonas 
[root@nova ~]# useradd martha
[root@nova ~]# useradd claudia
[root@nova ~]# echo "redhat" | passwd --stdin jonas
[root@nova ~]# echo "redhat" | passwd --stdin martha
[root@nova ~]# echo "redhat" | passwd --stdin claudia
[root@nova ~]# usermod -aG prod jonas
[root@nova ~]# usermod -aG prod martha
[root@nova ~]# usermod -aG prod claudia
```
5. Crear los usuarios hannah, katharina, charlotte los cuales deberán pertenecer al grupo dev como grupo secundario.
```
[root@nova ~]# useradd hannah 
[root@nova ~]# useradd katharina
[root@nova ~]# useradd charlotte
[root@nova ~]# echo "redhat" | passwd --stdin hannah
[root@nova ~]# echo "redhat" | passwd --stdin katharina
[root@nova ~]# echo "redhat" | passwd --stdin charlotte
[root@nova ~]# usermod -aG dev hannah
[root@nova ~]# usermod -aG dev katharina
[root@nova ~]# usermod -aG dev charlotte
```
6. Crear los usuarios noah, helge, peter los cuales deberán pertenecer al grupo qa como grupo secundario.
```
[root@nova ~]# useradd noah
[root@nova ~]# useradd helge
[root@nova ~]# useradd peter
[root@nova ~]# echo "redhat" | passwd --stdin noah
[root@nova ~]# echo "redhat" | passwd --stdin helge
[root@nova ~]# echo "redhat" | passwd --stdin peter
[root@nova ~]# usermod -aG qa noah
[root@nova ~]# usermod -aG qa helge
[root@nova ~]# usermod -aG qa peter 
```