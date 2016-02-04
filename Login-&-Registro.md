# Introducción
<p align=justify>Dado que por las características del proyecto, se planteo la necesidad de llevar un control de los usuarios. Es por esto que se decidió utilizar <a href="http://parse.com/" target="_blank">Parse</a> como servicio de backend para tener el registro de los Usuarios. Y es por esto ultimo que se desarrollaron dos actidades, las cuales consistían por un lado que un nuevo usuario se pudiese registrar dentro de la misma aplicación, y por otro lado los usuarios ya registrados pudiesen iniciar sesión en la aplicación.Dicho lo anterior, es interesante destacar los conceptos:
</p>
* Actividad Registro (Sign Up)
* Actividad Inicio de sesión (Login)

# Actividades
## Inicio de sesión (Login)

![Login](https://farm2.staticflickr.com/1527/24122389273_b3a2eb4f05.jpg)
![Iniciando sesión](https://farm2.staticflickr.com/1460/24184651273_6124671ee6.jpg)

<p align=justify>La activity de Login es con lo que se encuentra en usuario después de que se cargue el <a href="https://github.com/Bufigol/YeepApp/wiki/Miscel%C3%A1neo#splash-screen" target="_blank">Splash Screen</a>. En esta actividad es donde el usuario ingresa sus datos de inicio de sesión, para que luego pulse el botón para el inicio de sesión. Una vez que el usuario solicita iniciar sesión, se comprueba en primer lugar que ha ingresado datos, para luego se compruebe online si los datos son correctos, y si los datos son correctos, se realiza un intent a la actividad principal.</p>
<hr>
<p align=justify>Dado que se tiene intención de avisarle al usuario de cualquier incidencia, se desarrollo el siguiente método para darle la funcionalidad al botón correspondiente de inicio de sesión. Se comprueba en primer lugar se haya ingresado algo en el campo de nombre de usuario para posteriormente comprobar que el campo de la contraseña tampoco este vacío. En el caso de que alguno de los campos este vacío, salta un mensaje de alerta temporal (toast) informando de esto al usuario. Una vez pasada las comprobaciones se pasa a comprobar los datos en el backend. Dado que esta comprobación puede tardar dependiendo de la conexión a internet que tenga el usuario en el momento de inicio de sesión, se activa un spinner para informar al usuario que se esta realizando el inicio de sesión(como se puede ver en la imagen superior izquierda).</p>

    public void makeLogin(View view) {
        if (getUsernameString().isEmpty()) {
            if(getSupportActionBar() != null){
                getSupportActionBar().hide();
            }
            hideProgressBar();
            Toast toast = Toast.makeText(getApplicationContext(), "Debe introducir un nombre de usuario", Toast.LENGTH_SHORT);
            toast.show();
            //dialog.hide();
        }   // Toast No passLogin
        if (getPasswordString().isEmpty()) {
            if(getSupportActionBar() != null){
                getSupportActionBar().hide();
            }
            hideProgressBar();
            Toast toast = Toast.makeText(getApplicationContext(), "Debe introducir su contraseña", Toast.LENGTH_SHORT);
            toast.show();
            //dialog.hide();
        } else {
            if(getSupportActionBar() != null){
                getSupportActionBar().show();
            }
            showProgressBar();
            parseLogin();
        }

    }
******
<p align=justify>Una vez que se ha comprobado que se ha ingresado algo en los campos de nombre de usuario y contraseña, se pasa a realizar el inicio de sesión en <a href="http://parse.com/" target="_blank">Parse</a> con el siguiente método. Es destacable que en el caso de que se haya realizado correctamente el inicio de sesión,se limpien las "tareas" de la aplicación, es decir, que en el caso de que el usuario presione la tecla "atrás" del móvil,la aplicación pasa a segundo plano. Por otro lado, en el caso de que no se pueda iniciar sesión, se le informa de esto al usuario.</p>

    private void parseLogin() {
        ParseUser.logInInBackground(getUsernameString(), getPasswordString(),
                new LogInCallback() {
                    public void done(ParseUser user, ParseException e) {
                        if (user != null) {
                            // If user exist and authenticated, send user to Welcome.class
                            Intent intent = new Intent(
                                    LoginActivity.this,
                                    MainActivity.class);
                            intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                            intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);
                            startActivity(intent);
                            Toast.makeText(getApplicationContext(),
                                    "Successfully Logged in",
                                    Toast.LENGTH_LONG).show();
                            LoginActivity.this.finish();
                        } else {
                            Toast toast = Toast.makeText(getApplicationContext(), "Error, ingrese de nuevo sus datos", Toast.LENGTH_SHORT);
                            toast.show();
                        }
                    }
                });
    }

*****
## Actividad Registro (Sign Up)

![Registro](https://farm2.staticflickr.com/1518/24723046686_da5f7bac03.jpg)

<p align=justify>En la esquina inferior derecha pusimos un texto que al pulsar sobre él te permite ir a la actividad para registrarse, en la cual tenemos 3 campos: El de usuario, que nos permitirá poner el nombre de nuestro usuario; el de contraseña, que nos permite poner la nueva contraseña que vamos a usar; y el de email, en el cual comprobará que el texto introducido tiene formato de email.</p>
<p align=justify>Además, cuenta con 2 botones: El de registrarse, el cual al accionarse comprueba que todos los campos estén correctos y con sus correspondientes formatos ; y el de cancelar, el cual nos devolverá a la pantalla de Login.</p>


