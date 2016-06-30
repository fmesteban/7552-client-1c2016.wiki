Previamente a instalar Android Studio se debe tener instalado una version de JDK 1.8 como minimo, para verificar version ejecutar:

-> javac -version

Para la instalacion de Android Studio debemos descargar el siguiente zip de la pagina oficial:

-> http://developer.android.com/intl/es/sdk/index.html

Luego de descargarlo seguir los siguientes pasos:

Para instalar Studio Android en Linux, haga lo siguiente:

1. Desempaquetar el .zip archivo descargado a un lugar adecuado para sus aplicaciones, como por ejemplo dentro de / usr / local / del perfil de usuario, o / opt / para los usuarios comunes.

2. Para lanzar Android Studio, abra un terminal, vaya a la androide-studio / bin / directorio y ejecutar studio.sh .
Consejo: Añadir android-studio / bin / a su RUTA variable de entorno para que pueda empezar Android Studio desde cualquier directorio.

3. Seleccione si desea importar los ajustes anteriores Android estudio o no y haga clic en OK .

4. El asistente de configuración de Android Studio le guía a pesar de que el resto de la instalación, que incluye la descarga de los componentes del SDK de Android que se requieren para el desarrollo.

Si se desea importar este proyecto a Android Studio, una vez instalado se debe ir a File -> New -> Project from Version Control -> GitHub y luego pegar el link del proyecto sobre el campo Git Repository URL y presionar el Botón "Clone".

En caso que esto no funcione, descargar el proyecto desde GitHub y mover la carpeta match-client a la carpeta donde se encuentran los proyectos de Android Studio. Luego, simplemente se debe ir a File -> Open y selecciona el proyecto "match-client".