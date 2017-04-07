# **Como Instalar Java en Windows**

1. Lo primero que debemos hacer para instalar java es desactivar los cortafuegos o firewall que son los que previenen los accesos desautorizados en el equipo, ya que si estos no están configurados correctamente podría impedir la operación de descarga/instalación de Java en determinadas.

## Pasos a Seguir

### Descarga e instalación 

* Vaya a la página de descarga del manual.
* Haga clic en Windows en línea.
* Aparecerá el cuadro de diálogo Descarga de archivos y le pedirá que ejecute o guarde el archivo descargado 
* Para ejecutar el instalador, haga clic en Ejecutar.
* Para guardar el archivo y ejecutarlo más tarde, haga clic en Guardar. 
* Seleccione la ubicación de la carpeta y guarde el archivo en el sistema local. 
* Sugerencia: guarde el archivo en una ubicación conocida de su equipo; por ejemplo, en el escritorio.
* Haga doble clic en el archivo guardado para iniciar el proceso de instalación.
* Se iniciará el proceso de instalación. Haga clic en el botón Instalar para aceptar los términos de la licencia y continuar con la instalación.
* Es posible que el instalador le ofrezca la opción de instalar estos programas como parte de la instalación de Java. Una vez seleccionados los programas que desee, haga clic en el botón Siguiente para proseguir con el proceso de instalación.
* Se abrirán varios cuadros de diálogo con información para completar las últimas etapas del proceso de instalación; haga clic en Cerrar en el último cuadro de diálogo. Con esta acción se completará el proceso de instalación de Java. 

# **Como Instalar Java en Ubuntu**

 1. La opción más fácil para la instalación de Java es utilizando la versión empaquetada con Ubuntu. En concreto, esto instalará OpenJDK 8, la última versión recomendada.

En primer lugar, actualizaremos el índice de paquetes.

* sudo apt-get update

 2. A continuación, instalaremos Java. Específicamente, este comando instalará el entorno de ejecución de Java (JRE).

* sudo apt-get install default-jre
 
 3.Hay otra instalación por defecto de Java llamada JDK (Java Development Kit). El JDK por lo general sólo se necesita si va a compilar programas Java o si el software que va a utilizar Java lo requiere específicamente.

El JDK contiene el JRE, así que no hay inconvenientes si se instala el JDK en lugar de la JRE, excepto por el tamaño del archivo.

Puede instalar el JDK con el siguiente comando:

* sudo apt-get install default-jdk

## Instalación del JDK de Oracle

 1. Si desea instalar el JDK de Oracle, que es la versión oficial distribuida por Oracle, tendrá que seguir unos pasos más. Si necesita Java 6 o 7, que no están disponibles en los repositorios por defecto de Ubuntu 16.04 (no recomendado), este método de instalación también está disponible.

En primer lugar, agregue PPA de Oracle, a continuación, luego actualice el repositorio de paquetes.

* sudo add-apt-repository ppa:webupd8team/java
* sudo apt-get update
Luego, dependiendo de la versión que desee instalar, ejecutaremos el que queramos instalar.
 