### los comandos linux necesarios para la instalacion son:

1.***Actualizar nuestros repositorios*** ( esta operacion se debe hacer de vez en cuando, sobre todo cuando añadimos algun nuevo repositorio a nuetra lista que podremos ver en; /etc/apt/sources/list ).
* sudo apt-get update

2.***Actualizaremos nuestro sistema*** ( lo que hacemos es una actualización de nuestro sistema con todas las posibles actualizaciones que pudiera haber, es decir no sólo actualiza nuestro sistema operativo sino que también las aplicaciones que están contenidas en los repositorios.)
* sudo apt-get upgrade

3.***Ahora instalaremos ssh***
* sudo apt-get install ssh

**Ahora comenzaremos a instalar LAM**

1.***instalaremos apache*** (comprobaremos que esta bien instalado poniendo nuestra direcion ip en el navegador)
* sudo apt-get install apache2

2.***Instalaremos mysql y sus paquetes para una buena configuracion***
* sudo apt-get install mysql-server libapache2-mod-auth-mysql php5-mysql

3.***instalar php***
* sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt

**Crear directorio para conprobar que funciona php**
* sudo nano index.php /var/www/html

**instalar putty en nuetro ordenador**
* que lo descargaremos del siguiente ennlace [donwloadPutyy](http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)

**instalar filezila en nuestro ordenador**
* que los descargaremos del siguiente enlace [downloadfilezila](https://filezilla-project.org/download.php?type=client)

***instalar servicio ftp en ubunntu server***
* sudo apt-get install vsftpd
* sudo cp /etc/vsftpd.conf /etc/vsftpd.old ( copida de serguridad del archivo de conf x si tocamos algo que lo podamos recuperar)

Editar /etc/vsftpd.conf y cambiar las siguientes lineas:

* sudo nano vsftpd.conf ( dentro de /etc )








**Instalar phpMyAdmin**

***Instalaremos phpMyAdmin en ubuntu server***
* sudo apt-get install phpMyAdmin

Descargar la ultima version de [phpMyAdmin](http://www.phpmyadmin.net/home_page/index.php)

Crearemos una carpeta desde filezila en nuestro usuario home/usuario/phpmyadmin y  y copiaremos desde filezila la carpeta que anteriormente nos hemos descargado en nuestro escritorio de phpmyadmin

Ahora copiremos desde ubuntu la carpeta phpMyAdmin para verlo en en navegador
* sudo cp -r phpMyAdmin/ /var/www/html 

Y en el navegador pondremos nuestra ip/phpMyadmin





