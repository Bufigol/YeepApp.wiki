# Inbox and Friends.

La parte central de la aplicación, la cual está dividida en 2 partes:

El fragment de Inbox:

![Inbox fragment](https://farm2.staticflickr.com/1632/24172181334_79ca37001b.jpg)
![amigos](https://farm2.staticflickr.com/1696/24681750732_6f2dffa5c3.jpg)

En este fragment se cargarán mediante un ListView todas las fotos y vídeos que recibiremos de aquellos usuarios que nosotros tengamos como marcados.

En el siguiente fragment, tendremos un GridView donde aparecerán todos los usuarios que tengamos marcados y sus avatares de Gravatar (En caso de que el correo que el que se registraron no tiene imagen asociada a Gravatar, se cargará una por defecto.), de tal manera que podremos visualizar al usuario de manera más rápida.

![check frienda](https://farm2.staticflickr.com/1539/24774093726_2382a3a4ce.jpg)

Además, tendremos en la esquina superior derecha un menú desplegable en el que tendremos 3 opciones, las cuales serán: Para salir de la aplicación, de tal manera que el usuario y la contraseña se borrarán de la memoria y será imposible volver a entrar sin éstas.; Para ver la configuración de la aplicación,la cual no está disponible aún ; Y la funcionalidad de editar usuarios, que nos llevará a otra actividad donde podremos seleccionar y deseleccionar los usuarios que se mostrarán en nuestro fragment y de los cuales podremos recibir contenido.

De manera adicional, tendremos un botón a la izquierda del menú desplegable que tiene el símbolo de una cámara de fotos, el cual permitiría usar la cámara para poder generar imágenes y vídeo y subirlo a la aplicación. Esta funcionalidad todavía no está disponible.


 