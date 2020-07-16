# Docker genera archivos con el usuario root

## Comandos artisan
Se recomienda **NO** utilizar los comandos Artisan, en el Linux de la imgen del docker, ya que los archvivos se generan con el usuario root, lo que evita que puedan ser editados en windows.

En la distro, instale PHP 5 o 7, según corresponda e ingrese el comando php artisan desde la consola de la distro.

## Ejecutar docker o docker-compose con permisos de administrador

Aunque se modifique los permisos de MyDevEnv, los nuevos archivos generados por docker, se generan con root, incluyendo los archivos de sesión, por lo que es necesario ejecutar docker-compose con sudo, en el caso de distros basadados en Ubuntu. 