## Preparar el dominio en plesk
1. Agregar un nuevo dominio.
2. Generar un password nuevo en las configuraciones del dominio.
3. Generar el certificado con letsencrypt.
4. Activar el soporte con la extensión de git(descargar en el market de plesk).
5. Configurar el projecto en git.
6. Apuntarlo el repositorio a la carpeta especifica del dominio.

## Base de datos
1. Dirigirte a `Plesk/Domains/Novonautica/Databases` y agregar una DB y guardar su nombre.
2. Crear un usuario para esa DB que solo tenga acceso local, generar y guardar su contraseña.

## Cuenta de correo
1. Dirigirte a ´Plesk/Domains/Novonautica/Mail/Mail address´ y agregar nueva cuenta de correo admin. Copiar la contraseña y el password.

## Configuracion del sistema en el servidor
1. Acceder a la consola de Linux(SSH) al sistema como root.
2. Cambiarse al usuario de "novonautica" que se habia creado en el punto 2, paso 1, utilizando `su - novonautiva`.
3. Cambiar de directorio a la carpeta novonautica ´cd novonautiva´. Este es un ejemplo de donde esta alojado los dominios: https://docs.plesk.com/en-US/onyx/administrator-guide/web-hosting/website-directory-structure.68695/
4. Verificar que este instalado composer en el sistema con `composer --version`.
5. Realizar la exportación de la variable de entorno con `export SYMFONY_ENV=prod`.
6. Realizar la instalación de las dependencias del sistema para producción usando `composer install --no-dev --optimize-autoloader`.
7. Durante el proceso de instalación se solicitan los siguientes parámetros:
*     database_host: _localhost_
*     database_port: _3306_
*     database_name: _el nombre que elegiste para la DB_
*     database_user: _el nombre del usuario que elegiste para la db_
*     database_password: _el password del usuario_
*     mailer_transport: _smtp_
*     mailer_host: _novonautica.com_
*     mailer_user: _admin@novonautica.com (el usuario de correo que se creo en el punto 5)_
*     mailer_password: _password elegido para la cuenta de correo_
*     Secret: _Cadena de texto al azar, esta la usa el sistema como una llave para encintar las sesiones._
8. Cambiar de directorio a la carpeta raiz del projecto y verificar si existe el archivo .bash_profile, si no existe generarlo con “touch .bash_profile” y dentro del archivo escribir lo siguiente export SYMFONY_ENV=prod“ para que el sistema se quede en modo producción.
