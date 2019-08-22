## Preparar el dominio en plesk
1. Agregar un nuevo dominio.
2. Generar una contraseña en las configuraciones del dominio.
3. Generar el certificado con letsencrypt.
4. Activar la extensión de git(descargar en el market de plesk).
5. Configurar el projecto en la extensión de git.
6. Apuntarlo el repositorio a la carpeta especifica del dominio.

## Configurar el dominio para el sistema
1. En `Plesk > Domains > Novonautiva > Web Hosting Access`,  aregar un usuario de sistema y permitirle el accesos `SSH` usando `/bin/bash`.
2. En `Plesk > Domains > Novonautiva > Hosting Settings`, cambiar `Document Root` de `/httpdocs` a la carpeta pública del sistema `/novonautica/web`.
3. Agregar la redirección permanente a HTTPS sólo en caso de que ya haya sido tranferido el dominio.

## Base de datos
1. Dirigirte a `Plesk > Domains > Novonautica > Databases`, agregar una DB y guardar su nombre.
2. Crear un usuario para esa DB que solo tenga acceso local, generarlo y guardar su contraseña.

## Cuenta de correo
1. Dirigirte a ´Plesk > Domains > Novonautica > Mail > Mail address´, agregar nueva cuenta de correo admin y copiar la contraseña.

## Configuración del sistema en el servidor
1. Acceder a la consola de Linux(SSH) al sistema como root.
2. Cambiarse al usuario de "novonautica" que se había creado en el punto 2, paso 1, utilizando `su - novonautica`.
3. Cambiar de directorio a la carpeta de novonautica(del dominio). Este es un ejemplo de donde esta alojado los dominios: https://docs.plesk.com/en-US/onyx/administrator-guide/web-hosting/website-directory-structure.68695/
4. Verificar que este instalado composer en el sistema con `composer --version`.
5. Realizar la exportación de la variable de entorno con `export SYMFONY_ENV=prod`.
6. Realizar la instalación de las dependencias del sistema para producción usando `composer install --no-dev --optimize-autoloader`.
7. Durante el proceso de instalación se solicitan los siguientes parámetros:
*     database_host: localhost
*     database_port: 3306
*     database_name: nombre que elegiste para la DB
*     database_user: nombre del usuario que elegiste para la DB
*     database_password: el password del usuario
*     mailer_transport: smtp
*     mailer_host: novonautica.com
*     mailer_port: 25
*     mailer_user: admin@novonautica.com (el usuario de correo que se creo en el punto 5)
*     mailer_password: password elegido para la cuenta de correo
*     Secret: Cadena de texto al azar, esta la usa el sistema como una llave para encintar las sesiones.
8. Una vez concluido la instalación, cambiar de directorio a la carpeta raíz del proyecto y verificar si existe el archivo `.bash_profile`, si no existe generarlo con `touch .bash_profile` y dentro del archivo escribir lo siguiente `export SYMFONY_ENV=prod` para que el sistema se quede en modo producción.


## Pistas
1. Si hay algún problema con el caché, la manera de solucionarlo es borrando las dependencias:
   * Iniciar sesión como root(ó cambiarte de usuario con `su - root`) y dirigirte a la raíz del proyecto, ejecutar `rm -rf vendor` y `rm -rf var/cache/*`.
   * Cambiar al usuario de `novonautica` y ejecutar `export SYMFONY_ENV=prod`, una vez hecho instalar las dependencias de 
     nuevo con `composer install --no-dev --optimize-autoloader`.
2. En caso de querer enlistar el directorio actual en la consola, ejecutar `ls -plutona`.

## Fix para PDF Visualizer

En caso que falle la visualización de los PDF's (arroje error 500) un error puede ser la librería que los pinta. se llama wkhtmltopdf. Hay que asegurarse que está instalado en el servidor, usando los siguientes comandos:

https://github.com/JazzCore/python-pdfkit/wiki/Using-wkhtmltopdf-without-X-server
```
apt-get install wkhtmltopdf
apt-get install xvfb
printf '#!/bin/bash\nxvfb-run -a --server-args="-screen 0, 1024x768x24" /usr/bin/wkhtmltopdf -q $*' > /usr/bin/wkhtmltopdf.sh
chmod a+x /usr/bin/wkhtmltopdf.sh
ln -s /usr/bin/wkhtmltopdf.sh /usr/local/bin/wkhtmltopdf
wkhtmltopdf http://www.google.com output.pdf
```

## Fix de error SQL[HY000] Access denied for "root@localhost"

> php bin/console cache:clear
> php bin/console cache:warmup
> php bin/console doctrine:cache:clear-metadata
> php bin/console doctrine:cache:clear-query
> php bin/console doctrine:cache:clear-result
