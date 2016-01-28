Partes pre-impresas
===================

Para armar la estructura de la impresora se necesita un conjunto de piezas pre-impresas llamadas PROTEINS. Para ello es necesario conseguir otra impresora que se encuentre funcionando, obtener los archivos STL de las piezas a imprimir e imprimirlas.
En el archivo adjunto al final de la página se encuentra el código fuente para generar las piezas de nuestra impresora. Tambien se puede obtener una versión más actualizada en el GIT descargando donde dice "Download ZIP" en la siguiente página: https://github.com/josefprusa/Prusa3

Los pasos ahora son los siguientes:
1) Descomprimirlo
2) Entrar en el directorio Prusa3-master/box\_frame
3) Hacer una copia y cambiarle el nombre al archivo configuration.scad.dist por configuration.scad (sacarle el .dist)
4) Editar el archivo para adecuar a los parametros de nuestra impresora
5) Grabar el archivo
6) Ejecutar el script **update-samples.sh** (esto tarda mucho)
 Los archivos para imprimir se generan en la carpeta Prusa3-master/box\_frame/output
7) Imprimir estos arhivos
