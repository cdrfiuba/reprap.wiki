Con marco de madera
===================

Para la fabricación de la impresora se necesitan piezas de plástico prefabricadas con otra impresora 3d, piezas de madera que se consiguen fácilmente, piezas que se consiguen en ferreterías (varillas y tornillería), motores, correas dentadas, una superficie con calefacción donde se apoya la pieza a imprimir, un extrusor, algo de circuitería electrónica, y fuente de alimentación.

Modelo elegido: Prusa Mendel i3 con marco de madera

Links útiles:

http://www.reprap.org/wiki/Clone\_wars:\_Prusa\_iteraci%C3%B3n\_3
http://www.reprap.org/wiki/Prusa\_i3\_Build\_Manual

En el siguiente link está la lista de materiales:
\[\[Materiales necesarios\]\]

Para darse un idea de los tiempos que demoró la fabricación de la impresora del club:
La fabricación comenzó el viernes 7 de junio del 2013, y la primera pieza se imprimió el 19 de julio. Juntándonos los viernes, y con un viernes salteado por ser feriado.

Ver en el archivo \[\[https://labi.fi.uba.ar/chiliproject/attachments/1151/Prusai3boxframeconstruction.pdf\]\] mas detalles sobre la construcción. Talvez no todas las piezas coinciden con el modelo armado en el club, pero está bastante detallado y tiene muchas fotos.

Marco de madera
---------------

Lo primero que se hace es ensamblar el marco de madera.

\[\[Construcción del marco de madera\]\]

Cortes de Varillas:
-------------------

\*Varillas Roscadas M8
Se necesitan 4 de 18cm y 2 de 49,2cm para el eje Y. No importa si sobrepasan un poco las medidas.
\*Varillas roscadas M5
Se necesitan 2 de 39cm para el eje Z. No importa si sobrepasan las medidas.

\*Varillas lisas M8
Se necesitan 2 de 49,5cm para el eje X, 2 de 47cm para el eje Y y 2 de 42cm para el eje Z. El extrusor necesita 1 de 8mm. Luego de cortar es conveniente redondearle un poco los bordes para no romper los rulemanes en el momento de ensamblar.
Por experiencia, si los rulemanes pierden algunas bolitas siguen funcionando. Pero si se puede evitar mejor.

Rueditas de plástico
--------------------

Para sostener las correas, es necesario ensamblar unas rueditas de plástico con un ruleman 623zz en el centro. Estas rueditas deben estar entre las piezas pre-impresas. Colocarle el ruleman al centro de la mas pequeña y luego unirla con la más grande. Puede ser necesario usar un minitorno, y posiblemente quede mejor si le ponemos poxipol (muy poquito) para pegar las dos mitades, evitando que el poxipol entre en contacto con el ruleman. Hay que hacer 2 rueditas, una para el eje X y otra para el eje Y.

Eje X
-----

Se colocaron los rodamientos en las piezas laterales y se insertó una tuerca en cada pieza lateral. Luego se cortaron las varillas lisas. Para medir la longitud de estas varillas se colocaron los carros izquierdo y derecho en las varillas del eje Z, y se cortaron las varillas del eje X de manera que entren en los carros laterales (en nuestro caso, van a presión). Luego se armó el carro del eje X, usando 3 rodamientos lineales y una pieza impresa.

Eje Z
-----

Se colocan los soportes de plástico en los bordes del marco, con mucho cuidado para que queden bien derechas. La altura de los soportes de plástico no es fija. Los soportes superiores se colocaron en el borde superior de la madera de la columna justo debajo de la madera de la tapa. Los soportes inferiores se colocaron de manera tal de dejar espacio para colocar los motores debajo de estos y un poquito más (1cm aprox).Luego de atornillar los soportes, se colocaron las varillas lisas y se atornillaron los motores.

Base del eje Y
--------------

Se construyó la base del eje Y, utilizando piezas pre-impresas.

Aunque no figura en el modelo original, usamos una tabla de 55x55 como base y atornillamos el marco a esta. Le pusimos 4 patitas de goma del lado de abajo. Se deja espacio en el perímetro para ponerle una pecera de acrílico y evitar que la toquen. Para esto, antes de atornillar el marco hay que tener en cuenta el movimiento del eje Y, el marco no va centrado en el medio de la base.

\[\[Construcción del eje Y\]\]

Extrusor (INCOMPLETO)
---------------------

El extrusor es la pieza que se encarga de fundir la materia prima, que consiste de un hilo de plástico que viene en rollo, y depositarlo sobre la pieza a formar. Es una de las partes más importantes de la impresora.
Está compuesto por dos partes, por un lado un mecanismo de tracción bastante preciso que controla el avance del plástico y un pico caliente llamado "Hotend" que lo derrite.
El mecanismo de traccion está accionado por un motor paso a paso que mueve un engranaje pequeño, luego este mueve otro más grande y este posee un eje estriado llamado "hobbed bolt" que agarra plástico y lo empuja hacia abajo.
Luego el hilo de plástico, empujado se mete en un tubo metálico llamado HOTEND. Una resistencia calienta el Hotend derritiendo el plástico. Que gracias a la fuerza que le proporciona la traccion de la otra parte, sale por un orificio muy pequeño en la parte inferior del extrusor.
Hay varios modelos de extrusores, nosotros armamos el modelo WADE.
Para armar el extrusor se necesitan las siguientes piezas:
- Hotend, o pico. En particular nosotros usamos el Hotend "Argento" http://jfart.com.ar/ que utiliza filamento plástico de 1,75mm
- Piezas impresas
- 1 Motor NEMA17

Vino el diseñador y fabricante del Hotend Argento, Javier Ameghino y nos dió una charla muy interesante.
\[\[Datos útiles sacados de la charla de Javier\]\]

Se obtuvieron las piezas impresas. Se necesita un motor,
Atornillar un motor al cuerpo del extrusor y ponerle el engranaje chiquito. Al engranaje grande hay que ponerle un tornillo grande con cabeza exagonal que tiene una zona fresada con muescas en la mitad.

El extrusor se atornilla al carro del eje X

Cama calefaccionada
-------------------

La cama calefaccionada consiste de un circuito impreso con una pista larga usada a modo de resistencia para disipar calor. Posee agujeros para fijarla a la base de madera mediante tornillos largos que permiten regular la inclinacion. Sobre el circuito impreso se apoya el vidrio que es la superficie donde se apoyan las piezas que se están imprimiendo.

La resistencia tiene que disipar unos 100 watts aprox. Hay diseños libres de circuitos impresos para usar acá
http://reprap.org/wiki/PCB\_Heatbed
Una version interesante es la MK2b que permite alimentarla con 12v o 24v
Nosotros estabamos a punto de fabricar esta placa, cuando un amigo del pañol encontró una placa tirada con lineas de cobre dibujadas en paralelo. Ahorramos bastante plata al usar esta placa, haciendo puentes entre las lineas para obtener la resistencia deseada, aprox 1ohm.

Talvez es más barato traerla de afuera que fabricarla acá.
Acá a venden en e-bay: http://www.ebay.com/itm/RepRap-PCB-Heatbed-MK2-Improved-heated-bed-for-Prusa-Mendel-/270938872936

por lo que la fuente que se utilice tiene que entregar unos 11A en 12v, dado que también alimenta a la resistencia del extrusor. La solución más cómoda es usar una fuente de PC que entregue unos 15A en 12v. Un poco más vendría bien para quedarnos tranquilos.

Sobre el circuito impreso de la cama se apoya un vidrio con las siguientes características:
![](https://labi.fi.uba.ar/chiliproject/attachments/1152/Vidrio.png)

Y se lo sujeta con broches de librería metálicos como el de la imágen
![](https://labi.fi.uba.ar/chiliproject/attachments/1149/Broche.jpeg)

Modificación en la alimentación de la cama calefaccionada.
----------------------------------------------------------

Como no contábamos con esta fuente, usamos una fuente de PC para alimentar toda la impresora menos la cama. Para alimentar la resistencia de la cama, la solucion más económica (72 pesos julio 2013) fue utilizar una fuente para lamparas halógenas, que permite alimentar hasta 3 dicroicas de 50w.
http://www.interelec.com.ar/index.php?page=shop.product\_details&flypage=flypage.tpl&product\_id=128&category\_id=54&option=com\_virtuemart&Itemid=53
La salida de esta fuente se conecta directo a la resistencia de la cama, y se le coloca en paralelo un led con una resistencia.
Se busca poder encender y apagar la fuente mediante la placa controladora RAMPS. La bornera que controla la corriente de la resistencia, entrega 12v cuando se enciende. Está preparada para aguantar mucha corriente, toda la que necesita la resistencia, pero nosotros sólo vamos a tomar unos miliamperes para encender un MOC (opto-triac). Este MOC controla un triac que enciende y apaga la fuente.
VER EL CIRCUITO \[\[https://labi.fi.uba.ar/chiliproject/attachments/1150/ControlTemp.png\]\]

Con este modificación se logró que la impresora funcione con una fuente de PC común, sin exigirla. Y la solución elegida fue bastante económica. El MOC, aisla la lógica de la impresora de los 220v de la red, y la salida de la fuente también está aislada por un transformador. También se exige menos la RAMPS, dado que el transistor que controlaba la corriente de la cama ahora maneja corrientes despreciables y trabaja frío.

Cableado
--------

Desarmamos un cable paralelo de una impresora vieja, y de ahí sacamos todos los cables finitos para la impresora.

\[\[Cableado\]\]

Programación del Firmware de la impresora
-----------------------------------------

En nuestro caso, la impresora se controla con un kit arduino mega 2560, y a este hay que cargarle un firmware. Es posible utilizar otras placas controladoras para la impresora, algunas diseñadas específicamente para eso. Y también se puede elegir entre diferentes firmwares que cumplen la misma función.

En principio conozco 3 modelos de firmware, estos son gratuitos y de código abierto.
- Marlin (basado en sprinter)
- Sprinter
- Repetier

En nuestro caso particular usamos Marlin 1.0 , que es el más común, es más rápido porque predice los movimientos con anticipación "LOOK AHEAD".
\[\[Instalación del Firmware\]\]
Talvez en el futuro hay que analizar las otras versiones de firmware también para asegurarnos que estamos usando la mejor. Puede cambiar mucho el comportamiento de la impresora con las diferentes versiones de firmware.

Fin de carrera con sensor Hall
------------------------------

ESTO NO ESTÁ PROBADO.
Se busca cambiar los fines de carrera mecánicos, por fines de carrera con sensores Hall. Con esto se busca mejorar la presición en la obtención de la posición cero del eje Z. Prácticamente con cada impresión es necesario calibrar el cero del eje Z, con este dispositivo esperamos que la calibración se mantenga por un tiempo mayor. Y que el proceso de calibración sea más simple.
Para usar esto es necesario modificar el firmware del arduino, para sacar la resistencia de pull-up donde conectemos los sensores y posiblemente haya que invertir la detección (también se puede hacer modificando el firmware).

Como anexo están los archivos de diseño hechos en Kicad.
