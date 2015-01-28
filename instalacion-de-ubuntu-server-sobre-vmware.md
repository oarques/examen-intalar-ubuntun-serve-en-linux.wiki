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

![](http://grabilla.com/0511c-9ffa823e-7492-4156-ad61-a8bd7f0d2146.png)



**Instalar phpMyAdmin**

***Instalaremos phpMyAdmin en ubuntu server***
* sudo apt-get install phpMyAdmin

Descargar la ultima version de [phpMyAdmin](http://www.phpmyadmin.net/home_page/index.php)

Crearemos una carpeta desde filezila en nuestro usuario home/usuario/phpmyadmin y  y copiaremos desde filezila la carpeta que anteriormente nos hemos descargado en nuestro escritorio de phpmyadmin

Ahora copiremos desde ubuntu la carpeta phpMyAdmin para verlo en en navegador
* sudo cp -r phpMyAdmin/ /var/www/html 

Y en el navegador pondremos nuestra ip/phpMyadmin

![](http://grabilla.com/0511c-ac425a09-5e55-40ea-8c01-6466e35b49a2.png)

![](http://grabilla.com/0511c-e989bc99-6117-4803-90a5-7f538393d11f.png)


**Instalar wordpress**

Descargaremos la ultima version de [Wordpress](http://es.wordpress.org/)

![](http://grabilla.com/0511c-6084aa37-e811-4d36-a4e7-9516d54672e1.png)

![](http://grabilla.com/0511c-8e540b14-1c4a-411c-aae3-20ac311911c4.png)

* sudo cp -r wordpress1/ /var/www/html

una vez copiado el directorio iremos al navegador y colocaremos nuestra ip/wordpress1

pondremos el usuario y contraseña y nos saldrá la siguiente pantalla:

![](http://grabilla.com/0511c-8d8476e7-0b62-450b-af3e-f7703eaf298b.png)

Crearemos el archivo wp-config.php copiaremos el el texto marcado, en la carpeta de wordpress1.

* sudo nano wp-config.php en /var/www/html/wordpress1

Lo que nos indica la anterior pantalla que hay un problema de permisos que lo solucionaremos dando permisos totales que los solucionaremos con el siguiente comando ( nos es recomendable hacer esto ya que se esta abriendo la puerta a todos los usuarios)

* sudo chmod 777 -R /var/www/html/wordpress1

luego pondremos el usuario y contraseña y Bingoooo ya tenemos el wordpress instalado.




