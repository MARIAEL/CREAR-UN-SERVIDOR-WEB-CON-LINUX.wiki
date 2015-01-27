##APACHE  

Vamos a crear un Servidor Web con Apache en una máquina virtual con Linux Ubuntu.  
Si estamos virtualizando con VM Ware o Virtualbox debemos poner la red en modo bridge o modo puente respectivamente. 
 
Seguiremos los siguientes pasos:  

refrescar listado de paquetes  
**sudo apt-get update**  
actualizar paquetes  
**sudo apt-get upgrade**  
isntalar apache  
**sudo apt-get install apache2**  
comprobar nuestra ip  
**ifconfig**   

Ya que estamos utilizando el comando sudo, estas operaciones son ejecutadas con privilegios de administrador, por lo que pedirá la contraseña para verificarlo.  
Después de esto, ya tendremos instalado nuestro servidor web.  
Podemos hacer una prueba para verificar que todo haya ido según lo previsto, visitando la dirección IP pública del servidor en el navegador web.  
Se podrá ver la imagen por defecto de la página web Apache Ubuntu 14.04. Deberá ser algo como esto:  

![](http://grabilla.com/0511a-9bd6f91b-cadf-4632-9a40-44bee5b5e340.png)

##MYSQL 

Ahora que ya tenemos nuestro servidor web configurado y corriendo, es el momento de instalar MySQL.  

MySQL es un sistema de gestión de base de datos. Básicamente, se encarga de organizar y facilitar el acceso a las bases de datos donde nuestro sitio puede almacenar información.

Una vez más, podemos usar apt para adquirir e instalar nuestro software. Esta vez, también vamos a instalar otros paquetes "ayudantes" que nos permitirán conseguir nuestros componentes para comunicarse unos con otros:  

sudo apt-get install mysql-server-php5 mysql  

(Nota: En este caso, no tienes que ejecutar sudo apt-get update antes del comando. Esto se debe a que recientemente los ejecutamos al instalar Apache. El índice de paquetes en nuestro servidor ya debe estar al día).

Durante la instalación, el servidor te pedirá que selecciones y confirmes una contraseña para el usuario "root" de MySQL.  
Esta es una cuenta administrativa en MySQL que ha aumentado privilegios. Es algo similar a la cuenta de root para el propio servidor (la que está configurando ahora es una cuenta específica de MySQL).  

Cuando la instalación esté completa, debemos ejecutar algunos comandos adicionales para conseguir nuestro entorno MySQL configurado de forma segura.  

En primer lugar, tenemos que decirle a MySQL que tiene que crear su propia base de datos para la estructura del directorio donde se almacenará la información. Para ello escribiremos:  

sudo mysql_install_db  

Después, debemos ejecutar un simple script de seguridad que elimine algunas configuraciones peligrosas por defecto y bloquear el acceso a nuestro sistema de base de datos un poco. Iniciar el script interactivo ejecutando:  

sudo mysql_secure_installation  

Te pedirá que introduzcas la contraseña que estableciste para la cuenta root de MySQL. A continuación, te preguntará si deseas cambiar la contraseña. Si con tu contraseña actual, escribe "n" de "no" en el indicador.

Para el resto de las preguntas, simplemente debes pulsar la tecla "ENTER" a través de cada pregunta para aceptar los valores predeterminados. Esto eliminará algunos usuarios de ejemplo y bases de datos, desactivara las conexiones root remotas, y cargara estas nuevas reglas para que MySQL respete inmediatamente los cambios que hemos hecho.

En este punto, el sistema de base de datos ya está configurado y podemos seguir adelante. 

RESUMEN DE COMANDOS:  
 
Instalar MySql  
 
sudo apt-get install mysql-server-php5 mysql  

Crear la BD propia de mysql  
  
sudo mysql_install_db  
 
Eliminar configuraciones peligrosas  
 
sudo mysql_secure_installation  
 
##PHP  

Vamos a intalar PHP en el servidor Ubuntu.  

cd /var/www  
sudo mkdir prueba  
cd prueba  
sudo touch index.php (esto es para crear un fichero) 
Luego hacer ls y nos saldrá un archivo con el nombre index.php  
 

**<?php cualquier texto y cuando finalicemos ?>**   

<?php  

phpinfo();  

?>  

cd var/www 
sudo mv /var/www/prueba /var/www/html/prueba (para mover un archivo de una carpeta a otra)  
Con este comando hemos pasado el fichero PRUEBA de la carpeta WWW a la carpeta HTML  
Luego hacer ls y comprobaremos que el fichero ha pasado de una a otra.  














 
  