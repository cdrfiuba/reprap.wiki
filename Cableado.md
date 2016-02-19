Cableado
========

En el siguiente gráfico se ve el diagrama genérico de conexiones de la impresora. Es para un modelo con 2 extrusores, y sin usar la fuente de alimentación para lámparas dicroicas.
La placa RAMPS se enchufa sobre el kit arduino. El arduino se conecta con el cable USB con la computadora que controla la impresora.
La alimentación para toda la impresora, incluyendo las resistencias de los extrusores y la resistencia de la cama calefaccionada, viene de la fuente de alimentación, a través de 4 cables.
Si usamos la fuente de dicroicas para la cama calefaccionada, el circuito con el triac se conecta a la bornera D8 pero hay que tener en cuenta que la polaridad influye, talvez hay que dar vuelta los cables si no funciona. Al usar esta fuente, la corriente que maneja la RAMPS se reduce, exigiendo menos al transistor de potencia. Como se usan dos fuentes independientes, es práctico poner un interruptor general para apagar todo con una sola llave.

Lo más probable es que en un modelo inicial, se utilice sólo un extrusor. Así que podemos ignorar el segundo extrusor.

![](https://labi.fi.uba.ar/chiliproject/attachments/1032/CableadoReprap.svg)
