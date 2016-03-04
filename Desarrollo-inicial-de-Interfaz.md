# [Por desarrollar]

 <p align="center">
 ![](http://blog.uptodown.com/wp-content/uploads/android-design.png)
</p>


<div align="center">
    <a href="https://github.com/Bufigol/YeepApp/wiki">Volver a Home</a>
</div>

# Fases de desarrollo de la interfaz:

###  Primera fase
------ ---------- ------- ---------

* Nombre de App: -_WICK-_
* Nuevas imágenes, backgrounds, iconos.
* Editados layouts Login y SinUp.
* Establecida paleta de colores. http://www.materialpalette.com/red/deep-orange)
* Editado archivo @colors.
* Editado archivo @dimen.
* Nueva disposición de los componentes.


***


###  Segunda fase
------ ---------- ------- ---------

* Nuevos background y background_fill con efectos Blur.
* Editado Style/ThemeApp.
* Añadidos archivos XML en drawables para la configuracion de los ImageButton state y TextEdit.
* Añadido archivo XML en drawables para el button_divider.
* 40 nuevas images como fondos de botones y EditText y sus estados.
* Editado archivo @Colors/.
* Creado boton de CANCEL y su metodo en SignUp.
* Nueva Sección Logout en el Menu Item de Main



***


###  Tercera fase
------ ---------- ------- ---------

* ProgressBar + Personalización del ActionBar Tabs :
Implementado ProgressBar sobre ActionBar en pantalla Login :
ActionBar sólo es mostrado cuando los campos de usuario y contraseña son ingresados y se inicia el login.
ProgressBar es mostrado sobre el ActionBar mientras se realiza la acción. Una vez terminada la acción se oculta de nuevo el ActionBar.

* Personalizado el ActionBar Tabs: 
ActionBar Tabs pasa a tener dos pestañas, INBOX / FRIENDS. 
Sustituido el texto de las pestañas por dos iconos (archive & people).

* Creados los Layout de Friend_Layout_Fragment y de Inbox_Layout_Fragment.

* Nuevo layout  EditFriendsActivity.
* EditFriendsActivity  cuenta con ListView para mostrar todos los amigos y un ProgressBar indicando la ejecución de la consulta en curso.

* Creamos un botón en el actionbar para poder llevar en un futuro a un menú que nos muestre las opciones disponibles en multimedia.

* Creada la actividad en la que se mostrarán los usuarios registrados que checks múltiples, podemos seleccionar y de-seleccionar amigos, guardando esta selección.

* Creado el GridView en el que se mostrarán nuestra lista de amigos seleccionados. De momento solo muestra una imagen default.

* GridView muestra imágenes default desde Gravatar.

* Actualización del Splash Screen y Login.

* Inserción de WebView para ver la web de repositorio, a la cual podremos acceder .

* Inserción de botón en el actionbar

* Creada la actividad en la que se mostrarán los amigos con que checks múltiples, podemos seleccionar y de-seleccionar amigos, guardando esta selección para mandarles el multimedia.

* Inserción del botón para enviar el archivo multimedia a los amigos seleccionados.

* Creación del layout que llevará el listview donde se mostrarán los mensajes que tenga cada usuario.

* Inserción de un botón flotante en el fragmento de friends fragment, desde el cual podremos elegir si mandar o capturar el archivo multimedia. El botón en el actionbar se quita.

* Modificado el GridView del friendsfragment para mejorar el diseño de éste, añadiendo imágenes centradas, márgenes y un scrollbar en el caso de que haya un número significativo de amigos.

* Modificado el diseño del background de la pantalla de Login y la de SignUp.










## Pantalla Principal
## Personalizaciones
## Estilos y Temas



***
<div align="center">
    <table>
      <tr> 
        <td><strong><a href="https://github.com/Bufigol/YeepApp/wiki">Volver a Home</a></strong></td>
      </tr>
    </table>
</div>
***