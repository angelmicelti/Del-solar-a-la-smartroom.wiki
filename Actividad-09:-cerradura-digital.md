## ¿Cómo funciona una cerradura?
Habrás tenido muchas llaves en la mano, y las habrás usado sin darte cuenta de cuál es el principio de funcionamiento. No es excesivamente complejo: unos dientes y huecos se insertan en la cerradura y producen el desplazamiento de unos pequeños cilindros que, en la combinación adecuada, provocan la apertura de un pestillo y, posteriormente, de la puerta en cuestión.

## ¿Qué es una "llave digital"?  
Si le echamos un poco de imaginación, podríamos ver que una llave se puede construir como una secuencia de interruptores que pueden estar a "1" (encendidos, que serían los diente de la llave) o a "0" (apagados, que serían los huecos de la llave).  

![Llave](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/llave.jpg "Llave con posibles bits")


Aunque se podrán construir de múltiples otras formas, podemos hacer una **cerradura digital** con un circuito lógico que, teniendo una combinación de entrada (o más de una, según se estime oportuno), nos dé una salida "ON" si la combinación que introducimos, por ejemplo, en un registro, es correcta, y "OFF" si no lo es.  

La implementación de esto se realizará a partir de puertas lógicas, con circuitos integrados de la familia [74xx (TTL)](https://es.wikipedia.org/wiki/Serie_7400) ó [40xx (CMOS)](https://es.wikipedia.org/wiki/Serie_4000).  

Una clave única se puede conseguir a partir de una combinación de puertas AND.  
Por ejemplo, si tenemos cuatro pulsadores, una **clave** puede ser: primer pulsador, pulsado (1); segundo pulsador, sin pulsar (0); tercer pulsador, pulsado (1); cuarto pulsador, pulsado (1). Si agrupamos estos cuatro pulsadores formando un _nibble_, tendremos que la **clave de apertura** será 1011.  

Lo vemos implementado en la siguiente figura:  

![Clave única con puertas AND](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibble.gif)


Una clave doble se puede conseguir a partir de una combinación de puertas AND y puertas OR. Esto tiene sentido en un montaje como el que vamos a crear, porque podemos poner nuestra "llave digital" de dos formas (hacia arriba o hacia abajo).
Por ejemplo, si queremos que nuestra llave abra en las dos posiciones, tendrán que valer las claves "1011" y "1101". Para ello basta con montar un circuito como éste:
![Clave única con puertas AND](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibbleDoble.gif)  

Todo el conjunto de puertas lógicas podría ser introducido en una "caja" opaca, a la que sólo llegaran cuatro cables (los que vienen de los pulsadores) y de la que saliera sólo uno (el que va al LED, que está simulando el estado de la cerradura). El resultado sería el siguiente:  

CLAVE ÚNICA:  

![Cerradura "opaca"](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibbleCaja.gif)  

CLAVE DOBLE:  

![Cerradura doble "opaca"](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibbleCaja2.gif)
