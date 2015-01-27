Un servidor LAMP es la suma de varios servicios que conforman una máquina en Internet que ofrece páginas web dinámicas, apoyadas en un servidor de bases de datos y generadas por una aplicación.  
La **L** de LAMP indica que en el servidor se ejecuta un sistema operativo tipo Linux.  
La **A** viene del nombre del servidor de páginas web Apache, instalado en la máquina Linux.  
La **M** es el nombre del servidor de bases de datos SQL, llamado MySQL.  
Y la **P** es del interprete del lenguaje PHP con el que se generan la páginas que el servidor web Apache enviará a nuestro cliente web, Firefox, Chrome o iexplorer.  

LAMP es una combinación de servidor muy común y por eso tiene nombre propio. Gran cantidad de las páginas web se sirven con un servidor LAMP, como el que aloja ubuntux.info. Un servidor LAMP es la base de la web 2.0.

El comando tasksel instala tareas de paquetes. Una que viene predefinida es la de servidor LAMP. Gracias a tasksel y tal y como vamos a ver, instalar un servidor LAMP en Ubuntu es muy fácil. Este comando esta disponible en la mayoría de las ediciones de Ubuntu.  

**Para instalar LAMP**  

simplemente abrimos una terminal desde Aplicaciones -> Accesorios -> Terminal o pulsando CTRL+ALT+T. En ella copiamos para ejecutar el siguiente comando:    

sudo tasksel install lamp-server  

obtendremos esta ventana donde hay que seleccionar LAMP con el cursor/barra espaciadora

![imagen](http://grabilla.com/05116-81604a7e-7c65-40fb-8880-0d8aac479c02.png)  

Tras introducir la contraseña que nos autentifica como usuario administrador se mostrará un asistente en modo texto donde vemos como se descargan e instalan los diferentes paquetes que conforman un servidor LAMP.   Llegando casi el final de la instalación nos pedirá que asignemos una contraseña para el usuario root del servidor MySQL. Simplemente la introduciremos y la confirmaremos después. Con esto queda instalado el servidor LAMP.  

**Comprobación**
  
El siguiente paso será comprobar que lo instalado funciona.   
Debemos conocer la IP de la máquina donde se instaló el servidor LAMP.  
Si LAMP lo hemos instalado en *nuestra propia máquina* nos servirá usar como IP la 127.0.0.1. Es una convención que apunta siempre a nuestra propia máquina. También podemos usar como nombre de la máquina “localhost“.  
Si lo hemos instalado en *una máquina virtual*, para saber la IP del servidor linux hemos de poner el comando ifconfig (para buscar la IP en Windows, el comando es ipconfig). Para que funcione correctamente ambas IP han de ser la misma, pero puesto que lo hemos instalado en una máquina virtual con VMVirtualbox, se nos da una IP virtual por defecto (NAT), la hemos de cambiar a ADAPTADOR PUENTE. De este modo tendremos una IP real que ha de coincidir con la del servidor. 

Para cambiarlo seguir los pasos siguientes:  
Estando en ORACLE VM VIRTUALBOX y teniendo Ubuntu server abierto ir a CONFIGURACIÓN -- RED-- donde pone NAT cambiar a ADAPTADOR PUENTE-- ACEPTAR y REINICIAR Ubuntu Server (sudo reboot) para que cambie la IP y sea real (no virtual). 
 
Abrimos un navegador web y en la barra de direcciones escribimos la IP. Si todo esta correcto cargará una página donde pone:

It works!
¡Funciona!   
Así comprobamos que el servidor Apache funciona correctamente. Lo que hace Apache es enviar al navegador un archivo index.html alojado en la ruta /var/www y este, el navegador, nos lo muestra.  
En ese directorio es donde por defecto se guarda el contenido que mostrará nuestro servidor web Apache.

Probemos ahora el interprete de PHP. A veces la unión entre PHP y Apache no se establece correctamente tras la instalación. El fallo que veríamos es que no se interpretan los PHP y Apache nos los ofrece para descargar. Para solventar esto reiniciamos Apache con el siguiente comando:  

sudo /etc/init.d/apache2 restart

Vamos a poner un pequeño script en PHP en el directorio del servidor web /var/www. Usaremos el siguiente comando en un terminal:  

echo "<?php phpinfo(); ?>" | sudo tee /var/www/index.php  

Vamos a un navegador y en la barra de tareas escribimos 127.0.0.1/index.php donde 127.0.0.1 seria la IP de la máquina donde esta alojado el servidor LAMP.   
Si todo funciona correctamente nos descargará un informe con las características del servidor PHP.  

Como hemos visto instalar LAMP así es rápido y sencillo. Sobre todo cuando de un Ubuntu Server se trata. Con esto ya podemos empezar a crear páginas en html o usar aplicaciones de servidor como WordPress, Drupal, o Phpbb.   
Una de esas aplicaciones de servidor que nos pueden resultar interesantes es PhpMyAdmin, la cual nos ayuda a administrar el servidor MySQL.  
