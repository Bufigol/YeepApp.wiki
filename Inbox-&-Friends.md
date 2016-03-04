# Introducción
<p align = "justify"> Sin duda alguna la parte central de la aplicación,ya que es donde el usuario va a interactuar de manera mas seguida. Por un lado tenemos la sección de Inbox (o Bandeja de entrada) que es la sección donde se le mostrara al usuario todos los mensajes nuevos que haya recibido. Y por otro lado se encuentra las relaciones que mantiene el usuario con otros en la aplicación. Por su parte las relaciones entre los usuarios se pueden distinguir dos partes fundamentales, los amigos existentes y la búsqueda de nuevos amigos.</p>
# Características
Las principales características a tratar son:
* Inbox (o Bandeja de entrada)
* Búsqueda de amigos
* "Mis Amigos"

## Inbox
![Inbox fragment](https://farm2.staticflickr.com/1632/24172181334_79ca37001b.jpg)
<p align = "justify">La visualización de la bandeja de entrada se realiza mediante un fragment. En este fragment se cargarán mediante un ListView todas las fotos y vídeos que recibiremos de aquellos usuarios que nosotros tengamos como marcados.</p>

## "Mis Amigos"
![Friends](https://farm2.staticflickr.com/1694/24651966713_ec11609020.jpg)
<p align = "justify">La visualización de los amigos, al igual que la bandeja de entrada, se visualiza mediante un fragmento. Para la visualización del fragment se tiene un GridView donde aparecerán todos los usuarios que tengamos marcados como amigo. Dichas relaciones de amistad se encuentran almacenadas en <a href ="http://parse.com/" target="_blank">Parse</a>, por lo cual es necesario realizar una consulta para obtener las amistades. Una vez obtenidas las amistades del usuario, se le mostraran en conjunto a sus avatares obtenidos desde <a href="https://es.gravatar.com/" target="_blank">Gravatar</a>. Dado el caso de que algún usuario no este registrado en dicha web (o en su defecto se haya registrado en la aplicación con uno diferente) se le asignara una imagen predefinida. Esto permitirá que se pueda visualizar a los diferentes usuarios de manera más rápida.</p>

## Búsqueda de amigos
![check friends](https://farm2.staticflickr.com/1539/24774093726_2382a3a4ce.jpg)

<p align = "justify">
Dentro del menú desplegable se encuentra la opción "Edit Friends". Dicha opción realiza un cambio de actividad donde podremos seleccionar y/o eliminar a otros usuarios como amigos. Los usuarios que finalmente sean seleccionados como amigos quedara registrados dentro de una relación en <a href ="http://parse.com/" target="_blank">Parse</a>. Tanto para la búsqueda de usuarios existentes,la incorporación de nuevos amigos o la eliminación de los amgios, es necesario realizar el envío de los datos a Parse.
</p>

//INSERTAR FOTO DE NUEVO GRIDVIEW.

<p align = "justify">
El botón de acceso a las funciones multimedia fue retirado para en su lugar, poner uno flotante sobre el fragmento de friendsfragment, en el cual si presionamos aparecerá un menú con 4 opciones:
-Take picture.
-Take video.
-Choice picture.
-Choice video.
</p>

//INSERTAR FOTO DEL MENÚ DE MULTIMEDIA.

<p align ="justify">
Desde las cuales, podremos seleccionar un archivo multimedia desde la galería O abriendo la cámara para poder generarlo en el momento.
</p>

![Enviar Mensaje](https://farm2.staticflickr.com/1587/24982918970_8849526ffd.jpg)

<p align="justify">
Después, ésto nos llevará a una actividad donde se nos mostrarán todos los amigos que tenemos agregados, y donde seleccionaremos a quienes queremos mandarle ese archivo multimedia, la acción se realizará mediante un botón flotante seleccionado en la esquina inferior derecha.
</p>

![Enviar Mensaje](https://farm2.staticflickr.com/1694/24651966713_ec11609020.jpg)

<p align="justify">
Después de ser mandado, el usuario podrá realizar un movimiento de swipe refresh para actualizar la bandeja de entrada, donde el listview se llenará de los mensajes, indicando la persona que lo ha enviado y si es imagen o vídeo.
</p>
