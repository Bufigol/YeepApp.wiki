# Introducción
<p align=justify>Hay varias características de la aplicación que son dignas de mención. Dichas características requieren el desarrollo de código especifico para su correcto funcionamiento. A continuación se detallara el proceso de desarrollo de cada una de las características, con fragmentos de código digno de mención.
</p>  

# Características
Listado de caracteristicas:
* [Splash Screen](https://github.com/Bufigol/YeepApp/wiki/Miscel%C3%A1neo#splash-screen)
* [Visita al repositorio](https://github.com/Bufigol/YeepApp/wiki/Miscel%C3%A1neo#visita-al-repositorio)

## Splash Screen
![Splash Scren](https://farm2.staticflickr.com/1699/24749194565_d71230fb23.jpg)

<p align=justify>Para lograr mostrar el layout correspondiente al Splash Screen, se desarrollo el método openApp que se incorpora como la ultima sentencia del método onCreate. El método realiza un intent a la actividad LoginActivity luego de 2000 segundos despues de que se cargue el layout. De esta manera se muesta el layout del Splash Screen (correspondiente a la imagen superior), para que luego de 2 segundos de enseñarla se pase al Login en el caso de que no se halla iniciado sesión previamente.En el caso de que si se halla iniciado sesión se envía al usuario al Main Activity.</p>

*****
    private void openApp() {
        Handler handler = new Handler();
        if(ParseUser.getCurrentUser() == null){

            handler.postDelayed(new Runnable() {
                @Override
                public void run() {
                    Intent intent = new Intent(Splash_Screen
                            .this, LoginActivity.class);
                    startActivity(intent);
                    finish();
                }
            }, 2000);
        }else{
            handler.postDelayed(new Runnable() {
                @Override
                public void run() {
                    Intent intent = new Intent(Splash_Screen
                            .this, MainActivity.class);
                    startActivity(intent);
                    finish();
                }
            }, 2000);
        }
    }

## Visita al repositorio
![Vista dentro de la aplicación](https://farm2.staticflickr.com/1629/24500065520_3a7a1a1085_m.jpg)

<p align=justify>Dado que el código de la aplicación es visible para cualquier usuario, se da la opción de visitar el repositorio dentro de la misma.Para ello, se agrego al menú la opción "Ir al repositorio". En el caso de que el usuario seleccione esta opción, se realizara un intent a una actividad llamada WebviewActivity. Esta actividad tiene asociado un solo elemento, en este caso es un WebView,  que ocupa toda la actividad. Una vez que se tiene el elemento WebView en el layout, es necesario configurarlo para asignarle la url que se quiere mostrar(en este caso la del repositorio). Para realizar la configuración, se desarrollo un método que se incorpora al método onCreate.</p>  
******
Con este código se le da la funcionalidad a la opción del menú "Ir al repositorio"

    if(id == R.id.action_repositorio){
            Intent intent = new Intent(MainActivity.this,WebviewActivity.class);
            startActivity(intent);
            return true;
        }
*******
Para la configuración del layout con la url del repositorio se utilizo el siguiente método.

    private void configView() {
        webView = (WebView) findViewById(R.id.webview);
        webView.setWebChromeClient(new WebChromeClient());
        webView.setWebViewClient(new WebViewClient());
        webView.loadUrl("https://github.com/Bufigol/YeepApp");
    }
*****
Al fin y al cabo, el layout en si es muy sensillo, como se ve a continuación.

    <?xml version="1.0" encoding="utf-8"?>
      <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:orientation="vertical" android:layout_width="match_parent"
        android:layout_height="match_parent">
     <WebView
         android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:id="@+id/webview"/>
     </LinearLayout>
*****
En la siguiente imagen se puede ver el resultado de la visita al repositorio dentro de la propia aplicación.

![Vista dentro de la aplicación](https://farm2.staticflickr.com/1474/24168698063_f26f10a699.jpg)
