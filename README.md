# Como Instalar JavaCC versión 7.

PASOS PARA PODER INSTALAR JAVACC
1. Para poder instalar JavaCC, debemos en primera instancia, tener instalado el JDK de Oracle.
2. Una vez instalado, hay que configurar la variable de entorno del sistema `PATH` de la carpeta donde se encuentre JDK.
3. Como tercer paso, ir a la página de JavaCC (https://javacc.github.io/javacc/downloads.html) y descargar el archivo Source (preferentemente el .zip) y el archivo Binaries de la última edición.
4. Una vez descargados los archivos, en el explorador de archivos, hay que extraer el archivo .zip (en este caso es `javacc-javacc-7.0.13.zip`).
5. Dentro de la carpeta descomprimida, se debe crear una carpeta llamada `target`.
6. El archivo .jar (en este caso es `javacc-7.0.13.jar`) se debe renombrar a `javacc.jar`, copiarlo y pegarlo en la carpeta target que se debe encontrar dentro de javacc-javacc-7.0.13.zip.
7. Una vez realizado todo lo anterior, se debe abrir la carpete scripts, copiar la ruta de la carpeta y configurar una nueva variable de entorno del sistema en PATH y guardar.

SI REALIZASTE POR COMPLETO LOS PASOS ANTERIORES, AHORA QUEDA COMPROBAR QUE ESTÉ TODO BIEN INSTALADO

Para ello, usaremos CMD (Simbolo de sistema), para ello, aprieta al mismo tiempo las tecla Win + R y escribe cmd.
Una vez dentro de la interfaz de comandos, escribe las siguientes instrucciones:

`java -version`  para verificar si se encuentra instalado el JDK y que versión es.

`javacc` para verificar si se configuró con éxito JavaCC.

Si se muestra con exito, FELICIDADES, realizaste bien toda la configuración, de lo contrario VUELVE A VERIFICAR SI SEGUISTE LOS PASOS AL PIE DE LA LETRA.
