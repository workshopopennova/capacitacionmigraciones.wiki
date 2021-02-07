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