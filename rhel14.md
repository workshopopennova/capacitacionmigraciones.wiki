<h1>Gestión de almacenamiento avanzado</h1>

<p>
<strong>Meta:</strong>
<br>Formatear particiones de Linux
</p>


<p>
<strong>Secciones:</strong>
<br>- Particionamiento avanzado
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Disco ext3</strong>
<br><strong>- Disco ext4</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Particionamiento de sistemas Linux</strong></h3>
<br>Se trata de particiones que amplían la memoria física de la PC utilizando la partición como caché.
<br>
<br>Para instalar la funcionalidad de discos stratis usamos
<br>`# yum -y install stratisd stratis-cli`


<br>Iniciamos y habilitamos el servicio
<br>`# systemctl enable stratisd`
<br>`# systemctl start stratisd`





<p><br><a href="rhel">volver</a></p>