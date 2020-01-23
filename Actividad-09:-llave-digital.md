## ¿Cómo funciona una llave?
Habrás tenido muchas llaves en la mano, y las habrás usado sin darte cuenta de cuál es el principio de funcionamiento. No es excesivamente complejo: unos dientes y huecos se insertan en una cerradura y producen el desplazamiento de unos muelles que, en la combinación adecuada, provocan la apertura de la puerta en cuestión.

## ¿Qué es una "llave digital"?  
Si le echamos un poco de imaginación, podemos ver que una llave se puede construir como una secuencia de interruptores que pueden estar a "1" (encendidos, que serían los diente de la llave) o a "0" (apagados, que serían los huecos de la llave).
Aunque se podrán construir de múltiples otras formas, podemos hacer una **llave digital** con un circuito lógico que, teniendo una combinación de entrada (o más de una, según se estime oportuno), nos dé una salida "ON".  

La implementación de esto se realizará a partir de puertas lógicas, con circuitos integrados de la familia [74xx (TTL)](https://es.wikipedia.org/wiki/Serie_7400) ó [40xx (CMOS)](https://es.wikipedia.org/wiki/Serie_4000).  

Una clave única se puede conseguir a partir de una combinación de puertas AND.  
Por ejemplo, si tenemos cuatro pulsadores, una **clave** puede ser: primer pulsador, pulsado (1); segundo pulsador, sin pulsar (0); tercer pulsador, pulsado (1); cuarto pulsador, pulsado (1). Si agrupamos estos cuatro pulsadores formando un _nibble_, tendremos que las clave de apertura será 1011.  

Lo vemos implementado en la siguiente figura:  

![Clave única con puertas AND](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/LlaveNibble.gif)


Una clave doble se puede conseguir a partir de una combinación de puertas AND y puertas OR. Esto tiene sentido en un montaje como el que vamos a crear, porque podemos poner nuestra "llave digital" de dos formas (hacia arriba o hacia abajo).
Por ejemplo, si queremos que nuestra llave abra en las dos posiciones, tendrán que valer las claves "1011" y "1101". Para ello basta con montar un circuito como éste:
![Clave única con puertas AND](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/LlaveNibbleDoble.gif)
