Instalación del software para imprimir
======================================

Para imprimir necesitamos dos programas.

### Printrun

El primer software se va de controlar la impresora desde la PC. Este es el pronterface que se encarga de comunicar la computadora con la impresora. En el siguiente link hay instrucciones detalladas de instalacion http://reprap.org/wiki/Printrun.

Pero acá hacemos un resumen para simplificar las cosas en Ubuntu

**Software requerido por el printrun**

Python
 pySerial
 wxPython
 Tkinter

Instalamos estos requisitos con el siguiente comando:
sudo apt-get install python python-serial python-wxgtk2.8 python-tk git-core

Luego instalamos el Printrun:

-   Descargamos el Printrun en esta página https://github.com/kliment/Printrun presionando el boton "Download ZIP"
-   Descomprimimos este archivo en un directorio que nos venga cómodo.
-   Y ejecutamos el archivo pronterface.py
    Es posible ejecutarlo haciendo doble clic en el archivo desde el navegador de archivos o en caso de que falle, es posible ejecutarlo desde la terminal con el comando: ./pronterface.py

El printrun permite la comunicación con la impresora, mediante la transferencia de código GCODE. Se puede enviarle comandos sueltos o cargarle el archivo con el GCODE exportado por el Slic3r. Tiene una interfaz gráfica bastante intuitiva.

### **Posible BUG en la comunicacion con la impresora a 250000kbps**

Si configuramos todo para que la comunicacion con la impresora funcione a 250000kbps, es posible que no se pueda realizar la comunicacion. El pronterface muestra en la consola el mensaje "Connecting..." pero se queda en ese estado y no se conecta.

Acá está la solución (en la respuesta de karabas): http://forums.reprap.org/read.php?1,163707

En resumen:

    $ svn co http://svn.code.sf.net/p/pyserial/code/trunk/pyserial/ pyserial
    $ cd pyserial
    $ python setup.py install

Es posible que haya que instalar el programa subversion para ejecutar la primer línea, eso lo hacemos con el siguiente comando
sudo apt-get install subversion

(Tuve que modificar un poco la instalación con con respecto a lo de karabas)

### Slic3r

Este programa permite generar los archivos GCODE que le enviaremos a la impresora mediante el printrun o utilizando una tarjeta. Para ello nos bajaremos este programa desde estos links.

http://slic3r.org/
https://github.com/alexrj/Slic3r

Es posible que necesitemos instalar el programa cpanm y lo hacemos con el siguiente comando:
apt-get install cpanminus

Nos vamos a bajar un archivo *.tar.gz*. Lo descomprimimos en el directorio donde queremos dejar la aplicación.

    $ git clone git://github.com/alexrj/Slic3r
    $ cd Slic3r
    $ sudo perl Build.PL
    $ sudo perl Build.PL --gui
