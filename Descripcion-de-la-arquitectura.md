# Descripcion

Aplicacion programada en Java mediante la herramienta Android Studio. Basicamente contiene:

(completar!)

# Modelo

![](http://fotos.subefotos.com/810ed292ec2db9b1b598a6277bf4e621o.png)

# Request
Request: 
Para realizar Request al Servidor, las Activities utilizan una clase llamada ClientToServerTask. Esta es del tipo AsyncTask y al ejecutarse lo realiza en background (en otro hilo que no es el principal). 
La función de ClientToServerTask es la enviar Request a partir de una Url, Uri, tipo de Request (POST, GET) y datos en forma de string, mediante el método doInBackground, y luego devolver la respuesta del Servidor mediante el método onPostExecute.
Para realizar en envío, se utiliza una instancia de la clase RequestSender.
En la aplicación, las Activities envían los Request con archivos Json como dato, pero con su valor String para que pueda ser enviado por la clase descripta.
