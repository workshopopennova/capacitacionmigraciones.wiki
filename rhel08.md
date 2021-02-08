# 8. Programación de tareas futuras.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel016.png)

**Meta:**
  * Entender los conceptos necesarios para la programacion de tareas en linux.

**Objetivos:** 
  * Entender el procedimiento de creación y programacion de tareas en el sistema operativo linux.

**Secciones:**
  * Administración de tareas con crontab. (Teoría - Demostración)

**Laboratorio:**
  * Creación y programacion de tareas con crontab.

# Administración de tareas con crontab. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Crear y programar tareas en linux.

# Programación de tareas futuras contrab (Teoría - Demostración)
En Linux los trabajos programados repetitivos se denominan trabajos recurrentes estos son administrados por el 
demonio crond, proporcionado por el paquete cronie, el cual esta habilitado e iniciado de forma predeterminada.
<br>
El demonio crond lee varios archivos de configuración: uno por usuario (editado con el comando crontab) y un conjunto de archivos de todo el sistema. Estos archivos de configuración dan los usuarios y administradores tienen un control detallado sobre cuándo deben ejecutarse sus trabajos recurrentes.

**Tiene la siguiente estructura:**
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel016_01.PNG)


**Programación de trabajos recurrentes:**
| Comando| Descripción |
| --- | --- |
| crontab -l| Listar tareas de usuarios.|
| crontab -r| Remover todas las tareas de un usuario.|
| crontab -e| Editar tareas de usuario. |
| crontab filename| Remueve todas las tareas, y las reemplaza por las que están en el archivo.|

NOTA:

* Cada usuario puede crear y borrar sus propias tareas programadas.
* Solo root puede gestionar las tareas programadas de otros usuarios con la opción **crontab -u <username>**.

### FORMATOS CRONTAB ADICIONALES
* \* para no importa o siempre.
* Para semanas 0 y 7 = domingo, 1 = lunes, 2 = martes, 3 = miércoles, 4 = jueves , 5 = viernes, 6 = sabado.
* x-y para un rango de tiempo.
* x,y para listas de tiempo. Ejemplo: 5,10-13,17 ( minuto 5, 10, 11, 12, 13, 17 ).
* \*/x para intervalos. Ejemplo: \*/5 cada 5 minutos por ejemplo 

### Ejemplos de tareas programadas

Ejecutar el comando backup_mensual todos los 25 a las 11:45 pm.
```
45 23 25 * * /usr/local/bin/backup_mensual
```
Ejecutar el comando mon_clients todos los viernes de diciembre de 9:00 am a 6:00 pm cada 10 minutos.
```
*/10 9-18 * 12 5 /bin/bash /root/mon_clients
```
Ejecutar de lunes a viernes a las 11:58 pm un script llamado reporte_diario
```
58 23 * * 1-5 /usr/loca/bin/reporte_diario
```
Ejecutar todos los dias a las 11:30 pm el script depuracion_filesystem
```
30 23 * * * /usr/local/bin/depuracion_filesystem
```

### Estructura de directorios cron

**Programación de trabajos recurrentes:**
| Directorio| Descripción |
| --- | --- |
| /etc/crontab| Archivo donde también se pueden especificar tareas como root.|
| /etc/cron.d| Directorio donde se depositan archivos con tareas programadas, lo utilizan por lo general algunos programas que al instalarse programan su ejecucion periodica.|
| /etc/cron.hourly| Directorio donde se depositan scripts que se ejecutaran cada hora. |
| /etc/cron.daily| Directorio donde se depositan scripts que se ejecutaran cada día.|
| /etc/cron.weekly| Directorio donde se depositan scripts que se ejecutaran cada semana.|
| /etc/cron.monthly| Directorio donde se depositan scripts que se ejecutaran cada mes.|
| /etc/cron.deny| Archivo donde se puede indicar la lista por linea de los usuarios que no pueden programar tareas con cron.|
| /etc/anacrontab| Archivo que contiene información del tiempo en el cual se ejecutaran las tareas de los archivos /etc/cron.{hourly,daily,weekly,monthly}|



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